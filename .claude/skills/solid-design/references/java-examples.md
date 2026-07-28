# SOLID Principles — Java Examples

Java supports classes, interfaces, and abstract classes directly, so these examples map closely to the classic GoF/SOLID shape.

## Single Responsibility Principle (SRP)

**WRONG:**
```java
public class UserManager {
    public void createUser(String username, String email, String password) {
        if (!email.contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }

        String hashed = hashPassword(password);

        db.execute("INSERT INTO users VALUES (?, ?, ?)", username, email, hashed);

        sendWelcomeEmail(email);
        logger.info("User " + username + " created");
    }
}
```

**CORRECT:**
```java
public record User(String username, String email, String hashedPassword) { }

public class EmailValidator {
    public boolean isValid(String email) {
        return email.contains("@") && email.split("@")[1].contains(".");
    }
}

public class PasswordHasher {
    public String hash(String password) {
        return Base64.getEncoder().encodeToString(
                MessageDigest.getInstance("SHA-256").digest(password.getBytes(StandardCharsets.UTF_8)));
    }
}

public interface UserRepository {
    void save(User user);
}

public interface WelcomeEmailService {
    void send(String email);
}

public class UserService {
    private final UserRepository repository;
    private final EmailValidator emailValidator;
    private final PasswordHasher passwordHasher;
    private final WelcomeEmailService emailService;

    public UserService(UserRepository repository, EmailValidator emailValidator,
                        PasswordHasher passwordHasher, WelcomeEmailService emailService) {
        this.repository = repository;
        this.emailValidator = emailValidator;
        this.passwordHasher = passwordHasher;
        this.emailService = emailService;
    }

    public User createUser(String username, String email, String password) {
        if (!emailValidator.isValid(email)) {
            throw new IllegalArgumentException("Invalid email");
        }

        User user = new User(username, email, passwordHasher.hash(password));
        repository.save(user);
        emailService.send(email);
        return user;
    }
}
```

---

## Open/Closed Principle (OCP)

**WRONG:**
```java
public class ReportGenerator {
    public String generate(Map<String, Object> data, String reportType) {
        if (reportType.equals("pdf")) {
            return generatePdf(data);
        } else if (reportType.equals("html")) {
            return generateHtml(data);
        }
        // Must modify this method for each new type!
        throw new IllegalArgumentException("Unknown type: " + reportType);
    }
}
```

**CORRECT (interface + factory registry):**
```java
public interface ReportGenerator {
    String generate(Map<String, Object> data);
}

public class PdfReportGenerator implements ReportGenerator {
    public String generate(Map<String, Object> data) {
        return "PDF: " + data;
    }
}

public class HtmlReportGenerator implements ReportGenerator {
    public String generate(Map<String, Object> data) {
        return "<html>" + data + "</html>";
    }
}

public class ReportFactory {
    private final Map<String, Supplier<ReportGenerator>> generators = new HashMap<>(Map.of(
            "pdf", PdfReportGenerator::new,
            "html", HtmlReportGenerator::new
    ));

    public ReportGenerator create(String reportType) {
        Supplier<ReportGenerator> factory = generators.get(reportType);
        if (factory == null) {
            throw new IllegalArgumentException("Unknown type: " + reportType);
        }
        return factory.get();
    }

    // Allows extension without modification!
    public void register(String reportType, Supplier<ReportGenerator> factory) {
        generators.put(reportType, factory);
    }
}
```

---

## Liskov Substitution Principle (LSP)

**WRONG (classic Square/Rectangle problem):**
```java
public class Rectangle {
    protected double width;
    protected double height;

    public void setWidth(double width) { this.width = width; }
    public void setHeight(double height) { this.height = height; }
    public double getArea() { return width * height; }
}

public class Square extends Rectangle {
    @Override
    public void setWidth(double width) {
        this.width = width;
        this.height = width; // violates LSP: behavior differs from parent
    }

    @Override
    public void setHeight(double height) {
        this.width = height;
        this.height = height;
    }
}

void processRectangle(Rectangle rect) {
    rect.setWidth(5);
    rect.setHeight(10);
    assert rect.getArea() == 50; // Fails for Square!
}
```

**CORRECT:**
```java
public interface Shape {
    double getArea();
}

public class Rectangle implements Shape {
    private final double width;
    private final double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double getArea() { return width * height; }
}

public class Square implements Shape {
    private final double side;

    public Square(double side) { this.side = side; }

    public double getArea() { return side * side; }
}

// Works with common abstraction - no shared setWidth/setHeight contract to break
double processShape(Shape shape) {
    return shape.getArea();
}
```

---

## Interface Segregation Principle (ISP)

**WRONG:**
```java
public interface Worker {
    void work();
    void eat();
    void sleep();
}

public class RobotWorker implements Worker {
    public void work() { System.out.println("Robot working"); }
    public void eat() { throw new UnsupportedOperationException("Robots don't eat"); }
    public void sleep() { throw new UnsupportedOperationException("Robots don't sleep"); }
}
```

**CORRECT (segregated interfaces):**
```java
public interface Workable { void work(); }
public interface Eatable { void eat(); }
public interface Sleepable { void sleep(); }

public class HumanWorker implements Workable, Eatable, Sleepable {
    public void work() { System.out.println("Human working"); }
    public void eat() { System.out.println("Human eating"); }
    public void sleep() { System.out.println("Human sleeping"); }
}

public class RobotWorker implements Workable {
    public void work() { System.out.println("Robot working"); }
    public void recharge() { System.out.println("Robot recharging"); }
}

void manageWork(Workable worker) { worker.work(); }
void manageBreak(Eatable worker) { worker.eat(); } // RobotWorker can't be passed here - by design
```

---

## Dependency Inversion Principle (DIP)

**WRONG:**
```java
public class UserService {
    private final PostgreSqlDatabase db = new PostgreSqlDatabase();     // concrete - tight coupling!
    private final SmtpEmailService email = new SmtpEmailService();

    public void createUser(String username) {
        User user = new User(username);
        db.save(user);
        email.send(user.getEmail(), "Welcome");
    }
}
```

**CORRECT (constructor injection against abstractions):**
```java
public interface Database {
    void save(User user);
}

public interface EmailService {
    void send(String to, String message);
}

public class UserService {
    private final Database db;
    private final EmailService email;

    public UserService(Database db, EmailService email) {
        this.db = db;
        this.email = email;
    }

    public void createUser(String username) {
        User user = new User(username);
        db.save(user);
        email.send(user.getEmail(), "Welcome");
    }
}

// Composition root (e.g. Spring @Configuration, or manual wiring in main())
Database db = new PostgreSqlDatabase();
EmailService email = new SmtpEmailService();
UserService service = new UserService(db, email);

// Trivial to test with mocks (e.g. Mockito)
Database mockDb = mock(Database.class);
EmailService mockEmail = mock(EmailService.class);
UserService testService = new UserService(mockDb, mockEmail);
```

## Java-Specific Tips
- Use interfaces for every dependency you inject — enables both DIP and easy mocking (Mockito, JMock).
- Prefer a DI framework (Spring, Guice, CDI) as the composition root instead of manual `new`-ing dependencies scattered through the codebase.
- `final` classes/methods help enforce LSP by preventing further overriding once a contract is finalized.
- Favor small, focused interfaces over one large interface — Java allows implementing multiple interfaces, so ISP splits are cheap.
- `record` types (Java 16+) are a good fit for SRP-focused, immutable data-only types.

## References
- **Python**: [python-examples.md](./python-examples.md) · [solid-design-principles.md](./solid-design-principles.md)
- **C#**: [csharp-examples.md](./csharp-examples.md)
- **Java**: this file
