# Creational Patterns — C# Examples

Idiomatic C# implementations for each creational pattern.

## Factory Method Pattern

**WRONG (if-else chain):**
```csharp
public class ReportService
{
    public byte[] Generate(string reportType, Dictionary<string, object> data)
    {
        if (reportType == "pdf")
            return new PdfGenerator().Create(data);
        else if (reportType == "html")
            return new HtmlGenerator().Create(data);
        else
            throw new ArgumentException($"Unknown type: {reportType}");
    }
}
```

**CORRECT (registry dictionary + DI-friendly factory):**
```csharp
public interface IReportGenerator
{
    byte[] Generate(Dictionary<string, object> data);
}

public class PdfReportGenerator : IReportGenerator
{
    public byte[] Generate(Dictionary<string, object> data) => Encoding.UTF8.GetBytes("PDF content");
}

public class HtmlReportGenerator : IReportGenerator
{
    public byte[] Generate(Dictionary<string, object> data) => Encoding.UTF8.GetBytes("<html>Report</html>");
}

public class ReportFactory
{
    private readonly Dictionary<string, Func<IReportGenerator>> _generators = new()
    {
        ["pdf"] = () => new PdfReportGenerator(),
        ["html"] = () => new HtmlReportGenerator(),
    };

    public IReportGenerator Create(string reportType)
    {
        if (!_generators.TryGetValue(reportType, out var ctor))
            throw new ArgumentException($"Unknown report type: {reportType}. Available: {string.Join(", ", _generators.Keys)}");
        return ctor();
    }

    // Allows plugins/extensions without modifying the factory.
    public void Register(string reportType, Func<IReportGenerator> ctor) => _generators[reportType] = ctor;
}

// Usage
var factory = new ReportFactory();
var generator = factory.Create("pdf");
var report = generator.Generate(new Dictionary<string, object> { ["title"] = "Sales Report" });
```

**Benefits:** Easy to add new types, extensible via registration, follows Open/Closed Principle.

---

## Builder Pattern

**WRONG (telescoping constructor):**
```csharp
public class DatabaseConnection
{
    public DatabaseConnection(string host, int port, string username, string password,
        string database, bool sslEnabled = false, int timeout = 30, int maxConnections = 10,
        int retryAttempts = 3, int retryDelay = 5, bool autoCommit = true, bool readOnly = false)
    {
        // Too many parameters! Hard to use correctly.
    }
}
```

**CORRECT (Builder with fluent method chaining):**
```csharp
public sealed record DatabaseConnection(
    string Host,
    int Port,
    string Username,
    string Password,
    string Database,
    bool SslEnabled = false,
    int ConnectionTimeout = 30,
    int MaxConnections = 10);

public class DatabaseConnectionBuilder
{
    private string? _host;
    private int? _port;
    private string? _username;
    private string? _password;
    private string _database = "default";
    private bool _sslEnabled;
    private int _maxConnections = 10;

    public DatabaseConnectionBuilder Host(string host) { _host = host; return this; }
    public DatabaseConnectionBuilder Port(int port) { _port = port; return this; }

    public DatabaseConnectionBuilder Credentials(string username, string password)
    {
        _username = username;
        _password = password;
        return this;
    }

    public DatabaseConnectionBuilder EnableSsl() { _sslEnabled = true; return this; }
    public DatabaseConnectionBuilder PoolSize(int size) { _maxConnections = size; return this; }

    public DatabaseConnection Build()
    {
        if (_host is null || _port is null)
            throw new InvalidOperationException("Host and port are required");
        if (_username is null || _password is null)
            throw new InvalidOperationException("Credentials are required");

        return new DatabaseConnection(_host, _port.Value, _username, _password, _database,
            _sslEnabled, MaxConnections: _maxConnections);
    }
}

// Usage - clear, readable, hard to misuse
var prodConnection = new DatabaseConnectionBuilder()
    .Host("prod-db.example.com")
    .Port(5432)
    .Credentials("prod_user", "secure_password")
    .EnableSsl()
    .PoolSize(50)
    .Build();
```

**Benefits:** Readable, flexible, safe validation, self-documenting, easy to create variations.

---

## Dependency Injection

**WRONG (direct instantiation, tight coupling):**
```csharp
public class UserService
{
    private readonly PostgreSqlDatabase _db = new();
    private readonly SmtpEmailService _email = new();
    private readonly FileLogger _logger = new("/var/log/app.log");

    public void CreateUser(string username)
    {
        var user = new User(username);
        _db.Save(user);
        _email.Send(user.Email, "Welcome!");
        _logger.Log($"Created user: {username}");
    }
}
```

**CORRECT (constructor injection, registered with the DI container):**
```csharp
public interface IDatabase { void Save(User user); }
public interface IEmailService { void Send(string email, string message); }
public interface IAppLogger { void Log(string message); }

public class UserService
{
    private readonly IDatabase _db;
    private readonly IEmailService _email;
    private readonly IAppLogger _logger;

    // Dependencies injected - loose coupling, testable
    public UserService(IDatabase db, IEmailService email, IAppLogger logger)
    {
        _db = db;
        _email = email;
        _logger = logger;
    }

    public void CreateUser(string username)
    {
        var user = new User(username);
        _db.Save(user);
        _email.Send(user.Email, "Welcome!");
        _logger.Log($"Created user: {username}");
    }
}

// Composition root (e.g. Program.cs)
builder.Services.AddScoped<IDatabase, PostgreSqlDatabase>();
builder.Services.AddScoped<IEmailService, SmtpEmailService>();
builder.Services.AddSingleton<IAppLogger, FileLogger>();
builder.Services.AddScoped<UserService>();

// Easy to test with mocks (e.g. Moq)
var mockDb = new Mock<IDatabase>();
var service = new UserService(mockDb.Object, Mock.Of<IEmailService>(), Mock.Of<IAppLogger>());
service.CreateUser("test");
mockDb.Verify(d => d.Save(It.IsAny<User>()), Times.Once);
```

**Benefits:** Testable, flexible, loosely coupled, explicit dependencies.

---

## Singleton Pattern (Anti-Pattern Warning)

**Singletons are usually unnecessary in C#** — the built-in DI container already manages instance lifetime. Prefer these alternatives, in order:

**Alternative 1: DI container singleton lifetime (best!):**
```csharp
// Program.cs - container manages a single shared instance, still testable via interface
builder.Services.AddSingleton<IDatabasePool, DatabasePool>();
```

**Alternative 2: Constructor injection of a shared instance:**
```csharp
public class UserService
{
    public UserService(IDatabasePool dbPool) // Injected "singleton" - testable!
    {
        _dbPool = dbPool;
    }
}
```

**If you must use the classic Singleton (thread-safe, last resort):**
```csharp
public sealed class Singleton
{
    private static readonly Lazy<Singleton> _instance = new(() => new Singleton());
    public static Singleton Instance => _instance.Value;

    private Singleton() { }
}
```

## C#-Specific Tips
- **`Func<T>` dictionaries** are a clean way to implement Factory Method without a switch statement.
- **`record` types with a fluent Builder class** give immutable, validated construction.
- **Built-in DI container** (`IServiceCollection`) is the idiomatic way to do dependency injection — avoid hand-rolled service locators.
- **`AddSingleton`/`AddScoped`/`AddTransient`** cover almost all "singleton" needs — avoid the classic Singleton pattern unless the container isn't available.
- **`Lazy<T>`** provides thread-safe lazy initialization when a manual singleton is unavoidable.
