# Structural Patterns — C# Examples

Idiomatic C# implementations for each structural pattern.

## Adapter Pattern

**WRONG (incompatible interfaces):**
```csharp
// Third-party library with different interface
public class LegacyPaymentGateway
{
    public bool MakePayment(string accountNumber, int amountInCents)
    {
        Console.WriteLine($"Processing {amountInCents} cents from {accountNumber}");
        return true;
    }
}

public interface IPaymentProcessor
{
    bool Process(decimal amount, string paymentMethod);
}

// PROBLEM: LegacyPaymentGateway doesn't implement IPaymentProcessor!
```

**CORRECT:**
```csharp
public interface IPaymentProcessor
{
    bool Process(decimal amount, string paymentMethod);
    string CheckStatus(string transactionId);
}

public class LegacyPaymentGateway
{
    public bool MakePayment(string accountNumber, int amountInCents)
    {
        Console.WriteLine($"Processing {amountInCents} cents from {accountNumber}");
        return true;
    }

    public string GetTransactionStatus(int transactionId) => "SUCCESS";
}

public sealed class PaymentGatewayAdapter : IPaymentProcessor
{
    private readonly LegacyPaymentGateway _legacyGateway;

    public PaymentGatewayAdapter(LegacyPaymentGateway legacyGateway) => _legacyGateway = legacyGateway;

    public bool Process(decimal amount, string paymentMethod)
    {
        var amountInCents = (int)(amount * 100);
        return _legacyGateway.MakePayment(paymentMethod, amountInCents);
    }

    public string CheckStatus(string transactionId) =>
        _legacyGateway.GetTransactionStatus(int.Parse(transactionId));
}

// Usage - legacy code works seamlessly through IPaymentProcessor
IPaymentProcessor processor = new PaymentGatewayAdapter(new LegacyPaymentGateway());
processor.Process(99.99m, "account:12345");
```

**Benefits:** Legacy code works with new interface, client unchanged, easy to swap implementations.

---

## Decorator Pattern

**WRONG (class explosion):**
```csharp
public class Coffee { public virtual double Cost() => 2.0; }
public class CoffeeWithMilk : Coffee { public override double Cost() => base.Cost() + 0.5; }
public class CoffeeWithMilkAndSugar : CoffeeWithMilk { /* ... */ }
// N features = 2^N classes!
```

**CORRECT:**
```csharp
public interface IBeverage
{
    double Cost();
    string Description();
}

public sealed class SimpleCoffee : IBeverage
{
    public double Cost() => 2.0;
    public string Description() => "Simple coffee";
}

public abstract class BeverageDecorator : IBeverage
{
    protected readonly IBeverage Beverage;
    protected BeverageDecorator(IBeverage beverage) => Beverage = beverage;

    public virtual double Cost() => Beverage.Cost();
    public virtual string Description() => Beverage.Description();
}

public sealed class MilkDecorator : BeverageDecorator
{
    public MilkDecorator(IBeverage beverage) : base(beverage) { }
    public override double Cost() => Beverage.Cost() + 0.5;
    public override string Description() => Beverage.Description() + ", milk";
}

public sealed class SugarDecorator : BeverageDecorator
{
    public SugarDecorator(IBeverage beverage) : base(beverage) { }
    public override double Cost() => Beverage.Cost() + 0.2;
    public override string Description() => Beverage.Description() + ", sugar";
}

// Usage - flexible composition!
IBeverage fancyCoffee = new SugarDecorator(new MilkDecorator(new SimpleCoffee()));
Console.WriteLine($"{fancyCoffee.Description()}: ${fancyCoffee.Cost()}");
```

**Delegate-based middleware** (lightweight alternative for cross-cutting concerns):
```csharp
public delegate void Handler(HttpContext context);

public static Handler WithLogging(Handler next) => context =>
{
    var sw = Stopwatch.StartNew();
    next(context);
    Console.WriteLine($"{context.Request.Path} took {sw.ElapsedMilliseconds}ms");
};
```

**Benefits:** No class explosion, add/remove features at runtime, composable.

---

## Facade Pattern

**CORRECT:**
```csharp
public sealed class OrderFacade
{
    private readonly InventorySystem _inventory = new();
    private readonly PaymentGateway _payment = new();
    private readonly ShippingService _shipping = new();
    private readonly NotificationService _notification = new();

    // One method handles the entire workflow
    public OrderResult PlaceOrder(Order order)
    {
        try
        {
            if (!_inventory.CheckStock(order.ProductId))
                return OrderResult.Failure("Out of stock");

            _inventory.ReserveStock(order.ProductId, order.Quantity);

            if (!ProcessPayment(order))
            {
                _inventory.ReleaseStock(order.ProductId, order.Quantity);
                return OrderResult.Failure("Payment failed");
            }

            var tracking = ArrangeShipping(order);
            _notification.SendEmail(order.CustomerEmail, $"Order confirmed. Tracking: {tracking}");
            return OrderResult.Success(tracking);
        }
        catch (Exception ex)
        {
            _inventory.ReleaseStock(order.ProductId, order.Quantity);
            return OrderResult.Failure(ex.Message);
        }
    }

    private bool ProcessPayment(Order order)
    {
        _payment.Authorize(order.PaymentMethod);
        return _payment.Capture(order.TotalAmount).Success;
    }

    private string ArrangeShipping(Order order)
    {
        _shipping.CalculateCost(order.ShippingAddress);
        var label = _shipping.GenerateLabel(order);
        _shipping.SchedulePickup(label);
        return label.TrackingNumber;
    }
}

// Client code - simple!
var facade = new OrderFacade();
var result = facade.PlaceOrder(order);
```

**Benefits:** Simplified client code, encapsulated complexity, subsystems still accessible directly if needed.

---

## Proxy Pattern

**Lazy Loading Proxy** (using `Lazy<T>`):
```csharp
public sealed class ExpensiveObject
{
    public ExpensiveObject()
    {
        Console.WriteLine("Creating expensive object... (slow)");
    }

    public string Process() => "Processing: expensive data";
}

public sealed class LazyProxy
{
    private readonly Lazy<ExpensiveObject> _realObject = new(() => new ExpensiveObject());

    public string Process() => _realObject.Value.Process();
}
```

**Protection Proxy:**
```csharp
public interface IDocument
{
    string Read();
    void Write(string content);
}

public sealed class RealDocument : IDocument
{
    private string _content = string.Empty;
    public string Read() => _content;
    public void Write(string content) => _content = content;
}

public sealed class ProtectionProxy : IDocument
{
    private readonly RealDocument _document;
    private readonly string _userRole;

    public ProtectionProxy(RealDocument document, string userRole)
    {
        _document = document;
        _userRole = userRole;
    }

    public string Read() => _document.Read(); // Everyone can read

    public void Write(string content)
    {
        if (_userRole != "admin")
            throw new UnauthorizedAccessException("Only admins can write");
        _document.Write(content);
    }
}
```

**Caching Proxy:**
```csharp
public sealed class CachingProxy
{
    private readonly IDataService _realService;
    private readonly Dictionary<string, string> _cache = new();

    public CachingProxy(IDataService realService) => _realService = realService;

    public string FetchData(string key)
    {
        if (_cache.TryGetValue(key, out var cached))
            return cached;

        var data = _realService.FetchData(key);
        _cache[key] = data;
        return data;
    }
}
```

**Benefits:** Same interface as real object, transparent lazy loading/access control/caching.

---

## Composite Pattern

**CORRECT (uniform treatment via interface):**
```csharp
public interface IFileSystemComponent
{
    int GetSize();
    void Display(int indent = 0);
}

public sealed class FileItem : IFileSystemComponent
{
    private readonly string _name;
    private readonly int _size;

    public FileItem(string name, int size) => (_name, _size) = (name, size);

    public int GetSize() => _size;

    public void Display(int indent = 0) =>
        Console.WriteLine(new string(' ', indent * 2) + $"📄 {_name} ({_size} bytes)");
}

public sealed class Directory : IFileSystemComponent
{
    private readonly string _name;
    private readonly List<IFileSystemComponent> _children = new();

    public Directory(string name) => _name = name;

    public void Add(IFileSystemComponent component) => _children.Add(component);

    public int GetSize() => _children.Sum(c => c.GetSize()); // recursive

    public void Display(int indent = 0)
    {
        Console.WriteLine(new string(' ', indent * 2) + $"📁 {_name}/");
        foreach (var child in _children)
            child.Display(indent + 1);
    }
}

// Usage - treat files and directories uniformly
var root = new Directory("root");
root.Add(new FileItem("readme.txt", 1024));
var src = new Directory("src");
src.Add(new FileItem("main.cs", 2048));
root.Add(src);
root.Display();
Console.WriteLine($"Total size: {root.GetSize()} bytes");
```

**Benefits:** Uniform interface for leaf and composite, recursive operations, easy to add new component types.

## C#-Specific Tips
- **`interface` + `sealed` classes** for Adapter/Decorator/Composite leaves — prevents unintended further subclassing.
- **`abstract class`** for the base Decorator when shared state/behavior is needed; `interface` when it's pure delegation.
- **`Lazy<T>`** gives thread-safe lazy initialization for free — ideal for lazy-loading Proxies.
- **Delegates (`Action<T>`/`Func<T>`)** are a lightweight alternative to class-based Decorator for simple middleware-style wrapping.
- **LINQ (`Sum`, `Select`)** simplifies recursive Composite operations.
