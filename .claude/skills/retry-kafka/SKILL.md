---
name: retry-kafka
description: "Apply retry logic for transient Kafka consumer and producer failures in Python, C#, or Java. Detect consumer handlers that crash on broker/network errors without a dead-letter fallback, and non-idempotent producers, then recommend retry with backoff plus safe failure handling."
---

# Kafka Retry Pattern Expert

Apply retry with exponential backoff to Kafka consumer message handling and producer sends so transient broker/network failures don't crash the consumer or silently drop messages. The guidance below (problem, detection heuristics, classification, idempotency rules, decision tree) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "retry", "transient failure", "consumer crash", "dead letter", "DLQ", "broker unavailable", "idempotent producer", "resilience", "exponential backoff"
- **Code smells**: A consumer handler that throws on a transient broker/network error and takes the consumer down, no dead-letter topic for messages that exhaust retries, a producer without idempotence enabled, retry logic embedded in business/domain logic instead of the consumer loop or a handler wrapper

## Pattern Overview

**Problem:** Brokers rebalance, connections drop, and requests time out — all transient. Without retry, a single blip can crash a consumer process or, worse, silently drop a message. Without idempotent producer config, a retried send can duplicate a message.\
**Solution:** Wrap the consumer's message-processing handler with retry-with-backoff for transient errors, route to a dead-letter topic once retries are exhausted, and enable idempotent/exactly-once producer configuration.\
**Result:** The consumer stays up through transient broker issues, poison messages land in a dead-letter topic instead of blocking the partition forever, and retried sends never duplicate.

## When to Use

**✅ Apply retry when:** the failure is a broker/network-level error (connection lost, broker unavailable, request timeout); the message handler is idempotent or the dead-letter path is used for anything that isn't.

**❌ Skip retry for:** deserialization/schema errors (the message itself is malformed — retrying won't help, route straight to dead-letter); authorization/ACL errors (a permissions problem, not transient); business/domain validation errors from the handler.

## Detect Opportunities (Red Flags)

- The consumer's message handler raises on a transient broker error and the exception is unhandled — it crashes the consumer loop/process instead of retrying
- No dead-letter topic (or equivalent) exists for messages that exhaust retries — they're either dropped or block the partition indefinitely
- The producer doesn't have idempotent/exactly-once configuration enabled, so a retried send after a lost acknowledgment can duplicate the message
- Retry logic is written inline inside business/domain logic instead of in the consumer loop or a reusable handler wrapper
- Poison messages (malformed/undeserializable) are retried instead of being routed straight to dead-letter, wasting retry budget on something that will never succeed

## Core Retry Mechanics

**Backoff (illustrative default — tune per project):** `MAX_RETRIES = 3`, `BASE_DELAY = 0.5s`, exponential: `delay = BASE_DELAY * 2^attempt`.

| Attempt | Wait before | Cumulative |
|---|---|---|
| 1 | 0s (immediate) | 0s |
| 2 | 1.0s | 1.0s |
| 3 | 2.0s | 3.0s |
| — | publish to dead-letter topic, commit offset, continue | — |

**Error classification — transient vs. permanent:**

| Category | Transient (retry) | Permanent (route to dead-letter / never retry) |
|---|---|---|
| Broker/network | Broker unavailable, request timeout, connection lost | — |
| Message format | — | Deserialization/schema errors (poison message) |
| Authorization | — | ACL/permission denied |
| Business logic | — | Domain/validation exceptions raised by the handler |

**Idempotency considerations:**

| Concern | Guidance |
|---|---|
| Consumer handler | Design it to be safe to reprocess the same message (e.g. upsert by message key, not "create/append") — retries and at-least-once delivery both reprocess messages |
| Producer send | Enable idempotent producer configuration so a retried send (e.g. after a lost ack) is deduplicated by the broker, not duplicated |
| Offset commit | Commit the consumer offset only after the message is processed successfully or safely dead-lettered — never before |

## Quick Decision Tree

```
Consumer handler failure?
├─ Broker/network transient error (timeout, connection lost)? → retry with backoff ✅
├─ Deserialization/schema error (poison message)? → skip retry, route straight to dead-letter ❌
├─ Authorization/ACL error? → do NOT retry - alert, do not silently drop ❌
├─ Business/validation exception from the handler? → do NOT retry - dead-letter or reject ❌
└─ Retries exhausted on a transient error? → publish to dead-letter, commit offset, continue ✅

Producer send failure?
└─ Is idempotent/exactly-once producer config enabled? → if not, enable it before adding retry ⚠️
```

## Layer Placement

| Layer | Apply retry? | Reason |
|---|---|---|
| Consumer loop / message-handler wrapper | ✅ Yes — the only place | Keeps the consumer alive through transient errors; every handler benefits |
| Producer send wrapper | ✅ Yes, paired with idempotent config | Prevents both crashes and duplicate sends |
| Business/domain logic invoked by the handler | ❌ No | Retry is an infrastructure concern, not domain logic |

## Language Examples

Load the reference file matching the file you're working in — each covers the consumer retry-and-dead-letter loop, producer idempotence, and tests with a concrete example:

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) |
| C# | `.cs` | [csharp-examples.md](./references/csharp-examples.md) |
| Java | `.java` | [java-examples.md](./references/java-examples.md) |

## Common Mistakes

1. **Letting a transient error crash the consumer** — no retry around the handler means the whole consumer process goes down on a brief broker blip.
2. **No dead-letter path** — messages that exhaust retries are dropped silently or block the partition forever instead of being routed for inspection.
3. **Retrying poison messages** — a deserialization/schema error will never succeed on retry; route it to dead-letter immediately instead of wasting the retry budget.
4. **Producer without idempotent configuration** — a retried send after a lost acknowledgment duplicates the message downstream.

## Testing Patterns

Verify, regardless of language:
1. **Retries then succeeds** — simulate N-1 transient handler failures followed by success; assert the handler was invoked N times and the offset was committed once.
2. **Exhausts and dead-letters** — simulate `MAX_RETRIES` consecutive transient failures; assert the message was published to the dead-letter topic and the offset was still committed (so the consumer doesn't get stuck).
3. **Never retries poison/permanent errors** — simulate a deserialization or authorization error; assert the handler was invoked once (or not retried) and the message went straight to dead-letter/alerting.

See the language reference for concrete test code.

## Response Format

When suggesting Kafka retry:

1. **Identify the gap** — "This consumer handler has no retry around transient broker errors" or "this producer isn't configured for idempotent sends"
2. **Explain the risk** — "A brief broker blip crashes the consumer" or "a retried send can duplicate this message downstream"
3. **Show the fix** — wrap the handler with retry-then-dead-letter, or enable idempotent producer config, using the language reference for the active file
4. **Confirm idempotency** — note whether the handler safely reprocesses the same message (upsert semantics) before relying on at-least-once delivery + retry

## Language-Specific Tips

- **Python:** Wrap the handler with a retry decorator using `time.sleep`/`await asyncio.sleep`; on exhaustion, produce to a `<topic>.dlq` topic via the producer client before committing the offset. Full details in [python-examples.md](./references/python-examples.md).
- **C#:** Use the Confluent.Kafka .NET client's `ConsumeException.Error.IsFatal`/`IsBrokerError` to classify, and set `EnableIdempotence = true` on the `ProducerConfig`. Full details in [csharp-examples.md](./references/csharp-examples.md#c-specific-tips).
- **Java:** Classify with `org.apache.kafka.common.errors.RetriableException` vs. authorization/deserialization exceptions, and set `ENABLE_IDEMPOTENCE_CONFIG = true` on `ProducerConfig`; Spring Kafka's `DefaultErrorHandler` + `DeadLetterPublishingRecoverer` implement this declaratively. Full details in [java-examples.md](./references/java-examples.md#java-specific-tips).

## References
- **Python**: [python-examples.md](./references/python-examples.md)
- **C#**: [csharp-examples.md](./references/csharp-examples.md)
- **Java**: [java-examples.md](./references/java-examples.md)
