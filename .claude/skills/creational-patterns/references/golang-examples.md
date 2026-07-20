# Creational Patterns — Go Examples

Idiomatic Go implementations for each creational pattern. Go has no constructors or classes, so patterns rely on factory functions, functional options, and explicit struct injection.

## Factory Method Pattern

**WRONG (type-switch chain):**
```go
func GenerateReport(reportType string, data map[string]any) ([]byte, error) {
	switch reportType {
	case "pdf":
		return NewPDFGenerator().Create(data), nil
	case "html":
		return NewHTMLGenerator().Create(data), nil
	default:
		return nil, fmt.Errorf("unknown report type: %s", reportType)
	}
}
```

**CORRECT (registry map of constructor functions):**
```go
type ReportGenerator interface {
	Generate(data map[string]any) ([]byte, error)
}

type PDFReportGenerator struct{}

func (g *PDFReportGenerator) Generate(data map[string]any) ([]byte, error) {
	return []byte("PDF content"), nil
}

type HTMLReportGenerator struct{}

func (g *HTMLReportGenerator) Generate(data map[string]any) ([]byte, error) {
	return []byte("<html>Report</html>"), nil
}

type ReportFactory struct {
	generators map[string]func() ReportGenerator
}

func NewReportFactory() *ReportFactory {
	return &ReportFactory{
		generators: map[string]func() ReportGenerator{
			"pdf":  func() ReportGenerator { return &PDFReportGenerator{} },
			"html": func() ReportGenerator { return &HTMLReportGenerator{} },
		},
	}
}

func (f *ReportFactory) Create(reportType string) (ReportGenerator, error) {
	ctor, ok := f.generators[reportType]
	if !ok {
		return nil, fmt.Errorf("unknown report type: %s", reportType)
	}
	return ctor(), nil
}

// Register allows plugins/extensions without modifying the factory.
func (f *ReportFactory) Register(reportType string, ctor func() ReportGenerator) {
	f.generators[reportType] = ctor
}

// Usage
factory := NewReportFactory()
generator, err := factory.Create("pdf")
```

**Benefits:** Easy to add new types, extensible via registration, follows Open/Closed Principle.

---

## Builder Pattern

**WRONG (constructor with many positional params):**
```go
func NewDatabaseConnection(host string, port int, username, password, database string,
	sslEnabled bool, timeout, maxConns, retryAttempts int) *DatabaseConnection {
	// Too many positional parameters! Easy to mix up order.
	return &DatabaseConnection{ /* ... */ }
}
```

**CORRECT (functional options — idiomatic Go builder):**
```go
type DatabaseConnection struct {
	Host           string
	Port           int
	Username       string
	Password       string
	SSLEnabled     bool
	MaxConnections int
}

type Option func(*DatabaseConnection)

func WithSSL() Option {
	return func(c *DatabaseConnection) { c.SSLEnabled = true }
}

func WithPoolSize(size int) Option {
	return func(c *DatabaseConnection) { c.MaxConnections = size }
}

func NewDatabaseConnection(host string, port int, username, password string, opts ...Option) (*DatabaseConnection, error) {
	if host == "" || port == 0 {
		return nil, errors.New("host and port are required")
	}
	conn := &DatabaseConnection{
		Host:           host,
		Port:           port,
		Username:       username,
		Password:       password,
		MaxConnections: 10, // sensible default
	}
	for _, opt := range opts {
		opt(conn)
	}
	return conn, nil
}

// Usage - clear, readable, extensible without breaking callers
conn, err := NewDatabaseConnection(
	"prod-db.example.com", 5432, "prod_user", "secure_password",
	WithSSL(),
	WithPoolSize(50),
)
```

**Alternative: struct-based builder with method chaining** (closer to classic Builder, useful when validation must happen per-field):
```go
type ConnectionBuilder struct {
	conn DatabaseConnection
	err  error
}

func NewConnectionBuilder() *ConnectionBuilder {
	return &ConnectionBuilder{conn: DatabaseConnection{MaxConnections: 10}}
}

func (b *ConnectionBuilder) Host(host string) *ConnectionBuilder {
	b.conn.Host = host
	return b
}

func (b *ConnectionBuilder) Port(port int) *ConnectionBuilder {
	b.conn.Port = port
	return b
}

func (b *ConnectionBuilder) Build() (*DatabaseConnection, error) {
	if b.err != nil {
		return nil, b.err
	}
	if b.conn.Host == "" {
		return nil, errors.New("host is required")
	}
	return &b.conn, nil
}
```

**Benefits:** Readable, flexible, safe defaults, backward-compatible when adding new options.

---

## Dependency Injection

**WRONG (direct instantiation, tight coupling):**
```go
type UserService struct {
	db     *PostgreSQLDatabase
	email  *SMTPEmailService
	logger *FileLogger
}

func NewUserService() *UserService {
	return &UserService{
		db:     NewPostgreSQLDatabase(),
		email:  NewSMTPEmailService(),
		logger: NewFileLogger("/var/log/app.log"),
	}
}
```

**CORRECT (constructor injection via interfaces):**
```go
type Database interface {
	Save(user *User) error
}

type EmailService interface {
	Send(email, message string) error
}

type Logger interface {
	Log(message string)
}

type UserService struct {
	db     Database
	email  EmailService
	logger Logger
}

// Dependencies injected - loose coupling, testable
func NewUserService(db Database, email EmailService, logger Logger) *UserService {
	return &UserService{db: db, email: email, logger: logger}
}

func (s *UserService) CreateUser(username string) error {
	user := &User{Username: username}
	if err := s.db.Save(user); err != nil {
		return err
	}
	s.email.Send(user.Email, "Welcome!")
	s.logger.Log(fmt.Sprintf("Created user: %s", username))
	return nil
}

// Composition root (e.g. in main.go)
db := NewPostgreSQLDatabase()
email := NewSMTPEmailService()
logger := NewFileLogger("/var/log/app.log")
userService := NewUserService(db, email, logger)

// Easy to test with fakes/mocks implementing the interfaces
```

**Benefits:** Testable, flexible, loosely coupled, explicit dependencies.

---

## Singleton Pattern (Anti-Pattern Warning)

**Singletons are usually unnecessary in Go** — package-level state hides dependencies and complicates testing. Prefer these alternatives:

**Alternative 1: Explicit instance created once in `main` and passed down (best!):**
```go
// main.go
pool := NewDatabasePool()
userService := NewUserService(pool)
orderService := NewOrderService(pool)
```

**Alternative 2: `sync.Once` for lazy package-level initialization (only when truly global and unavoidable):**
```go
var (
	instance *DatabasePool
	once     sync.Once
)

func GetDatabasePool() *DatabasePool {
	once.Do(func() {
		instance = NewDatabasePool()
	})
	return instance
}
```

**Prefer passing the instance explicitly (dependency injection) over calling `GetDatabasePool()` from deep inside business logic** — it keeps dependencies visible and testable.

## Go-Specific Tips
- **Functional options** (`type Option func(*T)`) are the idiomatic Go Builder — extensible without breaking call sites.
- **Interfaces + constructor functions** (`NewXxx(deps...) *Xxx`) are the idiomatic Go DI — no DI framework needed.
- **Map of constructor functions** (`map[string]func() T`) is the idiomatic Go Factory registry.
- **`sync.Once`** is the only safe way to lazily initialize true package-level singletons; still prefer explicit injection from `main`.
- Go has no exceptions — return `error` from factories/builders instead of raising.
