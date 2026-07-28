# Structural Patterns — Java Examples

Idiomatic Java implementations for each structural pattern.

## Adapter Pattern

**WRONG (incompatible interfaces):**
```java
// Third-party library with different interface
public class LegacyPaymentGateway {
    public boolean makePayment(String accountNumber, int amountInCents) {
        System.out.println("Processing " + amountInCents + " cents from " + accountNumber);
        return true;
    }
}

public interface PaymentProcessor {
    boolean process(double amount, String paymentMethod);
}

// PROBLEM: LegacyPaymentGateway doesn't implement PaymentProcessor!
```

**CORRECT:**
```java
public interface PaymentProcessor {
    boolean process(double amount, String paymentMethod);
    String checkStatus(String transactionId);
}

public class LegacyPaymentGateway {
    public boolean makePayment(String accountNumber, int amountInCents) {
        System.out.println("Processing " + amountInCents + " cents from " + accountNumber);
        return true;
    }

    public String getTransactionStatus(int transactionId) { return "SUCCESS"; }
}

public class PaymentGatewayAdapter implements PaymentProcessor {
    private final LegacyPaymentGateway legacyGateway;

    public PaymentGatewayAdapter(LegacyPaymentGateway legacyGateway) {
        this.legacyGateway = legacyGateway;
    }

    public boolean process(double amount, String paymentMethod) {
        int amountInCents = (int) (amount * 100);
        return legacyGateway.makePayment(paymentMethod, amountInCents);
    }

    public String checkStatus(String transactionId) {
        return legacyGateway.getTransactionStatus(Integer.parseInt(transactionId));
    }
}

// Usage - legacy code works seamlessly through PaymentProcessor
PaymentProcessor processor = new PaymentGatewayAdapter(new LegacyPaymentGateway());
processor.process(99.99, "account:12345");
```

**Benefits:** Legacy code works with new interface, client unchanged, easy to swap implementations.

**Checklist:** Adapter only translates interfaces (no business logic) · Uses composition to hold adaptee · Maintains same interface as target.

---

## Decorator Pattern

**WRONG (class explosion):**
```java
public class Coffee { public double cost() { return 2.0; } }
public class CoffeeWithMilk extends Coffee {
    @Override public double cost() { return super.cost() + 0.5; }
}
public class CoffeeWithMilkAndSugar extends CoffeeWithMilk { /* ... */ }
// N features = 2^N classes!
```

**CORRECT:**
```java
public interface Beverage {
    double cost();
    String description();
}

public class SimpleCoffee implements Beverage {
    public double cost() { return 2.0; }
    public String description() { return "Simple coffee"; }
}

public abstract class BeverageDecorator implements Beverage {
    protected final Beverage beverage;
    protected BeverageDecorator(Beverage beverage) { this.beverage = beverage; }

    public double cost() { return beverage.cost(); }
    public String description() { return beverage.description(); }
}

public class MilkDecorator extends BeverageDecorator {
    public MilkDecorator(Beverage beverage) { super(beverage); }
    @Override public double cost() { return beverage.cost() + 0.5; }
    @Override public String description() { return beverage.description() + ", milk"; }
}

public class SugarDecorator extends BeverageDecorator {
    public SugarDecorator(Beverage beverage) { super(beverage); }
    @Override public double cost() { return beverage.cost() + 0.2; }
    @Override public String description() { return beverage.description() + ", sugar"; }
}

// Usage - flexible composition!
Beverage fancyCoffee = new SugarDecorator(new MilkDecorator(new SimpleCoffee()));
System.out.println(fancyCoffee.description() + ": $" + fancyCoffee.cost());
```

**Functional-style middleware** (lightweight alternative for cross-cutting concerns):
```java
public interface Handler { void handle(HttpContext context); }

public static Handler withLogging(Handler next) {
    return context -> {
        long start = System.nanoTime();
        next.handle(context);
        long elapsedMs = (System.nanoTime() - start) / 1_000_000;
        System.out.println(context.path() + " took " + elapsedMs + "ms");
    };
}
```

**Benefits:** No class explosion, add/remove features at runtime, composable.

**Checklist:** Each decorator has single responsibility · Composable in any order · Uses composition over inheritance.

---

## Facade Pattern

**CORRECT:**
```java
public class OrderFacade {
    private final InventorySystem inventory = new InventorySystem();
    private final PaymentGateway payment = new PaymentGateway();
    private final ShippingService shipping = new ShippingService();
    private final NotificationService notification = new NotificationService();

    // One method handles the entire workflow
    public OrderResult placeOrder(Order order) {
        try {
            if (!inventory.checkStock(order.productId())) {
                return OrderResult.failure("Out of stock");
            }

            inventory.reserveStock(order.productId(), order.quantity());

            if (!processPayment(order)) {
                inventory.releaseStock(order.productId(), order.quantity());
                return OrderResult.failure("Payment failed");
            }

            String tracking = arrangeShipping(order);
            notification.sendEmail(order.customerEmail(), "Order confirmed. Tracking: " + tracking);
            return OrderResult.success(tracking);
        } catch (Exception e) {
            inventory.releaseStock(order.productId(), order.quantity());
            return OrderResult.failure(e.getMessage());
        }
    }

    private boolean processPayment(Order order) {
        payment.authorize(order.paymentMethod());
        return payment.capture(order.totalAmount()).success();
    }

    private String arrangeShipping(Order order) {
        shipping.calculateCost(order.shippingAddress());
        Label label = shipping.generateLabel(order);
        shipping.schedulePickup(label);
        return label.trackingNumber();
    }
}

// Client code - simple!
OrderFacade facade = new OrderFacade();
OrderResult result = facade.placeOrder(order);
```

**Benefits:** Simplified client code, encapsulated complexity, subsystems still accessible directly if needed.

**Checklist:** Provides simplified, workflow-oriented methods · Delegates to subsystem components · Doesn't prevent direct subsystem access.

---

## Proxy Pattern

**Lazy Loading Proxy:**
```java
public class ExpensiveObject {
    public ExpensiveObject() {
        System.out.println("Creating expensive object... (slow)");
    }

    public String process() { return "Processing: expensive data"; }
}

public class LazyProxy {
    private ExpensiveObject realObject;

    public String process() {
        if (realObject == null) {
            realObject = new ExpensiveObject();
        }
        return realObject.process();
    }
}
```

**Protection Proxy:**
```java
public interface Document {
    String read();
    void write(String content);
}

public class RealDocument implements Document {
    private String content = "";
    public String read() { return content; }
    public void write(String content) { this.content = content; }
}

public class ProtectionProxy implements Document {
    private final RealDocument document;
    private final String userRole;

    public ProtectionProxy(RealDocument document, String userRole) {
        this.document = document;
        this.userRole = userRole;
    }

    public String read() { return document.read(); } // Everyone can read

    public void write(String content) {
        if (!"admin".equals(userRole)) {
            throw new SecurityException("Only admins can write");
        }
        document.write(content);
    }
}
```

**Caching Proxy:**
```java
public class CachingProxy {
    private final DataService realService;
    private final Map<String, String> cache = new HashMap<>();

    public CachingProxy(DataService realService) { this.realService = realService; }

    public String fetchData(String key) {
        return cache.computeIfAbsent(key, realService::fetchData);
    }
}
```

**Benefits:** Same interface as real object, transparent lazy loading/access control/caching.

**Checklist:** Same interface as real object · Contains only access control logic · Clear purpose (lazy, protection, caching, etc.).

---

## Composite Pattern

**CORRECT (uniform treatment via interface):**
```java
public interface FileSystemComponent {
    long getSize();
    void display(int indent);
}

public class FileItem implements FileSystemComponent {
    private final String name;
    private final long size;

    public FileItem(String name, long size) {
        this.name = name;
        this.size = size;
    }

    public long getSize() { return size; }

    public void display(int indent) {
        System.out.println("  ".repeat(indent) + "\uD83D\uDCC4 " + name + " (" + size + " bytes)");
    }
}

public class Directory implements FileSystemComponent {
    private final String name;
    private final List<FileSystemComponent> children = new ArrayList<>();

    public Directory(String name) { this.name = name; }

    public void add(FileSystemComponent component) { children.add(component); }

    public long getSize() {
        return children.stream().mapToLong(FileSystemComponent::getSize).sum(); // recursive
    }

    public void display(int indent) {
        System.out.println("  ".repeat(indent) + "\uD83D\uDCC1 " + name + "/");
        for (FileSystemComponent child : children) {
            child.display(indent + 1);
        }
    }
}

// Usage - treat files and directories uniformly
Directory root = new Directory("root");
root.add(new FileItem("readme.txt", 1024));
Directory src = new Directory("src");
src.add(new FileItem("Main.java", 2048));
root.add(src);
root.display(0);
System.out.println("Total size: " + root.getSize() + " bytes");
```

**Benefits:** Uniform interface for leaf and composite, recursive operations, easy to add new component types.

**Checklist:** Uniform interface for leaf and composite · Recursive operations work correctly · Leaf and composite properly distinguished.

## Java-Specific Tips
- **`interface` + `final` classes** for Adapter/Decorator/Composite leaves — prevents unintended further subclassing.
- **`abstract class`** for the base Decorator when shared state/behavior is needed; plain `interface` when it's pure delegation.
- **`Map.computeIfAbsent`** simplifies Caching Proxy implementations to a single line.
- **Functional interfaces (`Function<T,R>`)** are a lightweight alternative to class-based Decorator for simple middleware-style wrapping.
- **Streams (`sum`, `map`)** simplify recursive Composite operations.

## References
- **Python**: [python-examples.md](./python-examples.md) · [structural-design-patterns.md](./structural-design-patterns.md)
- **C#**: [csharp-examples.md](./csharp-examples.md)
- **Java**: this file
