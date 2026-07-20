# SOLID Principles — C# Examples

C# supports classes, interfaces, and abstract classes directly, so these examples map closely to the classic GoF/SOLID shape.

## Single Responsibility Principle (SRP)

**WRONG:**
```csharp
public class UserManager
{
    public void CreateUser(string username, string email, string password)
    {
        if (!email.Contains("@"))
            throw new ArgumentException("Invalid email");

        var hashed = Convert.ToBase64String(
            SHA256.HashData(Encoding.UTF8.GetBytes(password)));

        db.Execute("INSERT INTO users VALUES (@u, @e, @p)", username, email, hashed);

        SendWelcomeEmail(email);
        Logger.Log($"User {username} created");
    }
}
```

**CORRECT:**
```csharp
public record User(string Username, string Email, string HashedPassword);

public class EmailValidator
{
    public bool IsValid(string email) => email.Contains('@');
}

public class PasswordHasher
{
    public string Hash(string password) =>
        Convert.ToBase64String(SHA256.HashData(Encoding.UTF8.GetBytes(password)));
}

public interface IUserRepository
{
    void Save(User user);
}

public interface IWelcomeEmailService
{
    void Send(string email);
}

public class UserService
{
    private readonly IUserRepository _repository;
    private readonly EmailValidator _validator;
    private readonly PasswordHasher _hasher;
    private readonly IWelcomeEmailService _emailService;

    public UserService(IUserRepository repository, EmailValidator validator,
        PasswordHasher hasher, IWelcomeEmailService emailService)
    {
        _repository = repository;
        _validator = validator;
        _hasher = hasher;
        _emailService = emailService;
    }

    public User CreateUser(string username, string email, string password)
    {
        if (!_validator.IsValid(email))
            throw new ArgumentException("Invalid email");

        var user = new User(username, email, _hasher.Hash(password));
        _repository.Save(user);
        _emailService.Send(email);
        return user;
    }
}
```

---

## Open/Closed Principle (OCP)

**WRONG:**
```csharp
public class ReportGenerator
{
    public string Generate(Dictionary<string, object> data, string reportType)
    {
        switch (reportType)
        {
            case "pdf": return GeneratePdf(data);
            case "html": return GenerateHtml(data);
            // Must modify this method for each new type!
            default: throw new ArgumentException($"Unknown type: {reportType}");
        }
    }
}
```

**CORRECT (interface + factory registry):**
```csharp
public interface IReportGenerator
{
    string Generate(Dictionary<string, object> data);
}

public class PdfReportGenerator : IReportGenerator
{
    public string Generate(Dictionary<string, object> data) => $"PDF: {data}";
}

public class HtmlReportGenerator : IReportGenerator
{
    public string Generate(Dictionary<string, object> data) => $"<html>{data}</html>";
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
        if (!_generators.TryGetValue(reportType, out var factory))
            throw new ArgumentException($"Unknown type: {reportType}");
        return factory();
    }

    // Allows extension without modification!
    public void Register(string reportType, Func<IReportGenerator> factory) =>
        _generators[reportType] = factory;
}
```

---

## Liskov Substitution Principle (LSP)

**WRONG (classic Square/Rectangle problem):**
```csharp
public class Rectangle
{
    public virtual double Width { get; set; }
    public virtual double Height { get; set; }
    public double GetArea() => Width * Height;
}

public class Square : Rectangle
{
    public override double Width
    {
        get => base.Width;
        set { base.Width = value; base.Height = value; } // violates LSP
    }
    public override double Height
    {
        get => base.Height;
        set { base.Width = value; base.Height = value; }
    }
}

void ProcessRectangle(Rectangle rect)
{
    rect.Width = 5;
    rect.Height = 10;
    Debug.Assert(rect.GetArea() == 50); // Fails for Square!
}
```

**CORRECT:**
```csharp
public abstract class Shape
{
    public abstract double GetArea();
}

public class Rectangle : Shape
{
    public double Width { get; set; }
    public double Height { get; set; }
    public override double GetArea() => Width * Height;
}

public class Square : Shape
{
    public double Side { get; set; }
    public override double GetArea() => Side * Side;
}

// Works with common abstraction - no shared Width/Height contract to break
double ProcessShape(Shape shape) => shape.GetArea();
```

---

## Interface Segregation Principle (ISP)

**WRONG:**
```csharp
public interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
}

public class RobotWorker : IWorker
{
    public void Work() => Console.WriteLine("Robot working");
    public void Eat() => throw new NotSupportedException("Robots don't eat");
    public void Sleep() => throw new NotSupportedException("Robots don't sleep");
}
```

**CORRECT (segregated interfaces):**
```csharp
public interface IWorkable { void Work(); }
public interface IEatable { void Eat(); }
public interface ISleepable { void Sleep(); }

public class HumanWorker : IWorkable, IEatable, ISleepable
{
    public void Work() => Console.WriteLine("Human working");
    public void Eat() => Console.WriteLine("Human eating");
    public void Sleep() => Console.WriteLine("Human sleeping");
}

public class RobotWorker : IWorkable
{
    public void Work() => Console.WriteLine("Robot working");
    public void Recharge() => Console.WriteLine("Robot recharging");
}

void ManageWork(IWorkable worker) => worker.Work();
void ManageBreak(IEatable worker) => worker.Eat(); // RobotWorker can't be passed here - by design
```

---

## Dependency Inversion Principle (DIP)

**WRONG:**
```csharp
public class UserService
{
    private readonly SqlDatabase _db = new();          // concrete - tight coupling!
    private readonly SmtpEmailService _email = new();

    public void CreateUser(string username)
    {
        var user = new User(username);
        _db.Save(user);
        _email.Send(user.Email, "Welcome");
    }
}
```

**CORRECT (constructor injection against abstractions):**
```csharp
public interface IDatabase
{
    void Save(User user);
}

public interface IEmailService
{
    void Send(string to, string message);
}

public class UserService
{
    private readonly IDatabase _db;
    private readonly IEmailService _email;

    public UserService(IDatabase db, IEmailService email)
    {
        _db = db;
        _email = email;
    }

    public void CreateUser(string username)
    {
        var user = new User(username);
        _db.Save(user);
        _email.Send(user.Email, "Welcome");
    }
}

// Composition root (e.g. Program.cs with Microsoft.Extensions.DependencyInjection)
var services = new ServiceCollection();
services.AddSingleton<IDatabase, SqlDatabase>();
services.AddSingleton<IEmailService, SmtpEmailService>();
services.AddScoped<UserService>();

// Trivial to test with mocks (e.g. Moq)
var mockDb = new Mock<IDatabase>();
var mockEmail = new Mock<IEmailService>();
var service = new UserService(mockDb.Object, mockEmail.Object);
```

## C#-Specific Tips
- Use interfaces (`I` prefix by convention) for every dependency you inject — enables both DIP and easy mocking (Moq, NSubstitute).
- Prefer `Microsoft.Extensions.DependencyInjection` (or another DI container) as the composition root instead of manual `new`-ing dependencies.
- `sealed` classes/methods can help enforce LSP by preventing further overriding once a contract is finalized.
- Favor small, focused interfaces over one large interface — C# allows multiple interface implementation, so ISP splits are cheap.
- Records (`record`) are a good fit for SRP-focused, immutable data-only types.
