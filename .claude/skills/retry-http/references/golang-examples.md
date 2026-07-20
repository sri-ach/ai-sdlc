# HTTP Retry — Go Examples

Concrete example implementing retry as an `http.RoundTripper` so every call through the shared `*http.Client` retries transparently. For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry, client created per call

```go
func GetAccount(accountID string) (*Account, error) {
    // ❌ New client per call - no pooling, no way to inject retry
    client := &http.Client{Timeout: 5 * time.Second}

    // ❌ No retry - a transient 503 fails the caller immediately
    resp, err := client.Get("https://partner.example/accounts/" + accountID)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    if resp.StatusCode >= 400 {
        return nil, fmt.Errorf("partner returned %d", resp.StatusCode)
    }
    return decodeAccount(resp.Body)
}
```

## CORRECT: retrying RoundTripper wraps the shared client, 4xx never retried

```go
import (
    "context"
    "errors"
    "fmt"
    "io"
    "net"
    "net/http"
    "log/slog"
    "syscall"
    "time"
)

const (
    maxRetries = 3
    baseDelay  = 500 * time.Millisecond
)

var ErrRetryExhausted = errors.New("http retry: exhausted retries due to transient errors")

// retryingTransport retries 5xx responses and network/timeout errors.
// 4xx responses are returned as-is - they are permanent client errors.
type retryingTransport struct {
    next   http.RoundTripper
    logger *slog.Logger
}

func (t *retryingTransport) RoundTrip(req *http.Request) (*http.Response, error) {
    var lastErr error

    for attempt := 1; attempt <= maxRetries; attempt++ {
        attemptReq := req
        if attempt > 1 && req.Body != nil {
            if req.GetBody == nil {
                return nil, fmt.Errorf("request body is not replayable across retries")
            }
            body, err := req.GetBody()
            if err != nil {
                return nil, fmt.Errorf("failed to recreate request body for retry: %w", err)
            }
            cloned := req.Clone(req.Context())
            cloned.Body = body
            attemptReq = cloned
        }

        resp, err := t.next.RoundTrip(attemptReq)

        if err == nil && resp.StatusCode < 500 {
            return resp, nil // success, or a 4xx that must not be retried
        }

        if err != nil && !isTransient(err) {
            return nil, err // permanent error - propagate immediately
        }

        if resp != nil {
            io.Copy(io.Discard, resp.Body) // drain before retrying
            resp.Body.Close()
        }

        lastErr = err
        if lastErr == nil {
            lastErr = fmt.Errorf("server returned %d", resp.StatusCode)
        }

        if attempt < maxRetries {
            t.logger.Warn("transient HTTP error, retrying", "attempt", attempt, "max_retries", maxRetries)
            time.Sleep(baseDelay * time.Duration(1<<attempt))
        }
    }
    return nil, errors.Join(ErrRetryExhausted, lastErr)
}

func isTransient(err error) bool {
    var netErr net.Error
    if errors.As(err, &netErr) {
        return netErr.Timeout()
    }

    return errors.Is(err, syscall.ECONNRESET) ||
        errors.Is(err, syscall.ECONNREFUSED) ||
        errors.Is(err, io.ErrUnexpectedEOF)
}

func NewPartnerClient(logger *slog.Logger) *http.Client {
    return &http.Client{
        Timeout:   5 * time.Second,
        Transport: &retryingTransport{next: http.DefaultTransport, logger: logger}, // ✅ retry lives here
    }
}
```

**Callers use the shared client with no retry logic of their own:**

```go
type PartnerClient struct {
    httpClient *http.Client // ✅ shared, injected client with the retrying transport
    baseURL    string
}

func (c *PartnerClient) GetAccount(ctx context.Context, accountID string) (*Account, error) {
    req, _ := http.NewRequestWithContext(ctx, http.MethodGet, c.baseURL+"/accounts/"+accountID, nil)

    resp, err := c.httpClient.Do(req) // ✅ retry is inside the transport
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    if resp.StatusCode >= 400 {
        return nil, fmt.Errorf("partner returned %d", resp.StatusCode)
    }
    return decodeAccount(resp.Body)
}

func (c *PartnerClient) CreatePayment(ctx context.Context, payment Payment, idempotencyKey string) error {
    req, _ := http.NewRequestWithContext(ctx, http.MethodPost, c.baseURL+"/payments", payment.Reader())
    req.Header.Set("Idempotency-Key", idempotencyKey) // ✅ makes the POST safe to retry

    resp, err := c.httpClient.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    return nil
}
```

## Testing Patterns

```go
type sequenceRoundTripper struct {
    responses []*http.Response
    errors    []error
    calls     int
}

func (s *sequenceRoundTripper) RoundTrip(*http.Request) (*http.Response, error) {
    i := s.calls
    s.calls++
    return s.responses[i], s.errors[i]
}

func TestRetryingTransport_RetriesThenSucceeds(t *testing.T) {
    inner := &sequenceRoundTripper{
        responses: []*http.Response{{StatusCode: 503, Body: http.NoBody}, {StatusCode: 503, Body: http.NoBody}, {StatusCode: 200, Body: http.NoBody}},
        errors:    []error{nil, nil, nil},
    }
    transport := &retryingTransport{next: inner, logger: testLogger(t)}

    resp, err := transport.RoundTrip(httptest.NewRequest(http.MethodGet, "/accounts/1", nil))

    require.NoError(t, err)
    require.Equal(t, http.StatusOK, resp.StatusCode)
    require.Equal(t, 3, inner.calls)
}

func TestRetryingTransport_DoesNotRetry4xx(t *testing.T) {
    inner := &sequenceRoundTripper{
        responses: []*http.Response{{StatusCode: 404, Body: http.NoBody}},
        errors:    []error{nil},
    }
    transport := &retryingTransport{next: inner, logger: testLogger(t)}

    resp, err := transport.RoundTrip(httptest.NewRequest(http.MethodGet, "/accounts/1", nil))

    require.NoError(t, err)
    require.Equal(t, http.StatusNotFound, resp.StatusCode)
    require.Equal(t, 1, inner.calls) // no retry on a client error
}
```

## Go-Specific Tips
- Implement retry as an `http.RoundTripper` wrapping `Transport` on a shared `*http.Client` — every call through that client retries automatically, with no per-call-site code.
- Always drain and close the response body before retrying to avoid leaking connections.
- Classify network errors with `net.Error`/`errors.As`; classify HTTP failures by `resp.StatusCode >= 500`, never by matching response bodies.
- Attach an idempotency key header for POST/PATCH before allowing the retrying transport to touch those requests.
