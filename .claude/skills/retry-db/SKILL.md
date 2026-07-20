---
name: retry-db
description: "Apply retry logic for transient database connection failures in Python, Go, or C#. Detect repository/data-access methods missing retry on connection drops, pool exhaustion, or transient network errors, and recommend exponential backoff with correct idempotency safeguards."
---

# Database Retry Pattern Expert

Apply retry with exponential backoff to database access code so transient connection failures don't become hard errors. The guidance below (problem, detection heuristics, exception classification, idempotency rules, decision tree) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "retry", "transient failure", "connection error", "connection reset", "pool exhausted", "database reliability", "resilience", "exponential backoff"
- **Code smells**: Repository/data-access methods with no retry around connection errors, immediate failure on connection drop, manual ad-hoc retry loops duplicated per method, flaky DB-dependent tests, retry logic living in the service/route layer instead of the data-access layer

## Pattern Overview

**Problem:** Database connections drop, pools get exhausted, and networks blip — all transient. Without retry, a single blip becomes a hard failure for the caller.\
**Solution:** Wrap the single lowest-level "execute" method of the data-access layer with a retry decorator/middleware that retries only on connection-level errors, using exponential backoff.\
**Result:** Callers of the repository never see transient connection failures; permanent errors (constraint violations, business exceptions) still propagate immediately.

## When to Use

**✅ Apply retry when:** the operation can fail due to a dropped/reset connection, pool exhaustion, or a brief network blip; the operation is idempotent or can be made so.

**❌ Skip retry for:** permanent errors (constraint/validation violations, business exceptions like "not found"); fast-fail health checks; code already wrapped by an outer retry (e.g. a resilient ORM/driver or a service mesh); the service or route layer (retry belongs at the data-access layer, not above it).

## Detect Opportunities (Red Flags)

- The lowest-level "execute"/session-gateway method has no retry wrapper at all
- A manual `for attempt in range(...)` retry loop duplicated across multiple repository methods, each with different backoff
- The connection-error exception is caught **inside** the retried method and swallowed (e.g. returns `None`), so the retry wrapper never sees it and never retries
- Retry decorator applied to a domain-specific repository method instead of the shared low-level gateway — duplicated effort, inconsistent backoff
- A broad "database error" type is retried without distinguishing connection failures from constraint/validation/business errors (over-broad retry can mask or duplicate a write)
- New INSERT-style operations added without a uniqueness constraint, making a retried write unsafe (could double-insert)

## Core Retry Mechanics

**Backoff (illustrative default — tune per project):** `MAX_RETRIES = 3`, `BASE_DELAY = 0.5s`, exponential: `delay = BASE_DELAY * 2^attempt`.

| Attempt | Wait before | Cumulative |
|---|---|---|
| 1 | 0s (immediate) | 0s |
| 2 | 1.0s | 1.0s |
| 3 | 2.0s | 3.0s |
| — | raise a wrapped "retries exhausted" error | — |

**Exception/error classification — transient vs. permanent:**

| Category | Transient (retry) | Permanent (never retry) |
|---|---|---|
| Connection | Connection reset/refused, pool exhausted, driver-reported "connection invalidated" | — |
| Data integrity | — | Unique/foreign-key constraint violations, data/validation errors |
| Business logic | — | "Not found", "precondition failed", and other domain exceptions |

**Idempotency by operation type:**

| Operation | Safe to retry? | Notes |
|---|---|---|
| Read (SELECT / get-by-id) | ✅ Always | No side effects |
| Update with a specific condition | ✅ Yes | Same result each time |
| Delete with a specific condition | ✅ Yes | Already-deleted = no-op |
| Insert | ⚠️ Only with a uniqueness constraint | A retried insert after a successful-but-uncommitted attempt should fail as a (non-retried) constraint violation, not duplicate |
| Increment (`counter += 1` in application code) | ⚠️ Unsafe | Use an atomic `SET col = col + 1` in SQL instead |

## Quick Decision Tree

```
Data-access method lacks retry?
├─ Is it the shared low-level "execute"/session gateway? → wrap it once with retry ✅
├─ Is it a domain-specific repository method calling that gateway? → do NOT add retry here ❌
├─ Does it catch the connection error internally and swallow it? → let it propagate to the retry wrapper ✅
├─ Is the failure a constraint/validation/business error? → do NOT retry ❌
└─ Is it an INSERT without a uniqueness constraint? → add the constraint before enabling retry ⚠️
```

## Layer Placement

| Layer | Apply retry? | Reason |
|---|---|---|
| Lowest-level data-access "execute"/session gateway | ✅ Yes — the only place | Every caller benefits transparently |
| Domain-specific repository method | ❌ No | Delegates to the gateway, which already retries |
| Service / business-logic layer | ❌ No | Retry is an infrastructure concern |
| Route / controller / handler | ❌ No | Too high-level; framework layer |

## Language Examples

Load the reference file matching the file you're working in — each covers the retry wrapper, exception classification, idempotency, and tests with a concrete example:

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) |
| Go | `.go` | [golang-examples.md](./references/golang-examples.md) |
| C# | `.cs` | [csharp-examples.md](./references/csharp-examples.md) |

## Common Mistakes

1. **Retry at the wrong layer** — adding retry to a domain repository method or the service layer instead of the shared low-level gateway.
2. **Swallowing the exception before the wrapper sees it** — an inner try/catch around the connection error means the retry logic never triggers.
3. **Retrying non-idempotent writes without a safeguard** — an INSERT without a uniqueness constraint can silently duplicate a row on retry.
4. **Treating every database exception as transient** — retrying constraint violations or business exceptions can mask real bugs or duplicate side effects.

## Testing Patterns

Verify, regardless of language:
1. **Retries then succeeds** — simulate N-1 transient failures followed by success; assert the operation was called N times and the correct result was returned.
2. **Exhausts and raises** — simulate `MAX_RETRIES` consecutive transient failures; assert a wrapped "retries exhausted" error is raised (not the raw driver exception).
3. **Never retries permanent errors** — simulate a constraint/validation error; assert the operation was called exactly once and the original exception propagates.

See the language reference for concrete test code.

## Response Format

When suggesting database retry:

1. **Identify the gap** — "This repository method has no retry around transient connection errors"
2. **Explain the risk** — "A brief connection drop becomes a hard failure for every caller"
3. **Show the fix** — apply the retry wrapper at the correct layer, using the language reference for the active file
4. **Confirm idempotency** — note any operation that needs a uniqueness constraint or atomic update before it's safe to retry

## Language-Specific Tips

- **Python:** Wrap the gateway method with a decorator (`functools.wraps`) that loops with `time.sleep`/`await asyncio.sleep`; distinguish transient vs. permanent via driver-specific exception types (e.g. an "operational error" vs. an "integrity error"). Full details in [python-examples.md](./references/python-examples.md).
- **Go:** Wrap the call with a small `withRetry(ctx, fn func() error) error` helper; classify errors with `errors.Is`/`errors.As` against driver-specific sentinel errors, not string matching. Full details in [golang-examples.md](./references/golang-examples.md#go-specific-tips).
- **C#:** Use a resilience library (e.g. Polly) with `WaitAndRetryAsync` and a predicate that checks `IsTransient` on the driver exception, rather than hand-rolling a loop. Full details in [csharp-examples.md](./references/csharp-examples.md#c-specific-tips).

## References
- **Python**: [python-examples.md](./references/python-examples.md)
- **Go**: [golang-examples.md](./references/golang-examples.md)
- **C#**: [csharp-examples.md](./references/csharp-examples.md)
