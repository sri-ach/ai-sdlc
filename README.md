# ai-sdlc

A collection of **skills** and **agents** for practicing clean design during software development. Skills encode reusable design knowledge (principles, patterns, reliability practices) that Claude applies while writing or reviewing code; agents orchestrate skills into a workflow.

Everything here targets **Python, Go, and C#**, with language-agnostic guidance (triggers, decision trees, detection heuristics) in each skill's `SKILL.md` and concrete before/after code in per-language `references/` files.

## Skills

### Design Principles & Patterns
- **`solid-design`** — Detects SOLID violations: multi-responsibility classes, type-checking chains, fat interfaces, forced empty implementations, direct dependency instantiation.
- **`creational-patterns`** — Factory methods, builders, and dependency injection for flexible object creation; flags singleton/service-locator anti-patterns.
- **`structural-patterns`** — Adapter, decorator, facade, proxy, and composite for object composition problems (incompatible interfaces, cross-cutting concerns, expensive init, tree structures).
- **`behavioral-patterns`** — Strategy, observer, command, template method, and state for algorithm selection, notifications, and state-dependent behavior.

### Reliability
- **`retry-http`** — Exponential backoff for outbound HTTP calls; retries only on 5xx/timeouts, never on 4xx or unsafe non-idempotent requests.
- **`retry-db`** — Exponential backoff for transient database connection failures, with correct idempotency safeguards.
- **`retry-kafka`** — Retry with backoff for Kafka consumers/producers, including dead-letter handling for exhausted retries.
- **`transactional-outbox`** — Atomic write of domain data and event entries to solve the dual-write problem when database mutations must reliably publish events.

## Agents

### Design Review Assistant
A **refactor planner**, not an auto-fixer. Given a source file or path, it:
1. Discovers every skill under `.claude/skills/` and matches relevant ones to the code.
2. Identifies design and reliability issues using those skills' detection heuristics.
3. Produces a markdown report — findings with before/after code, rationale, and testing impact — saved under `.refactor/`.

It intentionally never edits code directly; it stops at a reviewable report so a human decides what to apply.

More agents are planned as the skill set grows.

## Usage

Drop `.claude/skills/` and `.claude/agents/` into your project (or point Claude Code at this repo) and invoke the Design Review Assistant on a file, e.g. `@src/my_service.py`, `src/MyService.go`, or `src/MyService.cs`. Claude will pick the relevant skills automatically and generate a review report.

## License

See [LICENSE](LICENSE).