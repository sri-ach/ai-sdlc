# Kafka Retry — C# Examples

Concrete example using the Confluent.Kafka .NET client. For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: handler crash on transient error, no dead-letter, non-idempotent producer

```csharp
public class OrderEventConsumer
{
    private readonly IConsumer<string, string> _consumer;

    public void Run(CancellationToken ct)
    {
        _consumer.Subscribe("orders");

        while (!ct.IsCancellationRequested)
        {
            var result = _consumer.Consume(ct);

            var orderEvent = Deserialize(result.Message.Value); // ❌ throws on malformed payload, crashes the loop
            ProcessOrderEvent(orderEvent);                       // ❌ no retry on transient broker errors

            _consumer.Commit(result);
        }
    }
}
```

## CORRECT: retry-then-dead-letter wrapper, idempotent producer

```csharp
using Confluent.Kafka;

public class DeserializationException : Exception
{
    public DeserializationException(string message) : base(message) { }
}

public class OrderEventConsumer
{
    private const int MaxRetries = 3;
    private static readonly TimeSpan BaseDelay = TimeSpan.FromSeconds(0.5);

    private readonly IConsumer<string, string> _consumer;
    private readonly IProducer<string, string> _dlqProducer;
    private readonly ILogger<OrderEventConsumer> _logger;

    public OrderEventConsumer(IConsumer<string, string> consumer, IProducer<string, string> dlqProducer, ILogger<OrderEventConsumer> logger)
    {
        _consumer = consumer;
        _dlqProducer = dlqProducer;
        _logger = logger;
    }

    private async Task HandleMessageAsync(ConsumeResult<string, string> result)
    {
        OrderEvent orderEvent;
        try
        {
            orderEvent = Deserialize(result.Message.Value);
        }
        catch (DeserializationException ex)
        {
            await DeadLetterAsync(result, ex.Message); // ✅ poison message - no retry, straight to dead-letter
            return;
        }

        Exception? lastError = null;
        for (var attempt = 1; attempt <= MaxRetries; attempt++)
        {
            try
            {
                await ProcessOrderEventAsync(orderEvent); // idempotent: upsert by orderEvent.Id
                return; // ✅ success
            }
            catch (KafkaException ex) when (!ex.Error.IsBrokerError && !ex.Error.IsFatal)
            {
                lastError = ex;
                if (attempt < MaxRetries)
                {
                    _logger.LogWarning("Transient Kafka error, retrying. Attempt {Attempt}/{MaxRetries}", attempt, MaxRetries);
                    await Task.Delay(BaseDelay * Math.Pow(2, attempt));
                }
            }
            catch (KafkaException ex)
            {
                _logger.LogError(ex, "Permanent Kafka error, not retrying");
                return; // authorization/permanent error - alert, do not retry, do not dead-letter silently
            }
        }
        await DeadLetterAsync(result, lastError?.Message ?? "unknown"); // ✅ exhausted - dead-letter, keep consuming
    }

    private Task DeadLetterAsync(ConsumeResult<string, string> result, string reason) =>
        _dlqProducer.ProduceAsync("orders.dlq", new Message<string, string>
        {
            Key = result.Message.Key,
            Value = result.Message.Value,
            Headers = new Headers { { "reason", Encoding.UTF8.GetBytes(reason) } },
        });

    public async Task RunAsync(CancellationToken ct)
    {
        _consumer.Subscribe("orders");

        while (!ct.IsCancellationRequested)
        {
            var result = _consumer.Consume(ct);
            await HandleMessageAsync(result);
            _consumer.Commit(result); // ✅ committed after success OR dead-letter, never before
        }
    }
}

public static class ProducerFactory
{
    public static IProducer<string, string> CreateIdempotent() =>
        new ProducerBuilder<string, string>(new ProducerConfig
        {
            BootstrapServers = "broker:9092",
            EnableIdempotence = true, // ✅ broker deduplicates retried sends
            Acks = Acks.All,
        }).Build();
}
```

## Testing Patterns

```csharp
[Fact]
public async Task HandleMessageAsync_RetriesThenSucceeds()
{
    var callCount = 0;
    _processOrderEvent = _ =>
    {
        callCount++;
        if (callCount < 3) throw new KafkaException(new Error(ErrorCode.Local_Transport));
        return Task.CompletedTask;
    };

    await _consumer.HandleMessageAsync(TestMessage());

    Assert.Equal(3, callCount);
    _dlqProducer.Verify(p => p.ProduceAsync(It.IsAny<string>(), It.IsAny<Message<string, string>>()), Times.Never);
}

[Fact]
public async Task HandleMessageAsync_DeadLettersAfterExhaustingRetries()
{
    _processOrderEvent = _ => throw new KafkaException(new Error(ErrorCode.Local_Transport));

    await _consumer.HandleMessageAsync(TestMessage());

    _dlqProducer.Verify(p => p.ProduceAsync("orders.dlq", It.IsAny<Message<string, string>>()), Times.Once);
}

[Fact]
public async Task HandleMessageAsync_DeadLettersPoisonMessageWithoutRetry()
{
    var callCount = 0;
    _processOrderEvent = _ => { callCount++; return Task.CompletedTask; };

    await _consumer.HandleMessageAsync(MalformedMessage());

    Assert.Equal(0, callCount); // deserialization failed before processing was ever attempted
    _dlqProducer.Verify(p => p.ProduceAsync("orders.dlq", It.IsAny<Message<string, string>>()), Times.Once);
}
```

## C#-Specific Tips
- Classify with `KafkaException.Error.IsBrokerError`/`IsFatal` rather than catching a bare `Exception`.
- Route `DeserializationException` (or your equivalent) straight to dead-letter — never spend retry attempts on a poison message.
- Call `_consumer.Commit(result)` only after `HandleMessageAsync` returns (success or dead-lettered), so an unprocessed message is never skipped.
- Set `EnableIdempotence = true` and `Acks = Acks.All` in `ProducerConfig` so retried sends are deduplicated by the broker.
