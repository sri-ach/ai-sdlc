# Creational Patterns — Java Examples

Idiomatic Java implementations for each creational pattern.

## Factory Method Pattern

**WRONG (if-else chain):**
```java
public class ReportService {
    public byte[] generate(String reportType, Map<String, Object> data) {
        if (reportType.equals("pdf")) {
            return new PdfGenerator().create(data);
        } else if (reportType.equals("html")) {
            return new HtmlGenerator().create(data);
        } else {
            throw new IllegalArgumentException("Unknown type: " + reportType);
        }
    }
}
```

**CORRECT (registry map + DI-friendly factory):**
```java
public interface ReportGenerator {
    byte[] generate(Map<String, Object> data);
}

public class PdfReportGenerator implements ReportGenerator {
    public byte[] generate(Map<String, Object> data) {
        return "PDF content".getBytes(StandardCharsets.UTF_8);
    }
}

public class HtmlReportGenerator implements ReportGenerator {
    public byte[] generate(Map<String, Object> data) {
        return "<html>Report</html>".getBytes(StandardCharsets.UTF_8);
    }
}

public class ReportFactory {
    private final Map<String, Supplier<ReportGenerator>> generators = new HashMap<>(Map.of(
            "pdf", PdfReportGenerator::new,
            "html", HtmlReportGenerator::new
    ));

    public ReportGenerator create(String reportType) {
        Supplier<ReportGenerator> ctor = generators.get(reportType);
        if (ctor == null) {
            throw new IllegalArgumentException(
                    "Unknown report type: " + reportType + ". Available: " + generators.keySet());
        }
        return ctor.get();
    }

    // Allows plugins/extensions without modifying the factory.
    public void register(String reportType, Supplier<ReportGenerator> ctor) {
        generators.put(reportType, ctor);
    }
}

// Usage
ReportFactory factory = new ReportFactory();
ReportGenerator generator = factory.create("pdf");
byte[] report = generator.generate(Map.of("title", "Sales Report"));
```

**Benefits:** Easy to add new types, extensible via registration, follows Open/Closed Principle.

---

## Builder Pattern

**WRONG (telescoping constructor):**
```java
public class DatabaseConnection {
    public DatabaseConnection(String host, int port, String username, String password,
            String database, boolean sslEnabled, int timeout, int maxConnections,
            int retryAttempts, int retryDelay, boolean autoCommit, boolean readOnly) {
        // Too many parameters! Hard to use correctly.
    }
}
```

**CORRECT (Builder with fluent method chaining):**
```java
public record DatabaseConnection(
        String host,
        int port,
        String username,
        String password,
        String database,
        boolean sslEnabled,
        int connectionTimeout,
        int maxConnections) {

    public static class Builder {
        private String host;
        private Integer port;
        private String username;
        private String password;
        private String database = "default";
        private boolean sslEnabled = false;
        private int connectionTimeout = 30;
        private int maxConnections = 10;

        public Builder host(String host) { this.host = host; return this; }
        public Builder port(int port) { this.port = port; return this; }

        public Builder credentials(String username, String password) {
            this.username = username;
            this.password = password;
            return this;
        }

        public Builder enableSsl() { this.sslEnabled = true; return this; }
        public Builder poolSize(int size) { this.maxConnections = size; return this; }

        public DatabaseConnection build() {
            if (host == null || port == null) {
                throw new IllegalStateException("Host and port are required");
            }
            if (username == null || password == null) {
                throw new IllegalStateException("Credentials are required");
            }
            return new DatabaseConnection(host, port, username, password, database,
                    sslEnabled, connectionTimeout, maxConnections);
        }
    }
}

// Usage - clear, readable, hard to misuse
DatabaseConnection prodConnection = new DatabaseConnection.Builder()
        .host("prod-db.example.com")
        .port(5432)
        .credentials("prod_user", "secure_password")
        .enableSsl()
        .poolSize(50)
        .build();
```

**Benefits:** Readable, flexible, safe validation, self-documenting, easy to create variations.

---

## Dependency Injection

**WRONG (direct instantiation, tight coupling):**
```java
public class UserService {
    private final PostgreSqlDatabase db = new PostgreSqlDatabase();
    private final SmtpEmailService email = new SmtpEmailService();
    private final FileLogger logger = new FileLogger("/var/log/app.log");

    public void createUser(String username) {
        User user = new User(username);
        db.save(user);
        email.send(user.getEmail(), "Welcome!");
        logger.log("Created user: " + username);
    }
}
```

**CORRECT (constructor injection, wired by a DI container or composition root):**
```java
public interface Database { void save(User user); }
public interface EmailService { void send(String email, String message); }
public interface AppLogger { void log(String message); }

public class UserService {
    private final Database db;
    private final EmailService email;
    private final AppLogger logger;

    // Dependencies injected - loose coupling, testable
    public UserService(Database db, EmailService email, AppLogger logger) {
        this.db = db;
        this.email = email;
        this.logger = logger;
    }

    public void createUser(String username) {
        User user = new User(username);
        db.save(user);
        email.send(user.getEmail(), "Welcome!");
        logger.log("Created user: " + username);
    }
}

// Composition root (e.g. Spring @Configuration, Guice Module, or manual wiring in main())
Database db = new PostgreSqlDatabase();
EmailService email = new SmtpEmailService();
AppLogger logger = new FileLogger("/var/log/app.log");
UserService service = new UserService(db, email, logger);

// Easy to test with mocks (e.g. Mockito)
Database mockDb = mock(Database.class);
UserService testService = new UserService(mockDb, mock(EmailService.class), mock(AppLogger.class));
testService.createUser("test");
verify(mockDb, times(1)).save(any(User.class));
```

**Benefits:** Testable, flexible, loosely coupled, explicit dependencies.

---

## Singleton Pattern (Anti-Pattern Warning)

**Singletons are usually unnecessary in Java** — a DI container (Spring's default singleton-scoped bean, Guice's `@Singleton`) already manages instance lifetime. Prefer these alternatives, in order:

**Alternative 1: DI container singleton scope (best!):**
```java
// Spring - singleton is the default bean scope, still testable via interface
@Component
public class DatabasePool implements IDatabasePool { /* ... */ }
```

**Alternative 2: Constructor injection of a shared instance:**
```java
public class UserService {
    private final DatabasePool dbPool;

    public UserService(DatabasePool dbPool) { // Injected "singleton" - testable!
        this.dbPool = dbPool;
    }
}
```

**If you must use the classic Singleton (thread-safe, last resort):**
```java
public final class Singleton {
    private static volatile Singleton instance;

    private Singleton() { }

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}

// Or, simpler and just as thread-safe: a single-element enum
public enum EnumSingleton {
    INSTANCE;
    public void doWork() { /* ... */ }
}
```

## Java-Specific Tips
- **`Map<String, Supplier<T>>` registries** are a clean way to implement Factory Method without an if-else/switch chain.
- **`record` types with a nested `Builder` class** give immutable, validated construction.
- **DI frameworks** (Spring, Guice, CDI/Jakarta EE) are the idiomatic way to do dependency injection — avoid hand-rolled service locators.
- **Spring's default singleton bean scope** (or Guice `@Singleton`) covers almost all "singleton" needs — avoid the classic double-checked-locking Singleton unless no container is available.
- **Single-element `enum`** is the simplest thread-safe classic Singleton implementation when a container truly isn't an option.

## References
- **Python**: [python-examples.md](./python-examples.md) · [creational-design-patterns.md](./creational-design-patterns.md)
- **C#**: [csharp-examples.md](./csharp-examples.md)
- **Java**: this file
