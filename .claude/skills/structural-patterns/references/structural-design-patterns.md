# Structural Patterns — Python Real-World Examples

Deeper, real-world Python examples that build on [python-examples.md](./python-examples.md). For pattern definitions, detection heuristics, and concise WRONG/CORRECT snippets, see the parent [SKILL.md](../SKILL.md) and [python-examples.md](./python-examples.md) — this file only covers larger, multi-class scenarios that don't fit there.

## Table of Contents

1. [Adapter Pattern](#adapter-pattern) — multi-cloud storage adapter
2. [Decorator Pattern](#decorator-pattern) — HTTP request/response decorators
3. [Facade Pattern](#facade-pattern) — e-commerce order facade
4. [Proxy Pattern](#proxy-pattern) — caching proxy
5. [Composite Pattern](#composite-pattern) — UI component hierarchy
6. [Applying Structural Patterns](#applying-structural-patterns) — combining all five in one weather service

---

## Adapter Pattern

### Real-World Example: Multi-Cloud Storage Adapter

```python
from abc import ABC, abstractmethod
from typing import BinaryIO


# Target interface (what our app expects)
class CloudStorage(Protocol):
    """Unified cloud storage interface"""
    
    def upload(self, file_path: str, content: bytes) -> str:
        """Upload file and return URL"""
        ...
    
    def download(self, file_path: str) -> bytes:
        """Download file content"""
        ...
    
    def delete(self, file_path: str) -> bool:
        """Delete file"""
        ...


# Adaptee 1: AWS S3 (third-party library)
class S3Client:
    """AWS S3 SDK with its own interface"""
    
    def put_object(self, bucket: str, key: str, body: bytes):
        print(f"S3: Uploading to {bucket}/{key}")
    
    def get_object(self, bucket: str, key: str) -> dict:
        return {"Body": b"file content", "ContentLength": 100}
    
    def delete_object(self, bucket: str, key: str):
        print(f"S3: Deleting {bucket}/{key}")


# Adaptee 2: Google Cloud Storage
class GCSClient:
    """Google Cloud Storage with different interface"""
    
    def upload_blob(self, bucket_name: str, source: bytes, destination: str):
        print(f"GCS: Uploading to {bucket_name}/{destination}")
    
    def download_blob(self, bucket_name: str, source: str) -> bytes:
        return b"file content"
    
    def remove_blob(self, bucket_name: str, blob_name: str):
        print(f"GCS: Deleting {bucket_name}/{blob_name}")


# Adapter for S3
class S3StorageAdapter:
    """Adapts S3Client to CloudStorage interface"""
    
    def __init__(self, s3_client: S3Client, bucket: str):
        self._client = s3_client
        self._bucket = bucket
    
    def upload(self, file_path: str, content: bytes) -> str:
        self._client.put_object(self._bucket, file_path, content)
        return f"https://s3.amazonaws.com/{self._bucket}/{file_path}"
    
    def download(self, file_path: str) -> bytes:
        response = self._client.get_object(self._bucket, file_path)
        return response["Body"]
    
    def delete(self, file_path: str) -> bool:
        self._client.delete_object(self._bucket, file_path)
        return True


# Adapter for GCS
class GCSStorageAdapter:
    """Adapts GCSClient to CloudStorage interface"""
    
    def __init__(self, gcs_client: GCSClient, bucket: str):
        self._client = gcs_client
        self._bucket = bucket
    
    def upload(self, file_path: str, content: bytes) -> str:
        self._client.upload_blob(self._bucket, content, file_path)
        return f"https://storage.googleapis.com/{self._bucket}/{file_path}"
    
    def download(self, file_path: str) -> bytes:
        return self._client.download_blob(self._bucket, file_path)
    
    def delete(self, file_path: str) -> bool:
        self._client.remove_blob(self._bucket, file_path)
        return True


# Application service (works with any cloud provider!)
class DocumentService:
    """Business logic independent of cloud provider"""
    
    def __init__(self, storage: CloudStorage):
        self._storage = storage
    
    def save_document(self, doc_name: str, content: bytes) -> str:
        """Save document to cloud storage"""
        url = self._storage.upload(f"documents/{doc_name}", content)
        print(f"Document saved at: {url}")
        return url
    
    def get_document(self, doc_name: str) -> bytes:
        """Retrieve document from cloud storage"""
        return self._storage.download(f"documents/{doc_name}")


# Configuration - easy to switch providers!
def create_document_service_with_aws() -> DocumentService:
    s3 = S3Client()
    storage = S3StorageAdapter(s3, "my-bucket")
    return DocumentService(storage)


def create_document_service_with_gcs() -> DocumentService:
    gcs = GCSClient()
    storage = GCSStorageAdapter(gcs, "my-bucket")
    return DocumentService(storage)


# Usage
service = create_document_service_with_aws()
service.save_document("report.pdf", b"PDF content")

# Easy to switch to GCS without changing DocumentService!
service_gcs = create_document_service_with_gcs()
service_gcs.save_document("report.pdf", b"PDF content")
```

**Pitfalls:** Keep adapters limited to interface translation — no business logic; extract shared logic instead of duplicating it across multiple adapters.

---

## Decorator Pattern

### Real-World Example: HTTP Request/Response Decorators

```python
from typing import Protocol, Dict, Any
from datetime import datetime
import json
import gzip


# Component interface
class HTTPHandler(Protocol):
    """Interface for handling HTTP requests"""
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        ...


# Concrete component
class BaseHTTPHandler:
    """Basic HTTP request handler"""
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        # Process request and return response
        return {
            "status": 200,
            "body": {"message": "Success", "data": request.get("body")},
            "headers": {}
        }


# Base decorator
class HTTPHandlerDecorator:
    """Base decorator for HTTP handlers"""
    
    def __init__(self, handler: HTTPHandler):
        self._handler = handler
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        return self._handler.handle(request)


# Concrete decorators
class LoggingDecorator(HTTPHandlerDecorator):
    """Adds logging to HTTP requests"""
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        print(f"[{datetime.now()}] Request: {request.get('method')} {request.get('path')}")
        
        response = self._handler.handle(request)
        
        print(f"[{datetime.now()}] Response: {response.get('status')}")
        return response


class AuthenticationDecorator(HTTPHandlerDecorator):
    """Adds authentication check"""
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        auth_token = request.get("headers", {}).get("Authorization")
        
        if not auth_token or not self._is_valid_token(auth_token):
            return {
                "status": 401,
                "body": {"error": "Unauthorized"},
                "headers": {}
            }
        
        # Token valid, proceed with request
        return self._handler.handle(request)
    
    def _is_valid_token(self, token: str) -> bool:
        # Validate token logic
        return token.startswith("Bearer ")


class CachingDecorator(HTTPHandlerDecorator):
    """Adds response caching"""
    
    def __init__(self, handler: HTTPHandler):
        super().__init__(handler)
        self._cache: Dict[str, Any] = {}
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        # Only cache GET requests
        if request.get("method") != "GET":
            return self._handler.handle(request)
        
        cache_key = f"{request.get('path')}?{request.get('query', '')}"
        
        if cache_key in self._cache:
            print(f"Cache hit: {cache_key}")
            return self._cache[cache_key]
        
        response = self._handler.handle(request)
        self._cache[cache_key] = response
        print(f"Cache miss: {cache_key}")
        return response


class CompressionDecorator(HTTPHandlerDecorator):
    """Adds response compression"""
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        response = self._handler.handle(request)
        
        # Check if client accepts gzip
        accept_encoding = request.get("headers", {}).get("Accept-Encoding", "")
        
        if "gzip" in accept_encoding and response.get("status") == 200:
            body = json.dumps(response.get("body", {})).encode()
            compressed_body = gzip.compress(body)
            
            response["body"] = compressed_body
            response["headers"]["Content-Encoding"] = "gzip"
            print(f"Compressed response: {len(body)} -> {len(compressed_body)} bytes")
        
        return response


class RateLimitDecorator(HTTPHandlerDecorator):
    """Adds rate limiting"""
    
    def __init__(self, handler: HTTPHandler, max_requests: int = 100):
        super().__init__(handler)
        self._max_requests = max_requests
        self._request_counts: Dict[str, int] = {}
    
    def handle(self, request: Dict[str, Any]) -> Dict[str, Any]:
        client_ip = request.get("client_ip", "unknown")
        
        # Check rate limit
        current_count = self._request_counts.get(client_ip, 0)
        if current_count >= self._max_requests:
            return {
                "status": 429,
                "body": {"error": "Too many requests"},
                "headers": {"Retry-After": "3600"}
            }
        
        self._request_counts[client_ip] = current_count + 1
        return self._handler.handle(request)


# Build handler pipeline with multiple decorators
def create_production_handler() -> HTTPHandler:
    """Create handler with all production features"""
    handler = BaseHTTPHandler()
    handler = AuthenticationDecorator(handler)
    handler = RateLimitDecorator(handler, max_requests=1000)
    handler = CachingDecorator(handler)
    handler = CompressionDecorator(handler)
    handler = LoggingDecorator(handler)
    return handler


def create_development_handler() -> HTTPHandler:
    """Create handler with only logging for development"""
    handler = BaseHTTPHandler()
    handler = LoggingDecorator(handler)
    return handler


# Usage
prod_handler = create_production_handler()
request = {
    "method": "GET",
    "path": "/api/users",
    "headers": {"Authorization": "Bearer token123", "Accept-Encoding": "gzip"},
    "client_ip": "192.168.1.1"
}

response = prod_handler.handle(request)
print(f"Response: {response}")
```

**Pitfalls:** Decorators should only enhance, never modify core logic; avoid making decorators order-dependent; too many stacked layers hurts performance and readability.

---

## Facade Pattern

### Real-World Example: E-commerce Order Facade

```python
from datetime import datetime
from typing import Dict, List, Any
from dataclasses import dataclass


# Complex subsystem components
@dataclass
class Product:
    product_id: str
    name: str
    price: float
    stock: int


class InventorySystem:
    """Manages product inventory"""
    
    def __init__(self):
        self._products = {
            "P001": Product("P001", "Laptop", 999.99, 10),
            "P002": Product("P002", "Mouse", 29.99, 50)
        }
    
    def check_availability(self, product_id: str, quantity: int) -> bool:
        product = self._products.get(product_id)
        return product is not None and product.stock >= quantity
    
    def reserve_product(self, product_id: str, quantity: int) -> bool:
        if self.check_availability(product_id, quantity):
            self._products[product_id].stock -= quantity
            print(f"Reserved {quantity} units of {product_id}")
            return True
        return False
    
    def get_product(self, product_id: str) -> Product:
        return self._products.get(product_id)


class PaymentGateway:
    """Handles payment processing"""
    
    def authorize_payment(self, amount: float, payment_method: str) -> str:
        print(f"Authorizing payment of ${amount} via {payment_method}")
        return f"AUTH-{datetime.now().timestamp()}"
    
    def capture_payment(self, authorization_id: str) -> bool:
        print(f"Capturing payment {authorization_id}")
        return True
    
    def refund_payment(self, authorization_id: str) -> bool:
        print(f"Refunding payment {authorization_id}")
        return True


class ShippingService:
    """Manages shipping and logistics"""
    
    def calculate_shipping(self, address: Dict[str, str], weight: float) -> float:
        # Calculate shipping cost based on address and weight
        return 15.99 if weight > 5 else 9.99
    
    def create_shipment(self, order_id: str, address: Dict[str, str]) -> str:
        print(f"Creating shipment for order {order_id}")
        return f"SHIP-{datetime.now().timestamp()}"


class NotificationService:
    """Sends notifications to customers"""
    
    def send_order_confirmation(self, email: str, order_id: str):
        print(f"Sending order confirmation to {email} for order {order_id}")
    
    def send_shipping_notification(self, email: str, tracking_number: str):
        print(f"Sending shipping notification to {email}, tracking: {tracking_number}")


class OrderDatabase:
    """Persists order data"""
    
    def save_order(self, order_data: Dict[str, Any]) -> str:
        order_id = f"ORD-{datetime.now().timestamp()}"
        print(f"Saving order {order_id} to database")
        return order_id


# Facade - simplifies complex order processing
class OrderProcessingFacade:
    """
    Simplified interface for order processing.
    Coordinates multiple subsystems to complete an order.
    """
    
    def __init__(
        self,
        inventory: InventorySystem,
        payment: PaymentGateway,
        shipping: ShippingService,
        notifications: NotificationService,
        database: OrderDatabase
    ):
        self._inventory = inventory
        self._payment = payment
        self._shipping = shipping
        self._notifications = notifications
        self._database = database
    
    def place_order(
        self,
        customer_email: str,
        items: List[Dict[str, Any]],  # [{"product_id": "P001", "quantity": 1}, ...]
        shipping_address: Dict[str, str],
        payment_method: str
    ) -> Dict[str, Any]:
        """
        Place an order - handles ALL the complexity!
        
        This ONE method coordinates:
        - Inventory check and reservation
        - Payment authorization and capture
        - Shipping calculation and creation
        - Order persistence
        - Customer notifications
        """
        print("=== Starting order processing ===")
        
        # Step 1: Validate inventory
        total_amount = 0.0
        for item in items:
            product_id = item["product_id"]
            quantity = item["quantity"]
            
            if not self._inventory.check_availability(product_id, quantity):
                return {"success": False, "error": f"Product {product_id} not available"}
            
            product = self._inventory.get_product(product_id)
            total_amount += product.price * quantity
        
        # Step 2: Calculate shipping
        total_weight = sum(item["quantity"] * 2.0 for item in items)  # Assume 2kg per item
        shipping_cost = self._shipping.calculate_shipping(shipping_address, total_weight)
        total_amount += shipping_cost
        
        # Step 3: Authorize payment
        auth_id = self._payment.authorize_payment(total_amount, payment_method)
        if not auth_id:
            return {"success": False, "error": "Payment authorization failed"}
        
        # Step 4: Reserve inventory
        for item in items:
            if not self._inventory.reserve_product(item["product_id"], item["quantity"]):
                # Rollback payment
                self._payment.refund_payment(auth_id)
                return {"success": False, "error": "Failed to reserve inventory"}
        
        # Step 5: Capture payment
        if not self._payment.capture_payment(auth_id):
            return {"success": False, "error": "Payment capture failed"}
        
        # Step 6: Save order
        order_data = {
            "customer_email": customer_email,
            "items": items,
            "total_amount": total_amount,
            "shipping_address": shipping_address
        }
        order_id = self._database.save_order(order_data)
        
        # Step 7: Create shipment
        tracking_number = self._shipping.create_shipment(order_id, shipping_address)
        
        # Step 8: Send notifications
        self._notifications.send_order_confirmation(customer_email, order_id)
        self._notifications.send_shipping_notification(customer_email, tracking_number)
        
        print("=== Order processing completed ===")
        
        return {
            "success": True,
            "order_id": order_id,
            "tracking_number": tracking_number,
            "total_amount": total_amount
        }


# Usage - client code is extremely simple!
def create_order_system():
    """Factory to wire up all subsystems"""
    inventory = InventorySystem()
    payment = PaymentGateway()
    shipping = ShippingService()
    notifications = NotificationService()
    database = OrderDatabase()
    
    return OrderProcessingFacade(inventory, payment, shipping, notifications, database)


# Client code
order_system = create_order_system()

# Place order with just one method call!
result = order_system.place_order(
    customer_email="customer@example.com",
    items=[
        {"product_id": "P001", "quantity": 1},
        {"product_id": "P002", "quantity": 2}
    ],
    shipping_address={
        "street": "123 Main St",
        "city": "New York",
        "state": "NY",
        "zip": "10001"
    },
    payment_method="credit_card"
)

print(f"\nOrder result: {result}")
```

**Pitfalls:** A facade should coordinate, not contain business logic; avoid a god-object facade — split into multiple facades if it grows too many responsibilities.

---

## Proxy Pattern

### Real-World Example: Caching Proxy

```python
from typing import Dict, Any, Optional
from datetime import datetime, timedelta
import hashlib


# Expensive external service
class WeatherAPIService:
    """External weather API - costs money and is slow"""
    
    def get_weather(self, city: str) -> Dict[str, Any]:
        print(f"💰 Calling expensive Weather API for {city}...")
        import time
        time.sleep(1)  # Simulate network delay
        
        # Simulate API response
        return {
            "city": city,
            "temperature": 72,
            "condition": "Sunny",
            "timestamp": datetime.now().isoformat()
        }


# Caching proxy
class CachedWeatherService:
    """
    Caching Proxy - reduces API calls by caching results
    """
    
    def __init__(self, api_service: WeatherAPIService, cache_duration_minutes: int = 10):
        self._api_service = api_service
        self._cache: Dict[str, Dict[str, Any]] = {}
        self._cache_duration = timedelta(minutes=cache_duration_minutes)
        self._cache_timestamps: Dict[str, datetime] = {}
    
    def get_weather(self, city: str) -> Dict[str, Any]:
        """Get weather with caching"""
        cache_key = self._get_cache_key(city)
        
        # Check if cached and not expired
        if self._is_cached(cache_key):
            print(f"✅ Cache hit for {city} - no API call needed!")
            return self._cache[cache_key]
        
        # Not cached or expired - call real API
        print(f"❌ Cache miss for {city} - calling API...")
        result = self._api_service.get_weather(city)
        
        # Cache the result
        self._cache[cache_key] = result
        self._cache_timestamps[cache_key] = datetime.now()
        
        return result
    
    def _get_cache_key(self, city: str) -> str:
        """Generate cache key from city name"""
        return hashlib.md5(city.lower().encode()).hexdigest()
    
    def _is_cached(self, cache_key: str) -> bool:
        """Check if result is cached and not expired"""
        if cache_key not in self._cache:
            return False
        
        cached_time = self._cache_timestamps[cache_key]
        age = datetime.now() - cached_time
        
        if age > self._cache_duration:
            print(f"⏰ Cache expired (age: {age})")
            return False
        
        return True
    
    def clear_cache(self):
        """Clear all cached results"""
        self._cache.clear()
        self._cache_timestamps.clear()
        print("🧹 Cache cleared")


# Usage comparison
print("=== WITHOUT CACHING ===")
api = WeatherAPIService()
print("Call 1:")
api.get_weather("New York")
print("\nCall 2 (same city):")
api.get_weather("New York")  # API called again - expensive!
print("\nCall 3 (same city):")
api.get_weather("New York")  # API called again - expensive!

print("\n" + "="*50)
print("=== WITH CACHING PROXY ===")
cached_api = CachedWeatherService(WeatherAPIService(), cache_duration_minutes=10)
print("Call 1:")
cached_api.get_weather("New York")  # API called
print("\nCall 2 (same city):")
cached_api.get_weather("New York")  # Cached - instant!
print("\nCall 3 (same city):")
cached_api.get_weather("New York")  # Cached - instant!
print("\nCall 4 (different city):")
cached_api.get_weather("Los Angeles")  # API called for new city
```

**Pitfalls:** A proxy's interface must match the real object exactly (no breaking substitution); watch for memory leaks from cached objects that are never released.

---

## Composite Pattern

### Real-World Example: UI Component Hierarchy

```python
from abc import ABC, abstractmethod
from typing import List


# Component interface
class UIComponent(ABC):
    """Base interface for UI components"""
    
    def __init__(self, name: str):
        self.name = name
    
    @abstractmethod
    def render(self, indent: int = 0) -> str:
        """Render component as HTML"""
        pass
    
    @abstractmethod
    def get_component_count(self) -> int:
        """Count total components"""
        pass
    
    def add(self, component: 'UIComponent') -> None:
        raise NotImplementedError("Leaf components can't have children")
    
    def remove(self, component: 'UIComponent') -> None:
        raise NotImplementedError("Leaf components can't have children")


# Leaf components
class Button(UIComponent):
    """Leaf - Button component"""
    
    def __init__(self, name: str, text: str):
        super().__init__(name)
        self.text = text
    
    def render(self, indent: int = 0) -> str:
        spaces = "  " * indent
        return f'{spaces}<button id="{self.name}">{self.text}</button>'
    
    def get_component_count(self) -> int:
        return 1


class TextInput(UIComponent):
    """Leaf - Text input component"""
    
    def __init__(self, name: str, placeholder: str):
        super().__init__(name)
        self.placeholder = placeholder
    
    def render(self, indent: int = 0) -> str:
        spaces = "  " * indent
        return f'{spaces}<input type="text" id="{self.name}" placeholder="{self.placeholder}" />'
    
    def get_component_count(self) -> int:
        return 1


class Label(UIComponent):
    """Leaf - Label component"""
    
    def __init__(self, name: str, text: str):
        super().__init__(name)
        self.text = text
    
    def render(self, indent: int = 0) -> str:
        spaces = "  " * indent
        return f'{spaces}<label id="{self.name}">{self.text}</label>'
    
    def get_component_count(self) -> int:
        return 1


# Composite components
class Panel(UIComponent):
    """Composite - Container for other components"""
    
    def __init__(self, name: str):
        super().__init__(name)
        self._children: List[UIComponent] = []
    
    def add(self, component: UIComponent) -> None:
        self._children.append(component)
    
    def remove(self, component: UIComponent) -> None:
        self._children.remove(component)
    
    def render(self, indent: int = 0) -> str:
        spaces = "  " * indent
        html = f'{spaces}<div class="panel" id="{self.name}">\n'
        
        for child in self._children:
            html += child.render(indent + 1) + "\n"
        
        html += f'{spaces}</div>'
        return html
    
    def get_component_count(self) -> int:
        return 1 + sum(child.get_component_count() for child in self._children)


class Form(UIComponent):
    """Composite - Form container"""
    
    def __init__(self, name: str, action: str):
        super().__init__(name)
        self.action = action
        self._children: List[UIComponent] = []
    
    def add(self, component: UIComponent) -> None:
        self._children.append(component)
    
    def remove(self, component: UIComponent) -> None:
        self._children.remove(component)
    
    def render(self, indent: int = 0) -> str:
        spaces = "  " * indent
        html = f'{spaces}<form id="{self.name}" action="{self.action}">\n'
        
        for child in self._children:
            html += child.render(indent + 1) + "\n"
        
        html += f'{spaces}</form>'
        return html
    
    def get_component_count(self) -> int:
        return 1 + sum(child.get_component_count() for child in self._children)


# Build complex UI hierarchy
page = Panel("main-container")

# Login form
login_form = Form("login-form", "/login")
login_form.add(Label("username-label", "Username:"))
login_form.add(TextInput("username", "Enter username"))
login_form.add(Label("password-label", "Password:"))
login_form.add(TextInput("password", "Enter password"))
login_form.add(Button("submit", "Login"))

page.add(login_form)

# Side panel
side_panel = Panel("sidebar")
side_panel.add(Label("welcome", "Welcome!"))
side_panel.add(Button("help", "Help"))
side_panel.add(Button("settings", "Settings"))

page.add(side_panel)

# Render entire UI hierarchy with one call!
print("=== RENDERED HTML ===")
print(page.render())

print(f"\n=== STATS ===")
print(f"Total components: {page.get_component_count()}")

# Can render individual components too
print("\n=== JUST THE FORM ===")
print(login_form.render())
```

**Pitfalls:** Avoid operations that only make sense for some nodes (breaks the uniform interface); don't force Composite onto non-hierarchical data.

---

## Applying Structural Patterns

### Combining Patterns

Structural patterns often work together. Here's a real-world example combining multiple patterns:

```python
from abc import ABC, abstractmethod
from typing import Dict, Any, List, Optional
from datetime import datetime


# === ADAPTER: External weather API ===
class OpenWeatherMapAPI:
    """Third-party weather API with incompatible interface"""
    
    def fetch_current_weather(self, city_name: str, api_key: str) -> Dict:
        return {
            "main": {"temp": 72.5, "humidity": 65},
            "weather": [{"description": "partly cloudy"}]
        }


class WeatherDataProvider(ABC):
    """Target interface our app expects"""
    
    @abstractmethod
    def get_weather(self, location: str) -> Dict[str, Any]:
        pass


class OpenWeatherAdapter(WeatherDataProvider):
    """ADAPTER: Adapts OpenWeatherMap API to our interface"""
    
    def __init__(self, api: OpenWeatherMapAPI, api_key: str):
        self._api = api
        self._api_key = api_key
    
    def get_weather(self, location: str) -> Dict[str, Any]:
        # Adapt external format to our format
        external_data = self._api.fetch_current_weather(location, self._api_key)
        return {
            "location": location,
            "temperature": external_data["main"]["temp"],
            "humidity": external_data["main"]["humidity"],
            "description": external_data["weather"][0]["description"]
        }


# === PROXY: Caching and access control ===
class CachedWeatherProvider(WeatherDataProvider):
    """PROXY: Adds caching to weather provider"""
    
    def __init__(self, provider: WeatherDataProvider, cache_duration_seconds: int = 300):
        self._provider = provider
        self._cache: Dict[str, Dict[str, Any]] = {}
        self._timestamps: Dict[str, datetime] = {}
        self._cache_duration = cache_duration_seconds
    
    def get_weather(self, location: str) -> Dict[str, Any]:
        # Check cache
        if self._is_cached(location):
            print(f"✅ Cache hit for {location}")
            return self._cache[location]
        
        # Fetch from real provider
        print(f"❌ Cache miss for {location}")
        data = self._provider.get_weather(location)
        
        # Cache result
        self._cache[location] = data
        self._timestamps[location] = datetime.now()
        
        return data
    
    def _is_cached(self, location: str) -> bool:
        if location not in self._cache:
            return False
        age = (datetime.now() - self._timestamps[location]).total_seconds()
        return age < self._cache_duration


# === DECORATOR: Add features to weather data ===
class WeatherDataDecorator(WeatherDataProvider):
    """Base decorator for weather data"""
    
    def __init__(self, provider: WeatherDataProvider):
        self._provider = provider
    
    def get_weather(self, location: str) -> Dict[str, Any]:
        return self._provider.get_weather(location)


class TemperatureUnitDecorator(WeatherDataDecorator):
    """DECORATOR: Converts temperature units"""
    
    def __init__(self, provider: WeatherDataProvider, to_celsius: bool = False):
        super().__init__(provider)
        self._to_celsius = to_celsius
    
    def get_weather(self, location: str) -> Dict[str, Any]:
        data = self._provider.get_weather(location)
        
        if self._to_celsius:
            # Convert Fahrenheit to Celsius
            data["temperature"] = (data["temperature"] - 32) * 5/9
            data["unit"] = "°C"
        else:
            data["unit"] = "°F"
        
        return data


class WeatherAlertsDecorator(WeatherDataDecorator):
    """DECORATOR: Adds weather alerts"""
    
    def get_weather(self, location: str) -> Dict[str, Any]:
        data = self._provider.get_weather(location)
        
        # Add alerts based on conditions
        alerts = []
        if data["temperature"] > 95:
            alerts.append("⚠️  Heat warning")
        if data["temperature"] < 32:
            alerts.append("❄️  Freeze warning")
        if data["humidity"] > 80:
            alerts.append("💧 High humidity")
        
        data["alerts"] = alerts
        return data


# === FACADE: Simplify weather system usage ===
class WeatherServiceFacade:
    """
    FACADE: Provides simple interface to complex weather system
    Coordinates multiple patterns working together
    """
    
    def __init__(self):
        # Build the pipeline: External API -> Adapter -> Proxy -> Decorators
        
        # 1. External API (Adaptee)
        external_api = OpenWeatherMapAPI()
        
        # 2. Adapter (adapt external API to our interface)
        adapter = OpenWeatherAdapter(external_api, api_key="demo-key")
        
        # 3. Proxy (add caching)
        cached_provider = CachedWeatherProvider(adapter, cache_duration_seconds=300)
        
        # 4. Decorators (add features)
        with_units = TemperatureUnitDecorator(cached_provider, to_celsius=False)
        with_alerts = WeatherAlertsDecorator(with_units)
        
        self._provider = with_alerts
    
    def get_current_weather(self, city: str) -> Dict[str, Any]:
        """Simple method - hides all pattern complexity!"""
        return self._provider.get_weather(city)
    
    def get_formatted_weather(self, city: str) -> str:
        """Get human-readable weather report"""
        data = self.get_current_weather(city)
        
        report = f"Weather in {data['location']}:\n"
        report += f"  Temperature: {data['temperature']:.1f}{data['unit']}\n"
        report += f"  Humidity: {data['humidity']}%\n"
        report += f"  Conditions: {data['description']}\n"
        
        if data.get('alerts'):
            report += f"  Alerts: {', '.join(data['alerts'])}\n"
        
        return report


# === COMPOSITE: Multiple location weather tracker ===
class WeatherDisplay(ABC):
    """Component interface for weather displays"""
    
    @abstractmethod
    def show(self) -> str:
        pass


class SingleLocationDisplay(WeatherDisplay):
    """COMPOSITE: Leaf - displays weather for one location"""
    
    def __init__(self, weather_service: WeatherServiceFacade, location: str):
        self._service = weather_service
        self._location = location
    
    def show(self) -> str:
        return self._service.get_formatted_weather(self._location)


class WeatherDashboard(WeatherDisplay):
    """COMPOSITE: Composite - displays multiple weather items"""
    
    def __init__(self, title: str):
        self._title = title
        self._displays: List[WeatherDisplay] = []
    
    def add(self, display: WeatherDisplay):
        self._displays.append(display)
    
    def show(self) -> str:
        output = f"\n{'='*50}\n{self._title}\n{'='*50}\n"
        for display in self._displays:
            output += display.show() + "\n"
        return output


# === USAGE: All patterns working together! ===
def main():
    # Create weather service (uses Facade, Adapter, Proxy, Decorator)
    weather_service = WeatherServiceFacade()
    
    # Create dashboard (uses Composite)
    dashboard = WeatherDashboard("My Weather Dashboard")
    
    # Add multiple locations
    dashboard.add(SingleLocationDisplay(weather_service, "New York"))
    dashboard.add(SingleLocationDisplay(weather_service, "Los Angeles"))
    dashboard.add(SingleLocationDisplay(weather_service, "Chicago"))
    
    # Display everything
    print(dashboard.show())
    
    # Request again - should use cache (Proxy pattern)
    print("\n=== Second request (cached) ===")
    print(weather_service.get_formatted_weather("New York"))


if __name__ == "__main__":
    main()
```

### Pattern Interaction Benefits

**Combining Adapter + Proxy:**
- Adapt external interface AND add caching/security
- Example: Database adapters with connection pooling

**Combining Decorator + Facade:**
- Facade provides simple interface
- Decorators add optional features
- Example: HTTP middleware stack

**Combining Composite + Decorator:**
- Build hierarchies with enhanced components
- Example: UI components with themes/styling

**Combining Proxy + Decorator:**
- Proxy controls access
- Decorators add functionality
- Example: Lazy-loaded objects with logging

---

*For pattern definitions, detection heuristics, and language-specific tips, see [SKILL.md](../SKILL.md). For concise WRONG/CORRECT snippets, see [python-examples.md](./python-examples.md).*
