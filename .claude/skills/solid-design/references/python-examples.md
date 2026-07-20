# SOLID Principles — Python Examples

Concise WRONG/CORRECT code for each principle. For a larger real-world example combining all five principles plus IDE/tooling support, see [solid-design-principles.md](./solid-design-principles.md).

## Single Responsibility Principle (SRP)

**WRONG:**
```python
class UserManager:
    def create_user(self, username, email, password):
        if "@" not in email:
            raise ValueError("Invalid email")

        import hashlib
        hashed = hashlib.sha256(password.encode()).hexdigest()

        self.db.execute("INSERT INTO users VALUES (?, ?, ?)",
                       (username, email, hashed))

        self._send_welcome_email(email)
        logger.info(f"User {username} created")
```

**CORRECT:**
```python
from dataclasses import dataclass

@dataclass
class User:
    username: str
    email: str
    hashed_password: str

class EmailValidator:
    @staticmethod
    def is_valid(email: str) -> bool:
        return "@" in email and "." in email.split("@")[1]

class PasswordHasher:
    @staticmethod
    def hash(password: str) -> str:
        import hashlib
        return hashlib.sha256(password.encode()).hexdigest()

class UserRepository:
    def __init__(self, db_connection):
        self.db = db_connection

    def save(self, user: User) -> None:
        self.db.execute("INSERT INTO users VALUES (?, ?, ?)",
                       (user.username, user.email, user.hashed_password))

class WelcomeEmailService:
    def send(self, email: str) -> None:
        pass

class UserService:
    def __init__(self, repository: UserRepository,
                 email_validator: EmailValidator,
                 password_hasher: PasswordHasher,
                 email_service: WelcomeEmailService):
        self.repository = repository
        self.email_validator = email_validator
        self.password_hasher = password_hasher
        self.email_service = email_service

    def create_user(self, username: str, email: str, password: str) -> User:
        if not self.email_validator.is_valid(email):
            raise ValueError("Invalid email")

        hashed_password = self.password_hasher.hash(password)
        user = User(username, email, hashed_password)

        self.repository.save(user)
        self.email_service.send(email)

        return user
```

---

## Open/Closed Principle (OCP)

**WRONG:**
```python
class ReportGenerator:
    def generate(self, data: dict, report_type: str) -> str:
        if report_type == "PDF":
            return self._generate_pdf(data)
        elif report_type == "HTML":
            return self._generate_html(data)
        elif report_type == "CSV":
            return self._generate_csv(data)
        # Must modify this method for each new type!
        else:
            raise ValueError(f"Unknown type: {report_type}")
```

**CORRECT (dictionary registry):**
```python
from typing import Protocol, Dict, Any

class ReportGenerator(Protocol):
    def generate(self, data: Dict[str, Any]) -> str: ...

class PDFReportGenerator:
    def generate(self, data: Dict[str, Any]) -> str:
        return f"PDF Report: {data}"

class HTMLReportGenerator:
    def generate(self, data: Dict[str, Any]) -> str:
        return f"<html>{data}</html>"

class ReportFactory:
    _generators = {
        "pdf": PDFReportGenerator,
        "html": HTMLReportGenerator,
    }

    @classmethod
    def create(cls, report_type: str) -> ReportGenerator:
        generator_class = cls._generators.get(report_type)
        if not generator_class:
            raise ValueError(f"Unknown type: {report_type}")
        return generator_class()

    @classmethod
    def register(cls, report_type: str, generator_class: type):
        """Allows extension without modification!"""
        cls._generators[report_type] = generator_class
```

---

## Liskov Substitution Principle (LSP)

**WRONG (classic Square/Rectangle problem):**
```python
class Rectangle:
    def __init__(self, width: float, height: float):
        self._width = width
        self._height = height

    def set_width(self, width: float):
        self._width = width

    def set_height(self, height: float):
        self._height = height

    def get_area(self) -> float:
        return self._width * self._height

class Square(Rectangle):
    def set_width(self, width: float):
        # Violates LSP: behavior differs from parent
        self._width = width
        self._height = width

    def set_height(self, height: float):
        self._width = height
        self._height = height

def process_rectangle(rect: Rectangle):
    rect.set_width(5)
    rect.set_height(10)
    assert rect.get_area() == 50  # Fails for Square!
```

**CORRECT:**
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def get_area(self) -> float: ...

class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self._width = width
        self._height = height

    def get_area(self) -> float:
        return self._width * self._height

class Square(Shape):
    def __init__(self, side: float):
        self._side = side

    def get_area(self) -> float:
        return self._side * self._side

# Works with common abstraction - no shared "set_width/set_height" contract to break
def process_shape(shape: Shape) -> float:
    return shape.get_area()
```

---

## Interface Segregation Principle (ISP)

**WRONG:**
```python
from abc import ABC, abstractmethod

class Worker(ABC):
    @abstractmethod
    def work(self): pass
    @abstractmethod
    def eat(self): pass
    @abstractmethod
    def sleep(self): pass

class RobotWorker(Worker):
    def work(self): print("Robot working")
    def eat(self): raise NotImplementedError("Robots don't eat")
    def sleep(self): raise NotImplementedError("Robots don't sleep")
```

**CORRECT (using Protocol):**
```python
from typing import Protocol

class Workable(Protocol):
    def work(self) -> None: ...

class Eatable(Protocol):
    def eat(self) -> None: ...

class Sleepable(Protocol):
    def sleep(self) -> None: ...

class HumanWorker:
    def work(self) -> None: print("Human working")
    def eat(self) -> None: print("Human eating")
    def sleep(self) -> None: print("Human sleeping")

class RobotWorker:
    def work(self) -> None: print("Robot working")
    def recharge(self) -> None: print("Robot recharging")

def manage_work(worker: Workable) -> None:
    worker.work()

def manage_break(worker: Eatable) -> None:
    worker.eat()
```

---

## Dependency Inversion Principle (DIP)

**WRONG:**
```python
class UserService:
    def __init__(self):
        # Direct instantiation - tight coupling!
        self.db = PostgreSQLDatabase()
        self.email = SMTPEmailService()

    def create_user(self, username: str):
        user = User(username)
        self.db.save(user)
        self.email.send(user.email, "Welcome")
```

**CORRECT (dependency injection):**
```python
from typing import Protocol

class Database(Protocol):
    def save(self, user: "User") -> None: ...

class EmailService(Protocol):
    def send(self, email: str, message: str) -> None: ...

class UserService:
    def __init__(self, db: Database, email_service: EmailService):
        # Dependencies injected - loose coupling!
        self.db = db
        self.email_service = email_service

    def create_user(self, username: str):
        user = User(username)
        self.db.save(user)
        self.email_service.send(user.email, "Welcome")

# Composition root
def create_user_service() -> UserService:
    return UserService(PostgreSQLDatabase(), SMTPEmailService())

# Easy to test with mocks!
def test_create_user():
    service = UserService(MockDatabase(), MockEmailService())
    service.create_user("test")
```
