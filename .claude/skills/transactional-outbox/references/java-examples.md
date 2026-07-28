# Transactional Outbox — Java Examples

Concrete example using Spring Data JPA for an order-processing service. For the pattern overview, decision tree, and common mistakes, see the parent [SKILL.md](../SKILL.md) — this file only covers language-specific code.

## Domain Models

```java
public enum OrderStatus {
    PENDING, CONFIRMED, CANCELLED
}

@Entity
@Table(name = "orders")
public class Order {
    @Id
    private UUID orderId;
    private UUID customerId;
    private BigDecimal totalAmount;

    @Enumerated(EnumType.STRING)
    private OrderStatus status = OrderStatus.PENDING;

    // constructors, getters, setters omitted
}

@Entity
@Table(name = "transaction_outbox")
public class OutboxEvent {
    // Row written in the SAME transaction as the domain change.
    @Id
    private UUID id;
    private String aggregateType;   // e.g. "order"
    private UUID aggregateId;
    private String eventType;       // "CREATED" | "CANCELLED"

    @Column(columnDefinition = "jsonb")
    private String payload;         // serialized JSON
    private String topic;
    private Instant createdAt = Instant.now();
    private Instant processedAt;    // null until published

    // constructors, getters, setters omitted
}
```

## WRONG: dual-write problem

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final MessageBroker messageBroker;

    @Transactional
    public UUID createOrder(UUID customerId, BigDecimal totalAmount) {
        Order order = new Order(UUID.randomUUID(), customerId, totalAmount);

        // Step 1: commit the database write
        orderRepository.save(order);
        // Transaction commits when the method returns.

        // Step 2: separate operation - if this fails, the order exists with no event
        try {
            messageBroker.publish("orders", Map.of("orderId", order.getOrderId(), "status", order.getStatus()));
        } catch (Exception e) {
            // Too late to roll back the DB write - order and event are now inconsistent
            log.error("Failed to publish order event", e);
        }

        return order.getOrderId();
    }
}
```

## CORRECT: write the domain row + outbox row atomically

```java
@Repository
public interface OrderJpaRepository extends JpaRepository<Order, UUID> { }

@Repository
public interface OutboxEventJpaRepository extends JpaRepository<OutboxEvent, UUID> {
    List<OutboxEvent> findTop100ByProcessedAtIsNullOrderByCreatedAtAsc();
}

@Service
public class OrderService {

    private final OrderJpaRepository orderRepository;
    private final OutboxEventJpaRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public OrderService(OrderJpaRepository orderRepository,
                         OutboxEventJpaRepository outboxRepository,
                         ObjectMapper objectMapper) {
        this.orderRepository = orderRepository;
        this.outboxRepository = outboxRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional // ✅ both inserts share one transaction - commit together, or neither does
    public UUID createOrder(UUID customerId, BigDecimal totalAmount) {
        Order order = new Order(UUID.randomUUID(), customerId, totalAmount);
        orderRepository.save(order);

        outboxRepository.save(new OutboxEvent(
                UUID.randomUUID(),
                "order",
                order.getOrderId(),
                "CREATED",
                toJson(Map.of("orderId", order.getOrderId(), "status", order.getStatus())),
                "orders"));

        return order.getOrderId();
    }

    @Transactional
    public void cancelOrder(UUID orderId) {
        Order order = orderRepository.findById(orderId)
                .orElseThrow(() -> new NoSuchElementException("Order " + orderId + " not found"));

        order.setStatus(OrderStatus.CANCELLED);
        orderRepository.save(order);

        outboxRepository.save(new OutboxEvent(
                UUID.randomUUID(),
                "order",
                order.getOrderId(),
                "CANCELLED",
                toJson(Map.of("orderId", order.getOrderId(), "status", order.getStatus())),
                "orders"));
    }

    private String toJson(Map<String, Object> payload) {
        try {
            return objectMapper.writeValueAsString(payload);
        } catch (JsonProcessingException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

## Relay process: poll the outbox and publish

```java
@Component
public class OutboxRelay {
    // Runs as a separate scheduled worker; publishes committed events and marks them processed.

    private final OutboxEventJpaRepository outboxRepository;
    private final MessageBroker messageBroker;
    private static final Logger log = LoggerFactory.getLogger(OutboxRelay.class);

    public OutboxRelay(OutboxEventJpaRepository outboxRepository, MessageBroker messageBroker) {
        this.outboxRepository = outboxRepository;
        this.messageBroker = messageBroker;
    }

    @Scheduled(fixedDelay = 1000) // keep it out of the request path
    @Transactional
    public void relayOutboxEvents() {
        List<OutboxEvent> pending = outboxRepository.findTop100ByProcessedAtIsNullOrderByCreatedAtAsc();

        for (OutboxEvent event : pending) {
            try {
                messageBroker.publish(event.getTopic(), event.getPayload());
                event.setProcessedAt(Instant.now());
            } catch (Exception e) {
                log.error("Failed to publish outbox event {}", event.getId(), e);
                // Left unprocessed - retried on the next poll
            }
        }
    }
}
```

## Testing Patterns

```java
@Test
void createOrderWritesDomainRowAndOutboxRow() {
    UUID orderId = orderService.createOrder(UUID.randomUUID(), BigDecimal.valueOf(42.0));

    assertTrue(orderJpaRepository.findById(orderId).isPresent());
    List<OutboxEvent> events = outboxEventJpaRepository.findAll().stream()
            .filter(e -> e.getAggregateId().equals(orderId))
            .toList();
    assertEquals(1, events.size());
    assertEquals("CREATED", events.get(0).getEventType());
}

@Test
void createOrderRollsBackBothOnFailure() {
    // simulate a failure in the outbox insert (e.g. via a Spring TransactionSynchronization
    // or a spy that throws), then assert the domain row was rolled back too:
    assertThrows(RuntimeException.class, () -> orderService.createOrderWithFailingOutbox());

    assertEquals(0, orderJpaRepository.count()); // order insert rolled back too
}
```

## Java-Specific Tips
- Use a single `@Transactional` method boundary so both the domain entity save and the outbox row save share one transaction — never call intermediate commits between them.
- Model `OutboxEvent` as a normal JPA entity, not a special framework type — it just needs to participate in the same commit/rollback as the domain entity.
- Run the relay via Spring's `@Scheduled` (or a Quartz job / separate worker process) — keep it out of the request path.
- Store `payload` as a `jsonb`/`text` column (via Jackson serialization) so events stay queryable without a separate deserialization step at write time.
- With plain JDBC (no Spring), wrap both inserts in a single `Connection` with `setAutoCommit(false)` and a manual `commit()`/`rollback()`.

## References
- **Python**: [python-examples.md](./python-examples.md)
- **Java**: this file
- **Pattern reference**: https://microservices.io/patterns/data/transactional-outbox.html
