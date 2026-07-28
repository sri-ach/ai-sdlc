# HTTP Retry — Java Examples

Concrete example using `java.net.http.HttpClient` with [resilience4j](https://resilience4j.readme.io/) for retry. For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry, client created per call

```java
public class PartnerClient {

    public Account getAccount(String accountId) throws IOException, InterruptedException {
        // ❌ New HttpClient per call - no connection reuse, no way to inject retry/mocks
        HttpClient client = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(5))
                .build();

        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://partner.example/accounts/" + accountId))
                .GET()
                .build();

        // ❌ No retry - a transient 503 fails the caller immediately
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() >= 400) {
            throw new HttpResponseException(response.statusCode(), response.body());
        }
        return Account.fromJson(response.body());
    }
}
```

## CORRECT: shared client + resilience4j retry, 4xx never retried

```java
import io.github.resilience4j.retry.Retry;
import io.github.resilience4j.retry.RetryConfig;
import io.github.resilience4j.retry.RetryRegistry;

import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.function.Predicate;

public class RetryExhaustedException extends RuntimeException {
    public RetryExhaustedException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class PartnerHttpClient {

    private static final int MAX_RETRIES = 3;
    private static final Duration BASE_DELAY = Duration.ofMillis(500);

    private final HttpClient httpClient; // ✅ shared/injected - poolable and mockable via a wrapper
    private final String baseUrl;
    private final Retry retry;

    public PartnerHttpClient(HttpClient httpClient, String baseUrl) {
        this.httpClient = httpClient;
        this.baseUrl = baseUrl;

        // ✅ Retry only 5xx responses and network-level IOException/timeouts.
        // 4xx (including 408) are never retried in this skill.
        RetryConfig config = RetryConfig.custom()
                .maxAttempts(MAX_RETRIES)
                .intervalFunction(attempt -> BASE_DELAY.toMillis() * (long) Math.pow(2, attempt))
                .retryOnException((Predicate<Throwable>) e ->
                        e instanceof java.io.IOException || e instanceof java.net.http.HttpTimeoutException)
                .retryOnResult(res -> res instanceof HttpResponse<?> r && r.statusCode() >= 500)
                .build();

        this.retry = RetryRegistry.of(config).retry("partner-client");
    }

    public Account getAccount(String accountId) {
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(baseUrl + "/accounts/" + accountId))
                .timeout(Duration.ofSeconds(5))
                .GET()
                .build();

        HttpResponse<String> response = executeWithRetry(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() >= 400) {
            throw new HttpResponseException(response.statusCode(), response.body()); // 4xx - permanent, not retried
        }
        return Account.fromJson(response.body());
    }

    public void createPayment(Payment payment, String idempotencyKey) {
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(baseUrl + "/payments"))
                .header("Content-Type", "application/json")
                .header("Idempotency-Key", idempotencyKey) // ✅ makes the POST safe to retry
                .POST(HttpRequest.BodyPublishers.ofString(payment.toJson()))
                .build();

        HttpResponse<String> response = executeWithRetry(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() >= 400) {
            throw new HttpResponseException(response.statusCode(), response.body());
        }
    }

    private <T> HttpResponse<T> executeWithRetry(HttpRequest request, HttpResponse.BodyHandler<T> handler) {
        try {
            return Retry.decorateCheckedSupplier(retry, () -> httpClient.send(request, handler)).get();
        } catch (Throwable e) {
            throw new RetryExhaustedException(
                    "Failed after " + MAX_RETRIES + " retries due to transient HTTP errors", e);
        }
    }
}
```

## Testing Patterns

```java
@Test
void getAccountRetriesThenSucceeds() throws Exception {
    HttpResponse<String> failing = mockResponse(503, "");
    HttpResponse<String> ok = mockResponse(200, accountJson());
    when(httpClient.send(any(), any())).thenReturn(failing, failing, ok);

    Account account = client.getAccount("acc-1");

    assertNotNull(account);
    verify(httpClient, times(3)).send(any(), any());
}

@Test
void getAccountDoesNotRetry4xx() throws Exception {
    when(httpClient.send(any(), any())).thenReturn(mockResponse(404, ""));

    assertThrows(HttpResponseException.class, () -> client.getAccount("missing"));

    verify(httpClient, times(1)).send(any(), any()); // no retry on a client error
}
```

## Java-Specific Tips
- Reuse a single `HttpClient` instance (it's thread-safe and pools connections internally) instead of constructing one per call.
- Use resilience4j's `RetryConfig.retryOnResult`/`retryOnException` predicates to keep 5xx/timeout classification declarative instead of a hand-rolled loop.
- For Spring-based services, `@Retryable(retryFor = {IOException.class}, noRetryFor = {HttpClientErrorException.class})` (Spring Retry) achieves the same separation with annotations.
- Attach an `Idempotency-Key` header before enabling retry on any POST/PATCH request.
- Never retry on `HttpClientErrorException`/4xx status codes — only `HttpServerErrorException`/5xx and `IOException`/timeout.

## References
- **Python**: [python-examples.md](./python-examples.md)
- **C#**: [csharp-examples.md](./csharp-examples.md)
- **Java**: this file
