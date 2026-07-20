# Behavioral Patterns — Python Examples

Concise WRONG/CORRECT code for each pattern. For an in-depth version with more real-world examples, see [behavioral-design-patterns.md](./behavioral-design-patterns.md).

## Strategy Pattern

**WRONG:**
```python
class PaymentProcessor:
    def process_payment(self, amount: float, method: str) -> bool:
        if method == "credit_card":
            print(f"Processing ${amount} via credit card")
            return True
        elif method == "paypal":
            print(f"Processing ${amount} via PayPal")
            return True
        elif method == "cryptocurrency":
            print(f"Processing ${amount} via cryptocurrency")
            return True
        else:
            raise ValueError(f"Unknown payment method: {method}")
```

**CORRECT:**
```python
from typing import Protocol

class PaymentStrategy(Protocol):
    def process(self, amount: float) -> bool: ...

class CreditCardStrategy:
    def __init__(self, card_number: str):
        self.card_number = card_number
    def process(self, amount: float) -> bool:
        print(f"Processing ${amount} via credit card")
        return True

class PayPalStrategy:
    def __init__(self, email: str):
        self.email = email
    def process(self, amount: float) -> bool:
        print(f"Processing ${amount} via PayPal ({self.email})")
        return True

class PaymentProcessor:
    def __init__(self, strategy: PaymentStrategy):
        self._strategy = strategy

    def set_strategy(self, strategy: PaymentStrategy):
        self._strategy = strategy

    def process_payment(self, amount: float) -> bool:
        return self._strategy.process(amount)

# Usage - switch strategies at runtime
processor = PaymentProcessor(CreditCardStrategy("1234-5678"))
processor.process_payment(100.0)
processor.set_strategy(PayPalStrategy("user@example.com"))
processor.process_payment(50.0)
```

**Function-based strategies (lightweight, Pythonic):**
```python
from typing import Callable

def sort_by_price(products: list) -> list:
    return sorted(products, key=lambda p: p['price'])

def sort_by_rating(products: list) -> list:
    return sorted(products, key=lambda p: p['rating'], reverse=True)

class ProductCatalog:
    def __init__(self, products: list, sort_strategy: Callable):
        self.products = products
        self.sort_strategy = sort_strategy

    def get_products(self) -> list:
        return self.sort_strategy(self.products)
```

---

## Observer Pattern

**WRONG (tight coupling):**
```python
class StockMarket:
    def __init__(self):
        self.price_display = PriceDisplay()
        self.chart_display = ChartDisplay()

    def set_price(self, price: float):
        self.price_display.update(price)
        self.chart_display.update(price)  # Must edit this class for every new display
```

**CORRECT:**
```python
from typing import Protocol, List

class Observer(Protocol):
    def update(self, price: float) -> None: ...

class StockMarket:
    def __init__(self):
        self._price = 100.0
        self._observers: List[Observer] = []

    def attach(self, observer: Observer) -> None:
        self._observers.append(observer)

    def detach(self, observer: Observer) -> None:
        self._observers.remove(observer)

    def notify(self) -> None:
        for observer in self._observers:
            observer.update(self._price)

    @property
    def price(self) -> float:
        return self._price

    @price.setter
    def price(self, value: float) -> None:
        if value != self._price:
            self._price = value
            self.notify()

class PriceDisplay:
    def update(self, price: float) -> None:
        print(f"[Price Display] Current price: ${price:.2f}")

class AlertSystem:
    def __init__(self, threshold: float):
        self.threshold = threshold
    def update(self, price: float) -> None:
        if price > self.threshold:
            print(f"[Alert] Price ${price} exceeded threshold {self.threshold}!")

# Usage
market = StockMarket()
market.attach(PriceDisplay())
market.attach(AlertSystem(threshold=150.0))
market.price = 160.0  # All observers notified
```

**Important — use `weakref` to prevent memory leaks:**
```python
import weakref

class Subject:
    def __init__(self):
        self._observers = []

    def attach(self, observer):
        self._observers.append(weakref.ref(observer))

    def notify(self):
        self._observers = [obs for obs in self._observers if obs() is not None]
        for obs_ref in self._observers:
            obs = obs_ref()
            if obs is not None:
                obs.update()
```

---

## Command Pattern

**WRONG:**
```python
class TextEditor:
    def __init__(self):
        self.text = ""

    def insert_text(self, text: str):
        self.text += text
        # Can't undo! Operation is lost forever
```

**CORRECT:**
```python
from abc import ABC, abstractmethod
from typing import List

class Command(ABC):
    @abstractmethod
    def execute(self) -> None: ...
    @abstractmethod
    def undo(self) -> None: ...

class TextEditor:
    def __init__(self):
        self.text = ""
    def insert_text(self, text: str):
        self.text += text
    def delete_text(self, length: int):
        self.text = self.text[:-length]

class InsertTextCommand(Command):
    def __init__(self, editor: TextEditor, text: str):
        self.editor = editor
        self.text = text
    def execute(self) -> None:
        self.editor.insert_text(self.text)
    def undo(self) -> None:
        self.editor.delete_text(len(self.text))

class CommandManager:
    def __init__(self):
        self.history: List[Command] = []
        self.current_index = -1

    def execute(self, command: Command):
        command.execute()
        self.history = self.history[:self.current_index + 1]
        self.history.append(command)
        self.current_index += 1

    def undo(self):
        if self.current_index >= 0:
            self.history[self.current_index].undo()
            self.current_index -= 1

# Usage
editor = TextEditor()
manager = CommandManager()
manager.execute(InsertTextCommand(editor, "Hello "))
manager.undo()  # Text: ''
```

---

## Template Method Pattern

**WRONG (duplicated structure):**
```python
class PDFReport:
    def generate(self, data):
        self._prepare_header()
        self._format_data_as_pdf(data)
        self._save_pdf()

class HTMLReport:
    def generate(self, data):
        self._prepare_header()
        self._format_data_as_html(data)
        self._save_html()
# Same structure duplicated!
```

**CORRECT:**
```python
from abc import ABC, abstractmethod

class ReportGenerator(ABC):
    def generate(self, data) -> str:
        """Template method - defines algorithm structure"""
        output = self._prepare_header() + self._format_data(data)
        self._save(output)
        return output

    def _prepare_header(self) -> str:
        return "=== REPORT ===\n"

    @abstractmethod
    def _format_data(self, data) -> str: ...

    @abstractmethod
    def _save(self, content: str) -> None: ...

class PDFReport(ReportGenerator):
    def _format_data(self, data) -> str:
        return f"PDF formatted data: {data}\n"
    def _save(self, content: str) -> None:
        print(f"Saving PDF: {len(content)} bytes")

class HTMLReport(ReportGenerator):
    def _format_data(self, data) -> str:
        return f"<div>{data}</div>\n"
    def _save(self, content: str) -> None:
        print(f"Saving HTML: {len(content)} bytes")

# Usage
PDFReport().generate({"sales": 1000})
HTMLReport().generate({"sales": 1000})
```

---

## State Pattern

**WRONG (state conditionals everywhere):**
```python
class Document:
    def __init__(self):
        self.state = "draft"  # draft, moderation, published

    def publish(self):
        if self.state == "draft":
            self.state = "moderation"
        elif self.state == "moderation":
            self.state = "published"
        elif self.state == "published":
            raise Exception("Already published")
```

**CORRECT:**
```python
from abc import ABC, abstractmethod

class DocumentState(ABC):
    @abstractmethod
    def publish(self, document: 'Document') -> None: ...

class DraftState(DocumentState):
    def publish(self, document: 'Document') -> None:
        print("Submitting for moderation")
        document.state = ModerationState()

class ModerationState(DocumentState):
    def publish(self, document: 'Document') -> None:
        print("Publishing document")
        document.state = PublishedState()

class PublishedState(DocumentState):
    def publish(self, document: 'Document') -> None:
        raise Exception("Already published")

class Document:
    def __init__(self):
        self.state: DocumentState = DraftState()
    def publish(self):
        self.state.publish(self)

# Usage
doc = Document()
doc.publish()  # draft -> moderation
doc.publish()  # moderation -> published
```
