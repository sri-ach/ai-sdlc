# Database Retry — Python Examples

Concrete example using SQLAlchemy async (the same approach applies to a sync `Session` — substitute `time.sleep` for `await asyncio.sleep` and drop the `async`/`await` keywords). For the pattern overview, exception classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry on the gateway method

```python
class Repository:
    """Shared low-level data-access gateway - every domain repo calls execute()."""

    def __init__(self, session_maker):
        self._session_maker = session_maker

    async def execute(self, operation):
        # ❌ Any connection error here becomes a hard failure for every caller
        async with self._session_maker() as session:
            async with session.begin():
                result = await operation(session)
                await session.commit()
                return result
```

## CORRECT: retry wrapper on the gateway, once, for all callers

```python
import asyncio
from functools import wraps

from psycopg import OperationalError
from sqlalchemy.exc import DBAPIError


class RetryExhaustedError(Exception):
    """Raised when all retry attempts fail due to connection issues."""


def retry_on_disconnect(func):
    """Retry the decorated method on transient DB connection errors only."""

    @wraps(func)
    async def wrapper(self, *args, **kwargs):
        last_error = None
        for attempt in range(1, self.MAX_RETRIES + 1):
            try:
                return await func(self, *args, **kwargs)
            except (OperationalError, DBAPIError) as e:
                # DBAPIError also covers IntegrityError/DataError - only retry
                # connection-level failures (connection_invalidated=True).
                is_transient = isinstance(e, OperationalError) or (
                    isinstance(e, DBAPIError) and e.connection_invalidated
                )
                if not is_transient:
                    raise  # permanent error - propagate immediately

                last_error = e
                if attempt < self.MAX_RETRIES:
                    self.logger.warning(
                        "DB connection error, retrying",
                        extra={"attempt": attempt, "max_retries": self.MAX_RETRIES},
                    )
                    await asyncio.sleep(self.BASE_DELAY_SEC * (2 ** attempt))
        raise RetryExhaustedError(
            f"Failed after {self.MAX_RETRIES} retries due to connection issues"
        ) from last_error

    return wrapper


class Repository:
    MAX_RETRIES = 3
    BASE_DELAY_SEC = 0.5

    def __init__(self, session_maker, logger):
        self._session_maker = session_maker
        self.logger = logger

    @retry_on_disconnect  # ✅ retry lives here - once, for all callers
    async def execute(self, operation):
        async with self._session_maker() as session:
            async with session.begin():           # auto-rollback on exception
                result = await operation(session)
                await session.commit()
                return result
```

**Domain repositories delegate via handler callables — no retry needed there:**

```python
class OrderRepository:
    """Domain repo - no retry logic here, execute() already retries."""

    def __init__(self, repository: Repository):
        self._repository = repository

    async def create_order(self, customer_id, total_amount):
        async def handler(session):
            order = Order(order_id=uuid4(), customer_id=customer_id, total_amount=total_amount)
            session.add(order)
            return order.order_id

        return await self._repository.execute(handler)  # ✅ retry is inside execute()
```

## Testing Patterns

```python
import pytest
from unittest.mock import AsyncMock

@pytest.mark.asyncio
async def test_execute_retries_then_succeeds(repository):
    operation = AsyncMock(side_effect=[OperationalError("lost"), OperationalError("lost"), "ok"])

    result = await repository.execute(operation)

    assert result == "ok"
    assert operation.call_count == 3

@pytest.mark.asyncio
async def test_execute_raises_after_exhausting_retries(repository):
    operation = AsyncMock(side_effect=OperationalError("lost"))

    with pytest.raises(RetryExhaustedError):
        await repository.execute(operation)

    assert operation.call_count == repository.MAX_RETRIES

@pytest.mark.asyncio
async def test_execute_does_not_retry_permanent_error(repository):
    permanent = DBAPIError("stmt", {}, Exception("unique violation"), connection_invalidated=False)
    operation = AsyncMock(side_effect=permanent)

    with pytest.raises(DBAPIError):
        await repository.execute(operation)

    assert operation.call_count == 1  # no retry on a permanent error
```

## Python-Specific Tips
- Prefer a decorator (`functools.wraps`) around the gateway method over a manual loop copy-pasted into every repository method.
- Classify by exception type/attribute (e.g. `connection_invalidated`), never by parsing the error message string.
- For sync code (`Session`, `psycopg2`), use the identical structure with `time.sleep` instead of `await asyncio.sleep`, and drop `async`/`await`.
- Keep `MAX_RETRIES`/`BASE_DELAY_SEC` as class attributes so subclasses/tests can override them without touching the decorator.
