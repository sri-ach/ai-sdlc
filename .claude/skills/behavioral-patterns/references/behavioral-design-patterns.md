# Behavioral Patterns — Python Real-World Examples

Deeper, real-world Python examples that build on [python-examples.md](./python-examples.md). For pattern definitions, detection heuristics, and concise WRONG/CORRECT snippets, see the parent [SKILL.md](../SKILL.md) and [python-examples.md](./python-examples.md) — this file only covers larger, multi-class scenarios that don't fit there.

## Table of Contents

1. [Strategy Pattern](#strategy-pattern) — data export strategies
2. [Observer Pattern](#observer-pattern) — event bus
3. [Command Pattern](#command-pattern) — task queue system
4. [Template Method Pattern](#template-method-pattern) — data processing pipeline
5. [State Pattern](#state-pattern) — connection state machine
6. [Applying Behavioral Patterns](#applying-behavioral-patterns) — combining all five in one order system

---

## Strategy Pattern

### Real-World Example: Data Export Strategies

```python
from typing import Protocol, List, Dict, Any
from abc import ABC
import json
import csv
from io import StringIO


# Strategy interface
class ExportStrategy(Protocol):
    """Interface for data export strategies"""
    
    def export(self, data: List[Dict[str, Any]]) -> str:
        """Export data and return as string"""
        ...


# Concrete strategies
class JSONExportStrategy:
    """Export data as JSON"""
    
    def __init__(self, indent: int = 2):
        self.indent = indent
    
    def export(self, data: List[Dict[str, Any]]) -> str:
        return json.dumps(data, indent=self.indent)


class CSVExportStrategy:
    """Export data as CSV"""
    
    def __init__(self, delimiter: str = ","):
        self.delimiter = delimiter
    
    def export(self, data: List[Dict[str, Any]]) -> str:
        if not data:
            return ""
        
        output = StringIO()
        writer = csv.DictWriter(output, fieldnames=data[0].keys(), delimiter=self.delimiter)
        writer.writeheader()
        writer.writerows(data)
        return output.getvalue()


class XMLExportStrategy:
    """Export data as XML"""
    
    def export(self, data: List[Dict[str, Any]]) -> str:
        lines = ['<?xml version="1.0" encoding="UTF-8"?>', '<records>']
        
        for record in data:
            lines.append('  <record>')
            for key, value in record.items():
                lines.append(f'    <{key}>{value}</{key}>')
            lines.append('  </record>')
        
        lines.append('</records>')
        return '\n'.join(lines)


class HTMLTableExportStrategy:
    """Export data as HTML table"""
    
    def export(self, data: List[Dict[str, Any]]) -> str:
        if not data:
            return "<table></table>"
        
        lines = ['<table border="1">']
        
        # Header
        lines.append('  <thead>')
        lines.append('    <tr>')
        for key in data[0].keys():
            lines.append(f'      <th>{key}</th>')
        lines.append('    </tr>')
        lines.append('  </thead>')
        
        # Body
        lines.append('  <tbody>')
        for record in data:
            lines.append('    <tr>')
            for value in record.values():
                lines.append(f'      <td>{value}</td>')
            lines.append('    </tr>')
        lines.append('  </tbody>')
        
        lines.append('</table>')
        return '\n'.join(lines)


# Context
class DataExporter:
    """
    Data exporter using Strategy pattern.
    Supports multiple export formats.
    """
    
    def __init__(self, strategy: ExportStrategy):
        self._strategy = strategy
    
    def set_strategy(self, strategy: ExportStrategy):
        """Change export strategy"""
        self._strategy = strategy
    
    def export_data(self, data: List[Dict[str, Any]]) -> str:
        """Export data using current strategy"""
        return self._strategy.export(data)


# Usage
sample_data = [
    {"id": 1, "name": "Alice", "age": 30, "city": "New York"},
    {"id": 2, "name": "Bob", "age": 25, "city": "Los Angeles"},
    {"id": 3, "name": "Charlie", "age": 35, "city": "Chicago"}
]

# Export as JSON
exporter = DataExporter(JSONExportStrategy())
json_output = exporter.export_data(sample_data)
print("JSON Export:")
print(json_output)
print("\n" + "="*50 + "\n")

# Export as CSV
exporter.set_strategy(CSVExportStrategy())
csv_output = exporter.export_data(sample_data)
print("CSV Export:")
print(csv_output)
print("\n" + "="*50 + "\n")

# Export as XML
exporter.set_strategy(XMLExportStrategy())
xml_output = exporter.export_data(sample_data)
print("XML Export:")
print(xml_output)
```

**Pitfalls:** A strategy with only one implementation is over-engineering; keep strategies stateless and free of business logic beyond the algorithm itself; watch for strategies mutating shared state.

---

## Observer Pattern

### Real-World Example: Event System

```python
from typing import Dict, List, Callable, Any
from dataclasses import dataclass
from datetime import datetime
from enum import Enum


class EventType(Enum):
    """Supported event types"""
    USER_REGISTERED = "user_registered"
    ORDER_PLACED = "order_placed"
    PAYMENT_PROCESSED = "payment_processed"
    EMAIL_SENT = "email_sent"


@dataclass
class Event:
    """Event data"""
    type: EventType
    data: Dict[str, Any]
    timestamp: datetime = None
    
    def __post_init__(self):
        if self.timestamp is None:
            self.timestamp = datetime.now()


# Event bus (Subject)
class EventBus:
    """
    Central event bus using Observer pattern.
    Supports multiple event types and multiple subscribers per event.
    """
    
    def __init__(self):
        self._subscribers: Dict[EventType, List[Callable]] = {}
    
    def subscribe(self, event_type: EventType, handler: Callable[[Event], None]) -> None:
        """Subscribe handler to event type"""
        if event_type not in self._subscribers:
            self._subscribers[event_type] = []
        
        self._subscribers[event_type].append(handler)
        print(f"✓ Subscribed {handler.__name__} to {event_type.value}")
    
    def unsubscribe(self, event_type: EventType, handler: Callable[[Event], None]) -> None:
        """Unsubscribe handler from event type"""
        if event_type in self._subscribers:
            self._subscribers[event_type].remove(handler)
            print(f"✗ Unsubscribed {handler.__name__} from {event_type.value}")
    
    def publish(self, event: Event) -> None:
        """Publish event to all subscribers"""
        print(f"\n📢 Publishing event: {event.type.value}")
        
        if event.type in self._subscribers:
            for handler in self._subscribers[event.type]:
                try:
                    handler(event)
                except Exception as e:
                    print(f"Error in handler {handler.__name__}: {e}")


# Event handlers (Observers)
def send_welcome_email(event: Event) -> None:
    """Send welcome email when user registers"""
    user_email = event.data.get('email')
    print(f"  [Email Service] Sending welcome email to {user_email}")


def create_user_profile(event: Event) -> None:
    """Create user profile when user registers"""
    user_id = event.data.get('user_id')
    print(f"  [Profile Service] Creating profile for user {user_id}")


def log_registration(event: Event) -> None:
    """Log user registration"""
    print(f"  [Logger] User registered: {event.data}")


def process_order(event: Event) -> None:
    """Process order"""
    order_id = event.data.get('order_id')
    print(f"  [Order Service] Processing order {order_id}")


def update_inventory(event: Event) -> None:
    """Update inventory after order"""
    items = event.data.get('items', [])
    print(f"  [Inventory Service] Updating inventory for {len(items)} items")


def send_order_confirmation(event: Event) -> None:
    """Send order confirmation email"""
    order_id = event.data.get('order_id')
    email = event.data.get('email')
    print(f"  [Email Service] Sending order confirmation for {order_id} to {email}")


def update_metrics(event: Event) -> None:
    """Update metrics dashboard"""
    print(f"  [Metrics Service] Recording payment of ${event.data.get('amount')}")


# Application setup
event_bus = EventBus()

# Subscribe handlers to events
print("=== Setting up event subscriptions ===")
event_bus.subscribe(EventType.USER_REGISTERED, send_welcome_email)
event_bus.subscribe(EventType.USER_REGISTERED, create_user_profile)
event_bus.subscribe(EventType.USER_REGISTERED, log_registration)

event_bus.subscribe(EventType.ORDER_PLACED, process_order)
event_bus.subscribe(EventType.ORDER_PLACED, update_inventory)
event_bus.subscribe(EventType.ORDER_PLACED, send_order_confirmation)

event_bus.subscribe(EventType.PAYMENT_PROCESSED, update_metrics)

# Publish events
print("\n" + "="*50)
print("=== Publishing events ===")
print("="*50)

# User registration event
user_event = Event(
    type=EventType.USER_REGISTERED,
    data={"user_id": 123, "email": "user@example.com", "name": "John Doe"}
)
event_bus.publish(user_event)

# Order placement event
order_event = Event(
    type=EventType.ORDER_PLACED,
    data={
        "order_id": "ORD-456",
        "user_id": 123,
        "email": "user@example.com",
        "items": ["item1", "item2"],
        "total": 99.99
    }
)
event_bus.publish(order_event)

# Payment processed event
payment_event = Event(
    type=EventType.PAYMENT_PROCESSED,
    data={"order_id": "ORD-456", "amount": 99.99, "method": "credit_card"}
)
event_bus.publish(payment_event)
```

**Pitfalls:** Too many observers hurts performance; observers must not modify subject state (causes notification loops); avoid relying on notification order between observers.

---

## Command Pattern

### Real-World Example: Task Queue System

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Any
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
import time


class TaskStatus(Enum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"


# Command interface
class Task(ABC):
    """Base task command"""
    
    def __init__(self):
        self.status = TaskStatus.PENDING
        self.result = None
        self.error = None
        self.created_at = datetime.now()
        self.completed_at = None
    
    @abstractmethod
    def execute(self) -> Any:
        """Execute the task"""
        pass
    
    def run(self) -> None:
        """Run task with error handling"""
        try:
            self.status = TaskStatus.RUNNING
            self.result = self.execute()
            self.status = TaskStatus.COMPLETED
            self.completed_at = datetime.now()
        except Exception as e:
            self.status = TaskStatus.FAILED
            self.error = str(e)
            self.completed_at = datetime.now()
            raise


# Concrete tasks
class SendEmailTask(Task):
    """Task to send email"""
    
    def __init__(self, to: str, subject: str, body: str):
        super().__init__()
        self.to = to
        self.subject = subject
        self.body = body
    
    def execute(self) -> Any:
        print(f"  📧 Sending email to {self.to}")
        print(f"     Subject: {self.subject}")
        time.sleep(0.5)  # Simulate work
        return {"sent": True, "timestamp": datetime.now()}


class ProcessPaymentTask(Task):
    """Task to process payment"""
    
    def __init__(self, amount: float, card: str):
        super().__init__()
        self.amount = amount
        self.card = card
    
    def execute(self) -> Any:
        print(f"  💳 Processing payment of ${self.amount}")
        print(f"     Card: {self.card[-4:].rjust(len(self.card), '*')}")
        time.sleep(0.5)  # Simulate work
        return {"transaction_id": "TXN-123", "status": "approved"}


class GenerateReportTask(Task):
    """Task to generate report"""
    
    def __init__(self, report_type: str, date_range: str):
        super().__init__()
        self.report_type = report_type
        self.date_range = date_range
    
    def execute(self) -> Any:
        print(f"  📊 Generating {self.report_type} report")
        print(f"     Date range: {self.date_range}")
        time.sleep(1.0)  # Simulate longer work
        return {"report_id": "RPT-456", "size": "2.5MB"}


class BackupDatabaseTask(Task):
    """Task to backup database"""
    
    def __init__(self, database: str):
        super().__init__()
        self.database = database
    
    def execute(self) -> Any:
        print(f"  💾 Backing up database: {self.database}")
        time.sleep(0.8)  # Simulate work
        return {"backup_file": f"{self.database}_backup.sql", "size": "15MB"}


# Task queue (Invoker)
class TaskQueue:
    """
    Task queue that manages and executes tasks.
    Supports prioritization, retry, and history.
    """
    
    def __init__(self):
        self.queue: List[Task] = []
        self.history: List[Task] = []
    
    def add_task(self, task: Task) -> None:
        """Add task to queue"""
        self.queue.append(task)
        print(f"✓ Task added: {task.__class__.__name__}")
    
    def execute_next(self) -> bool:
        """Execute next task in queue"""
        if not self.queue:
            return False
        
        task = self.queue.pop(0)
        print(f"\n▶️  Executing: {task.__class__.__name__}")
        
        try:
            task.run()
            print(f"  ✓ Completed successfully")
            self.history.append(task)
            return True
        except Exception as e:
            print(f"  ✗ Failed: {e}")
            self.history.append(task)
            return False
    
    def execute_all(self) -> None:
        """Execute all tasks in queue"""
        while self.queue:
            self.execute_next()
    
    def show_queue(self) -> None:
        """Show pending tasks"""
        print(f"\n📋 Queue ({len(self.queue)} tasks):")
        for i, task in enumerate(self.queue, 1):
            print(f"  {i}. {task.__class__.__name__}")
    
    def show_history(self) -> None:
        """Show task history"""
        print(f"\n📜 History ({len(self.history)} tasks):")
        for i, task in enumerate(self.history, 1):
            status_icon = "✓" if task.status == TaskStatus.COMPLETED else "✗"
            print(f"  {status_icon} {i}. {task.__class__.__name__} - {task.status.value}")


# Usage - task queue system
print("=== Task Queue System ===\n")

queue = TaskQueue()

# Add tasks to queue
queue.add_task(SendEmailTask("user@example.com", "Welcome", "Thank you for signing up"))
queue.add_task(ProcessPaymentTask(99.99, "1234-5678-9012-3456"))
queue.add_task(GenerateReportTask("Sales Report", "2026-01-01 to 2026-01-31"))
queue.add_task(BackupDatabaseTask("production_db"))
queue.add_task(SendEmailTask("admin@example.com", "Report Ready", "Your report is ready"))

queue.show_queue()

# Execute all tasks
print("\n" + "="*50)
print("=== Executing Tasks ===")
print("="*50)

queue.execute_all()

# Show history
print("\n" + "="*50)
queue.show_history()
```

**Pitfalls:** Keep commands focused — complex logic belongs in a service, not the command; commands that mutate global state are hard to undo; non-idempotent commands are risky to retry.

---

## Template Method Pattern

### Real-World Example: Data Processing Pipeline

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Any
import time


class DataProcessor(ABC):
    """
    Template for data processing pipeline.
    All processors follow same pipeline structure.
    """
    
    def process(self, raw_data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """
        Template method - data processing pipeline.
        Steps: validate → transform → enrich → clean → finalize
        """
        start_time = time.time()
        print(f"\n{'='*50}")
        print(f"Processing with {self.__class__.__name__}")
        print(f"{'='*50}\n")
        
        # Step 1: Validate (common with customizable rules)
        print("Step 1: Validation")
        validated_data = self.validate(raw_data)
        
        # Step 2: Transform (customizable)
        print("\nStep 2: Transformation")
        transformed_data = self.transform(validated_data)
        
        # Step 3: Enrich (optional hook)
        print("\nStep 3: Enrichment")
        enriched_data = self.enrich(transformed_data)
        
        # Step 4: Clean (common but customizable)
        print("\nStep 4: Cleaning")
        cleaned_data = self.clean(enriched_data)
        
        # Step 5: Finalize (optional hook)
        print("\nStep 5: Finalization")
        final_data = self.finalize(cleaned_data)
        
        elapsed = time.time() - start_time
        print(f"\n✓ Processing completed in {elapsed:.2f}s")
        print(f"  Input: {len(raw_data)} records")
        print(f"  Output: {len(final_data)} records\n")
        
        return final_data
    
    def validate(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Common validation with customizable rules"""
        print("  [Common] Running validation...")
        valid_data = []
        
        for record in data:
            if self.is_valid(record):
                valid_data.append(record)
            else:
                print(f"  ✗ Invalid record: {record}")
        
        print(f"  ✓ {len(valid_data)}/{len(data)} records valid")
        return valid_data
    
    @abstractmethod
    def is_valid(self, record: Dict[str, Any]) -> bool:
        """Validation rule - subclasses define what makes record valid"""
        pass
    
    @abstractmethod
    def transform(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Transform data - must be implemented by subclasses"""
        pass
    
    def enrich(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Optional hook for enrichment - default: no enrichment"""
        print("  [Common] No enrichment configured")
        return data
    
    def clean(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Common cleaning with customizable rules"""
        print("  [Common] Cleaning data...")
        cleaned = []
        
        for record in data:
            cleaned_record = self.clean_record(record)
            if cleaned_record:
                cleaned.append(cleaned_record)
        
        return cleaned
    
    def clean_record(self, record: Dict[str, Any]) -> Dict[str, Any]:
        """Clean individual record - can be overridden"""
        # Default: remove None values
        return {k: v for k, v in record.items() if v is not None}
    
    def finalize(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Optional hook for finalization - default: return as-is"""
        return data


# Concrete processors
class UserDataProcessor(DataProcessor):
    """Process user data"""
    
    def is_valid(self, record: Dict[str, Any]) -> bool:
        """User must have email and name"""
        return 'email' in record and 'name' in record
    
    def transform(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Normalize email and name"""
        print("  [Users] Normalizing emails and names...")
        transformed = []
        
        for record in data:
            transformed.append({
                'email': record['email'].lower(),
                'name': record['name'].title(),
                'age': record.get('age')
            })
        
        return transformed
    
    def enrich(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Add user category based on age"""
        print("  [Users] Categorizing users by age...")
        enriched = []
        
        for record in data:
            record = record.copy()
            age = record.get('age', 0)
            
            if age < 18:
                record['category'] = 'minor'
            elif age < 65:
                record['category'] = 'adult'
            else:
                record['category'] = 'senior'
            
            enriched.append(record)
        
        return enriched


class ProductDataProcessor(DataProcessor):
    """Process product data"""
    
    def is_valid(self, record: Dict[str, Any]) -> bool:
        """Product must have SKU and price"""
        return 'sku' in record and 'price' in record and record['price'] > 0
    
    def transform(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Standardize SKU format and convert prices"""
        print("  [Products] Standardizing SKUs and prices...")
        transformed = []
        
        for record in data:
            transformed.append({
                'sku': record['sku'].upper().strip(),
                'price': round(float(record['price']), 2),
                'name': record.get('name', 'Unknown'),
                'stock': record.get('stock')
            })
        
        return transformed
    
    def enrich(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Add price tier and availability status"""
        print("  [Products] Adding price tiers and availability...")
        enriched = []
        
        for record in data:
            record = record.copy()
            price = record['price']
            
            # Price tier
            if price < 10:
                record['price_tier'] = 'budget'
            elif price < 100:
                record['price_tier'] = 'standard'
            else:
                record['price_tier'] = 'premium'
            
            # Availability
            stock = record.get('stock', 0)
            record['available'] = stock > 0
            
            enriched.append(record)
        
        return enriched
    
    def finalize(self, data: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
        """Sort by price"""
        print("  [Products] Sorting by price...")
        return sorted(data, key=lambda x: x['price'])


# Usage
user_data = [
    {'email': 'ALICE@EXAMPLE.COM', 'name': 'alice', 'age': 30},
    {'email': 'Bob@Example.com', 'name': 'bob smith', 'age': 15},
    {'email': 'charlie@example.com', 'name': 'charlie'},  # Invalid - no age okay
    {'name': 'dave'},  # Invalid - no email
    {'email': 'EVE@EXAMPLE.COM', 'name': 'eve johnson', 'age': 70}
]

product_data = [
    {'sku': 'abc-123', 'price': 99.99, 'name': 'Widget', 'stock': 10},
    {'sku': 'def-456', 'price': 5.50, 'name': 'Gadget', 'stock': 0},
    {'sku': 'ghi-789', 'price': 150.00, 'name': 'Premium Item', 'stock': 5},
    {'sku': 'jkl-012', 'price': -10},  # Invalid - negative price
    {'sku': 'mno-345', 'price': 25.00, 'name': 'Regular Item'}
]

# Process users
user_processor = UserDataProcessor()
processed_users = user_processor.process(user_data)

# Process products
product_processor = ProductDataProcessor()
processed_products = product_processor.process(product_data)
```

**Pitfalls:** Too many abstract methods suggests Strategy may fit better; if subclasses need to override most steps, the abstraction is too thin.

---

## State Pattern

### Real-World Example: Connection State Machine

```python
from abc import ABC, abstractmethod
from typing import TYPE_CHECKING
import time

if TYPE_CHECKING:
    from __main__ import Connection


# State interface
class ConnectionState(ABC):
    """Base state for connection"""
    
    @abstractmethod
    def connect(self, connection: 'Connection') -> None:
        pass
    
    @abstractmethod
    def disconnect(self, connection: 'Connection') -> None:
        pass
    
    @abstractmethod
    def send_data(self, connection: 'Connection', data: str) -> None:
        pass
    
    @abstractmethod
    def receive_data(self, connection: 'Connection') -> str:
        pass
    
    @abstractmethod
    def get_state_name(self) -> str:
        pass


# Concrete states
class DisconnectedState(ConnectionState):
    """Connection is disconnected"""
    
    def connect(self, connection: 'Connection') -> None:
        print("🔌 Connecting...")
        time.sleep(0.5)
        connection.set_state(ConnectingState())
        # Automatically transition to connected after connecting
        connection.connect()
    
    def disconnect(self, connection: 'Connection') -> None:
        print("ℹ️  Already disconnected")
    
    def send_data(self, connection: 'Connection', data: str) -> None:
        print("✗ Cannot send data - not connected!")
    
    def receive_data(self, connection: 'Connection') -> str:
        print("✗ Cannot receive data - not connected!")
        return ""
    
    def get_state_name(self) -> str:
        return "Disconnected"


class ConnectingState(ConnectionState):
    """Connection is in progress"""
    
    def connect(self, connection: 'Connection') -> None:
        print("Establishing connection...")
        time.sleep(0.3)
        connection.set_state(ConnectedState())
        print(f"✓ Connection established! State: {connection.get_state_name()}")
    
    def disconnect(self, connection: 'Connection') -> None:
        print("⚠️  Aborting connection...")
        connection.set_state(DisconnectedState())
        print(f"State: {connection.get_state_name()}")
    
    def send_data(self, connection: 'Connection', data: str) -> None:
        print("✗ Cannot send data - still connecting!")
    
    def receive_data(self, connection: 'Connection') -> str:
        print("✗ Cannot receive data - still connecting!")
        return ""
    
    def get_state_name(self) -> str:
        return "Connecting"


class ConnectedState(ConnectionState):
    """Connection is active"""
    
    def connect(self, connection: 'Connection') -> None:
        print("ℹ️  Already connected")
    
    def disconnect(self, connection: 'Connection') -> None:
        print("🔌 Disconnecting...")
        time.sleep(0.3)
        connection.set_state(DisconnectedState())
        print(f"✓ Disconnected. State: {connection.get_state_name()}")
    
    def send_data(self, connection: 'Connection', data: str) -> None:
        print(f"📤 Sending: {data}")
        connection.increment_data_sent(len(data))
    
    def receive_data(self, connection: 'Connection') -> str:
        data = "Sample response data"
        print(f"📥 Receiving: {data}")
        connection.increment_data_received(len(data))
        return data
    
    def get_state_name(self) -> str:
        return "Connected"


# Context
class Connection:
    """
    Network connection using State pattern.
    Behavior changes based on connection state.
    """
    
    def __init__(self, host: str):
        self.host = host
        self._state: ConnectionState = DisconnectedState()
        self.data_sent = 0
        self.data_received = 0
        print(f"Connection to {host} initialized. State: {self.get_state_name()}\n")
    
    def set_state(self, state: ConnectionState) -> None:
        """Change connection state"""
        self._state = state
    
    def get_state_name(self) -> str:
        """Get current state name"""
        return self._state.get_state_name()
    
    def connect(self) -> None:
        """Delegate to current state"""
        self._state.connect(self)
    
    def disconnect(self) -> None:
        """Delegate to current state"""
        self._state.disconnect(self)
    
    def send_data(self, data: str) -> None:
        """Delegate to current state"""
        self._state.send_data(self, data)
    
    def receive_data(self) -> str:
        """Delegate to current state"""
        return self._state.receive_data(self)
    
    def increment_data_sent(self, bytes_count: int) -> None:
        self.data_sent += bytes_count
    
    def increment_data_received(self, bytes_count: int) -> None:
        self.data_received += bytes_count
    
    def get_stats(self) -> dict:
        return {
            "state": self.get_state_name(),
            "data_sent": self.data_sent,
            "data_received": self.data_received
        }


# Usage
conn = Connection("api.example.com")

print("--- Try operations while disconnected ---")
conn.send_data("Hello")  # Can't send
conn.receive_data()  # Can't receive

print("\n--- Connect ---")
conn.connect()

print("\n--- Send and receive data ---")
conn.send_data("Request data")
conn.receive_data()
conn.send_data("More data")

print("\n--- Try connecting again ---")
conn.connect()  # Already connected

print("\n--- Disconnect ---")
conn.disconnect()

print("\n--- Try sending after disconnect ---")
conn.send_data("This won't work")

print(f"\n--- Connection Stats ---")
stats = conn.get_stats()
for key, value in stats.items():
    print(f"  {key}: {value}")
```

**Pitfalls:** Too many states calls for a hierarchical state machine; keep transitions inside state classes, not scattered across the context; never share mutable data between state objects.

---

## Applying Behavioral Patterns

### Combining Patterns

Behavioral patterns often work together. Here's a comprehensive example:

```python
from abc import ABC, abstractmethod
from typing import List, Callable, Dict, Any
from dataclasses import dataclass
from enum import Enum


# === STRATEGY: Different pricing strategies ===

class PricingStrategy(ABC):
    """Strategy for calculating price"""
    
    @abstractmethod
    def calculate_price(self, base_price: float, quantity: int) -> float:
        pass


class RegularPricing(PricingStrategy):
    def calculate_price(self, base_price: float, quantity: int) -> float:
        return base_price * quantity


class BulkDiscountPricing(PricingStrategy):
    def calculate_price(self, base_price: float, quantity: int) -> float:
        total = base_price * quantity
        if quantity >= 10:
            return total * 0.9  # 10% discount
        return total


class MemberPricing(PricingStrategy):
    def calculate_price(self, base_price: float, quantity: int) -> float:
        return base_price * quantity * 0.85  # 15% member discount


# === OBSERVER: Event notifications ===

class OrderObserver(ABC):
    """Observer for order events"""
    
    @abstractmethod
    def on_order_placed(self, order_id: str, total: float) -> None:
        pass


class EmailNotifier(OrderObserver):
    def on_order_placed(self, order_id: str, total: float) -> None:
        print(f"  📧 Email: Order {order_id} confirmed. Total: ${total:.2f}")


class SMSNotifier(OrderObserver):
    def on_order_placed(self, order_id: str, total: float) -> None:
        print(f"  📱 SMS: Your order {order_id} for ${total:.2f} is confirmed!")


class InventorySystem(OrderObserver):
    def on_order_placed(self, order_id: str, total: float) -> None:
        print(f"  📦 Inventory: Updating stock for order {order_id}")


# === COMMAND: Order operations ===

class OrderCommand(ABC):
    """Base command for order operations"""
    
    @abstractmethod
    def execute(self) -> None:
        pass
    
    @abstractmethod
    def undo(self) -> None:
        pass


class PlaceOrderCommand(OrderCommand):
    def __init__(self, order_id: str, items: List[Dict], total: float):
        self.order_id = order_id
        self.items = items
        self.total = total
    
    def execute(self) -> None:
        print(f"Command: Placing order {self.order_id}")
    
    def undo(self) -> None:
        print(f"Command: Cancelling order {self.order_id}")


# === STATE: Order state machine ===

class OrderState(ABC):
    @abstractmethod
    def process(self, order: 'ShoppingOrder') -> None:
        pass
    
    @abstractmethod
    def ship(self, order: 'ShoppingOrder') -> None:
        pass


class PendingOrderState(OrderState):
    def process(self, order: 'ShoppingOrder') -> None:
        print("  State: Processing payment...")
        order.set_state(ProcessedOrderState())
    
    def ship(self, order: 'ShoppingOrder') -> None:
        print("  State: Cannot ship - payment not processed!")


class ProcessedOrderState(OrderState):
    def process(self, order: 'ShoppingOrder') -> None:
        print("  State: Already processed")
    
    def ship(self, order: 'ShoppingOrder') -> None:
        print("  State: Shipping order...")
        order.set_state(ShippedOrderState())


class ShippedOrderState(OrderState):
    def process(self, order: 'ShoppingOrder') -> None:
        print("  State: Already processed")
    
    def ship(self, order: 'ShoppingOrder') -> None:
        print("  State: Already shipped")


# === Main application combining all patterns ===

class ShoppingOrder:
    """
    Order system combining behavioral patterns:
    - Strategy for pricing
    - Observer for notifications
    - Command for operations
    - State for order lifecycle
    """
    
    def __init__(
        self,
        order_id: str,
        pricing_strategy: PricingStrategy
    ):
        self.order_id = order_id
        self.pricing_strategy = pricing_strategy
        self.items: List[Dict[str, Any]] = []
        self.observers: List[OrderObserver] = []
        self._state: OrderState = PendingOrderState()
        self.command_history: List[OrderCommand] = []
    
    # Strategy pattern
    def set_pricing_strategy(self, strategy: PricingStrategy) -> None:
        self.pricing_strategy = strategy
    
    def calculate_total(self) -> float:
        total = 0
        for item in self.items:
            price = self.pricing_strategy.calculate_price(
                item['price'],
                item['quantity']
            )
            total += price
        return total
    
    # Observer pattern
    def attach_observer(self, observer: OrderObserver) -> None:
        self.observers.append(observer)
    
    def notify_observers(self) -> None:
        total = self.calculate_total()
        for observer in self.observers:
            observer.on_order_placed(self.order_id, total)
    
    # Command pattern
    def execute_command(self, command: OrderCommand) -> None:
        command.execute()
        self.command_history.append(command)
    
    # State pattern
    def set_state(self, state: OrderState) -> None:
        self._state = state
    
    def process_payment(self) -> None:
        self._state.process(self)
    
    def ship_order(self) -> None:
        self._state.ship(self)
    
    # Business methods
    def add_item(self, name: str, price: float, quantity: int) -> None:
        self.items.append({
            'name': name,
            'price': price,
            'quantity': quantity
        })
        print(f"Added: {quantity}x {name} @ ${price} each")
    
    def place_order(self) -> None:
        print(f"\n{'='*50}")
        print(f"Placing Order {self.order_id}")
        print(f"{'='*50}\n")
        
        # Calculate total using strategy
        total = self.calculate_total()
        print(f"Total: ${total:.2f}\n")
        
        # Execute command
        command = PlaceOrderCommand(self.order_id, self.items, total)
        self.execute_command(command)
        
        # Process payment (state change)
        print()
        self.process_payment()
        
        # Notify observers
        print("\nNotifying observers:")
        self.notify_observers()


# Usage - all patterns working together!
print("=== E-Commerce Order System ===\n")

# Create order with regular pricing strategy
order = ShoppingOrder("ORD-12345", RegularPricing())

# Attach observers
order.attach_observer(EmailNotifier())
order.attach_observer(SMSNotifier())
order.attach_observer(InventorySystem())

# Add items
order.add_item("Widget", 10.0, 2)
order.add_item("Gadget", 25.0, 1)

# Place order
order.place_order()

print("\n" + "="*50)
print("\n=== Bulk Order with Discount ===\n")

# New order with bulk discount strategy
bulk_order = ShoppingOrder("ORD-12346", BulkDiscountPricing())
bulk_order.attach_observer(EmailNotifier())

bulk_order.add_item("Widget", 10.0, 15)  # Qualifies for discount
bulk_order.place_order()

# Try to ship
print()
bulk_order.ship_order()
```

---

*For pattern definitions, detection heuristics, and language-specific tips, see [SKILL.md](../SKILL.md). For concise WRONG/CORRECT snippets, see [python-examples.md](./python-examples.md).*
