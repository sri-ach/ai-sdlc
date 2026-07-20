# Transactional Outbox — Python Examples

Concrete example using SQLAlchemy (async) for an order-processing service. For the pattern overview, decision tree, and common mistakes, see the parent [SKILL.md](../SKILL.md) — this file only covers language-specific code.

## Domain Models

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Optional
from uuid import UUID, uuid4

class OrderStatus(str, Enum):
    PENDING = "PENDING"
    CONFIRMED = "CONFIRMED"
    CANCELLED = "CANCELLED"

@dataclass
class Order:
    order_id: UUID
    customer_id: UUID
    total_amount: float
    status: OrderStatus = OrderStatus.PENDING

@dataclass
class OutboxEvent:
    """Row written in the SAME transaction as the domain change."""
    id: UUID
    aggregate_type: str       # e.g. "order"
    aggregate_id: UUID
    event_type: str           # "CREATED" | "CANCELLED"
    payload: dict
    topic: str
    created_at: datetime = field(default_factory=datetime.utcnow)
    processed_at: Optional[datetime] = None
```

## WRONG: dual-write problem

```python
async def create_order(session, customer_id, total_amount, message_broker):
    order = Order(order_id=uuid4(), customer_id=customer_id, total_amount=total_amount)

    # Step 1: commit the database write
    async with session.begin():
        session.add(order)
    # Transaction already committed here!

    # Step 2: separate operation - if this fails, the order exists with no event
    try:
        await message_broker.publish("orders", {"order_id": str(order.order_id), "status": order.status})
    except Exception as exc:
        # Too late to roll back the DB write - order and event are now inconsistent
        logger.error(f"Failed to publish order event: {exc}")

    return order.order_id
```

## CORRECT: write the domain row + outbox row atomically

```python
from sqlalchemy import select

class OrderRepository:
    def __init__(self, session_factory):
        self._session_factory = session_factory

    async def create_order(self, customer_id, total_amount) -> UUID:
        order = Order(order_id=uuid4(), customer_id=customer_id, total_amount=total_amount)

        async with self._session_factory() as session, session.begin():
            session.add(order)
            session.add(OutboxEvent(
                id=uuid4(),
                aggregate_type="order",
                aggregate_id=order.order_id,
                event_type="CREATED",
                payload={"order_id": str(order.order_id), "status": order.status.value},
                topic="orders",
            ))
            # Both inserts commit together, or neither does.

        return order.order_id

    async def cancel_order(self, order_id: UUID) -> None:
        async with self._session_factory() as session, session.begin():
            order = await session.get(Order, order_id)
            if order is None:
                raise LookupError(f"Order {order_id} not found")

            order.status = OrderStatus.CANCELLED

            session.add(OutboxEvent(
                id=uuid4(),
                aggregate_type="order",
                aggregate_id=order.order_id,
                event_type="CANCELLED",
                payload={"order_id": str(order.order_id), "status": order.status.value},
                topic="orders",
            ))
```

## Relay process: poll the outbox and publish

```python
import asyncio

async def relay_outbox_events(session_factory, message_broker, batch_size: int = 100):
    """Runs as a separate worker; publishes committed events and marks them processed."""
    while True:
        async with session_factory() as session, session.begin():
            stmt = select(OutboxEvent).where(OutboxEvent.processed_at.is_(None)).limit(batch_size)
            pending = (await session.execute(stmt)).scalars().all()

            for event in pending:
                try:
                    await message_broker.publish(event.topic, event.payload)
                    event.processed_at = datetime.utcnow()
                except Exception as exc:
                    logger.error(f"Failed to publish outbox event {event.id}: {exc}")
                    # Left unprocessed - retried on the next poll

        await asyncio.sleep(1)
```

## Testing Patterns

```python
import pytest

@pytest.mark.asyncio
async def test_create_order_writes_domain_row_and_outbox_row(session_factory):
    repo = OrderRepository(session_factory)

    order_id = await repo.create_order(customer_id=uuid4(), total_amount=42.0)

    async with session_factory() as session:
        assert await session.get(Order, order_id) is not None
        events = (await session.execute(
            select(OutboxEvent).where(OutboxEvent.aggregate_id == order_id)
        )).scalars().all()
        assert len(events) == 1
        assert events[0].event_type == "CREATED"

@pytest.mark.asyncio
async def test_create_order_rolls_back_both_on_failure(session_factory, monkeypatch):
    repo = OrderRepository(session_factory)
    monkeypatch.setattr(
        OutboxEvent, "__init__",
        lambda *a, **k: (_ for _ in ()).throw(RuntimeError("boom")),
    )

    with pytest.raises(RuntimeError):
        await repo.create_order(customer_id=uuid4(), total_amount=42.0)

    async with session_factory() as session:
        rows = (await session.execute(select(Order))).scalars().all()
        assert rows == []  # order insert rolled back too
```

## Python-Specific Tips
- Use a single `async with session.begin()` block so both inserts share one transaction — never call `session.commit()` between them.
- Model `OutboxEvent` as a normal SQLAlchemy row, not a special framework type — it just needs to survive the same commit/rollback as the domain row.
- Run the relay as its own asyncio task, Celery beat job, or cron-triggered script — keep it out of the request path.
- Store `payload` as a `JSON`/`JSONB` column so events stay queryable without deserializing.
