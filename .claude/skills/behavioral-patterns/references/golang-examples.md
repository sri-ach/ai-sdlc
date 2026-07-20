# Behavioral Patterns — Go Examples

Go has no classes/inheritance, so patterns rely on **interfaces**, **function types**, and **composition**.

## Strategy Pattern

**WRONG:**
```go
func ProcessPayment(amount float64, method string) bool {
    switch method {
    case "credit_card":
        fmt.Printf("Processing $%.2f via credit card\n", amount)
        return true
    case "paypal":
        fmt.Printf("Processing $%.2f via PayPal\n", amount)
        return true
    default:
        panic("unknown payment method: " + method)
    }
}
```

**CORRECT (interface-based strategy):**
```go
type PaymentStrategy interface {
    Process(amount float64) bool
}

type CreditCardStrategy struct {
    CardNumber string
}

func (s CreditCardStrategy) Process(amount float64) bool {
    fmt.Printf("Processing $%.2f via credit card\n", amount)
    return true
}

type PayPalStrategy struct {
    Email string
}

func (s PayPalStrategy) Process(amount float64) bool {
    fmt.Printf("Processing $%.2f via PayPal (%s)\n", amount, s.Email)
    return true
}

type PaymentProcessor struct {
    strategy PaymentStrategy
}

func (p *PaymentProcessor) SetStrategy(s PaymentStrategy) { p.strategy = s }
func (p PaymentProcessor) ProcessPayment(amount float64) bool { return p.strategy.Process(amount) }

// Usage - switch strategies at runtime
processor := PaymentProcessor{strategy: CreditCardStrategy{CardNumber: "1234-5678"}}
processor.ProcessPayment(100.0)
processor.SetStrategy(PayPalStrategy{Email: "user@example.com"})
processor.ProcessPayment(50.0)
```

**Function-type strategies (idiomatic, lightweight):**
```go
type SortStrategy func(products []Product) []Product

func SortByPrice(products []Product) []Product {
    sort.Slice(products, func(i, j int) bool { return products[i].Price < products[j].Price })
    return products
}

type ProductCatalog struct {
    Products     []Product
    SortStrategy SortStrategy
}

func (c ProductCatalog) GetProducts() []Product { return c.SortStrategy(c.Products) }
```

---

## Observer Pattern

**WRONG (tight coupling):**
```go
type StockMarket struct {
    priceDisplay *PriceDisplay
    chartDisplay *ChartDisplay
}

func (m *StockMarket) SetPrice(price float64) {
    m.priceDisplay.Update(price)
    m.chartDisplay.Update(price) // Must edit this struct for every new display
}
```

**CORRECT:**
```go
type Observer interface {
    Update(price float64)
}

type StockMarket struct {
    price     float64
    observers []Observer
}

func (m *StockMarket) Attach(o Observer) { m.observers = append(m.observers, o) }

func (m *StockMarket) SetPrice(price float64) {
    if price != m.price {
        m.price = price
        for _, o := range m.observers {
            o.Update(price)
        }
    }
}

type PriceDisplay struct{}
func (PriceDisplay) Update(price float64) { fmt.Printf("[Price Display] Current price: $%.2f\n", price) }

type AlertSystem struct {
    Threshold float64
}
func (a AlertSystem) Update(price float64) {
    if price > a.Threshold {
        fmt.Printf("[Alert] Price $%.2f exceeded threshold %.2f!\n", price, a.Threshold)
    }
}

// Usage
market := &StockMarket{}
market.Attach(PriceDisplay{})
market.Attach(AlertSystem{Threshold: 150.0})
market.SetPrice(160.0) // All observers notified
```

**Channel-based observer (idiomatic Go alternative for concurrent notification):**
```go
type EventBus struct {
    subscribers map[string][]chan Event
    mu          sync.Mutex
}

func (b *EventBus) Subscribe(eventType string) <-chan Event {
    ch := make(chan Event, 1)
    b.mu.Lock()
    b.subscribers[eventType] = append(b.subscribers[eventType], ch)
    b.mu.Unlock()
    return ch
}

func (b *EventBus) Publish(event Event) {
    b.mu.Lock()
    defer b.mu.Unlock()
    for _, ch := range b.subscribers[event.Type] {
        ch <- event
    }
}
```

---

## Command Pattern

**WRONG:**
```go
type TextEditor struct {
    Text string
}

func (e *TextEditor) InsertText(text string) {
    e.Text += text
    // Can't undo! Operation is lost forever
}
```

**CORRECT:**
```go
type Command interface {
    Execute()
    Undo()
}

type TextEditor struct {
    Text string
}

func (e *TextEditor) InsertText(text string) { e.Text += text }
func (e *TextEditor) DeleteText(length int)  { e.Text = e.Text[:len(e.Text)-length] }

type InsertTextCommand struct {
    Editor *TextEditor
    Text   string
}

func (c InsertTextCommand) Execute() { c.Editor.InsertText(c.Text) }
func (c InsertTextCommand) Undo()    { c.Editor.DeleteText(len(c.Text)) }

type CommandManager struct {
    history      []Command
    currentIndex int
}

func (m *CommandManager) Execute(cmd Command) {
    cmd.Execute()
    m.history = append(m.history[:m.currentIndex+1], cmd)
    m.currentIndex++
}

func (m *CommandManager) Undo() {
    if m.currentIndex >= 0 {
        m.history[m.currentIndex].Undo()
        m.currentIndex--
    }
}

// Usage
editor := &TextEditor{}
manager := &CommandManager{currentIndex: -1}
manager.Execute(InsertTextCommand{Editor: editor, Text: "Hello "})
manager.Undo() // Text: ""
```

---

## Template Method Pattern

Go has no abstract classes, so the "algorithm skeleton" is a concrete struct/function that calls an injected interface for the varying steps — essentially composition standing in for inheritance.

**WRONG (duplicated structure):**
```go
func GeneratePDFReport(data string) string {
    header := "=== REPORT ===\n"
    body := "PDF formatted data: " + data
    save("pdf", header+body)
    return header + body
}

func GenerateHTMLReport(data string) string {
    header := "=== REPORT ===\n" // duplicated
    body := "<div>" + data + "</div>"
    save("html", header+body)
    return header + body
}
```

**CORRECT:**
```go
// ReportFormatter defines the steps that vary per report type
type ReportFormatter interface {
    FormatData(data string) string
    Save(content string)
}

// ReportGenerator holds the fixed algorithm skeleton
type ReportGenerator struct {
    formatter ReportFormatter
}

func (g ReportGenerator) Generate(data string) string {
    header := "=== REPORT ===\n"
    body := g.formatter.FormatData(data)
    result := header + body
    g.formatter.Save(result)
    return result
}

type PDFFormatter struct{}
func (PDFFormatter) FormatData(data string) string { return "PDF formatted data: " + data }
func (PDFFormatter) Save(content string)           { fmt.Printf("Saving PDF: %d bytes\n", len(content)) }

type HTMLFormatter struct{}
func (HTMLFormatter) FormatData(data string) string { return "<div>" + data + "</div>" }
func (HTMLFormatter) Save(content string)            { fmt.Printf("Saving HTML: %d bytes\n", len(content)) }

// Usage
ReportGenerator{formatter: PDFFormatter{}}.Generate("sales: 1000")
ReportGenerator{formatter: HTMLFormatter{}}.Generate("sales: 1000")
```

---

## State Pattern

**WRONG (state conditionals everywhere):**
```go
type Document struct {
    State string // "draft", "moderation", "published"
}

func (d *Document) Publish() {
    switch d.State {
    case "draft":
        d.State = "moderation"
    case "moderation":
        d.State = "published"
    case "published":
        panic("already published")
    }
}
```

**CORRECT:**
```go
type DocumentState interface {
    Publish(doc *Document)
}

type DraftState struct{}
func (DraftState) Publish(doc *Document) {
    fmt.Println("Submitting for moderation")
    doc.State = ModerationState{}
}

type ModerationState struct{}
func (ModerationState) Publish(doc *Document) {
    fmt.Println("Publishing document")
    doc.State = PublishedState{}
}

type PublishedState struct{}
func (PublishedState) Publish(doc *Document) {
    panic("already published")
}

type Document struct {
    State DocumentState
}

func NewDocument() *Document { return &Document{State: DraftState{}} }
func (d *Document) Publish()  { d.State.Publish(d) }

// Usage
doc := NewDocument()
doc.Publish() // draft -> moderation
doc.Publish() // moderation -> published
```

## Go-Specific Tips
- Function types (`type Strategy func(...) ...`) are often simpler than an interface + struct for single-method strategies.
- No `weakref` equivalent — observers are typically cleaned up explicitly (`Detach`) or via channel closure, not GC-assisted weak references.
- Template Method has no language support; simulate it via composition: a fixed struct/function calls an injected interface for the varying steps (this looks like Strategy but the intent is a fixed skeleton).
- Channels + goroutines are an idiomatic alternative to Observer for concurrent event delivery.
- `context.Context` cancellation is commonly used for cancelable/undoable long-running commands instead of a manual undo stack.
