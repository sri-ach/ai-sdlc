# Structural Patterns — Go Examples

Idiomatic Go implementations for each structural pattern. Go has no inheritance — composition, interfaces, and struct embedding do the work.

## Adapter Pattern

**WRONG (incompatible interfaces):**
```go
// Third-party library with different interface
type LegacyPaymentGateway struct{}

func (g *LegacyPaymentGateway) MakePayment(accountNumber string, amountInCents int) bool {
	fmt.Printf("Processing %d cents from %s\n", amountInCents, accountNumber)
	return true
}

type PaymentProcessor interface {
	Process(amount float64, paymentMethod string) bool
}

// PROBLEM: LegacyPaymentGateway doesn't satisfy PaymentProcessor!
```

**CORRECT:**
```go
type PaymentProcessor interface {
	Process(amount float64, paymentMethod string) bool
	CheckStatus(transactionID string) string
}

type LegacyPaymentGateway struct{}

func (g *LegacyPaymentGateway) MakePayment(accountNumber string, amountInCents int) bool {
	fmt.Printf("Processing %d cents from %s\n", amountInCents, accountNumber)
	return true
}

func (g *LegacyPaymentGateway) GetTransactionStatus(transactionID int) string {
	return "SUCCESS"
}

// Adapter wraps the legacy type and satisfies PaymentProcessor
type PaymentGatewayAdapter struct {
	legacy *LegacyPaymentGateway
}

func NewPaymentGatewayAdapter(legacy *LegacyPaymentGateway) *PaymentGatewayAdapter {
	return &PaymentGatewayAdapter{legacy: legacy}
}

func (a *PaymentGatewayAdapter) Process(amount float64, paymentMethod string) bool {
	amountInCents := int(amount * 100)
	return a.legacy.MakePayment(paymentMethod, amountInCents)
}

func (a *PaymentGatewayAdapter) CheckStatus(transactionID string) string {
	id, _ := strconv.Atoi(transactionID)
	return a.legacy.GetTransactionStatus(id)
}

// Usage - legacy code works seamlessly through the PaymentProcessor interface
var processor PaymentProcessor = NewPaymentGatewayAdapter(&LegacyPaymentGateway{})
processor.Process(99.99, "account:12345")
```

**Benefits:** Legacy code works with new interface, client unchanged, easy to swap implementations.

---

## Decorator Pattern

**WRONG (struct explosion):**
```go
type Coffee struct{}
func (c Coffee) Cost() float64 { return 2.0 }

type CoffeeWithMilk struct{ Coffee }
func (c CoffeeWithMilk) Cost() float64 { return c.Coffee.Cost() + 0.5 }

type CoffeeWithMilkAndSugar struct{ CoffeeWithMilk }
// N features = 2^N structs!
```

**CORRECT (embedding-based decorator):**
```go
type Beverage interface {
	Cost() float64
	Description() string
}

type SimpleCoffee struct{}

func (SimpleCoffee) Cost() float64      { return 2.0 }
func (SimpleCoffee) Description() string { return "Simple coffee" }

// MilkDecorator embeds a Beverage and adds behavior
type MilkDecorator struct {
	Beverage
}

func (m MilkDecorator) Cost() float64 {
	return m.Beverage.Cost() + 0.5
}

func (m MilkDecorator) Description() string {
	return m.Beverage.Description() + ", milk"
}

type SugarDecorator struct {
	Beverage
}

func (s SugarDecorator) Cost() float64 {
	return s.Beverage.Cost() + 0.2
}

func (s SugarDecorator) Description() string {
	return s.Beverage.Description() + ", sugar"
}

// Usage - flexible composition!
fancyCoffee := SugarDecorator{MilkDecorator{SimpleCoffee{}}}
fmt.Printf("%s: $%.2f\n", fancyCoffee.Description(), fancyCoffee.Cost())
```

**Functional middleware** (idiomatic Go alternative, common for HTTP handlers):
```go
type Handler func(w http.ResponseWriter, r *http.Request)

func WithLogging(next Handler) Handler {
	return func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		next(w, r)
		log.Printf("%s took %v", r.URL.Path, time.Since(start))
	}
}

func WithAuth(next Handler) Handler {
	return func(w http.ResponseWriter, r *http.Request) {
		if r.Header.Get("Authorization") == "" {
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return
		}
		next(w, r)
	}
}

// Stack decorators
handler := WithLogging(WithAuth(myHandler))
```

**Benefits:** No struct explosion, add/remove features at runtime, composable via embedding or function wrapping.

---

## Facade Pattern

**CORRECT:**
```go
type OrderFacade struct {
	inventory    *InventorySystem
	payment      *PaymentGateway
	shipping     *ShippingService
	notification *NotificationService
}

func NewOrderFacade() *OrderFacade {
	return &OrderFacade{
		inventory:    NewInventorySystem(),
		payment:      NewPaymentGateway(),
		shipping:     NewShippingService(),
		notification: NewNotificationService(),
	}
}

// PlaceOrder - one method handles the entire workflow
func (f *OrderFacade) PlaceOrder(order Order) (OrderResult, error) {
	if !f.inventory.CheckStock(order.ProductID) {
		return OrderResult{}, errors.New("out of stock")
	}
	f.inventory.ReserveStock(order.ProductID, order.Quantity)

	if !f.processPayment(order) {
		f.inventory.ReleaseStock(order.ProductID, order.Quantity)
		return OrderResult{}, errors.New("payment failed")
	}

	tracking := f.arrangeShipping(order)
	f.notification.SendEmail(order.CustomerEmail, "Order confirmed: "+tracking)
	return OrderResult{Success: true, TrackingNumber: tracking}, nil
}

func (f *OrderFacade) processPayment(order Order) bool {
	f.payment.Authorize(order.PaymentMethod)
	return f.payment.Capture(order.TotalAmount).Success
}

func (f *OrderFacade) arrangeShipping(order Order) string {
	f.shipping.CalculateCost(order.ShippingAddress)
	label := f.shipping.GenerateLabel(order)
	f.shipping.SchedulePickup(label)
	return label.TrackingNumber
}

// Client code - simple!
facade := NewOrderFacade()
result, err := facade.PlaceOrder(order)
```

**Benefits:** Simplified client code, encapsulated complexity, subsystems still accessible directly if needed.

---

## Proxy Pattern

**Lazy Loading Proxy** (using `sync.Once` for thread-safe lazy init):
```go
type ExpensiveObject struct {
	data string
}

func newExpensiveObject() *ExpensiveObject {
	fmt.Println("Creating expensive object... (slow)")
	return &ExpensiveObject{data: "Expensive data"}
}

func (e *ExpensiveObject) Process() string {
	return "Processing: " + e.data
}

type LazyProxy struct {
	realObject *ExpensiveObject
	once       sync.Once
}

func (p *LazyProxy) Process() string {
	p.once.Do(func() {
		p.realObject = newExpensiveObject()
	})
	return p.realObject.Process()
}
```

**Protection Proxy:**
```go
type Document interface {
	Read() string
	Write(content string) error
}

type RealDocument struct {
	content string
}

func (d *RealDocument) Read() string { return d.content }
func (d *RealDocument) Write(content string) error {
	d.content = content
	return nil
}

type ProtectionProxy struct {
	document *RealDocument
	userRole string
}

func (p *ProtectionProxy) Read() string {
	return p.document.Read() // Everyone can read
}

func (p *ProtectionProxy) Write(content string) error {
	if p.userRole != "admin" {
		return errors.New("only admins can write")
	}
	return p.document.Write(content)
}
```

**Caching Proxy:**
```go
type CachingProxy struct {
	realService DataService
	cache       map[string]string
	mu          sync.RWMutex
}

func (p *CachingProxy) FetchData(key string) string {
	p.mu.RLock()
	if data, ok := p.cache[key]; ok {
		p.mu.RUnlock()
		return data
	}
	p.mu.RUnlock()

	data := p.realService.FetchData(key)
	p.mu.Lock()
	p.cache[key] = data
	p.mu.Unlock()
	return data
}
```

**Benefits:** Same interface as real object, transparent lazy loading/access control/caching.

---

## Composite Pattern

**CORRECT (uniform treatment via interface):**
```go
type FileSystemComponent interface {
	GetSize() int
	Display(indent int)
}

type File struct {
	Name string
	Size int
}

func (f *File) GetSize() int { return f.Size }
func (f *File) Display(indent int) {
	fmt.Printf("%s📄 %s (%d bytes)\n", strings.Repeat("  ", indent), f.Name, f.Size)
}

type Directory struct {
	Name     string
	Children []FileSystemComponent
}

func (d *Directory) Add(component FileSystemComponent) {
	d.Children = append(d.Children, component)
}

func (d *Directory) GetSize() int {
	total := 0
	for _, child := range d.Children {
		total += child.GetSize() // recursive
	}
	return total
}

func (d *Directory) Display(indent int) {
	fmt.Printf("%s📁 %s/\n", strings.Repeat("  ", indent), d.Name)
	for _, child := range d.Children {
		child.Display(indent + 1)
	}
}

// Usage - treat files and directories uniformly
root := &Directory{Name: "root"}
root.Add(&File{Name: "readme.txt", Size: 1024})
src := &Directory{Name: "src"}
src.Add(&File{Name: "main.go", Size: 2048})
root.Add(src)
root.Display(0)
fmt.Printf("Total size: %d bytes\n", root.GetSize())
```

**Benefits:** Uniform interface for leaf and composite, recursive operations, easy to add new component types.

## Go-Specific Tips
- **Struct embedding** is the idiomatic way to implement Decorator/Adapter delegation (embed the interface, override selected methods).
- **Interfaces with implicit satisfaction** replace explicit "implements" declarations — any type with the right methods satisfies the interface.
- **`sync.Once`** for thread-safe lazy-loading proxies.
- **Function types** (`type Handler func(...)`) are idiomatic for Decorator-style HTTP middleware.
- No inheritance — Composite/Adapter/Decorator all rely on composition + interfaces, not subclassing.
