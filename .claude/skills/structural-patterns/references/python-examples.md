# Structural Patterns — Python Examples

Concise WRONG/CORRECT Python code for each structural pattern. For deeper, real-world examples see [structural-design-patterns.md](./structural-design-patterns.md).

## Adapter Pattern

**WRONG (incompatible interfaces):**
```python
# Third-party library with different interface
class LegacyPaymentGateway:
    def make_payment(self, account_number: str, amount_in_cents: int) -> bool:
        print(f"Processing {amount_in_cents} cents from {account_number}")
        return True

class CheckoutService:
    def __init__(self, payment_processor):
        self.payment_processor = payment_processor

    def complete_purchase(self, amount: float, payment_method: str):
        # Expects process() method, not make_payment()!
        return self.payment_processor.process(amount, payment_method)

# PROBLEM: Can't use LegacyPaymentGateway directly!
```

**CORRECT:**
```python
from typing import Protocol

class PaymentProcessor(Protocol):
    def process(self, amount: float, payment_method: str) -> bool: ...
    def check_status(self, transaction_id: str) -> str: ...

class LegacyPaymentGateway:
    def make_payment(self, account_number: str, amount_in_cents: int) -> bool:
        print(f"Processing {amount_in_cents} cents from {account_number}")
        return True

    def get_transaction_status(self, transaction_id: int) -> str:
        return "SUCCESS"

class PaymentGatewayAdapter:
    def __init__(self, legacy_gateway: LegacyPaymentGateway):
        self._legacy_gateway = legacy_gateway

    def process(self, amount: float, payment_method: str) -> bool:
        amount_in_cents = int(amount * 100)
        account_number = payment_method.split(':')[1] if ':' in payment_method else payment_method
        return self._legacy_gateway.make_payment(account_number, amount_in_cents)

    def check_status(self, transaction_id: str) -> str:
        return self._legacy_gateway.get_transaction_status(int(transaction_id))

class CheckoutService:
    def __init__(self, payment_processor: PaymentProcessor):
        self.payment_processor = payment_processor

    def complete_purchase(self, amount: float, payment_method: str) -> bool:
        return self.payment_processor.process(amount, payment_method)

# Usage - legacy code works seamlessly!
adapted_gateway = PaymentGatewayAdapter(LegacyPaymentGateway())
checkout = CheckoutService(adapted_gateway)
checkout.complete_purchase(99.99, "account:12345")
```

**Benefits:** Legacy code works with new interface, client unchanged, easy to swap implementations.

**Checklist:**
- [ ] Adapter only translates interfaces (no business logic)
- [ ] Uses composition to hold adaptee
- [ ] Maintains same interface as target

---

## Decorator Pattern

**WRONG (class explosion):**
```python
class Coffee:
    def cost(self) -> float:
        return 2.0

class CoffeeWithMilk(Coffee):
    def cost(self) -> float:
        return super().cost() + 0.5

class CoffeeWithMilkAndSugar(Coffee):
    def cost(self) -> float:
        return super().cost() + 0.5 + 0.2

# N features = 2^N classes!
```

**CORRECT:**
```python
from typing import Protocol

class Beverage(Protocol):
    def cost(self) -> float: ...
    def description(self) -> str: ...

class SimpleCoffee:
    def cost(self) -> float:
        return 2.0

    def description(self) -> str:
        return "Simple coffee"

class BeverageDecorator:
    def __init__(self, beverage: Beverage):
        self._beverage = beverage

    def cost(self) -> float:
        return self._beverage.cost()

    def description(self) -> str:
        return self._beverage.description()

class MilkDecorator(BeverageDecorator):
    def cost(self) -> float:
        return self._beverage.cost() + 0.5

    def description(self) -> str:
        return self._beverage.description() + ", milk"

class SugarDecorator(BeverageDecorator):
    def cost(self) -> float:
        return self._beverage.cost() + 0.2

    def description(self) -> str:
        return self._beverage.description() + ", sugar"

# Usage - flexible composition!
fancy_coffee = SugarDecorator(MilkDecorator(SimpleCoffee()))
print(f"{fancy_coffee.description()}: ${fancy_coffee.cost()}")
```

**Python function decorators** (idiomatic alternative for cross-cutting concerns):
```python
from functools import wraps
import time

def timing_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time() - start:.4f}s")
        return result
    return wrapper

@timing_decorator
def expensive_computation(n: int) -> int:
    return n * n
```

**Benefits:** No class explosion, add/remove features at runtime, composable.

**Checklist:**
- [ ] Each decorator has single responsibility
- [ ] Decorators composable in any order
- [ ] Uses composition over inheritance

---

## Facade Pattern

**WRONG (client coordinates complex subsystem directly):**
```python
class OrderProcessor:
    def process_order(self, order):
        inventory = InventorySystem()
        if not inventory.check_stock(order.product_id):
            raise ValueError("Out of stock")
        inventory.reserve_stock(order.product_id, order.quantity)

        payment = PaymentGateway()
        payment.authorize(order.payment_method)
        result = payment.capture(order.total_amount)
        if not result.success:
            inventory.release_stock(order.product_id, order.quantity)
            raise ValueError("Payment failed")

        shipping = ShippingService()
        shipping.calculate_cost(order.shipping_address)
        label = shipping.generate_label(order)
        shipping.schedule_pickup(label)

        notification = NotificationService()
        notification.send_email(order.customer_email, "Order confirmed")
```

**CORRECT:**
```python
class OrderFacade:
    """Simplified interface for e-commerce operations"""

    def __init__(self):
        self._inventory = InventorySystem()
        self._payment = PaymentGateway()
        self._shipping = ShippingService()
        self._notification = NotificationService()

    def place_order(self, order: "Order") -> "OrderResult":
        """One method handles entire workflow"""
        try:
            if not self._inventory.check_stock(order.product_id):
                return OrderResult(success=False, error="Out of stock")

            self._inventory.reserve_stock(order.product_id, order.quantity)

            if not self._process_payment(order):
                self._inventory.release_stock(order.product_id, order.quantity)
                return OrderResult(success=False, error="Payment failed")

            tracking = self._arrange_shipping(order)
            self._send_confirmations(order, tracking)
            return OrderResult(success=True, tracking_number=tracking)
        except Exception as e:
            self._inventory.release_stock(order.product_id, order.quantity)
            return OrderResult(success=False, error=str(e))

    def _process_payment(self, order) -> bool:
        self._payment.authorize(order.payment_method)
        return self._payment.capture(order.total_amount).success

    def _arrange_shipping(self, order) -> str:
        self._shipping.calculate_cost(order.shipping_address)
        label = self._shipping.generate_label(order)
        self._shipping.schedule_pickup(label)
        return label.tracking_number

    def _send_confirmations(self, order, tracking: str):
        self._notification.send_email(order.customer_email, f"Order confirmed. Tracking: {tracking}")

# Client code - simple!
facade = OrderFacade()
result = facade.place_order(order)
```

**Benefits:** Simplified client code, encapsulated complexity, subsystems still accessible directly if needed.

**Checklist:**
- [ ] Provides simplified, workflow-oriented methods
- [ ] Delegates to subsystem components
- [ ] Doesn't prevent direct subsystem access

---

## Proxy Pattern

**Lazy Loading Proxy:**
```python
from typing import Optional

class ExpensiveObject:
    def __init__(self):
        print("Creating expensive object... (slow)")
        self.data = "Expensive data"

    def process(self):
        return f"Processing: {self.data}"

class LazyProxy:
    """Proxy that delays creation until first use"""

    def __init__(self):
        self._real_object: Optional[ExpensiveObject] = None

    def process(self):
        if self._real_object is None:
            self._real_object = ExpensiveObject()
        return self._real_object.process()
```

**Protection Proxy:**
```python
from typing import Protocol

class Document(Protocol):
    def read(self) -> str: ...
    def write(self, content: str) -> None: ...

class RealDocument:
    def __init__(self, filename: str):
        self.filename = filename
        self._content = ""

    def read(self) -> str:
        return self._content

    def write(self, content: str) -> None:
        self._content = content

class ProtectionProxy:
    def __init__(self, document: RealDocument, user_role: str):
        self._document = document
        self._user_role = user_role

    def read(self) -> str:
        return self._document.read()  # Everyone can read

    def write(self, content: str) -> None:
        if self._user_role != "admin":
            raise PermissionError("Only admins can write")
        self._document.write(content)
```

**Caching Proxy:**
```python
class CachingProxy:
    def __init__(self, real_service):
        self._real_service = real_service
        self._cache = {}

    def fetch_data(self, key: str):
        if key in self._cache:
            return self._cache[key]
        data = self._real_service.fetch_data(key)
        self._cache[key] = data
        return data
```

**Benefits:** Same interface as real object, transparent lazy loading/access control/caching.

**Checklist:**
- [ ] Same interface as real object
- [ ] Contains only access control logic
- [ ] Clear purpose (lazy, protection, caching, etc.)

---

## Composite Pattern

**CORRECT (uniform treatment of leaf and container):**
```python
from abc import ABC, abstractmethod
from typing import List

class FileSystemComponent(ABC):
    @abstractmethod
    def get_size(self) -> int: ...

    @abstractmethod
    def display(self, indent: int = 0) -> None: ...

class File(FileSystemComponent):
    def __init__(self, name: str, size: int):
        self.name = name
        self.size = size

    def get_size(self) -> int:
        return self.size

    def display(self, indent: int = 0) -> None:
        print("  " * indent + f"📄 {self.name} ({self.size} bytes)")

class Directory(FileSystemComponent):
    def __init__(self, name: str):
        self.name = name
        self.children: List[FileSystemComponent] = []

    def add(self, component: FileSystemComponent):
        self.children.append(component)

    def get_size(self) -> int:
        return sum(child.get_size() for child in self.children)  # recursive

    def display(self, indent: int = 0) -> None:
        print("  " * indent + f"📁 {self.name}/")
        for child in self.children:
            child.display(indent + 1)

# Usage - treat files and directories uniformly
root = Directory("root")
root.add(File("readme.txt", 1024))
src = Directory("src")
src.add(File("main.py", 2048))
root.add(src)
root.display()
print(f"Total size: {root.get_size()} bytes")
```

**Benefits:** Uniform interface for leaf and composite, recursive operations, easy to add new component types.

**Checklist:**
- [ ] Uniform interface for leaf and composite
- [ ] Recursive operations work correctly
- [ ] Leaf and composite properly distinguished

## Python-Specific Tips
- **Protocol (PEP 544)** for interfaces (especially Adapter, Decorator)
- **ABC** for explicit base classes (Composite)
- **Function decorators** (`@decorator` + `functools.wraps`) for Decorator pattern
- **`__getattr__`** for dynamic proxying
- **Duck typing** allows flexible pattern implementations
