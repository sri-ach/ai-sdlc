# Behavioral Patterns — Java Examples

Java supports classes, interfaces, abstract classes, and functional interfaces (lambdas) directly — these patterns map closely to the classic GoF shape.

## Strategy Pattern

**WRONG:**
```java
public class PaymentProcessor {
    public boolean processPayment(double amount, String method) {
        switch (method) {
            case "credit_card":
                System.out.println("Processing $" + amount + " via credit card");
                return true;
            case "paypal":
                System.out.println("Processing $" + amount + " via PayPal");
                return true;
            default:
                throw new IllegalArgumentException("Unknown payment method: " + method);
        }
    }
}
```

**CORRECT:**
```java
public interface PaymentStrategy {
    boolean process(double amount);
}

public class CreditCardStrategy implements PaymentStrategy {
    private final String cardNumber;
    public CreditCardStrategy(String cardNumber) { this.cardNumber = cardNumber; }

    public boolean process(double amount) {
        System.out.println("Processing $" + amount + " via credit card");
        return true;
    }
}

public class PayPalStrategy implements PaymentStrategy {
    private final String email;
    public PayPalStrategy(String email) { this.email = email; }

    public boolean process(double amount) {
        System.out.println("Processing $" + amount + " via PayPal (" + email + ")");
        return true;
    }
}

public class PaymentProcessor {
    private PaymentStrategy strategy;

    public PaymentProcessor(PaymentStrategy strategy) { this.strategy = strategy; }
    public void setStrategy(PaymentStrategy strategy) { this.strategy = strategy; }
    public boolean processPayment(double amount) { return strategy.process(amount); }
}

// Usage - switch strategies at runtime
PaymentProcessor processor = new PaymentProcessor(new CreditCardStrategy("1234-5678"));
processor.processPayment(100.0);
processor.setStrategy(new PayPalStrategy("user@example.com"));
processor.processPayment(50.0);
```

**Lambda-based strategies (lightweight, idiomatic for simple cases):**
```java
public class ProductCatalog {
    private final List<Product> products;
    private Function<List<Product>, List<Product>> sortStrategy;

    public ProductCatalog(List<Product> products, Function<List<Product>, List<Product>> sortStrategy) {
        this.products = products;
        this.sortStrategy = sortStrategy;
    }

    public List<Product> getProducts() { return sortStrategy.apply(products); }
}

// Usage
var catalog = new ProductCatalog(products,
        list -> list.stream().sorted(Comparator.comparingDouble(Product::price)).toList());
```

---

## Observer Pattern

**WRONG (tight coupling):**
```java
public class StockMarket {
    private final PriceDisplay priceDisplay = new PriceDisplay();
    private final ChartDisplay chartDisplay = new ChartDisplay();

    public void setPrice(double price) {
        priceDisplay.update(price);
        chartDisplay.update(price); // Must edit this class for every new display
    }
}
```

**CORRECT:**
```java
public interface Observer {
    void update(double price);
}

public class StockMarket {
    private double price;
    private final List<Observer> observers = new ArrayList<>();

    public void attach(Observer observer) { observers.add(observer); }
    public void detach(Observer observer) { observers.remove(observer); }

    public void setPrice(double price) {
        if (price != this.price) {
            this.price = price;
            for (Observer observer : observers) {
                observer.update(price);
            }
        }
    }
}

public class PriceDisplay implements Observer {
    public void update(double price) {
        System.out.printf("[Price Display] Current price: $%.2f%n", price);
    }
}

public class AlertSystem implements Observer {
    private final double threshold;
    public AlertSystem(double threshold) { this.threshold = threshold; }

    public void update(double price) {
        if (price > threshold) {
            System.out.println("[Alert] Price $" + price + " exceeded threshold " + threshold + "!");
        }
    }
}

// Usage
StockMarket market = new StockMarket();
market.attach(new PriceDisplay());
market.attach(new AlertSystem(150.0));
market.setPrice(160.0); // All observers notified
```

**Important — use `WeakReference` to prevent memory leaks:**
```java
public class Subject {
    private final List<WeakReference<Observer>> observers = new ArrayList<>();

    public void attach(Observer observer) {
        observers.add(new WeakReference<>(observer));
    }

    public void notifyObservers() {
        observers.removeIf(ref -> ref.get() == null);
        for (WeakReference<Observer> ref : observers) {
            Observer obs = ref.get();
            if (obs != null) obs.update(0);
        }
    }
}
```

---

## Command Pattern

**WRONG:**
```java
public class TextEditor {
    private final StringBuilder text = new StringBuilder();

    public void insertText(String text) {
        this.text.append(text);
        // Can't undo! Operation is lost forever
    }
}
```

**CORRECT:**
```java
public interface Command {
    void execute();
    void undo();
}

public class TextEditor {
    private final StringBuilder text = new StringBuilder();

    public void insertText(String text) { this.text.append(text); }
    public void deleteText(int length) { text.delete(text.length() - length, text.length()); }
    public String getText() { return text.toString(); }
}

public class InsertTextCommand implements Command {
    private final TextEditor editor;
    private final String text;

    public InsertTextCommand(TextEditor editor, String text) {
        this.editor = editor;
        this.text = text;
    }

    public void execute() { editor.insertText(text); }
    public void undo() { editor.deleteText(text.length()); }
}

public class CommandManager {
    private final List<Command> history = new ArrayList<>();
    private int currentIndex = -1;

    public void execute(Command command) {
        command.execute();
        history.subList(currentIndex + 1, history.size()).clear();
        history.add(command);
        currentIndex++;
    }

    public void undo() {
        if (currentIndex >= 0) {
            history.get(currentIndex).undo();
            currentIndex--;
        }
    }
}

// Usage
TextEditor editor = new TextEditor();
CommandManager manager = new CommandManager();
manager.execute(new InsertTextCommand(editor, "Hello "));
manager.undo(); // Text: ""
```

---

## Template Method Pattern

**WRONG (duplicated structure):**
```java
public class PdfReport {
    public void generate(String data) {
        prepareHeader();
        formatDataAsPdf(data);
        savePdf();
    }
}

public class HtmlReport {
    public void generate(String data) {
        prepareHeader(); // duplicated
        formatDataAsHtml(data);
        saveHtml();
    }
}
```

**CORRECT:**
```java
public abstract class ReportGenerator {
    // Template method - defines algorithm structure; final so it can't be overridden
    public final String generate(String data) {
        String output = prepareHeader() + formatData(data);
        save(output);
        return output;
    }

    protected String prepareHeader() { return "=== REPORT ===\n"; }
    protected abstract String formatData(String data);
    protected abstract void save(String content);
}

public class PdfReport extends ReportGenerator {
    protected String formatData(String data) { return "PDF formatted data: " + data + "\n"; }
    protected void save(String content) { System.out.println("Saving PDF: " + content.length() + " bytes"); }
}

public class HtmlReport extends ReportGenerator {
    protected String formatData(String data) { return "<div>" + data + "</div>\n"; }
    protected void save(String content) { System.out.println("Saving HTML: " + content.length() + " bytes"); }
}

// Usage
new PdfReport().generate("sales: 1000");
new HtmlReport().generate("sales: 1000");
```

---

## State Pattern

**WRONG (state conditionals everywhere):**
```java
public class Document {
    private String state = "draft";

    public void publish() {
        switch (state) {
            case "draft" -> state = "moderation";
            case "moderation" -> state = "published";
            case "published" -> throw new IllegalStateException("Already published");
        }
    }
}
```

**CORRECT:**
```java
public interface DocumentState {
    void publish(Document document);
}

public class DraftState implements DocumentState {
    public void publish(Document document) {
        System.out.println("Submitting for moderation");
        document.setState(new ModerationState());
    }
}

public class ModerationState implements DocumentState {
    public void publish(Document document) {
        System.out.println("Publishing document");
        document.setState(new PublishedState());
    }
}

public class PublishedState implements DocumentState {
    public void publish(Document document) {
        throw new IllegalStateException("Already published");
    }
}

public class Document {
    private DocumentState state = new DraftState();

    public void setState(DocumentState state) { this.state = state; }
    public void publish() { state.publish(this); }
}

// Usage
Document doc = new Document();
doc.publish(); // draft -> moderation
doc.publish(); // moderation -> published
```

## Java-Specific Tips
- Functional interfaces (`Function<T,R>`, `Supplier<T>`, `Consumer<T>`) with lambdas are often a lighter-weight substitute for the classic Strategy interface.
- Use `abstract class` with a `final` template method (public, non-overridable) and `protected abstract`/overridable steps for Template Method — this enforces the algorithm skeleton.
- Prefer `java.util.Observable` alternatives like `PropertyChangeSupport` or reactive streams (Project Reactor, RxJava) for complex event streams over hand-rolled Observer plumbing.
- `record` types work well for immutable Command objects capturing undo state.
- Always detach/unregister listeners (or use `WeakReference`) to avoid memory leaks — a common source of leaks in long-lived Java Observer implementations.

## References
- **Python**: [python-examples.md](./python-examples.md) · [behavioral-design-patterns.md](./behavioral-design-patterns.md)
- **C#**: [csharp-examples.md](./csharp-examples.md)
- **Java**: this file
