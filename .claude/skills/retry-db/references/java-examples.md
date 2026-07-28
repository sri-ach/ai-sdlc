# Database Retry — Java Examples

Concrete example using Spring `JdbcTemplate`/`TransactionTemplate` with [resilience4j](https://resilience4j.readme.io/) for retry. For the pattern overview, exception classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry on the gateway method

```java
@Repository
public class Repository {
    // Shared low-level data-access gateway - every domain repo calls execute()

    private final TransactionTemplate transactionTemplate;

    public Repository(TransactionTemplate transactionTemplate) {
        this.transactionTemplate = transactionTemplate;
    }

    public <T> T execute(Function<TransactionStatus, T> operation) {
        // ❌ Any connection error here becomes a hard failure for every caller
        return transactionTemplate.execute(operation::apply);
    }
}
```

## CORRECT: retry wrapper on the gateway, once, for all callers

```java
import io.github.resilience4j.retry.Retry;
import io.github.resilience4j.retry.RetryConfig;
import io.github.resilience4j.retry.RetryRegistry;
import org.springframework.dao.TransientDataAccessException;
import org.springframework.dao.DataIntegrityViolationException;

public class RetryExhaustedException extends RuntimeException {
    public RetryExhaustedException(String message, Throwable cause) {
        super(message, cause);
    }
}

@Repository
public class Repository {

    private static final int MAX_RETRIES = 3;
    private static final Duration BASE_DELAY = Duration.ofMillis(500);

    private final TransactionTemplate transactionTemplate;
    private final Retry retry;
    private static final Logger log = LoggerFactory.getLogger(Repository.class);

    public Repository(TransactionTemplate transactionTemplate) {
        this.transactionTemplate = transactionTemplate;

        // ✅ Only retry Spring's TransientDataAccessException hierarchy (connection loss,
        // deadlocks, pool exhaustion). DataIntegrityViolationException (constraint
        // violations) and other permanent errors are never retried.
        RetryConfig config = RetryConfig.custom()
                .maxAttempts(MAX_RETRIES)
                .intervalFunction(attempt -> BASE_DELAY.toMillis() * (long) Math.pow(2, attempt))
                .retryOnException(e -> e instanceof TransientDataAccessException)
                .build();

        this.retry = RetryRegistry.of(config).retry("db-gateway");
    }

    public <T> T execute(Function<TransactionStatus, T> operation) { // ✅ retry lives here
        try {
            return Retry.decorateSupplier(retry,
                    () -> transactionTemplate.execute(operation::apply)).get();
        } catch (TransientDataAccessException e) {
            throw new RetryExhaustedException(
                    "Failed after " + MAX_RETRIES + " retries due to connection issues", e);
        }
    }
}
```

**Domain repositories delegate — no retry needed there:**

```java
@Repository
public class OrderRepository {
    // Domain repo - no retry logic here, execute() already retries

    private final Repository repository;
    private final JdbcTemplate jdbcTemplate;

    public OrderRepository(Repository repository, JdbcTemplate jdbcTemplate) {
        this.repository = repository;
        this.jdbcTemplate = jdbcTemplate;
    }

    public UUID createOrder(UUID customerId, BigDecimal totalAmount) {
        return repository.execute(status -> { // ✅ retry is inside execute()
            UUID orderId = UUID.randomUUID();
            jdbcTemplate.update(
                    "INSERT INTO orders (id, customer_id, total_amount) VALUES (?, ?, ?)",
                    orderId, customerId, totalAmount);
            return orderId;
        });
    }
}
```

## Testing Patterns

```java
@Test
void executeRetriesThenSucceeds() {
    AtomicInteger calls = new AtomicInteger();
    Function<TransactionStatus, String> op = status -> {
        if (calls.incrementAndGet() < 3) {
            throw new TransientDataAccessResourceException("connection lost");
        }
        return "ok";
    };

    String result = repository.execute(op);

    assertEquals("ok", result);
    assertEquals(3, calls.get());
}

@Test
void executeThrowsAfterExhaustingRetries() {
    Function<TransactionStatus, String> op = status -> {
        throw new TransientDataAccessResourceException("connection lost");
    };

    assertThrows(RetryExhaustedException.class, () -> repository.execute(op));
}

@Test
void executeDoesNotRetryPermanentError() {
    AtomicInteger calls = new AtomicInteger();
    Function<TransactionStatus, String> op = status -> {
        calls.incrementAndGet();
        throw new DataIntegrityViolationException("unique constraint violation");
    };

    assertThrows(DataIntegrityViolationException.class, () -> repository.execute(op));
    assertEquals(1, calls.get()); // no retry on a permanent error
}
```

## Java-Specific Tips
- Classify with Spring's `TransientDataAccessException` hierarchy (or JDBC `SQLTransientException`/`SQLTransientConnectionException` if not using Spring) rather than matching vendor SQL error codes by hand.
- Use resilience4j's `Retry.decorateSupplier`/`@Retry` annotation over a hand-rolled `for` loop copy-pasted into every repository method.
- With plain JDBC (no Spring), catch `java.sql.SQLTransientException` for retryable errors and `java.sql.SQLIntegrityConstraintViolationException` for permanent ones.
- Keep `MAX_RETRIES`/`BASE_DELAY` as named constants so they can be tuned or overridden per environment without touching the retry logic.

## References
- **Python**: [python-examples.md](./python-examples.md)
- **C#**: [csharp-examples.md](./csharp-examples.md)
- **Java**: this file
