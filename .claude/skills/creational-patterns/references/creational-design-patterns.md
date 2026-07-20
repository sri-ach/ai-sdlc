# Creational Patterns — Python Real-World Examples

Deeper, real-world Python examples that build on [python-examples.md](./python-examples.md). For pattern definitions, detection heuristics, and concise WRONG/CORRECT snippets, see the parent [SKILL.md](../SKILL.md) and [python-examples.md](./python-examples.md) — this file only covers larger, multi-class scenarios that don't fit there.

Singleton is intentionally omitted here: [python-examples.md](./python-examples.md#singleton-pattern-anti-pattern-warning) already shows the module-level-instance alternative, the dependency-injection alternative, and the thread-safe last-resort implementation — there's no additional real-world scenario needed beyond those.

## Table of Contents

1. [Factory Method Pattern](#factory-method-pattern) — database connection factory
2. [Builder Pattern](#builder-pattern) — HTTP request builder
3. [Dependency Injection](#dependency-injection) — DI framework/container
4. [Applying Creational Patterns](#applying-creational-patterns) — combining factory, builder, and DI in one reporting service

---

## Factory Method Pattern

### Real-World Example: Database Connection Factory

```python
from abc import ABC, abstractmethod
from typing import Protocol, Dict, Any
from dataclasses import dataclass


@dataclass
class ConnectionConfig:
    """Configuration for database connection"""
    host: str
    port: int
    username: str
    password: str
    database: str


# Product interface
class DatabaseConnection(Protocol):
    """Interface for database connections"""
    
    def connect(self) -> None:
        """Establish connection"""
        ...
    
    def execute(self, query: str) -> list:
        """Execute query and return results"""
        ...
    
    def close(self) -> None:
        """Close connection"""
        ...


# Concrete products
class PostgreSQLConnection:
    """PostgreSQL database connection"""
    
    def __init__(self, config: ConnectionConfig):
        self.config = config
        self._connection = None
    
    def connect(self) -> None:
        print(f"Connecting to PostgreSQL at {self.config.host}:{self.config.port}")
        # import psycopg2
        # self._connection = psycopg2.connect(...)
    
    def execute(self, query: str) -> list:
        print(f"Executing PostgreSQL query: {query}")
        return []
    
    def close(self) -> None:
        print("Closing PostgreSQL connection")


class MySQLConnection:
    """MySQL database connection"""
    
    def __init__(self, config: ConnectionConfig):
        self.config = config
        self._connection = None
    
    def connect(self) -> None:
        print(f"Connecting to MySQL at {self.config.host}:{self.config.port}")
        # import mysql.connector
        # self._connection = mysql.connector.connect(...)
    
    def execute(self, query: str) -> list:
        print(f"Executing MySQL query: {query}")
        return []
    
    def close(self) -> None:
        print("Closing MySQL connection")


class SQLiteConnection:
    """SQLite database connection"""
    
    def __init__(self, config: ConnectionConfig):
        self.config = config
        self._connection = None
    
    def connect(self) -> None:
        print(f"Connecting to SQLite database: {self.config.database}")
        # import sqlite3
        # self._connection = sqlite3.connect(...)
    
    def execute(self, query: str) -> list:
        print(f"Executing SQLite query: {query}")
        return []
    
    def close(self) -> None:
        print("Closing SQLite connection")


# Factory
class DatabaseConnectionFactory:
    """Factory for creating database connections based on type"""
    
    @staticmethod
    def create(db_type: str, config: ConnectionConfig) -> DatabaseConnection:
        """
        Create database connection based on type.
        
        Args:
            db_type: Database type ("postgresql", "mysql", "sqlite")
            config: Connection configuration
            
        Returns:
            DatabaseConnection instance
        """
        factories = {
            "postgresql": PostgreSQLConnection,
            "mysql": MySQLConnection,
            "sqlite": SQLiteConnection,
        }
        
        connection_class = factories.get(db_type.lower())
        
        if connection_class is None:
            raise ValueError(
                f"Unsupported database type: {db_type}. "
                f"Supported types: {list(factories.keys())}"
            )
        
        return connection_class(config)


# Client code
class DataRepository:
    """Repository that works with any database"""
    
    def __init__(self, connection: DatabaseConnection):
        self.connection = connection
    
    def fetch_users(self) -> list:
        """Fetch users - database-agnostic"""
        return self.connection.execute("SELECT * FROM users")


# Usage - easy to switch databases!
def create_postgres_repository() -> DataRepository:
    config = ConnectionConfig(
        host="localhost",
        port=5432,
        username="user",
        password="pass",
        database="mydb"
    )
    connection = DatabaseConnectionFactory.create("postgresql", config)
    connection.connect()
    return DataRepository(connection)


def create_sqlite_repository() -> DataRepository:
    config = ConnectionConfig(
        host="",
        port=0,
        username="",
        password="",
        database="local.db"
    )
    connection = DatabaseConnectionFactory.create("sqlite", config)
    connection.connect()
    return DataRepository(connection)


# Switch databases with one line!
repo = create_postgres_repository()
# repo = create_sqlite_repository()
users = repo.fetch_users()
```

**Pitfalls:** A factory should only create objects, not contain business logic; avoid over-engineering simple object creation; if a factory needs too many parameters, consider Builder instead.

---

## Builder Pattern

### Real-World Example: HTTP Request Builder

```python
from typing import Dict, Optional, Any
from dataclasses import dataclass, field
from enum import Enum


class HTTPMethod(Enum):
    GET = "GET"
    POST = "POST"
    PUT = "PUT"
    DELETE = "DELETE"
    PATCH = "PATCH"


@dataclass(frozen=True)
class HTTPRequest:
    """Immutable HTTP request configuration"""
    url: str
    method: HTTPMethod
    headers: Dict[str, str] = field(default_factory=dict)
    query_params: Dict[str, str] = field(default_factory=dict)
    body: Optional[Any] = None
    timeout: int = 30
    retries: int = 3
    verify_ssl: bool = True
    auth_token: Optional[str] = None


class HTTPRequestBuilder:
    """Builder for HTTP requests with fluent interface"""
    
    def __init__(self, url: str):
        self._url = url
        self._method = HTTPMethod.GET
        self._headers: Dict[str, str] = {}
        self._query_params: Dict[str, str] = {}
        self._body: Optional[Any] = None
        self._timeout = 30
        self._retries = 3
        self._verify_ssl = True
        self._auth_token: Optional[str] = None
    
    def get(self) -> 'HTTPRequestBuilder':
        """Set method to GET"""
        self._method = HTTPMethod.GET
        return self
    
    def post(self, body: Any = None) -> 'HTTPRequestBuilder':
        """Set method to POST with optional body"""
        self._method = HTTPMethod.POST
        if body is not None:
            self._body = body
        return self
    
    def put(self, body: Any = None) -> 'HTTPRequestBuilder':
        """Set method to PUT with optional body"""
        self._method = HTTPMethod.PUT
        if body is not None:
            self._body = body
        return self
    
    def delete(self) -> 'HTTPRequestBuilder':
        """Set method to DELETE"""
        self._method = HTTPMethod.DELETE
        return self
    
    def header(self, key: str, value: str) -> 'HTTPRequestBuilder':
        """Add single header"""
        self._headers[key] = value
        return self
    
    def headers(self, headers: Dict[str, str]) -> 'HTTPRequestBuilder':
        """Add multiple headers"""
        self._headers.update(headers)
        return self
    
    def query(self, key: str, value: str) -> 'HTTPRequestBuilder':
        """Add single query parameter"""
        self._query_params[key] = value
        return self
    
    def query_params(self, params: Dict[str, str]) -> 'HTTPRequestBuilder':
        """Add multiple query parameters"""
        self._query_params.update(params)
        return self
    
    def json_body(self, data: Dict[str, Any]) -> 'HTTPRequestBuilder':
        """Set JSON body and appropriate header"""
        self._body = data
        self._headers["Content-Type"] = "application/json"
        return self
    
    def bearer_token(self, token: str) -> 'HTTPRequestBuilder':
        """Set bearer token authorization"""
        self._auth_token = token
        self._headers["Authorization"] = f"Bearer {token}"
        return self
    
    def timeout(self, seconds: int) -> 'HTTPRequestBuilder':
        """Set request timeout"""
        self._timeout = seconds
        return self
    
    def retry(self, attempts: int) -> 'HTTPRequestBuilder':
        """Set retry attempts"""
        self._retries = attempts
        return self
    
    def insecure(self) -> 'HTTPRequestBuilder':
        """Disable SSL verification (development only!)"""
        self._verify_ssl = False
        return self
    
    def build(self) -> HTTPRequest:
        """Build HTTPRequest instance"""
        return HTTPRequest(
            url=self._url,
            method=self._method,
            headers=self._headers,
            query_params=self._query_params,
            body=self._body,
            timeout=self._timeout,
            retries=self._retries,
            verify_ssl=self._verify_ssl,
            auth_token=self._auth_token
        )


# Usage - expressive and readable!

# Simple GET request
request = (
    HTTPRequestBuilder("https://api.example.com/users")
    .get()
    .query("page", "1")
    .query("limit", "10")
    .build()
)

# POST request with JSON body
request = (
    HTTPRequestBuilder("https://api.example.com/users")
    .post()
    .json_body({
        "name": "John Doe",
        "email": "john@example.com"
    })
    .bearer_token("abc123token")
    .timeout(60)
    .build()
)

# Complex request with many options
request = (
    HTTPRequestBuilder("https://api.example.com/data")
    .get()
    .headers({
        "Accept": "application/json",
        "User-Agent": "MyApp/1.0"
    })
    .query_params({
        "filter": "active",
        "sort": "created_at",
        "order": "desc"
    })
    .bearer_token("xyz789token")
    .timeout(120)
    .retry(5)
    .build()
)
```

**Pitfalls:** Don't reach for Builder on simple objects (a dataclass with defaults is enough); keep the builder free of business logic; validate in `build()`, not throughout the chain.

---

## Dependency Injection

### Real-World Example: DI Framework

```python
from dataclasses import dataclass
from typing import Protocol, List


# Domain interfaces
class ProductRepository(Protocol):
    def find_by_id(self, product_id: str): ...
    def save(self, product) -> None: ...


class OrderRepository(Protocol):
    def save(self, order) -> None: ...


class PaymentGateway(Protocol):
    def charge(self, amount: float, payment_method: str) -> bool: ...


class NotificationService(Protocol):
    def notify(self, user_id: str, message: str) -> None: ...


# Service with many dependencies
class OrderService:
    """
    Order service with injected dependencies.
    Clear what this service depends on!
    """
    
    def __init__(
        self,
        product_repo: ProductRepository,
        order_repo: OrderRepository,
        payment_gateway: PaymentGateway,
        notifications: NotificationService
    ):
        self.product_repo = product_repo
        self.order_repo = order_repo
        self.payment_gateway = payment_gateway
        self.notifications = notifications
    
    def place_order(self, user_id: str, items: List[dict], payment_method: str):
        """Place order - orchestrates injected dependencies"""
        
        # Calculate total
        total = sum(item['price'] * item['quantity'] for item in items)
        
        # Charge payment
        if not self.payment_gateway.charge(total, payment_method):
            raise Exception("Payment failed")
        
        # Save order
        order = {"user_id": user_id, "items": items, "total": total}
        self.order_repo.save(order)
        
        # Notify user
        self.notifications.notify(user_id, f"Order placed! Total: ${total}")


# Concrete implementations
class PostgreSQLProductRepository:
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
    
    def find_by_id(self, product_id: str):
        return {"id": product_id, "name": "Product", "price": 99.99}
    
    def save(self, product) -> None:
        pass


class PostgreSQLOrderRepository:
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
    
    def save(self, order) -> None:
        print(f"Saving order: {order}")


class StripePaymentGateway:
    def __init__(self, api_key: str):
        self.api_key = api_key
    
    def charge(self, amount: float, payment_method: str) -> bool:
        print(f"Charging ${amount} via Stripe")
        return True


class EmailNotificationService:
    def __init__(self, smtp_config: dict):
        self.smtp_config = smtp_config
    
    def notify(self, user_id: str, message: str) -> None:
        print(f"Emailing user {user_id}: {message}")


# DI Container - manually wiring dependencies
class DIContainer:
    """
    Simple DI container for manual dependency management.
    For larger apps, consider dependency-injector or injector library.
    """
    
    def __init__(self, config: dict):
        self.config = config
        self._instances = {}
    
    def get_product_repo(self) -> ProductRepository:
        """Create or return cached ProductRepository"""
        if 'product_repo' not in self._instances:
            self._instances['product_repo'] = PostgreSQLProductRepository(
                self.config['database_url']
            )
        return self._instances['product_repo']
    
    def get_order_repo(self) -> OrderRepository:
        """Create or return cached OrderRepository"""
        if 'order_repo' not in self._instances:
            self._instances['order_repo'] = PostgreSQLOrderRepository(
                self.config['database_url']
            )
        return self._instances['order_repo']
    
    def get_payment_gateway(self) -> PaymentGateway:
        """Create or return cached PaymentGateway"""
        if 'payment_gateway' not in self._instances:
            self._instances['payment_gateway'] = StripePaymentGateway(
                self.config['stripe_api_key']
            )
        return self._instances['payment_gateway']
    
    def get_notification_service(self) -> NotificationService:
        """Create or return cached NotificationService"""
        if 'notification_service' not in self._instances:
            self._instances['notification_service'] = EmailNotificationService(
                self.config['smtp_config']
            )
        return self._instances['notification_service']
    
    def get_order_service(self) -> OrderService:
        """Create OrderService with all dependencies injected"""
        return OrderService(
            product_repo=self.get_product_repo(),
            order_repo=self.get_order_repo(),
            payment_gateway=self.get_payment_gateway(),
            notifications=self.get_notification_service()
        )


# Application setup
config = {
    'database_url': 'postgresql://localhost/myapp',
    'stripe_api_key': 'sk_test_xxxxx',
    'smtp_config': {'host': 'smtp.gmail.com', 'port': 587}
}

container = DIContainer(config)

# Get service with all dependencies wired up!
order_service = container.get_order_service()

# Use service
order_service.place_order(
    user_id="user123",
    items=[{"product_id": "p1", "price": 99.99, "quantity": 2}],
    payment_method="credit_card"
)
```

**Pitfalls:** Avoid the Service Locator anti-pattern (pulling dependencies from a global registry hides what a class needs); watch for circular dependencies — a sign of poor design.

---

## Applying Creational Patterns

### Combining Patterns

Creational patterns often work together effectively. Here's a real-world example:

```python
from abc import ABC, abstractmethod
from typing import Protocol, Dict, Any, Optional
from dataclasses import dataclass
from enum import Enum


# === FACTORY METHOD: Create different report types ===

class ReportFormat(Enum):
    PDF = "pdf"
    HTML = "html"
    EXCEL = "excel"


class ReportGenerator(Protocol):
    """Product interface"""
    def generate(self, data: Dict[str, Any]) -> bytes: ...


class PDFGenerator:
    def generate(self, data: Dict[str, Any]) -> bytes:
        return b"PDF content"


class HTMLGenerator:
    def generate(self, data: Dict[str, Any]) -> bytes:
        return b"<html>HTML content</html>"


class ExcelGenerator:
    def generate(self, data: Dict[str, Any]) -> bytes:
        return b"Excel content"


class ReportGeneratorFactory:
    """Factory for creating report generators"""
    
    _generators = {
        ReportFormat.PDF: PDFGenerator,
        ReportFormat.HTML: HTMLGenerator,
        ReportFormat.EXCEL: ExcelGenerator,
    }
    
    @classmethod
    def create(cls, format: ReportFormat) -> ReportGenerator:
        generator_class = cls._generators.get(format)
        if not generator_class:
            raise ValueError(f"Unknown format: {format}")
        return generator_class()


# === BUILDER: Build complex report configuration ===

@dataclass(frozen=True)
class ReportConfig:
    """Complex report configuration"""
    title: str
    format: ReportFormat
    include_header: bool
    include_footer: bool
    page_size: str
    orientation: str
    font_size: int
    date_format: str
    filters: Dict[str, Any]
    sorting: Dict[str, str]


class ReportConfigBuilder:
    """Builder for complex report configuration"""
    
    def __init__(self, title: str):
        self._title = title
        self._format = ReportFormat.PDF
        self._include_header = True
        self._include_footer = True
        self._page_size = "A4"
        self._orientation = "portrait"
        self._font_size = 12
        self._date_format = "%Y-%m-%d"
        self._filters: Dict[str, Any] = {}
        self._sorting: Dict[str, str] = {}
    
    def format(self, format: ReportFormat) -> 'ReportConfigBuilder':
        self._format = format
        return self
    
    def no_header(self) -> 'ReportConfigBuilder':
        self._include_header = False
        return self
    
    def no_footer(self) -> 'ReportConfigBuilder':
        self._include_footer = False
        return self
    
    def page_size(self, size: str) -> 'ReportConfigBuilder':
        self._page_size = size
        return self
    
    def landscape(self) -> 'ReportConfigBuilder':
        self._orientation = "landscape"
        return self
    
    def filter(self, field: str, value: Any) -> 'ReportConfigBuilder':
        self._filters[field] = value
        return self
    
    def sort_by(self, field: str, order: str = "asc") -> 'ReportConfigBuilder':
        self._sorting[field] = order
        return self
    
    def build(self) -> ReportConfig:
        return ReportConfig(
            title=self._title,
            format=self._format,
            include_header=self._include_header,
            include_footer=self._include_footer,
            page_size=self._page_size,
            orientation=self._orientation,
            font_size=self._font_size,
            date_format=self._date_format,
            filters=self._filters,
            sorting=self._sorting
        )


# === DEPENDENCY INJECTION: Report service with injected dependencies ===

class DataSource(Protocol):
    """Interface for data sources"""
    def fetch(self, filters: Dict[str, Any]) -> Dict[str, Any]: ...


class PostgreSQLDataSource:
    """Concrete data source"""
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
    
    def fetch(self, filters: Dict[str, Any]) -> Dict[str, Any]:
        print(f"Fetching data from PostgreSQL with filters: {filters}")
        return {"records": [{"id": 1, "name": "Item 1"}]}


class ReportService:
    """
    Service combining all patterns:
    - Uses Factory to create generators
    - Uses Builder for configuration
    - Uses DI for data source
    """
    
    def __init__(
        self,
        data_source: DataSource,
        generator_factory: ReportGeneratorFactory
    ):
        """Dependencies injected"""
        self.data_source = data_source
        self.generator_factory = generator_factory
    
    def generate_report(self, config: ReportConfig) -> bytes:
        """
        Generate report using all patterns:
        1. Fetch data using injected data source
        2. Create generator using factory
        3. Use configuration from builder
        """
        
        # Fetch data (DI)
        data = self.data_source.fetch(config.filters)
        
        # Add config to data
        data.update({
            "title": config.title,
            "include_header": config.include_header,
            "include_footer": config.include_footer,
            "page_size": config.page_size,
            "orientation": config.orientation
        })
        
        # Create generator using factory
        generator = self.generator_factory.create(config.format)
        
        # Generate report
        return generator.generate(data)


# === USAGE: All patterns working together ===

def main():
    # Setup dependencies (Composition Root)
    data_source = PostgreSQLDataSource("postgresql://localhost/reports")
    factory = ReportGeneratorFactory()
    service = ReportService(data_source, factory)
    
    # Build complex configuration using Builder
    config = (
        ReportConfigBuilder("Sales Report Q4 2025")
        .format(ReportFormat.PDF)
        .landscape()
        .filter("date_from", "2025-10-01")
        .filter("date_to", "2025-12-31")
        .filter("region", "North America")
        .sort_by("revenue", "desc")
        .build()
    )
    
    # Generate report
    report = service.generate_report(config)
    print(f"Generated {len(report)} bytes")
    
    # Easy to generate different reports!
    excel_config = (
        ReportConfigBuilder("Monthly Summary")
        .format(ReportFormat.EXCEL)
        .no_footer()
        .filter("month", "2025-12")
        .build()
    )
    
    excel_report = service.generate_report(excel_config)


if __name__ == "__main__":
    main()
```

---

*For pattern definitions, detection heuristics, and language-specific tips, see [SKILL.md](../SKILL.md). For concise WRONG/CORRECT snippets, see [python-examples.md](./python-examples.md).*
