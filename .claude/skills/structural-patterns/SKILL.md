---
name: structural-patterns
description: "Apply structural design patterns for object composition in Python, Go, or C#. Detect opportunities for adapters (interface conversion), decorators (dynamic behavior), facades (simplification), proxies (access control), and composites (tree structures)."
---

# Structural Design Patterns Expert

Apply structural patterns for object composition and structure challenges. The guidance below (triggers, decision guide, detection heuristics, checklists) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "adapter", "wrapper", "decorator", "facade", "proxy", "composite", "tree structure", "composition"
- **Code smells**: Incompatible interfaces, class explosion from features, complex subsystem coordination, expensive object init, tree/hierarchy handling

## Pattern Selection Guide

**Need to integrate incompatible interfaces?** → **Adapter**
**Need to add behavior dynamically?** → **Decorator**
**Need to simplify complex subsystem?** → **Facade**
**Need to control access or delay initialization?** → **Proxy**
**Need to represent part-whole hierarchy?** → **Composite**

## Core Patterns

### 1. Adapter Pattern
**Convert the interface of a class into another interface clients expect.**

**Detect:** Third-party libs with incompatible interfaces; legacy code that can't be modified; multiple systems needing unified interface; interface version mismatches.

**Benefits:** Legacy code works with new interface, client unchanged, easy to swap implementations.

**Checklist:** Adapter only translates interfaces (no business logic) · Uses composition to hold adaptee · Maintains same interface as target.

**Examples:** [Python](./references/python-examples.md#adapter-pattern) · [Go](./references/golang-examples.md#adapter-pattern) · [C#](./references/csharp-examples.md#adapter-pattern)

---

### 2. Decorator Pattern
**Attach additional responsibilities to an object dynamically.**

**Detect:** Features needed at runtime; class explosion from subclassing combos; cross-cutting concerns (logging, caching, auth); middleware/plugin systems.

**Benefits:** No class explosion, add/remove features at runtime, easy to combine, each decorator focuses on one feature.

**Checklist:** Each decorator has single responsibility · Composable in any order · Uses composition over inheritance.

**Examples:** [Python](./references/python-examples.md#decorator-pattern) · [Go](./references/golang-examples.md#decorator-pattern) · [C#](./references/csharp-examples.md#decorator-pattern)

---

### 3. Facade Pattern
**Provide a simplified interface to a complex subsystem.**

**Detect:** Complex subsystems with many components; client code with intricate coordination logic; need simplified API for common workflows; too many dependencies in client code.

**Benefits:** Simplified client code, encapsulated complexity, common workflows easy to use, subsystems still accessible directly if needed.

**Checklist:** Provides simplified, workflow-oriented methods · Delegates to subsystem components · Doesn't prevent direct subsystem access.

**Examples:** [Python](./references/python-examples.md#facade-pattern) · [Go](./references/golang-examples.md#facade-pattern) · [C#](./references/csharp-examples.md#facade-pattern)

---

### 4. Proxy Pattern
**Provide a surrogate or placeholder for another object to control access.**

**Detect:** Expensive object initialization (lazy loading); access control or security needed; caching expensive operations; remote object access; logging/monitoring.

**Benefits:** Same interface as real object, transparent lazy loading/access control/caching.

**Checklist:** Same interface as real object · Contains only access control logic · Clear purpose (lazy, protection, caching, etc.) · Properly manages real object lifecycle.

**Examples:** [Python](./references/python-examples.md#proxy-pattern) · [Go](./references/golang-examples.md#proxy-pattern) · [C#](./references/csharp-examples.md#proxy-pattern)

---

### 5. Composite Pattern
**Compose objects into tree structures to represent part-whole hierarchies.**

**Detect:** Tree or hierarchical structures; part-whole relationships; need to treat individual and grouped objects uniformly; recursive operations on structures; if-else chains to handle leaves vs containers.

**Benefits:** Uniform interface for leaf and composite, recursive operations, easy to add new component types.

**Checklist:** Uniform interface for leaf and composite · Recursive operations work correctly · Leaf and composite properly distinguished.

**Examples:** [Python](./references/python-examples.md#composite-pattern) · [Go](./references/golang-examples.md#composite-pattern) · [C#](./references/csharp-examples.md#composite-pattern)

---

## Language Examples

Load the reference file matching the file you're working in — each covers all 5 patterns with idiomatic WRONG/CORRECT code and language-specific tips:

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) (or [structural-design-patterns.md](./references/structural-design-patterns.md) for deeper, real-world examples) |
| Go | `.go` | [golang-examples.md](./references/golang-examples.md) |
| C# | `.cs` | [csharp-examples.md](./references/csharp-examples.md) |

## Response Format

When addressing structural pattern opportunities:

1. **Identify the pattern need** - "This code could benefit from [Pattern] because..."
2. **Explain the problem** - List current issues
3. **Provide pattern-based solution** - Show concrete implementation in the language of the active file, using the matching reference above
4. **Explain benefits** - How pattern solves problems

## Language-Specific Tips

- **Python:** `Protocol`/`ABC` for interfaces; function decorators + `functools.wraps` for Decorator; `__getattr__` for dynamic proxying; duck typing. Full list in [python-examples.md](./references/python-examples.md).
- **Go:** No inheritance — struct embedding for Decorator/Adapter delegation; interfaces with implicit satisfaction; `sync.Once` for lazy-loading proxies; function types for middleware-style decorators. Full list in [golang-examples.md](./references/golang-examples.md#go-specific-tips).
- **C#:** `interface` + `sealed` classes for Adapter/Decorator/Composite; `abstract class` for shared decorator state; `Lazy<T>` for thread-safe lazy proxies; delegates (`Action<T>`/`Func<T>`) for lightweight middleware. Full list in [csharp-examples.md](./references/csharp-examples.md#c-specific-tips).

## When NOT to Use Patterns

Don't over-engineer:
- **Simple interfaces** - Direct usage is clearer
- **Stable subsystems** - Facade adds unnecessary layer
- **No access control needed** - Don't add Proxy
- **Flat structures** - Composite is overkill

---

Remember: Structural patterns are about simplifying relationships. Use them to reduce complexity, not create it!

## References
- **Python (concise)**: [python-examples.md](./references/python-examples.md)
- **Python (real-world)**: [structural-design-patterns.md](./references/structural-design-patterns.md) - Larger, multi-class scenarios for each pattern (no repeated definitions/WRONG-CORRECT basics — those live in python-examples.md and above)
- **Go**: [golang-examples.md](./references/golang-examples.md)
- **C#**: [csharp-examples.md](./references/csharp-examples.md)
- **Python Patterns**: https://refactoring.guru/design-patterns/python
- **Go Patterns**: https://refactoring.guru/design-patterns/go
- **C# Patterns**: https://refactoring.guru/design-patterns/csharp
- **Gang of Four Book**: "Design Patterns: Elements of Reusable Object-Oriented Software" by Gamma et al. (classic patterns reference)