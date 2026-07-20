# Kafka Retry — Go Examples

Concrete example using `confluent-kafka-go`. For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: handler crash on transient error, no dead-letter, non-idempotent producer

```go
func run(consumer *kafka.Consumer, producer *kafka.Producer) {
    consumer.SubscribeTopics([]string{"orders"}, nil)

    for {
        msg, err := consumer.ReadMessage(-1)
        if err != nil {
            continue
        }

        orderEvent, err := deserialize(msg.Value)
        if err != nil {
            log.Fatal(err) // ❌ crashes the whole consumer on any error, even a transient one
        }

        if err := processOrderEvent(orderEvent); err != nil {
            log.Fatal(err) // ❌ no retry, no dead-letter fallback
        }

        consumer.CommitMessage(msg)
    }
}
```

## CORRECT: retry-then-dead-letter wrapper, idempotent producer

```go
import (
    "context"
    "errors"
    "log/slog"
    "time"

    "github.com/confluentinc/confluent-kafka-go/v2/kafka"
)

const (
    maxRetries = 3
    baseDelay  = 500 * time.Millisecond
)

var ErrDeserialization = errors.New("poison message: deserialization failed")

type OrderEventConsumer struct {
    consumer    *kafka.Consumer
    dlqProducer *kafka.Producer
    logger      *slog.Logger
}

func (c *OrderEventConsumer) handleMessage(msg *kafka.Message) {
    orderEvent, err := deserialize(msg.Value)
    if err != nil {
        c.deadLetter(msg, ErrDeserialization) // ✅ poison message - no retry, straight to dead-letter
        return
    }

    var lastErr error
    for attempt := 1; attempt <= maxRetries; attempt++ {
        err := processOrderEvent(orderEvent) // idempotent: upsert by orderEvent.ID
        if err == nil {
            return // ✅ success
        }

        var kafkaErr kafka.Error
        if errors.As(err, &kafkaErr) && !kafkaErr.IsRetriable() {
            c.logger.Error("permanent kafka error, not retrying", "err", err)
            return // authorization/permanent error - alert, do not retry, do not dead-letter silently
        }

        lastErr = err
        if attempt < maxRetries {
            c.logger.Warn("transient kafka error, retrying", "attempt", attempt, "max_retries", maxRetries)
            time.Sleep(baseDelay * time.Duration(1<<attempt))
        }
    }
    c.deadLetter(msg, lastErr) // ✅ exhausted - dead-letter, keep consuming
}

func (c *OrderEventConsumer) deadLetter(msg *kafka.Message, reason error) {
    c.dlqProducer.Produce(&kafka.Message{
        TopicPartition: kafka.TopicPartition{Topic: strPtr("orders.dlq")},
        Key:            msg.Key,
        Value:          msg.Value,
        Headers:        []kafka.Header{{Key: "reason", Value: []byte(reason.Error())}},
    }, nil)
}

func (c *OrderEventConsumer) Run(ctx context.Context) error {
    if err := c.consumer.SubscribeTopics([]string{"orders"}, nil); err != nil {
        return err
    }

    for ctx.Err() == nil {
        msg, err := c.consumer.ReadMessage(1 * time.Second)
        if err != nil {
            continue // poll timeout - not a message error
        }

        c.handleMessage(msg)
        c.consumer.CommitMessage(msg) // ✅ committed after success OR dead-letter, never before
    }
    return ctx.Err()
}

func newIdempotentProducer() (*kafka.Producer, error) {
    return kafka.NewProducer(&kafka.ConfigMap{
        "bootstrap.servers": "broker:9092",
        "enable.idempotence": true, // ✅ broker deduplicates retried sends
        "acks":               "all",
    })
}
```

## Testing Patterns

```go
func TestHandleMessage_RetriesThenSucceeds(t *testing.T) {
    calls := 0
    processOrderEvent = func(OrderEvent) error {
        calls++
        if calls < 3 {
            return kafka.NewError(kafka.ErrTransport, "transient", true)
        }
        return nil
    }

    c := newTestConsumer(t)
    c.handleMessage(testMessage())

    require.Equal(t, 3, calls)
    require.Zero(t, c.dlqProducer.(*fakeProducer).callCount)
}

func TestHandleMessage_DeadLettersAfterExhaustingRetries(t *testing.T) {
    processOrderEvent = func(OrderEvent) error {
        return kafka.NewError(kafka.ErrTransport, "transient", true)
    }

    c := newTestConsumer(t)
    c.handleMessage(testMessage())

    require.Equal(t, 1, c.dlqProducer.(*fakeProducer).callCount)
}

func TestHandleMessage_DeadLettersPoisonMessageWithoutRetry(t *testing.T) {
    c := newTestConsumer(t)
    c.handleMessage(malformedMessage())

    require.Equal(t, 1, c.dlqProducer.(*fakeProducer).callCount)
}
```

## Go-Specific Tips
- Classify with `kafka.Error.IsRetriable()` (or the equivalent for `segmentio/kafka-go`) rather than string-matching.
- Route deserialization failures straight to dead-letter — a poison message will never succeed on retry.
- Commit the message offset only after `handleMessage` returns (success or dead-lettered), never before, so the consumer doesn't skip unprocessed messages.
- Set `enable.idempotence: true` and `acks: all` in the producer's `ConfigMap` so retried sends are deduplicated by the broker.
