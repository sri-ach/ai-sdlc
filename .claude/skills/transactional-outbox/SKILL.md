---
name: transactional-outbox
description: "Apply the Transactional Outbox pattern in Python or Java to ensure reliable event publishing. Detect database mutations that need external notifications and ensure atomic write of domain data with event entries."
---

# Transactional Outbox Pattern Expert

Apply Transactional Outbox when database mutations need reliable event publishing to a message broker (e.g. Kafka, RabbitMQ, SQS). The guidance below (problem, decision tree, detection heuristics, common mistakes) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "outbox", "event publishing", "message broker", "Kafka", "atomic write", "event consistency", "domain events", "dual-write problem"
- **Code smells**: Direct broker publish calls from repositories, separate transactions for DB write + event, lost events after failures, inconsistent event delivery, dual-write problem

## Pattern Overview

**Problem:** The database write and the message-broker publish must be atomic, but they're separate systems.\
**Solution:** Write the domain row AND an outbox row in the same DB transaction. A separate relay process polls the outbox table and publishes to the broker.\
**Result:** Guaranteed at-least-once delivery, no lost events.

## When to Use

**✅ Use When:** DB mutations trigger external notifications; event delivery must be guaranteed; multiple services react to domain changes; event sourcing/CQRS; eventual consistency needed.\
**❌ Skip When:** Events optional; synchronous comms acceptable; single monolith; real-time delivery required.

## Detect Opportunities

Look for these code smells (see the language reference for the matching WRONG/CORRECT code):

### Red Flag 1: Dual-Write Problem
The database write commits in one transaction, then the broker publish happens as a separate, later operation. If the publish fails, the domain row exists with no corresponding event.

### Red Flag 2: Try/Except (or try/catch) Around Event Publishing
Wrapping the publish call in error handling after the DB transaction has already committed can't undo the write — it only logs the inconsistency, it doesn't prevent it.

### Red Flag 3: Missing Event Notifications
Some code paths that mutate an entity (e.g. update, delete) publish an event and others don't, because the event isn't tied to the transaction by construction.

## Pattern Implementation

### Core Pattern

**WRONG (dual-write):** write the domain row, commit, then publish to the broker as a separate step. If the publish fails or the process crashes in between, the domain row exists with no corresponding event and downstream services never learn about the change.

**CORRECT (transactional outbox):** in one transaction, insert the domain row **and** an outbox row describing the event, then commit once. A separate relay process polls unprocessed outbox rows, publishes them to the broker, and marks them processed — retrying on failure. Because the outbox row is part of the same transaction as the domain write, they are always consistent: either both are committed or neither is.

See the language reference for full WRONG/CORRECT code, an update/cancel example, and the relay implementation: [Python](./references/python-examples.md) · [Java](./references/java-examples.md)

### Outbox Schema

The outbox table stores one row per event, regardless of language/ORM:

```sql
CREATE TABLE transaction_outbox (
    id UUID PRIMARY KEY,
    aggregate_type VARCHAR(255),  -- e.g. "order"
    aggregate_id UUID,            -- entity ID
    event_type VARCHAR(50),       -- "CREATED", "UPDATED", "CANCELLED", ...
    payload JSONB,                -- event data
    created_at TIMESTAMP,
    processed_at TIMESTAMP,       -- NULL until published
    topic VARCHAR(255)            -- destination topic/queue
);
```

### Relay Process

A separate, long-running process (background task, worker binary, or scheduled job — never inline with the request) polls for rows where `processed_at IS NULL`, publishes each to the broker, and sets `processed_at` on success. Failed publishes are simply left unprocessed and retried on the next poll, giving at-least-once delivery. See the language reference for a working implementation.

## Benefits

1. **Atomic Consistency**: Domain data + event committed together, no dual-write problem
2. **Guaranteed Delivery**: Event always in the outbox if the DB write succeeds; the relay retries; at-least-once delivery
3. **Resilience**: Broker outages don't affect domain operations; events accumulate and publish once the broker is available
4. **Audit Trail**: Complete event history; track creation/publish times
5. **Decoupling**: Domain logic is isolated from messaging; no broker client dependency in the repository

## Testing Patterns

Verify, regardless of language:
1. **Outbox row created** — a successful domain write also produces exactly one outbox row with the expected `event_type` and `aggregate_id`.
2. **Atomic rollback** — if the outbox insert fails, the domain row is rolled back too (and vice versa).
3. **Correct event type** — updates produce `"UPDATED"`, cancellations produce `"CANCELLED"`, etc. (not always `"CREATED"`).

See the language reference for concrete test code: [Python](./references/python-examples.md#testing-patterns) · [Java](./references/java-examples.md#testing-patterns)

## Quick Decision Tree

```
Repository method needs to...
├─ Create entity?
│  1. Begin transaction
│  2. Insert domain row
│  3. Insert outbox row (event_type = "CREATED")
│  4. Commit
│
├─ Update entity?
│  1. Begin transaction
│  2. Fetch and update domain row
│  3. Insert outbox row (event_type = "UPDATED")
│  4. Commit
│
└─ Delete entity?
   1. Begin transaction
   2. Insert outbox row FIRST (event_type = "DELETED"/"CANCELLED")
   3. Delete domain row
   4. Commit
```

## Language Examples

Load the reference file matching the file you're working in — each covers the full pattern with a real-world order-processing example (WRONG/CORRECT, relay process, tests):

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) |
| Java | `.java` | [java-examples.md](./references/java-examples.md) |

## Common Mistakes

1. **Forgetting the outbox row** — the domain write succeeds but no event is ever published, because the outbox insert was skipped for that code path.
2. **Writing the outbox row outside the transaction** — inserting it after the domain transaction has already committed reintroduces the dual-write problem the pattern is meant to solve.
3. **Wrong event type** — reusing a `"CREATED"` event for an update/delete path means consumers can't distinguish what actually happened.

See the language reference for the WRONG/CORRECT code for each mistake.

## Response Format

When suggesting the Transactional Outbox pattern:

1. **Identify the problem**
   - "This code has a dual-write problem: the database write and the broker publish are not atomic"

2. **Explain the risk**
   - "If the publish fails after the DB commit, the event is lost and downstream services miss the update"

3. **Show the solution**
   - Provide complete code with the outbox pattern applied, using the language reference for the active file

4. **Highlight benefits**
   - "Guaranteed event delivery with atomic consistency"

## Language-Specific Tips

- **Python:** Use `async with session.begin()` (SQLAlchemy) so the domain row and outbox row share one transaction; run the relay as an asyncio task, Celery job, or cron script. Full details in [python-examples.md](./references/python-examples.md).
- **Java:** Use a single `@Transactional` Spring method (or JDBC transaction) so the domain row and outbox row share one transaction; run the relay via `@Scheduled` or a separate worker process. Full details in [java-examples.md](./references/java-examples.md).

## References
- **Python**: [python-examples.md](./references/python-examples.md)
- **Java**: [java-examples.md](./references/java-examples.md)
- **Pattern reference**: https://microservices.io/patterns/data/transactional-outbox.html

---

**End of Transactional Outbox Pattern Skill**
