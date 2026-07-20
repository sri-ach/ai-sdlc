# SOLID Principles — Go Examples

Go has no classes/inheritance, so SOLID applies through **interfaces** (implicitly satisfied), **composition**, and **small, focused contracts** rather than class hierarchies.

## Single Responsibility Principle (SRP)

**WRONG:**
```go
type UserManager struct {
    db *sql.DB
}

func (m *UserManager) CreateUser(username, email, password string) error {
    if !strings.Contains(email, "@") {
        return errors.New("invalid email")
    }

    h := sha256.Sum256([]byte(password))
    hashed := hex.EncodeToString(h[:])

    _, err := m.db.Exec("INSERT INTO users VALUES (?, ?, ?)", username, email, hashed)
    if err != nil {
        return err
    }

    sendWelcomeEmail(email) // mixed concern
    log.Printf("user %s created", username)
    return nil
}
```

**CORRECT:**
```go
type User struct {
    Username, Email, HashedPassword string
}

type EmailValidator struct{}
func (EmailValidator) IsValid(email string) bool { return strings.Contains(email, "@") }

type PasswordHasher struct{}
func (PasswordHasher) Hash(password string) string {
    h := sha256.Sum256([]byte(password))
    return hex.EncodeToString(h[:])
}

type UserRepository struct{ db *sql.DB }
func (r UserRepository) Save(u User) error {
    _, err := r.db.Exec("INSERT INTO users VALUES (?, ?, ?)", u.Username, u.Email, u.HashedPassword)
    return err
}

type WelcomeEmailService struct{}
func (WelcomeEmailService) Send(email string) error { return nil }

type UserService struct {
    repo      UserRepository
    validator EmailValidator
    hasher    PasswordHasher
    email     WelcomeEmailService
}

func (s UserService) CreateUser(username, email, password string) (User, error) {
    if !s.validator.IsValid(email) {
        return User{}, errors.New("invalid email")
    }
    user := User{username, email, s.hasher.Hash(password)}
    if err := s.repo.Save(user); err != nil {
        return User{}, err
    }
    return user, s.email.Send(email)
}
```

---

## Open/Closed Principle (OCP)

**WRONG:**
```go
func GenerateReport(data map[string]any, reportType string) (string, error) {
    switch reportType {
    case "pdf":
        return generatePDF(data), nil
    case "html":
        return generateHTML(data), nil
    // Must edit this function for every new report type!
    default:
        return "", fmt.Errorf("unknown type: %s", reportType)
    }
}
```

**CORRECT (interface + registry):**
```go
type ReportGenerator interface {
    Generate(data map[string]any) string
}

type PDFReportGenerator struct{}
func (PDFReportGenerator) Generate(data map[string]any) string { return fmt.Sprintf("PDF: %v", data) }

type HTMLReportGenerator struct{}
func (HTMLReportGenerator) Generate(data map[string]any) string { return fmt.Sprintf("<html>%v</html>", data) }

var reportRegistry = map[string]func() ReportGenerator{
    "pdf":  func() ReportGenerator { return PDFReportGenerator{} },
    "html": func() ReportGenerator { return HTMLReportGenerator{} },
}

func CreateReportGenerator(reportType string) (ReportGenerator, error) {
    factory, ok := reportRegistry[reportType]
    if !ok {
        return nil, fmt.Errorf("unknown type: %s", reportType)
    }
    return factory(), nil
}

// New types register themselves without modifying CreateReportGenerator:
// reportRegistry["csv"] = func() ReportGenerator { return CSVReportGenerator{} }
```

---

## Liskov Substitution Principle (LSP)

Go has no inheritance, but LSP still applies to **interface implementations** — anything satisfying an interface must honor its contract, not just its method signatures.

**WRONG (contract violated even without inheritance):**
```go
type Resizable interface {
    SetWidth(w float64)
    SetHeight(h float64)
    Area() float64
}

type Rectangle struct{ width, height float64 }
func (r *Rectangle) SetWidth(w float64)  { r.width = w }
func (r *Rectangle) SetHeight(h float64) { r.height = h }
func (r *Rectangle) Area() float64       { return r.width * r.height }

type Square struct{ side float64 }
func (s *Square) SetWidth(w float64)  { s.side = w } // silently changes both dimensions
func (s *Square) SetHeight(h float64) { s.side = h }  // violates caller's expectation
func (s *Square) Area() float64       { return s.side * s.side }

func Resize(r Resizable) {
    r.SetWidth(5)
    r.SetHeight(10)
    // Expects 50; Square silently yields 100 - breaks substitutability
}
```

**CORRECT (narrower interface, no shared contract to violate):**
```go
type Shape interface {
    Area() float64
}

type Rectangle struct{ Width, Height float64 }
func (r Rectangle) Area() float64 { return r.Width * r.Height }

type Square struct{ Side float64 }
func (s Square) Area() float64 { return s.Side * s.Side }

// Any Shape can be substituted safely - only Area() is guaranteed
func PrintArea(s Shape) { fmt.Println(s.Area()) }
```

---

## Interface Segregation Principle (ISP)

Go's standard library already favors this (`io.Reader`, `io.Writer`) — keep interfaces to one or two methods.

**WRONG:**
```go
type Worker interface {
    Work()
    Eat()
    Sleep()
}

type RobotWorker struct{}
func (RobotWorker) Work()  { fmt.Println("Robot working") }
func (RobotWorker) Eat()   { panic("robots don't eat") }  // forced, meaningless method
func (RobotWorker) Sleep() { panic("robots don't sleep") }
```

**CORRECT (small, composable interfaces):**
```go
type Workable interface{ Work() }
type Eatable interface{ Eat() }
type Sleepable interface{ Sleep() }

type HumanWorker struct{}
func (HumanWorker) Work()  { fmt.Println("Human working") }
func (HumanWorker) Eat()   { fmt.Println("Human eating") }
func (HumanWorker) Sleep() { fmt.Println("Human sleeping") }

type RobotWorker struct{}
func (RobotWorker) Work()     { fmt.Println("Robot working") }
func (RobotWorker) Recharge() { fmt.Println("Robot recharging") }

func ManageWork(w Workable) { w.Work() } // RobotWorker satisfies this without Eat/Sleep
```

---

## Dependency Inversion Principle (DIP)

**WRONG:**
```go
type UserService struct {
    db    *PostgresDatabase // concrete type - tight coupling!
    email *SMTPEmailService
}

func NewUserService() *UserService {
    return &UserService{
        db:    NewPostgresDatabase(),
        email: NewSMTPEmailService(),
    }
}
```

**CORRECT (depend on interfaces, inject concrete types):**
```go
type Database interface {
    Save(u User) error
}

type EmailService interface {
    Send(to, message string) error
}

type UserService struct {
    db    Database
    email EmailService
}

func NewUserService(db Database, email EmailService) *UserService {
    return &UserService{db: db, email: email}
}

// Composition root (e.g. main.go) wires concrete implementations
func main() {
    svc := NewUserService(NewPostgresDatabase(), NewSMTPEmailService())
    _ = svc
}

// Trivial to test with fakes that satisfy the interfaces
type fakeDatabase struct{ saved []User }
func (f *fakeDatabase) Save(u User) error { f.saved = append(f.saved, u); return nil }
```

## Go-Specific Tips
- Interfaces are satisfied implicitly — define small interfaces at the point of use (consumer side), not next to the implementation.
- No inheritance means LSP violations come from interface implementations breaking behavioral contracts, not overridden methods — watch for panics/no-ops in methods that satisfy an interface.
- Prefer struct composition (embedding) over trying to simulate class hierarchies.
- Constructor functions (`NewX(deps...) *X`) are the idiomatic way to do dependency injection; there's no DI framework needed for most codebases.
- Keep interfaces to 1-3 methods (ISP) — this is standard Go style, not just a SOLID nicety.
