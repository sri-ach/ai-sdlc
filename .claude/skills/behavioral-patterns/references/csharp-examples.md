# Behavioral Patterns — C# Examples

C# supports classes, interfaces, abstract classes, and delegates directly — these patterns map closely to the classic GoF shape.

## Strategy Pattern

**WRONG:**
```csharp
public class PaymentProcessor
{
    public bool ProcessPayment(decimal amount, string method)
    {
        switch (method)
        {
            case "credit_card":
                Console.WriteLine($"Processing ${amount} via credit card");
                return true;
            case "paypal":
                Console.WriteLine($"Processing ${amount} via PayPal");
                return true;
            default:
                throw new ArgumentException($"Unknown payment method: {method}");
        }
    }
}
```

**CORRECT:**
```csharp
public interface IPaymentStrategy
{
    bool Process(decimal amount);
}

public class CreditCardStrategy : IPaymentStrategy
{
    private readonly string _cardNumber;
    public CreditCardStrategy(string cardNumber) => _cardNumber = cardNumber;
    public bool Process(decimal amount)
    {
        Console.WriteLine($"Processing ${amount} via credit card");
        return true;
    }
}

public class PayPalStrategy : IPaymentStrategy
{
    private readonly string _email;
    public PayPalStrategy(string email) => _email = email;
    public bool Process(decimal amount)
    {
        Console.WriteLine($"Processing ${amount} via PayPal ({_email})");
        return true;
    }
}

public class PaymentProcessor
{
    private IPaymentStrategy _strategy;
    public PaymentProcessor(IPaymentStrategy strategy) => _strategy = strategy;
    public void SetStrategy(IPaymentStrategy strategy) => _strategy = strategy;
    public bool ProcessPayment(decimal amount) => _strategy.Process(amount);
}

// Usage - switch strategies at runtime
var processor = new PaymentProcessor(new CreditCardStrategy("1234-5678"));
processor.ProcessPayment(100.0m);
processor.SetStrategy(new PayPalStrategy("user@example.com"));
processor.ProcessPayment(50.0m);
```

**Delegate-based strategies (lightweight, idiomatic for simple cases):**
```csharp
public class ProductCatalog
{
    private readonly List<Product> _products;
    public Func<List<Product>, List<Product>> SortStrategy { get; set; }

    public ProductCatalog(List<Product> products, Func<List<Product>, List<Product>> sortStrategy)
    {
        _products = products;
        SortStrategy = sortStrategy;
    }

    public List<Product> GetProducts() => SortStrategy(_products);
}

// Usage
var catalog = new ProductCatalog(products, p => p.OrderBy(x => x.Price).ToList());
```

---

## Observer Pattern

**WRONG (tight coupling):**
```csharp
public class StockMarket
{
    private readonly PriceDisplay _priceDisplay = new();
    private readonly ChartDisplay _chartDisplay = new();

    public void SetPrice(decimal price)
    {
        _priceDisplay.Update(price);
        _chartDisplay.Update(price); // Must edit this class for every new display
    }
}
```

**CORRECT (classic Observer, or use C# events):**
```csharp
public interface IObserver
{
    void Update(decimal price);
}

public class StockMarket
{
    private decimal _price;
    private readonly List<IObserver> _observers = new();

    public void Attach(IObserver observer) => _observers.Add(observer);
    public void Detach(IObserver observer) => _observers.Remove(observer);

    public decimal Price
    {
        get => _price;
        set
        {
            if (value != _price)
            {
                _price = value;
                foreach (var observer in _observers) observer.Update(_price);
            }
        }
    }
}

public class PriceDisplay : IObserver
{
    public void Update(decimal price) => Console.WriteLine($"[Price Display] Current price: ${price:F2}");
}

public class AlertSystem : IObserver
{
    private readonly decimal _threshold;
    public AlertSystem(decimal threshold) => _threshold = threshold;
    public void Update(decimal price)
    {
        if (price > _threshold) Console.WriteLine($"[Alert] Price ${price} exceeded threshold {_threshold}!");
    }
}

// Usage
var market = new StockMarket();
market.Attach(new PriceDisplay());
market.Attach(new AlertSystem(150.0m));
market.Price = 160.0m; // All observers notified
```

**Native C# events (idiomatic alternative to the classic Observer interface):**
```csharp
public class StockMarketEvents
{
    public event Action<decimal>? PriceChanged;

    private decimal _price;
    public decimal Price
    {
        get => _price;
        set { _price = value; PriceChanged?.Invoke(value); }
    }
}

// Usage
var market = new StockMarketEvents();
market.PriceChanged += price => Console.WriteLine($"Price: {price:F2}");
market.Price = 160.0m;
```

---

## Command Pattern

**WRONG:**
```csharp
public class TextEditor
{
    public string Text { get; private set; } = "";
    public void InsertText(string text) => Text += text; // Can't undo!
}
```

**CORRECT:**
```csharp
public interface ICommand
{
    void Execute();
    void Undo();
}

public class TextEditor
{
    public string Text { get; private set; } = "";
    public void InsertText(string text) => Text += text;
    public void DeleteText(int length) => Text = Text[..^length];
}

public class InsertTextCommand : ICommand
{
    private readonly TextEditor _editor;
    private readonly string _text;
    public InsertTextCommand(TextEditor editor, string text) { _editor = editor; _text = text; }
    public void Execute() => _editor.InsertText(_text);
    public void Undo() => _editor.DeleteText(_text.Length);
}

public class CommandManager
{
    private readonly List<ICommand> _history = new();
    private int _currentIndex = -1;

    public void Execute(ICommand command)
    {
        command.Execute();
        _history.RemoveRange(_currentIndex + 1, _history.Count - _currentIndex - 1);
        _history.Add(command);
        _currentIndex++;
    }

    public void Undo()
    {
        if (_currentIndex >= 0)
        {
            _history[_currentIndex].Undo();
            _currentIndex--;
        }
    }
}

// Usage
var editor = new TextEditor();
var manager = new CommandManager();
manager.Execute(new InsertTextCommand(editor, "Hello "));
manager.Undo(); // Text: ""
```

---

## Template Method Pattern

**WRONG (duplicated structure):**
```csharp
public class PDFReport
{
    public void Generate(string data)
    {
        PrepareHeader();
        FormatDataAsPdf(data);
        SavePdf();
    }
}

public class HTMLReport
{
    public void Generate(string data)
    {
        PrepareHeader(); // duplicated
        FormatDataAsHtml(data);
        SaveHtml();
    }
}
```

**CORRECT:**
```csharp
public abstract class ReportGenerator
{
    // Template method - defines algorithm structure, sealed against override
    public string Generate(string data)
    {
        var output = PrepareHeader() + FormatData(data);
        Save(output);
        return output;
    }

    protected virtual string PrepareHeader() => "=== REPORT ===\n";
    protected abstract string FormatData(string data);
    protected abstract void Save(string content);
}

public class PDFReport : ReportGenerator
{
    protected override string FormatData(string data) => $"PDF formatted data: {data}\n";
    protected override void Save(string content) => Console.WriteLine($"Saving PDF: {content.Length} bytes");
}

public class HTMLReport : ReportGenerator
{
    protected override string FormatData(string data) => $"<div>{data}</div>\n";
    protected override void Save(string content) => Console.WriteLine($"Saving HTML: {content.Length} bytes");
}

// Usage
new PDFReport().Generate("sales: 1000");
new HTMLReport().Generate("sales: 1000");
```

---

## State Pattern

**WRONG (state conditionals everywhere):**
```csharp
public class Document
{
    public string State { get; set; } = "draft";

    public void Publish()
    {
        State = State switch
        {
            "draft" => "moderation",
            "moderation" => "published",
            "published" => throw new InvalidOperationException("Already published"),
            _ => State
        };
    }
}
```

**CORRECT:**
```csharp
public interface IDocumentState
{
    void Publish(Document document);
}

public class DraftState : IDocumentState
{
    public void Publish(Document document)
    {
        Console.WriteLine("Submitting for moderation");
        document.State = new ModerationState();
    }
}

public class ModerationState : IDocumentState
{
    public void Publish(Document document)
    {
        Console.WriteLine("Publishing document");
        document.State = new PublishedState();
    }
}

public class PublishedState : IDocumentState
{
    public void Publish(Document document) => throw new InvalidOperationException("Already published");
}

public class Document
{
    public IDocumentState State { get; set; } = new DraftState();
    public void Publish() => State.Publish(this);
}

// Usage
var doc = new Document();
doc.Publish(); // draft -> moderation
doc.Publish(); // moderation -> published
```

## C#-Specific Tips
- Native `event`/`Action<T>`/`Func<T>` delegates are often a lighter-weight substitute for the classic Observer/Strategy interfaces.
- Use `abstract class` + `sealed` template methods (non-overridable public method, `protected abstract`/`virtual` steps) for Template Method — this enforces the algorithm skeleton.
- Prefer `IObservable<T>`/`IObserver<T>` (Reactive Extensions) for complex event streams instead of hand-rolled Observer plumbing.
- Records (`record`) work well for immutable Command objects capturing undo state.
- No manual weak-reference cleanup needed for events if you unsubscribe (`-=`) properly to avoid memory leaks — .NET events are a common source of leaks otherwise.
