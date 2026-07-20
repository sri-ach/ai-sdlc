---
name: creational-patterns
description: "Apply creational design patterns for flexible object creation in Python, Go, or C#. Detect opportunities for factory methods, builders, and dependency injection. Warn against singleton anti-patterns and service locators."
---

# Creational Design Patterns Expert

Apply creational patterns for flexible object creation and construction. The guidance below (triggers, decision tree, detection heuristics, checklists) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "factory", "builder", "singleton", "dependency injection", "create", "instantiate", "construction"
- **Code smells**: Complex constructors (>5 params), if-elif chains for object creation, global variables, direct dependency instantiation

## Core Patterns

### 1. Factory Method Pattern
**Define an interface for creating objects, let subclasses/registry decide which class to instantiate.**

**Detect:** Multiple if-elif chains for instantiation; type string/enum determines object type; adding new types requires modifying existing code; similar creation logic duplicated.

**Benefits:** Easy to add new types, extensible via registration, follows Open/Closed Principle.

**Examples:** [Python](./references/python-examples.md#factory-method-pattern) · [Go](./references/golang-examples.md#factory-method-pattern) · [C#](./references/csharp-examples.md#factory-method-pattern)

---

### 2. Builder Pattern
**Construct complex objects step-by-step with a fluent interface.**

**Detect:** Constructors with >4-5 params; many optional params with complex defaults; multi-step object init; difficulty creating object variations.

**Benefits:** Readable, flexible, safe validation, self-documenting, easy to create variations.

**Examples:** [Python](./references/python-examples.md#builder-pattern) · [Go](./references/golang-examples.md#builder-pattern) · [C#](./references/csharp-examples.md#builder-pattern)

---

### 3. Dependency Injection
**Provide dependencies from outside rather than creating them internally.**

**Detect:** Objects creating own dependencies; direct service instantiation inside classes; hard to test; global service/resource access.

**Benefits:** Testable, flexible, loosely coupled, explicit dependencies.

**Examples:** [Python](./references/python-examples.md#dependency-injection) · [Go](./references/golang-examples.md#dependency-injection) · [C#](./references/csharp-examples.md#dependency-injection)

---

### 4. Singleton Pattern (⚠️ ANTI-PATTERN WARNING)

**Singletons are often an anti-pattern because they:**
- Make testing difficult (global mutable state)
- Hide dependencies (violate Dependency Inversion Principle)
- Introduce tight coupling
- Are difficult to parallelize
- Can lead to bugs in multi-threaded environments

**Consider alternatives first, in order:** a language-native "single instance created once at the composition root" approach (e.g. Python module-level instance, Go instance built in `main`, C# DI container singleton lifetime), then **Dependency Injection** passing that instance around. Only fall back to a classic thread-safe Singleton if neither works — see the language reference for idiomatic alternatives and the last-resort implementation.

**Only use Singleton if:**
- Truly need exactly one instance (rare!)
- Can't use a module/composition-root instance
- Can't use dependency injection
- Understand the testability cost

**Examples:** [Python](./references/python-examples.md#singleton-pattern-anti-pattern-warning) · [Go](./references/golang-examples.md#singleton-pattern-anti-pattern-warning) · [C#](./references/csharp-examples.md#singleton-pattern-anti-pattern-warning)

---

## Language Examples

Load the reference file matching the file you're working in — each covers all 4 patterns with idiomatic WRONG/CORRECT code and language-specific tips:

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) (or [creational-design-patterns.md](./references/creational-design-patterns.md) for deeper, real-world examples) |
| Go | `.go` | [golang-examples.md](./references/golang-examples.md) |
| C# | `.cs` | [csharp-examples.md](./references/csharp-examples.md) |

## Pattern Selection Decision Tree

Use this tree when addressing object creation questions:

1. **Does code create different types at runtime?**
   → **Factory Method Pattern** (dictionary registry)

2. **Does constructor have >4 parameters?**
   → **Builder Pattern** (fluent interface)

3. **Is there exactly one instance needed globally?**
   - First: Try **module-level instance**
   - Second: Consider **Dependency Injection**
   - Last resort: **Singleton** (explain drawbacks)

4. **Does class create its own dependencies?**
   → **Dependency Injection** (always!)

5. **Is object creation complex or multi-step?**
   → **Builder** or **Factory Method**

## Anti-Patterns to Avoid

- **Service Locator** (hidden dependencies) - A class pulling dependencies from a global registry (`ServiceLocator.get('database')`) instead of receiving them via constructor. Hides what a class actually needs and makes testing harder. Use explicit constructor injection instead.
- **Global mutable variables** - Lazily-initialized global state guarded by `if _instance is None` checks scattered through the codebase. Prefer a single instance created once at the composition root (module-level instance / `main` / DI container) and passed down explicitly.

## Response Format

When addressing creational pattern opportunities:

1. **Identify the pattern need** - "This code could benefit from [Pattern] because..."
2. **Explain the problem** - List current issues
3. **Provide pattern-based solution** - Show concrete implementation in the language of the active file, using the matching reference above
4. **Explain benefits** - How pattern solves problems

## Language-Specific Tips

- **Python:** Dictionary-based registries for Factory Method; `dataclasses(frozen=True)` for immutable Builder products; `Protocol` (PEP 544) for dependency interfaces; module-level instances instead of Singleton; `functools.cached_property` for lazy init. Full list in [python-examples.md](./references/python-examples.md).
- **Go:** Functional options (`type Option func(*T)`) as the idiomatic Builder; interfaces + constructor functions (`NewXxx(deps...) *Xxx`) as idiomatic DI; map of constructor functions for Factory registries; `sync.Once` only as a last resort for package-level singletons. Full list in [golang-examples.md](./references/golang-examples.md#go-specific-tips).
- **C#:** `Func<T>` dictionaries for Factory Method; fluent Builder over `record` types; built-in DI container (`IServiceCollection`) instead of hand-rolled service locators; `AddSingleton`/`AddScoped`/`AddTransient` instead of the classic Singleton pattern. Full list in [csharp-examples.md](./references/csharp-examples.md#c-specific-tips).

## When NOT to Use Patterns

Don't over-engineer:
- **Simple object creation** - Use direct instantiation or dataclass/struct defaults
- **2-3 constructor parameters** - Default arguments are sufficient
- **One-time use code** - Scripts, migrations - keep simple!
- **No changing requirements** - YAGNI principle

---

Remember: Dependency Injection is almost always beneficial. Singleton is almost always an anti-pattern. Use a composition-root instance or DI instead!

## References
- **Python (concise)**: [python-examples.md](./references/python-examples.md)
- **Python (real-world)**: [creational-design-patterns.md](./references/creational-design-patterns.md) - Larger, multi-class scenarios for Factory Method, Builder, and DI (no repeated definitions/WRONG-CORRECT basics — those live in python-examples.md and above; Singleton alternatives are fully covered in python-examples.md, so no separate real-world example is needed)
- **Go**: [golang-examples.md](./references/golang-examples.md)
- **C#**: [csharp-examples.md](./references/csharp-examples.md)
- **Python Patterns**: https://refactoring.guru/design-patterns/python
- **Go Patterns**: https://refactoring.guru/design-patterns/go
- **C# Patterns**: https://refactoring.guru/design-patterns/csharp
- **Gang of Four Book**: "Design Patterns: Elements of Reusable Object-Oriented Software" by Gamma et al. (classic patterns reference)