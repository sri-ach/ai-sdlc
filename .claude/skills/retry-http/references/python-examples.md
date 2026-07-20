# HTTP Retry — Python Examples

Concrete example using `requests` (sync). The same approach applies to `httpx.AsyncClient` — substitute `await asyncio.sleep` for `time.sleep` and catch `httpx.HTTPStatusError`/`httpx.TimeoutException`/`httpx.ConnectError` instead. For the pattern overview, classification, and idempotency rules, see the parent [SKILL.md](../SKILL.md).

## WRONG: no retry, client created per call

```python
import requests

def get_account(account_id: str) -> dict:
    # ❌ New session per call - no pooling, no way to inject retry/mocks
    # ❌ No retry - a transient 503 fails the caller immediately
    response = requests.get(f"https://partner.example/accounts/{account_id}", timeout=5)
    response.raise_for_status()
    return response.json()
```

## CORRECT: shared client + retry decorator, 4xx never retried

```python
import time
from functools import wraps

import requests


class RetryExhaustedError(Exception):
    """Raised when all retry attempts fail due to transient HTTP errors."""


def retry_on_http_error(func):
    """Retry on 5xx responses, timeouts, and connection errors. Never retries 4xx."""

    @wraps(func)
    def wrapper(self, *args, **kwargs):
        last_error = None
        for attempt in range(1, self.MAX_RETRIES + 1):
            try:
                response = func(self, *args, **kwargs)
                if response.status_code >= 500:
                    raise requests.HTTPError(response=response)
                if response.status_code >= 400:
                    raise requests.HTTPError(response=response)  # 4xx - permanent, do not retry
                return response
            except (requests.HTTPError, requests.Timeout, requests.ConnectionError) as e:
                if isinstance(e, requests.HTTPError) and e.response.status_code < 500:
                    raise  # 4xx - permanent, do not retry

                last_error = e
                if attempt < self.MAX_RETRIES:
                    self.logger.warning(
                        "Transient HTTP error, retrying",
                        extra={"attempt": attempt, "max_retries": self.MAX_RETRIES},
                    )
                    time.sleep(self.BASE_DELAY_SEC * (2 ** attempt))
        raise RetryExhaustedError(
            f"Failed after {self.MAX_RETRIES} retries due to transient HTTP errors"
        ) from last_error

    return wrapper


class PartnerHttpClient:
    MAX_RETRIES = 3
    BASE_DELAY_SEC = 0.5

    def __init__(self, session: requests.Session, base_url: str, logger):
        self._session = session  # ✅ shared/injected - poolable and mockable
        self._base_url = base_url
        self.logger = logger

    @retry_on_http_error  # ✅ retry lives here - once, for every method
    def get_account(self, account_id: str) -> requests.Response:
        return self._session.get(f"{self._base_url}/accounts/{account_id}", timeout=5)

    @retry_on_http_error
    def create_payment(self, payment: dict, idempotency_key: str) -> requests.Response:
        # ✅ POST is retry-safe because the partner deduplicates by idempotency key
        return self._session.post(
            f"{self._base_url}/payments",
            json=payment,
            headers={"Idempotency-Key": idempotency_key},
            timeout=5,
        )
```

## Testing Patterns

```python
import pytest
from unittest.mock import MagicMock
import requests

@pytest.fixture
def client():
    session = MagicMock(spec=requests.Session)
    return PartnerHttpClient(session, "https://partner.example", logger=MagicMock())

def test_retries_on_5xx_then_succeeds(client):
    failing = MagicMock(status_code=503)
    ok = MagicMock(status_code=200)
    client._session.get.side_effect = [failing, failing, ok]

    result = client.get_account("acc-1")

    assert result.status_code == 200
    assert client._session.get.call_count == 3

def test_raises_after_exhausting_retries(client):
    client._session.get.return_value = MagicMock(status_code=503)

    with pytest.raises(RetryExhaustedError):
        client.get_account("acc-1")

    assert client._session.get.call_count == client.MAX_RETRIES

def test_does_not_retry_4xx(client):
    client._session.get.return_value = MagicMock(status_code=404)

    with pytest.raises(requests.HTTPError):
        client.get_account("acc-1")

    assert client._session.get.call_count == 1  # no retry on a client error
```

## Python-Specific Tips
- Inject the `requests.Session`/`httpx.AsyncClient` into the client class instead of importing `requests`/`httpx` directly at the call site — this is what makes retry and mocking possible.
- Classify by `response.status_code` and specific exception types (`Timeout`, `ConnectionError`) — never by parsing response bodies/messages.
- For `httpx.AsyncClient`, reuse one instance across the app's lifetime (e.g. constructed once at startup) instead of creating one per request.
- Only retry POST/PATCH calls that carry an idempotency key the partner honors; otherwise leave them non-retried or make the endpoint idempotent first.
