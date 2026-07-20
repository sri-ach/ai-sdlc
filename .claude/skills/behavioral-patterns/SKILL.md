---
name: behavioral-patterns
description: "Apply behavioral design patterns for algorithms and object interactions in Python, Go, or C#. Detect opportunities for strategy (algorithms), observer (notifications), command (operations), template method (algorithm skeleton), and state (state-dependent behavior)."
---

# Behavioral Design Patterns Expert

Apply behavioral patterns for algorithms, object interactions, responsibility assignment. The guidance below (triggers, decision guide, detection heuristics, checklists) is language-agnostic; concrete code lives in per-language reference files under `references/` — see [Language Examples](#language-examples).

## When to Activate

Trigger when user mentions or code exhibits:
- **Keywords**: "strategy", "observer", "command", "template method", "state", "algorithm", "notification", "event", "listener", "undo/redo"
- **Code smells**: Large if-elif for behavior selection, manual notification chains, complex state conditionals, duplicated algorithm structures

## Pattern Selection Guide

**Multiple algorithms for same task?** → **Strategy**
**One object changes, many need notification?** → **Observer**
**Need to queue/undo operations?** → **Command**
**Same algorithm structure with variations?** → **Template Method**
**Behavior changes based on state?** → **State**
**Complex conditionals on type/state?** → **Strategy** (type-based) or **State** (state-based)

## Core Patterns

### 1. Strategy Pattern
**Define a family of algorithms, encapsulate each one, make them interchangeable.**

**Detect:** Large if-elif selecting algorithm by type; multiple methods with similar structure; algorithms swapped at runtime; complex conditional behavior selection.

**Benefits:** Easy to add new algorithms, testable strategies, no conditional logic, algorithms isolated.

**Examples:** [Python](./references/python-examples.md#strategy-pattern) · [Go](./references/golang-examples.md#strategy-pattern) · [C#](./references/csharp-examples.md#strategy-pattern)

---

### 2. Observer Pattern
**Define one-to-many dependency so when one object changes state, dependents notified automatically.**

**Detect:** Manual notification chains; objects reacting to state changes; pub/sub requirements; one change requiring many updates.

**Benefits:** Observers added/removed at runtime, subject doesn't know concrete observers, follows Open/Closed Principle.

**Watch for:** Observer references can leak memory if never detached — check the language reference for the idiomatic cleanup approach (e.g. `weakref` in Python).

**Examples:** [Python](./references/python-examples.md#observer-pattern) · [Go](./references/golang-examples.md#observer-pattern) · [C#](./references/csharp-examples.md#observer-pattern)

---

### 3. Command Pattern
**Encapsulate a request as an object for parameterization, queuing, logging, and undo operations.**

**Detect:** Direct method calls needing undo/redo; operations needing queuing/scheduling; task/job queue systems; need to parameterize objects with operations.

**Benefits:** Undo/redo support, operation queuing, command history, decouples invoker from receiver.

**Examples:** [Python](./references/python-examples.md#command-pattern) · [Go](./references/golang-examples.md#command-pattern) · [C#](./references/csharp-examples.md#command-pattern)

---

### 4. Template Method Pattern
**Define the skeleton of an algorithm in a base class, letting subclasses override specific steps without changing the structure.**

**Detect opportunities:**
- Duplicated algorithm structure across multiple classes
- Methods with same sequence of steps but different implementations
- Framework-style base classes with extension points
- Common workflow with customizable steps

**Benefits:** Algorithm structure in one place, avoid code duplication, subclasses control specific steps only.

**Note:** Go has no inheritance/abstract classes — see the Go reference for how this pattern is simulated via composition + an injected interface for the varying steps.

**Examples:** [Python](./references/python-examples.md#template-method-pattern) · [Go](./references/golang-examples.md#template-method-pattern) · [C#](./references/csharp-examples.md#template-method-pattern)

---

### 5. State Pattern
**Allow an object to alter its behavior when its internal state changes.**

**Detect opportunities:**
- Large conditional statements based on object state
- Behavior changes dramatically based on internal state
- State transitions scattered across multiple methods
- Multiple boolean flags representing state combinations

**Benefits:** State-specific behavior encapsulated, state transitions explicit, eliminates complex conditionals.

**Examples:** [Python](./references/python-examples.md#state-pattern) · [Go](./references/golang-examples.md#state-pattern) · [C#](./references/csharp-examples.md#state-pattern)

---

## Language Examples

Load the reference file matching the file you're working in — each covers all 5 patterns with idiomatic WRONG/CORRECT code and language-specific tips:

| Language | File extension | Reference |
|----------|----------------|-----------|
| Python | `.py` | [python-examples.md](./references/python-examples.md) (or [behavioral-design-patterns.md](./references/behavioral-design-patterns.md) for deeper, real-world examples) |
| Go | `.go` | [golang-examples.md](./references/golang-examples.md) |
| C# | `.cs` | [csharp-examples.md](./references/csharp-examples.md) |

## Response Format

When addressing behavioral pattern opportunities:

1. **Identify the pattern need** - "This code could benefit from [Pattern] because..."
2. **Explain the problem** - List current issues
3. **Provide pattern-based solution** - Show concrete implementation in the language of the active file, using the matching reference above
4. **Explain benefits** - How pattern solves problems

## Language-Specific Tips

- **Python:** `Protocol`/callables for lightweight strategies; `weakref` for observers to prevent memory leaks; `dataclasses` for command state; `ABC` for template methods. Full list in [python-examples.md](./references/python-examples.md).
- **Go:** No classes/inheritance — function types for strategies; interfaces for observers/commands/state; Template Method simulated via composition + injected interface for varying steps; channels as an alternative to Observer. Full list in [golang-examples.md](./references/golang-examples.md#go-specific-tips).
- **C#:** Native `event`/`Action<T>`/`Func<T>` delegates for lightweight Strategy/Observer; `abstract class` + sealed template method for Template Method; unsubscribe (`-=`) from events to avoid leaks. Full list in [csharp-examples.md](./references/csharp-examples.md#c-specific-tips).

## When NOT to Use Patterns

Don't over-engineer:
- **2-3 algorithms** - Simple if-elif is fine for Strategy
- **No undo needed** - Don't use Command
- **No state transitions** - Don't use State
- **No duplicated structure** - Don't use Template Method
- **Few observers** - Direct calls may be simpler

---

Remember: Behavioral patterns manage complexity in algorithms and interactions. Use them to clarify intent and reduce conditionals, not to add abstraction for its own sake!

## References
- **Python (concise)**: [python-examples.md](./references/python-examples.md)
- **Python (real-world)**: [behavioral-design-patterns.md](./references/behavioral-design-patterns.md) - Larger, multi-class scenarios for each pattern (no repeated definitions/WRONG-CORRECT basics — those live in python-examples.md and above)
- **Go**: [golang-examples.md](./references/golang-examples.md)
- **C#**: [csharp-examples.md](./references/csharp-examples.md)
- **Python Patterns**: https://refactoring.guru/design-patterns/python
- **Go Patterns**: https://refactoring.guru/design-patterns/go
- **C# Patterns**: https://refactoring.guru/design-patterns/csharp
- **Gang of Four Book**: "Design Patterns: Elements of Reusable Object-Oriented Software" by Gamma et al. (classic patterns reference)