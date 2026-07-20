# Creational Patterns — Python Examples

Concise WRONG/CORRECT Python code for each creational pattern. For deeper, real-world examples see [creational-design-patterns.md](./creational-design-patterns.md).

## Factory Method Pattern

**WRONG (if-elif chain):**
```python
class Report:
    def generate(self, report_type: str, data: dict) -> bytes:
        if report_type == "pdf":
            from pdf_lib import PDFGenerator
            return PDFGenerator().create_pdf(data)
        elif report_type == "html":
            from html_lib import HTMLGenerator
            return HTMLGenerator().create_html(data)
        elif report_type == "excel":
            from excel_lib import ExcelGenerator
            return ExcelGenerator().create_excel(data)
        else:
            raise ValueError(f"Unknown type: {report_type}")
```

**CORRECT (dictionary registry):**
```python
from typing import Protocol, Dict, Any

class ReportGenerator(Protocol):
    def generate(self, data: Dict[str, Any]) -> bytes: ...

class PDFReportGenerator:
    def generate(self, data: Dict[str, Any]) -> bytes:
        return b"PDF content"

class HTMLReportGenerator:
    def generate(self, data: Dict[str, Any]) -> bytes:
        return b"<html>Report</html>"

class ReportFactory:
    _generators = {
        "pdf": PDFReportGenerator,
        "html": HTMLReportGenerator,
    }

    @classmethod
    def create(cls, report_type: str) -> ReportGenerator:
        generator_class = cls._generators.get(report_type)
        if generator_class is None:
            raise ValueError(
                f"Unknown report type: {report_type}. "
                f"Available: {list(cls._generators.keys())}"
            )
        return generator_class()

    @classmethod
    def register(cls, report_type: str, generator_class: type):
        """Allows plugins and extensions!"""
        cls._generators[report_type] = generator_class

# Usage
generator = ReportFactory.create("pdf")
report = generator.generate({"title": "Sales Report"})

# Easy to extend without modifying the factory!
class MarkdownReportGenerator:
    def generate(self, data: Dict[str, Any]) -> bytes:
        return b"# Markdown Report"

ReportFactory.register("markdown", MarkdownReportGenerator)
```

**Benefits:** Easy to add new types, extensible via registration, follows Open/Closed Principle.

---

## Builder Pattern

**WRONG (telescoping constructor):**
```python
class DatabaseConnection:
    def __init__(self, host, port, username, password, database,
                 ssl_enabled=False, ssl_cert_path=None,
                 connection_timeout=30, max_connections=10,
                 retry_attempts=3, retry_delay=5,
                 auto_commit=True, read_only=False):
        # Too many parameters! Hard to use correctly
        self.host = host
        # ... 13 more parameters!
```

**CORRECT (Builder with method chaining):**
```python
from dataclasses import dataclass
from typing import Optional

@dataclass(frozen=True)
class DatabaseConnection:
    host: str
    port: int
    username: str
    password: str
    database: str
    ssl_enabled: bool = False
    connection_timeout: int = 30
    max_connections: int = 10

class DatabaseConnectionBuilder:
    def __init__(self):
        self._host: Optional[str] = None
        self._port: Optional[int] = None
        self._username: Optional[str] = None
        self._password: Optional[str] = None
        self._database: Optional[str] = None
        self._ssl_enabled = False
        self._connection_timeout = 30
        self._max_connections = 10

    def host(self, host: str) -> "DatabaseConnectionBuilder":
        self._host = host
        return self

    def port(self, port: int) -> "DatabaseConnectionBuilder":
        self._port = port
        return self

    def credentials(self, username: str, password: str) -> "DatabaseConnectionBuilder":
        self._username = username
        self._password = password
        return self

    def enable_ssl(self) -> "DatabaseConnectionBuilder":
        self._ssl_enabled = True
        return self

    def pool_size(self, size: int) -> "DatabaseConnectionBuilder":
        self._max_connections = size
        return self

    def build(self) -> DatabaseConnection:
        if not self._host or not self._port:
            raise ValueError("Host and port are required")
        if not self._username or not self._password:
            raise ValueError("Credentials are required")
        return DatabaseConnection(
            host=self._host,
            port=self._port,
            username=self._username,
            password=self._password,
            database=self._database or "default",
            ssl_enabled=self._ssl_enabled,
            connection_timeout=self._connection_timeout,
            max_connections=self._max_connections,
        )

# Usage - clear, readable, hard to misuse
prod_connection = (
    DatabaseConnectionBuilder()
    .host("prod-db.example.com")
    .port(5432)
    .credentials("prod_user", "secure_password")
    .enable_ssl()
    .pool_size(50)
    .build()
)
```

**Benefits:** Readable, flexible, safe validation, self-documenting, easy to create variations.

---

## Dependency Injection

**WRONG (direct instantiation, tight coupling):**
```python
class UserService:
    def __init__(self):
        self.db = PostgreSQLDatabase()
        self.email = SMTPEmailService()
        self.logger = FileLogger("/var/log/app.log")

    def create_user(self, username: str):
        user = User(username)
        self.db.save(user)
        self.email.send(user.email, "Welcome!")
        self.logger.log(f"Created user: {username}")
```

**CORRECT (constructor injection):**
```python
from typing import Protocol

class Database(Protocol):
    def save(self, user: "User") -> None: ...

class EmailService(Protocol):
    def send(self, email: str, message: str) -> None: ...

class Logger(Protocol):
    def log(self, message: str) -> None: ...

class UserService:
    def __init__(self, db: Database, email: EmailService, logger: Logger):
        self.db = db
        self.email = email
        self.logger = logger

    def create_user(self, username: str):
        user = User(username)
        self.db.save(user)
        self.email.send(user.email, "Welcome!")
        self.logger.log(f"Created user: {username}")

# Composition root - construct dependencies once
def create_user_service() -> UserService:
    return UserService(PostgreSQLDatabase(), SMTPEmailService(), FileLogger("/var/log/app.log"))

# Easy to test with mocks!
def test_create_user():
    mock_db, mock_email, mock_logger = Mock(spec=Database), Mock(spec=EmailService), Mock(spec=Logger)
    service = UserService(mock_db, mock_email, mock_logger)
    service.create_user("test")
    mock_db.save.assert_called_once()
```

**Benefits:** Testable, flexible, loosely coupled, explicit dependencies.

---

## Singleton Pattern (Anti-Pattern Warning)

**Singletons are usually an anti-pattern in Python** — they hide dependencies, create global mutable state, and make testing harder. Prefer these alternatives, in order:

**Alternative 1: Module-level instance (Pythonic!):**
```python
# database.py
class _DatabasePool:
    def __init__(self):
        self._pool = []

    def get_connection(self):
        return self._pool[0] if self._pool else None

pool = _DatabasePool()  # Module-level instance - simple and Pythonic!

# Usage
from database import pool
conn = pool.get_connection()
```

**Alternative 2: Dependency Injection (best!):**
```python
class UserService:
    def __init__(self, db_pool: "DatabasePool"):
        self.db_pool = db_pool  # Inject the "singleton" - testable!

db_pool = DatabasePool()  # Create once at composition root
user_service = UserService(db_pool)
order_service = OrderService(db_pool)
```

**If you must use Singleton (thread-safe, last resort):**
```python
from threading import Lock

class Singleton:
    _instance = None
    _lock = Lock()

    def __new__(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
        return cls._instance
```

## Python-Specific Tips
- **Dictionary-based registries** for Factory Method (Pythonic!)
- **Dataclasses with `frozen=True`** for immutable Builder products
- **Protocol (PEP 544)** for dependency interfaces
- **Module-level instances** instead of Singleton
- **`functools.cached_property`** for lazy initialization
