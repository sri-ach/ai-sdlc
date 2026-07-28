# Kafka Retry — Java Examples

Concrete example using the Apache Kafka Java client (`KafkaConsumer`/`KafkaProducer`). For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: handler crash on transient error, no dead-letter, non-idempotent producer

```java
public class OrderEventConsumer {

    private final KafkaConsumer<String, String> consumer;
    private final KafkaProducer<String, String> producer; // ❌ no idempotence configured

    public void run() {
        consumer.subscribe(List.of("orders"));

        while (true) {
            ConsumerRecords<String, String> records = consumer.poll(Duration.ofSeconds(1));
            for (ConsumerRecord<String, String> record : records) {
                OrderEvent event = deserialize(record.value()); // ❌ throws on malformed payload, crashes the loop
                processOrderEvent(event);                        // ❌ no retry on transient broker errors
            }
            consumer.commitSync();
        }
    }
}
```

## CORRECT: retry-then-dead-letter wrapper, idempotent producer

```java
import org.apache.kafka.clients.consumer.*;
import org.apache.kafka.clients.producer.*;
import org.apache.kafka.common.errors.RetriableException;

public class DeserializationException extends RuntimeException {
    public DeserializationException(String message) { super(message); }
}

public class OrderEventConsumer {

    private static final int MAX_RETRIES = 3;
    private static final Duration BASE_DELAY = Duration.ofMillis(500);
    private static final Logger log = LoggerFactory.getLogger(OrderEventConsumer.class);

    private final KafkaConsumer<String, String> consumer;
    private final KafkaProducer<String, String> dlqProducer;

    public OrderEventConsumer(KafkaConsumer<String, String> consumer, KafkaProducer<String, String> dlqProducer) {
        this.consumer = consumer;
        this.dlqProducer = dlqProducer;
    }

    private void handleMessage(ConsumerRecord<String, String> record) {
        OrderEvent event;
        try {
            event = deserialize(record.value());
        } catch (DeserializationException e) {
            deadLetter(record, "deserialization_error: " + e.getMessage()); // ✅ poison message - straight to dead-letter
            return;
        }

        Exception lastError = null;
        for (int attempt = 1; attempt <= MAX_RETRIES; attempt++) {
            try {
                processOrderEvent(event); // idempotent: upsert by event.id()
                return; // ✅ success
            } catch (RetriableException e) {
                lastError = e;
                if (attempt < MAX_RETRIES) {
                    log.warn("Transient Kafka error, retrying. Attempt {}/{}", attempt, MAX_RETRIES);
                    sleep(BASE_DELAY.multipliedBy((long) Math.pow(2, attempt)));
                }
            } catch (AuthorizationException e) {
                log.error("Permanent Kafka error, not retrying", e);
                return; // authorization/permanent error - alert, do not retry, do not dead-letter silently
            }
        }
        deadLetter(record, String.valueOf(lastError)); // ✅ exhausted - dead-letter, keep consuming
    }

    private void deadLetter(ConsumerRecord<String, String> record, String reason) {
        ProducerRecord<String, String> dlqRecord =
                new ProducerRecord<>("orders.dlq", record.key(), record.value());
        dlqRecord.headers().add("reason", reason.getBytes(StandardCharsets.UTF_8));
        dlqProducer.send(dlqRecord);
        dlqProducer.flush();
    }

    public void run() {
        consumer.subscribe(List.of("orders"));

        while (true) {
            ConsumerRecords<String, String> records = consumer.poll(Duration.ofSeconds(1));
            for (ConsumerRecord<String, String> record : records) {
                handleMessage(record);
            }
            consumer.commitSync(); // ✅ committed after success OR dead-letter, never before
        }
    }

    private static void sleep(Duration duration) {
        try {
            Thread.sleep(duration.toMillis());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

public final class ProducerFactory {
    public static KafkaProducer<String, String> createIdempotent() {
        Properties props = new Properties();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "broker:9092");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true); // ✅ broker deduplicates retried sends
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        return new KafkaProducer<>(props);
    }
}
```

## Testing Patterns

```java
@Test
void handleMessageRetriesThenSucceeds() {
    AtomicInteger calls = new AtomicInteger();
    doAnswer(inv -> {
        if (calls.incrementAndGet() < 3) throw new TimeoutException("broker unavailable");
        return null;
    }).when(orderProcessor).process(any());

    consumer.handleMessage(testRecord());

    assertEquals(3, calls.get());
    verify(dlqProducer, never()).send(any());
}

@Test
void handleMessageDeadLettersAfterExhaustingRetries() {
    doThrow(new TimeoutException("broker unavailable")).when(orderProcessor).process(any());

    consumer.handleMessage(testRecord());

    verify(dlqProducer, times(1)).send(argThat(r -> r.topic().equals("orders.dlq")));
}

@Test
void handleMessageDeadLettersPoisonMessageWithoutRetry() {
    consumer.handleMessage(malformedRecord());

    verify(orderProcessor, never()).process(any()); // deserialization failed before processing was attempted
    verify(dlqProducer, times(1)).send(any());
}
```

## Java-Specific Tips
- Classify with `org.apache.kafka.common.errors.RetriableException` (broker/network transient) vs. `AuthorizationException`/deserialization exceptions (permanent) rather than catching a bare `Exception`.
- Route `DeserializationException` (or your own poison-message exception) straight to dead-letter — never spend retry attempts on it.
- Call `consumer.commitSync()` only after every record in the batch is handled (success or dead-lettered), so an unprocessed message is never skipped.
- Set `ENABLE_IDEMPOTENCE_CONFIG = true` and `ACKS_CONFIG = "all"` in `ProducerConfig` so retried sends are deduplicated by the broker.
- If using Spring Kafka, `DefaultErrorHandler` with a `FixedBackOff`/`ExponentialBackOff` plus a `DeadLetterPublishingRecoverer` implements this whole pattern declaratively.

## References
- **Python**: [python-examples.md](./python-examples.md)
- **C#**: [csharp-examples.md](./csharp-examples.md)
- **Java**: this file
