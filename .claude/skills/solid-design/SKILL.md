---
name: solid-design
description: "Apply SOLID principles when designing, reviewing, or refactoring code in Python, Go, or C#. Detect violations like classes with multiple responsibilities, if-elif/switch chains on types, forced empty implementations, fat interfaces, and direct dependency instantiation."
---

# SOLID Design Principles Expert

Apply SOLID principles when reviewing, designing, or refactoring code. The guidance below (triggers, decision tree, detection heuristics, red flags) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "SOLID", "single responsibility", "open/closed", "dependency injection", "interface", "abstraction", "design principle", "refactor", "architecture"
- **Code smells**: Long classes, "Manager"/"Handler" names, if-elif or switch chains on type, type checks used to pick behavior, methods that throw/panic because they don't apply, tight coupling

## Core Principles

### 1. Single Responsibility Principle (SRP)
**A class/type should have one, and only one, reason to change.**

**Detect violations:** Multiple unrelated methods; "Manager"/"Handler"/"Utility" names; methods >30 lines; imports from many domains; >5-7 public methods.

**Benefits:** Each class/type has one responsibility, easy to test, reusable components.

**Examples:** [Python](./references/python-examples.md#single-responsibility-principle-srp) · [Go](./references/golang-examples.md#single-responsibility-principle-srp) · [C#](./references/csharp-examples.md#single-responsibility-principle-srp)

---

### 2. Open/Closed Principle (OCP)
**Software entities should be open for extension but closed for modification.**

**Detect violations:** Long if-elif/switch chains on type; adding new types requires editing existing methods; type checks to select behavior.

**Benefits:** Add new types without modifying existing code, extensible via registration/polymorphism.

**Examples:** [Python](./references/python-examples.md#openclosed-principle-ocp) · [Go](./references/golang-examples.md#openclosed-principle-ocp) · [C#](./references/csharp-examples.md#openclosed-principle-ocp)

---

### 3. Liskov Substitution Principle (LSP)
**Objects/implementations of an abstraction should be replaceable with one another without breaking the application.**

**Detect violations:** Subclass/implementation throws or panics for methods the abstraction promises; requires type checks to special-case a specific implementation; method contracts change (strengthened preconditions/weakened postconditions).

**Benefits:** Polymorphism works correctly, no unexpected behaviors when swapping implementations.

**Examples:** [Python](./references/python-examples.md#liskov-substitution-principle-lsp) · [Go](./references/golang-examples.md#liskov-substitution-principle-lsp) · [C#](./references/csharp-examples.md#liskov-substitution-principle-lsp)

---

### 4. Interface Segregation Principle (ISP)
**Clients should not be forced to depend on interfaces/methods they do not use.**

**Detect violations:** Fat interfaces/base classes; implementations with empty/stub/throwing methods; optional methods bolted onto a shared contract.

**Benefits:** Focused interfaces, no forced implementations, clear contracts.

**Examples:** [Python](./references/python-examples.md#interface-segregation-principle-isp) · [Go](./references/golang-examples.md#interface-segregation-principle-isp) · [C#](./references/csharp-examples.md#interface-segregation-principle-isp)

---

### 5. Dependency Inversion Principle (DIP)
**Depend on abstractions, not concretions. High-level modules should not depend on low-level modules.**

**Detect violations:** Classes/types instantiating dependencies internally; hard-coded concrete imports; hard to test; tight coupling between layers.

**Benefits:** Testable, flexible, loosely coupled, easy to swap implementations.

**Examples:** [Python](./references/python-examples.md#dependency-inversion-principle-dip) · [Go](./references/golang-examples.md#dependency-inversion-principle-dip) · [C#](./references/csharp-examples.md#dependency-inversion-principle-dip)

---

## Quick Decision Tree

When reviewing code, check:

1. **Multiple responsibilities in one class/type?** → Violates SRP
   - Split into focused classes/types; use dependency injection for composition
2. **if-elif/switch chains on type?** → Violates OCP
   - Use a Factory/registry keyed by type, or Strategy pattern for the varying behavior
3. **Implementation throws/panics for an inherited or interface method?** → Violates LSP
   - Redesign the abstraction hierarchy; prefer composition over inheritance
4. **Fat interface forcing stub/empty methods?** → Violates ISP
   - Split into multiple focused interfaces/protocols
5. **Direct instantiation of dependencies?** → Violates DIP
   - Use constructor injection; define an interface/protocol for the dependency; wire concrete types only at the composition root

## Language Examples

Load the reference file matching the file you're working in — each covers all 5 principles with idiomatic WRONG/CORRECT code:

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) (or [solid-design-principles.md](./references/solid-design-principles.md) for a deeper real-world example + IDE/tooling support) |
| Go | `.go` | [golang-examples.md](./references/golang-examples.md) |
| C# | `.cs` | [csharp-examples.md](./references/csharp-examples.md) |

## Response Format

When identifying SOLID violations:

1. **Identify violation** - "This code violates [Principle] because..."
2. **Explain impact** - List specific problems
3. **Provide refactored solution** - Show concrete code in the language of the active file, using the matching reference above
4. **Explain benefits** - How refactoring solves the problems

## Language-Specific Tips

- **Python:** `Protocol` (PEP 544) for structural/duck-typed interfaces; `ABC` for explicit contracts; `dataclasses` for data-only classes (SRP); type hints + `mypy --strict` to catch DIP/LSP/ISP issues. Full details in [python-examples.md](./references/python-examples.md) and [solid-design-principles.md](./references/solid-design-principles.md).
- **Go:** No classes/inheritance — interfaces are satisfied implicitly, so define small consumer-side interfaces (1-3 methods) for ISP; constructor functions (`NewX(deps...)`) are the idiomatic DI mechanism; LSP violations show up as panicking/no-op methods on an interface implementation, not overridden methods. Full details in [golang-examples.md](./references/golang-examples.md#go-specific-tips).
- **C#:** Interfaces (`I`-prefixed) for every injected dependency; a DI container (e.g. `Microsoft.Extensions.DependencyInjection`) as the composition root; `sealed` to lock down a finalized contract; multiple interface implementation makes ISP splits cheap. Full details in [csharp-examples.md](./references/csharp-examples.md#c-specific-tips).

## When NOT to Apply SOLID

Don't over-engineer:
- **Simple scripts** - Direct code is fine
- **Prototypes** - YAGNI (You Aren't Gonna Need It)
- **Stable, single-use code** - No expected changes
- **Performance-critical** - Profile first
- **Small types** (<100 lines with clear purpose)

## Red Flags Summary

**SRP:** "Manager"/"Handler" names, methods >30 lines, >7 public methods, multiple unrelated imports
**OCP:** if-elif/switch chains on types, type checks to select behavior
**LSP:** Methods that throw/panic instead of implementing the contract, type checks to detect a specific implementation
**ISP:** Empty/stub method implementations, fat base classes/interfaces
**DIP:** Direct instantiation inside classes/types, hard to test

## References
- **Python**: [python-examples.md](./references/python-examples.md) · [solid-design-principles.md](./references/solid-design-principles.md) (real-world example + IDE/tooling)
- **Go**: [golang-examples.md](./references/golang-examples.md)
- **C#**: [csharp-examples.md](./references/csharp-examples.md)
- **Book**: "Clean Architecture" by Robert C. Martin
- **SOLID in Python**: https://realpython.com/solid-principles-python/