# SOLID Principles — Python Real-World Example & Tooling

Deeper, real-world Python example that builds on [python-examples.md](./python-examples.md). For principle definitions, detection heuristics, and concise WRONG/CORRECT snippets, see the parent [SKILL.md](../SKILL.md) and [python-examples.md](./python-examples.md) — this file only covers a larger, multi-class scenario combining all five principles, plus IDE/tooling support.

## Applying SOLID Together: Order Processing Service

```python
from abc import ABC, abstractmethod
from typing import Protocol
from dataclasses import dataclass


# === Domain Model (SRP) ===
@dataclass
class Order:
    """Single responsibility: Represent order data"""
    order_id: str
    customer_email: str
    total_amount: float
    items: list


# === Abstractions (DIP) ===
class OrderRepository(Protocol):
    def save(self, order: Order) -> None: ...
    def find_by_id(self, order_id: str) -> Order | None: ...


class PaymentProcessor(Protocol):
    def process(self, amount: float, method: str) -> bool: ...


class NotificationSender(Protocol):
    def send(self, recipient: str, message: str) -> None: ...


# === Concrete Implementations (OCP, LSP, ISP) ===
class SQLOrderRepository:
    def save(self, order: Order) -> None:
        print(f"Saving order {order.order_id} to SQL database")

    def find_by_id(self, order_id: str) -> Order | None:
        return None


class StripePaymentProcessor:
    def process(self, amount: float, method: str) -> bool:
        print(f"Processing ${amount} via Stripe")
        return True


class PayPalPaymentProcessor:
    """New payment processor - OCP in action, no changes to OrderService needed"""
    def process(self, amount: float, method: str) -> bool:
        print(f"Processing ${amount} via PayPal")
        return True


class EmailNotificationSender:
    def send(self, recipient: str, message: str) -> None:
        print(f"Sending email to {recipient}: {message}")


class SMSNotificationSender:
    """New notification channel - OCP in action"""
    def send(self, recipient: str, message: str) -> None:
        print(f"Sending SMS to {recipient}: {message}")


# === High-Level Business Logic (SRP, DIP) ===
class OrderService:
    """
    Single responsibility: Orchestrate order processing workflow.
    Depends on abstractions, not concrete implementations (DIP).
    """

    def __init__(
        self,
        repository: OrderRepository,
        payment_processor: PaymentProcessor,
        notification_sender: NotificationSender
    ):
        self.repository = repository
        self.payment_processor = payment_processor
        self.notification_sender = notification_sender

    def place_order(self, order: Order, payment_method: str) -> bool:
        if not self.payment_processor.process(order.total_amount, payment_method):
            return False

        self.repository.save(order)
        self.notification_sender.send(
            order.customer_email,
            f"Order {order.order_id} confirmed!"
        )
        return True


# === Composition Root (Dependency Injection) ===
def create_order_service_for_production() -> OrderService:
    return OrderService(
        repository=SQLOrderRepository(),
        payment_processor=StripePaymentProcessor(),
        notification_sender=EmailNotificationSender()
    )


def create_order_service_for_testing() -> OrderService:
    class MockRepository:
        def save(self, order: Order) -> None: pass
        def find_by_id(self, order_id: str) -> Order | None: return None

    class MockPaymentProcessor:
        def process(self, amount: float, method: str) -> bool: return True

    class MockNotificationSender:
        def send(self, recipient: str, message: str) -> None: pass

    return OrderService(
        repository=MockRepository(),
        payment_processor=MockPaymentProcessor(),
        notification_sender=MockNotificationSender()
    )


# Easy to extend with new implementations - no OrderService changes needed!
alternative_service = OrderService(
    repository=SQLOrderRepository(),
    payment_processor=PayPalPaymentProcessor(),
    notification_sender=SMSNotificationSender()
)
```

**How each principle shows up here:**
- **SRP:** Each class has one clear purpose (`Order` is data-only, `OrderService` only orchestrates)
- **OCP:** New payment processors/notifiers (`PayPalPaymentProcessor`, `SMSNotificationSender`) added without modifying `OrderService`
- **LSP:** All implementations substitute freely for their `Protocol` abstractions
- **ISP:** Each interface is focused (`OrderRepository`, `PaymentProcessor`, `NotificationSender`)
- **DIP:** `OrderService` depends on abstractions, injected at a composition root, and is trivially testable with mocks

---

## IDE Support

### VS Code
- **Pylance** — advanced type checking, helps enforce SOLID principles
- **Python** (Microsoft) — IntelliSense and refactoring tools

**Recommended settings:**
```json
{
    "python.analysis.typeCheckingMode": "strict",
    "python.linting.enabled": true,
    "python.linting.mypyEnabled": true
}
```

**Useful commands:** `Ctrl/Cmd + .` (quick fixes/refactoring), `F2` (rename symbol), `Ctrl/Cmd + Click` (go to definition)

### PyCharm
- **Refactor menu** — extract interface, extract superclass (`Ctrl/Cmd + Alt + Shift + T`)
- **UML diagrams** — visualize class hierarchies (Tools → Diagrams → Show UML)
- **Code inspection** — flags abstract methods not implemented, PEP 8 violations

### Type Checking with mypy
```bash
pip install mypy
mypy src/ --strict
```
Helps enforce: DIP (depend on abstractions), LSP (catches signature mismatches), ISP (identifies unused protocol methods).
