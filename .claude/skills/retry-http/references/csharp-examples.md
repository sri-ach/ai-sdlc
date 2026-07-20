# HTTP Retry — C# Examples

Concrete example using `HttpClient` with `IHttpClientFactory` and [Polly](https://github.com/App-vNext/Polly). For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry, client created per call

```csharp
public class PartnerClient
{
    public async Task<Account> GetAccountAsync(string accountId)
    {
        // ❌ New HttpClient per call - socket exhaustion risk, no pooling
        using var client = new HttpClient { Timeout = TimeSpan.FromSeconds(5) };

        // ❌ No retry - a transient 503 fails the caller immediately
        var response = await client.GetAsync($"https://partner.example/accounts/{accountId}");
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<Account>();
    }
}
```

## CORRECT: Polly policy registered once on a named/typed HttpClient

```csharp
using Polly;

// Startup / DI registration - retry lives here, once, for every call through this client
public static class HttpClientRegistration
{
    public static IServiceCollection AddPartnerClient(this IServiceCollection services)
    {
        services.AddHttpClient<PartnerClient>(client =>
            {
                client.BaseAddress = new Uri("https://partner.example");
                client.Timeout = TimeSpan.FromSeconds(5);
            })
            .AddPolicyHandler(GetRetryPolicy());

        return services;
    }

    private static IAsyncPolicy<HttpResponseMessage> GetRetryPolicy()
    {
        const int maxRetries = 3;
        var baseDelay = TimeSpan.FromSeconds(0.5);

        // ✅ Retry only 5xx and transport-level HttpRequestException.
        // 4xx (including 408) are never retried in this skill.
        return Policy<HttpResponseMessage>
            .Handle<HttpRequestException>()
            .OrResult(response => (int)response.StatusCode >= 500)
            .WaitAndRetryAsync(
                maxRetries,
                attempt => baseDelay * Math.Pow(2, attempt));
    }
}

public class PartnerClient
{
    private readonly HttpClient _httpClient; // ✅ injected by IHttpClientFactory, retry already wired up

    public PartnerClient(HttpClient httpClient) => _httpClient = httpClient;

    public async Task<Account> GetAccountAsync(string accountId)
    {
        var response = await _httpClient.GetAsync($"/accounts/{accountId}");
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<Account>();
    }

    public async Task CreatePaymentAsync(Payment payment, string idempotencyKey)
    {
        var request = new HttpRequestMessage(HttpMethod.Post, "/payments")
        {
            Content = JsonContent.Create(payment),
        };
        request.Headers.Add("Idempotency-Key", idempotencyKey); // ✅ makes the POST safe to retry

        var response = await _httpClient.SendAsync(request);
        response.EnsureSuccessStatusCode();
    }
}
```

## Testing Patterns

```csharp
[Fact]
public async Task GetAccountAsync_RetriesThenSucceeds()
{
    var handler = new SequenceHandler(
        new HttpResponseMessage(HttpStatusCode.ServiceUnavailable),
        new HttpResponseMessage(HttpStatusCode.ServiceUnavailable),
        new HttpResponseMessage(HttpStatusCode.OK) { Content = JsonContent.Create(new Account()) });

    var client = CreateClientWithRetryPolicy(handler);

    var account = await client.GetAccountAsync("acc-1");

    Assert.NotNull(account);
    Assert.Equal(3, handler.CallCount);
}

[Fact]
public async Task GetAccountAsync_DoesNotRetry4xx()
{
    var handler = new SequenceHandler(new HttpResponseMessage(HttpStatusCode.NotFound));
    var client = CreateClientWithRetryPolicy(handler);

    await Assert.ThrowsAsync<HttpRequestException>(() => client.GetAccountAsync("missing"));

    Assert.Equal(1, handler.CallCount); // no retry on a client error
}
```

## C#-Specific Tips
- Register clients with `IHttpClientFactory` (`AddHttpClient<T>()`) instead of `new HttpClient()` — it manages pooling and is where `AddPolicyHandler` attaches retry once, for every call.
- Build a policy that matches only `HttpRequestException` and `StatusCode >= 500` to enforce strict 5xx-only retry behavior.
- Prefer `WaitAndRetryAsync` with an exponential delay selector over a manual `for` loop — it composes with circuit breakers and timeouts from the same library.
- Attach an idempotency key header before allowing a POST/PATCH through a client with retry enabled.
