# Kafka Retry — Python Examples

Concrete example using `confluent-kafka`. For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: handler crash on transient error, no dead-letter, non-idempotent producer

```python
from confluent_kafka import Consumer, Producer

producer = Producer({"bootstrap.servers": "broker:9092"})  # ❌ no idempotence configured

def handle_message(consumer: Consumer, msg):
    order_event = deserialize(msg.value())
    process_order_event(order_event)  # ❌ any transient broker/network error here crashes the loop
    consumer.commit(msg)

def run():
    consumer = Consumer({"bootstrap.servers": "broker:9092", "group.id": "orders"})
    consumer.subscribe(["orders"])
    while True:
        msg = consumer.poll(1.0)
        if msg is not None:
            handle_message(consumer, msg)  # ❌ no retry, no dead-letter fallback
```

## CORRECT: retry-then-dead-letter wrapper, idempotent producer

```python
import time
from functools import wraps

from confluent_kafka import Consumer, KafkaException, Producer


class DeserializationError(Exception):
    """Raised for a malformed/poison message - never retried."""


def retry_on_transient_error(func):
    """Retry the handler on transient broker/network errors; dead-letter on exhaustion."""

    @wraps(func)
    def wrapper(self, msg, *args, **kwargs):
        last_error = None
        for attempt in range(1, self.MAX_RETRIES + 1):
            try:
                return func(self, msg, *args, **kwargs)
            except DeserializationError:
                self._dead_letter(msg, reason="deserialization_error")
                return  # ✅ poison message - no retry, straight to dead-letter
            except KafkaException as e:
                if not e.args[0].retriable():
                    raise  # permanent broker error (e.g. auth) - do not retry

                last_error = e
                if attempt < self.MAX_RETRIES:
                    self.logger.warning(
                        "Transient Kafka error, retrying",
                        extra={"attempt": attempt, "max_retries": self.MAX_RETRIES},
                    )
                    time.sleep(self.BASE_DELAY_SEC * (2 ** attempt))
        self._dead_letter(msg, reason=str(last_error))  # ✅ exhausted - dead-letter, keep consuming

    return wrapper


class OrderEventConsumer:
    MAX_RETRIES = 3
    BASE_DELAY_SEC = 0.5

    def __init__(self, consumer: Consumer, dlq_producer: Producer, logger):
        self._consumer = consumer
        self._dlq_producer = dlq_producer
        self.logger = logger

    @retry_on_transient_error  # ✅ retry + dead-letter live here, once, for every message
    def handle_message(self, msg):
        order_event = deserialize(msg.value())  # raises DeserializationError on bad payload
        process_order_event(order_event)         # idempotent: upsert by order_event.id

    def _dead_letter(self, msg, reason: str):
        self._dlq_producer.produce("orders.dlq", key=msg.key(), value=msg.value(), headers={"reason": reason})
        self._dlq_producer.flush()

    def run(self):
        self._consumer.subscribe(["orders"])
        while True:
            msg = self._consumer.poll(1.0)
            if msg is not None and msg.error() is None:
                self.handle_message(msg)
                self._consumer.commit(msg)  # ✅ committed after success OR dead-letter, never before


def make_idempotent_producer() -> Producer:
    return Producer({
        "bootstrap.servers": "broker:9092",
        "enable.idempotence": True,  # ✅ broker deduplicates retried sends
        "acks": "all",
    })
```

## Testing Patterns

```python
import pytest
from unittest.mock import MagicMock

@pytest.fixture
def consumer_wrapper():
    return OrderEventConsumer(MagicMock(), MagicMock(), logger=MagicMock())

def test_handle_message_retries_then_succeeds(consumer_wrapper, monkeypatch):
    calls = {"n": 0}
    def fake_process(event):
        calls["n"] += 1
        if calls["n"] < 3:
            raise KafkaException(FakeKafkaError(retriable=True))
    monkeypatch.setattr("process_order_event", fake_process)

    consumer_wrapper.handle_message(fake_message())

    assert calls["n"] == 3
    consumer_wrapper._dlq_producer.produce.assert_not_called()

def test_handle_message_dead_letters_after_exhausting_retries(consumer_wrapper, monkeypatch):
    monkeypatch.setattr("process_order_event", MagicMock(side_effect=KafkaException(FakeKafkaError(retriable=True))))

    consumer_wrapper.handle_message(fake_message())

    consumer_wrapper._dlq_producer.produce.assert_called_once()

def test_handle_message_dead_letters_poison_message_without_retry(consumer_wrapper, monkeypatch):
    process = MagicMock(side_effect=DeserializationError("bad payload"))
    monkeypatch.setattr("process_order_event", process)

    consumer_wrapper.handle_message(fake_message())

    assert process.call_count == 1  # no retry on a poison message
    consumer_wrapper._dlq_producer.produce.assert_called_once()
```

## Python-Specific Tips
- Distinguish transient vs. permanent Kafka errors via `KafkaError.retriable()`, not by string-matching the error message.
- Route deserialization/schema errors straight to the dead-letter topic — never let them consume retry attempts.
- Commit the offset only after the handler either succeeds or is safely dead-lettered, so the consumer never gets stuck reprocessing the same poison message forever.
- Set `enable.idempotence: True` (and `acks: all`) on the producer so retried sends are deduplicated by the broker.
