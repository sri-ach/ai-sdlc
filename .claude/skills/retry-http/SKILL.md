---
name: retry-http
description: "Apply retry logic for transient outbound HTTP failures in Python, C#, or Java. Detect HTTP client calls missing retry on 5xx responses or network timeouts, and recommend exponential backoff that never retries 4xx errors or non-idempotent requests without a safeguard."
---

# HTTP Retry Pattern Expert

Apply retry with exponential backoff to outbound HTTP calls so transient server/network failures don't become hard errors, while never retrying client (4xx) errors. In this skill, retry policy is strict: retry only on 5xx responses and network/timeout failures. The guidance below (problem, detection heuristics, classification, idempotency rules, decision tree) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "retry", "transient failure", "timeout", "connection error", "5xx", "outbound call", "partner API", "resilience", "exponential backoff"
- **Code smells**: Outbound HTTP calls with no retry on 5xx/timeout, inconsistent timeout policy between methods, an HTTP client instantiated per-call instead of shared/injected, retry applied at the service layer instead of the HTTP client/adapter layer

## Pattern Overview

**Problem:** Outbound HTTP calls fail transiently — a 503 during a deploy, a network timeout, a dropped connection — but the caller shouldn't have to handle that.\
**Solution:** Wrap the shared HTTP client/adapter with retry middleware that retries only on 5xx responses and network/timeout errors, using exponential backoff. 4xx errors (client mistakes) are never retried.\
**Result:** Callers get a resilient client transparently; permanent client errors still surface immediately so the bug in the request gets fixed.

## When to Use

**✅ Apply retry when:** the call can fail due to a transient 5xx, timeout, or connection error; the HTTP verb/operation is idempotent or has an idempotency safeguard.

**❌ Skip retry for:** all 4xx responses (including 408 - fix/request handling instead of retrying at this layer); non-idempotent POSTs without an idempotency key; calls already behind a resilient gateway/service mesh with its own retry; the service layer (retry belongs in the HTTP client/adapter, not above it).

## Detect Opportunities (Red Flags)

- An outbound call to a partner/dependency has no retry at all — a transient 503 propagates straight to the caller
- Inconsistent timeout policy — one method sets a timeout, another doesn't, so a slow partner can hang the caller indefinitely
- The HTTP client is constructed inline per call instead of shared/injected — no connection pooling, and no way to intercept calls for retry/testing
- 4xx and 5xx are retried the same way — retrying a 4xx just resends a bad request
- A POST/PATCH without an idempotency key is retried, risking duplicate side effects on the server

## Core Retry Mechanics

**Backoff (illustrative default — tune per project):** `MAX_RETRIES = 3`, `BASE_DELAY = 0.5s`, exponential: `delay = BASE_DELAY * 2^attempt`.

| Attempt | Wait before | Cumulative |
|---|---|---|
| 1 | 0s (immediate) | 0s |
| 2 | 1.0s | 1.0s |
| 3 | 2.0s | 3.0s |
| — | raise a wrapped "retries exhausted" error | — |

**Response/error classification — transient vs. permanent:**

| Category | Transient (retry) | Permanent (never retry) |
|---|---|---|
| Status code | 5xx (server error) | 4xx (client error — fix the request) |
| Network | Connection timeout, connection refused/reset | — |
| Application | — | Business/validation exceptions raised from a successful response |

**Idempotency by HTTP verb:**

| Verb | Safe to retry? | Notes |
|---|---|---|
| GET | ✅ Always | No side effects |
| PUT | ✅ Yes (typically) | Full replace — same result each time |
| DELETE | ✅ Yes | Already-deleted = same end state |
| POST | ⚠️ Only with an idempotency key | Without one, a retried POST after a successful-but-lost response can create a duplicate resource |
| PATCH | ⚠️ Depends | Safe only if the patch itself is idempotent (e.g. "set to X", not "increment by 1") |

## Quick Decision Tree

```
Outbound HTTP call lacks retry?
├─ Is the failure a 5xx or a timeout/connection error? → retry with backoff ✅
├─ Is the failure a 4xx? → do NOT retry - fix the request ❌
├─ Is it a GET/PUT/DELETE? → safe to retry as-is ✅
├─ Is it a POST/PATCH without an idempotency key? → add the key before enabling retry ⚠️
└─ Is retry currently in the service layer? → move it into the HTTP client/adapter layer ❌→✅
```

## Layer Placement

| Layer | Apply retry? | Reason |
|---|---|---|
| HTTP client/adapter (shared, injected) | ✅ Yes — the only place | Every caller of the client benefits transparently |
| Service / business-logic layer | ❌ No | Retry is a transport concern |
| Route / controller / handler | ❌ No | Too high-level |

## Language Examples

Load the reference file matching the file you're working in — each covers the retry wrapper, status-code classification, idempotency, and tests with a concrete example:

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) |
| C# | `.cs` | [csharp-examples.md](./references/csharp-examples.md) |
| Java | `.java` | [java-examples.md](./references/java-examples.md) |

## Common Mistakes

1. **Retrying 4xx alongside 5xx** — a 400/404/422 is a client error; retrying it just resends the same bad request.
2. **Retry at the wrong layer** — adding retry in the service that calls the HTTP client instead of in the client/adapter itself.
3. **Per-call client instantiation** — creating a new HTTP client for every call prevents connection pooling and makes retry/mocking harder.
4. **Retrying non-idempotent POSTs without a safeguard** — can create duplicate resources on the server when a response is lost after a successful write.

## Testing Patterns

Verify, regardless of language:
1. **Retries then succeeds** — simulate N-1 transient failures (5xx/timeout) followed by success; assert the call count and final result.
2. **Exhausts and raises** — simulate `MAX_RETRIES` consecutive transient failures; assert a wrapped "retries exhausted" error.
3. **Never retries 4xx** — simulate a 4xx response; assert the call was made exactly once and the error propagates immediately.

See the language reference for concrete test code.

## Response Format

When suggesting HTTP retry:

1. **Identify the gap** — "This outbound call has no retry around transient 5xx/timeout failures"
2. **Explain the risk** — "A brief partner outage becomes a hard failure for every caller"
3. **Show the fix** — apply retry in the HTTP client/adapter, using the language reference for the active file
4. **Confirm idempotency** — flag any POST/PATCH that needs an idempotency key before retry is safe

## Language-Specific Tips

- **Python:** Wrap the shared client (`requests.Session` or `httpx.AsyncClient`) with a decorator that inspects `response.status_code` / catches `Timeout`/`ConnectionError`; inject the client so it can be mocked in tests. Full details in [python-examples.md](./references/python-examples.md).
- **C#:** Use `IHttpClientFactory` with a Polly `AddPolicyHandler` registered once per named/typed client, and a predicate that retries only on `HttpRequestException` or HTTP 5xx responses (never 4xx, including 408). Full details in [csharp-examples.md](./references/csharp-examples.md#c-specific-tips).
- **Java:** Reuse a single (thread-safe) `HttpClient` instance and wrap calls with resilience4j's `Retry`, classifying via `retryOnResult`/`retryOnException` predicates on the 5xx status code and `IOException`/timeout (never 4xx). Full details in [java-examples.md](./references/java-examples.md#java-specific-tips).

## References
- **Python**: [python-examples.md](./references/python-examples.md)
- **C#**: [csharp-examples.md](./references/csharp-examples.md)
- **Java**: [java-examples.md](./references/java-examples.md)
