# Database Retry — C# Examples

Concrete example using ADO.NET/EF Core with [Polly](https://github.com/App-vNext/Polly) for resilience. For the pattern overview, exception classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry around the transaction

```csharp
public class Repository
{
    private readonly DbContext _dbContext;

    public Repository(DbContext dbContext) => _dbContext = dbContext;

    public async Task<T> ExecuteAsync<T>(Func<DbContext, Task<T>> operation)
    {
        await using var transaction = await _dbContext.Database.BeginTransactionAsync();

        // ❌ Any transient SqlException here is a hard failure for every caller
        var result = await operation(_dbContext);
        await transaction.CommitAsync();
        return result;
    }
}
```

## CORRECT: retry policy wraps the gateway method, once, for all callers

```csharp
using Polly;
using Polly.Retry;
using Microsoft.Data.SqlClient;

public class RetryExhaustedException : Exception
{
    public RetryExhaustedException(string message, Exception inner) : base(message, inner) { }
}

public class Repository
{
    private const int MaxRetries = 3;
    private static readonly TimeSpan BaseDelay = TimeSpan.FromSeconds(0.5);

    private readonly DbContext _dbContext;
    private readonly ILogger<Repository> _logger;
    private readonly AsyncRetryPolicy _retryPolicy;

    public Repository(DbContext dbContext, ILogger<Repository> logger)
    {
        _dbContext = dbContext;
        _logger = logger;

        // ✅ Only retry connection-level failures - SqlException.IsTransient
        // already excludes constraint violations, permission errors, etc.
        _retryPolicy = Policy
            .Handle<SqlException>(ex => ex.IsTransient)
            .WaitAndRetryAsync(
                MaxRetries,
                attempt => BaseDelay * Math.Pow(2, attempt),
                onRetry: (ex, delay, attempt, _) =>
                    _logger.LogWarning(
                        "DB connection error, retrying. Attempt {Attempt}/{MaxRetries}",
                        attempt, MaxRetries));
    }

    public async Task<T> ExecuteAsync<T>(Func<DbContext, Task<T>> operation) // ✅ retry lives here
    {
        try
        {
            return await _retryPolicy.ExecuteAsync(async () =>
            {
                await using var transaction = await _dbContext.Database.BeginTransactionAsync();
                var result = await operation(_dbContext);
                await transaction.CommitAsync();
                return result;
            });
        }
        catch (SqlException ex) when (ex.IsTransient)
        {
            throw new RetryExhaustedException(
                $"Failed after {MaxRetries} retries due to connection issues", ex);
        }
    }
}
```

**Domain repositories delegate — no retry needed there:**

```csharp
public class OrderRepository
{
    private readonly Repository _repository;

    public OrderRepository(Repository repository) => _repository = repository;

    public Task<Guid> CreateOrderAsync(Guid customerId, decimal totalAmount) =>
        _repository.ExecuteAsync(async dbContext =>
        {
            var order = new Order { OrderId = Guid.NewGuid(), CustomerId = customerId, TotalAmount = totalAmount };
            dbContext.Add(order);
            await dbContext.SaveChangesAsync();
            return order.OrderId;
        }); // ✅ retry is inside ExecuteAsync()
}
```

## Testing Patterns

```csharp
[Fact]
public async Task ExecuteAsync_RetriesThenSucceeds()
{
    var callCount = 0;
    Func<DbContext, Task<string>> operation = _ =>
    {
        callCount++;
        if (callCount < 3) throw CreateTransientSqlException();
        return Task.FromResult("ok");
    };

    var result = await _repository.ExecuteAsync(operation);

    Assert.Equal("ok", result);
    Assert.Equal(3, callCount);
}

[Fact]
public async Task ExecuteAsync_ThrowsAfterExhaustingRetries()
{
    Func<DbContext, Task<string>> operation = _ => throw CreateTransientSqlException();

    await Assert.ThrowsAsync<RetryExhaustedException>(() => _repository.ExecuteAsync(operation));
}

[Fact]
public async Task ExecuteAsync_DoesNotRetryPermanentError()
{
    var callCount = 0;
    Func<DbContext, Task<string>> operation = _ =>
    {
        callCount++;
        throw new DbUpdateException("unique constraint violation");
    };

    await Assert.ThrowsAsync<DbUpdateException>(() => _repository.ExecuteAsync(operation));
    Assert.Equal(1, callCount); // no retry on a permanent error
}
```

## C#-Specific Tips
- Prefer a resilience library (Polly) over a hand-rolled loop — `WaitAndRetryAsync` with an exception predicate keeps classification and backoff declarative and testable.
- Use driver-provided transience signals where available (e.g. `SqlException.IsTransient`) instead of matching error numbers/messages.
- Register the retry policy once (e.g. via `IHttpClientFactory`-style DI registration or a singleton `Repository`) so every domain repository reuses it automatically.
- For `Microsoft.Data.SqlClient`, `IsTransient` already excludes constraint violations, permission errors, and other permanent failures — no separate exclusion list needed.
