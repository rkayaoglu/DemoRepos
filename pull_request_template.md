# PR Review Checklist — C# / OOP

Use this checklist for every pull request. Check off each item before approving.

---

## Correctness

- [ ] Logic is sound — edge cases handled
  - Null/empty inputs, boundary values, unexpected enum values
- [ ] Exceptions caught at the right level and typed correctly
  - No bare `catch (Exception e)` swallowing failures silently
- [ ] Nullable reference types respected — no unchecked `null` dereferences
  - Check `?` annotations, `ArgumentNullException.ThrowIfNull` at boundaries
- [ ] Tests cover the happy path and at least 2 failure modes
  - xUnit/NUnit with Arrange-Act-Assert; mock via interfaces not concrete types
- [ ] No secrets, credentials, or PII in the diff
  - Check config, comments, log statements, hardcoded strings

---

## OOP Principles

- [ ] **Single Responsibility** — each class has one reason to change
  - Fat classes doing orchestration + persistence + mapping are a red flag
- [ ] **Open/Closed** — extended via abstraction, not by modifying existing code
  - New behaviour added through inheritance or composition, not if/switch sprawl
- [ ] **Liskov Substitution** — subclasses honour the base contract
  - No overrides that throw `NotSupportedException` or silently no-op
- [ ] **Interface Segregation** — interfaces are focused, not catch-all
  - Callers shouldn't depend on methods they never use
- [ ] **Dependency Inversion** — depend on abstractions, inject via constructor
  - No `new ConcreteService()` inside business logic; use DI container
- [ ] Encapsulation respected — internals not exposed unnecessarily
  - Fields are private; state changes go through methods, not public setters
- [ ] Inheritance vs composition choice is justified
  - Prefer composition; inheritance used only for true "is-a" relationships

---

## C# Specifics

- [ ] `async/await` used correctly end-to-end
  - No `.Result` or `.Wait()` blocking; `ConfigureAwait(false)` in libraries; `CancellationToken` propagated
- [ ] Disposables wrapped in `using` or disposed explicitly
  - `IDisposable` / `IAsyncDisposable` — especially DB connections, streams, HttpClient
- [ ] LINQ is readable and not hiding N+1 or deferred-execution surprises
  - Materialise with `.ToList()` before iterating multiple times
- [ ] Records or immutable types used where state shouldn't mutate
  - `record`, `readonly struct`, or `init` setters for DTOs and value objects
- [ ] Naming follows C# conventions
  - PascalCase for types/methods/properties; camelCase for locals; `_camelCase` for private fields

---

## OWASP Security

> Tags reference [OWASP Top 10](https://owasp.org/www-project-top-ten/).

- [ ] All inputs validated and sanitised before use `[A03]`
  - FluentValidation or DataAnnotations at API boundary; reject unexpected shapes early
- [ ] Parameterised queries only — no string-concatenated SQL `[A03]`
  - EF Core or Dapper with parameters; never `$"SELECT * WHERE id={id}"`
- [ ] Authentication enforced — endpoints not accidentally open `[A07]`
  - `[Authorize]` present; default-deny policy applied; anonymous endpoints are explicit and intentional
- [ ] Authorisation checked at the right layer — not just UI `[A01]`
  - Don't trust client-supplied user IDs or roles; resource ownership verified server-side
- [ ] Sensitive data not logged, cached, or over-returned in responses `[A02]`
  - Passwords, tokens, card numbers, PII stripped from logs and API responses; DTOs don't expose internal fields
- [ ] No vulnerable or outdated NuGet packages introduced `[A06]`
  - Run `dotnet list package --vulnerable`; no pinning to known-CVE versions
- [ ] Error responses don't leak stack traces or internal details `[A05]`
  - Global exception handler returns generic messages to clients; detail goes to structured logs only
- [ ] File uploads, redirects, and deserialisation are safe `[A08]`
  - Validate file type/size server-side; no open redirects; avoid `BinaryFormatter` — use `System.Text.Json`

---

## Context & Process

- [ ] PR description explains the "why", not just the "what"
  - Ticket link, decision rationale, screenshots if UI changed
- [ ] Breaking changes flagged — API contracts, serialisation shape, DB schema
  - Migration scripts included; consumers updated or versioned
- [ ] Monitoring or logging added for new failure surfaces
  - Structured logging with Serilog/ILogger; no sensitive data in log args
- [ ] PR is reviewable in size — ideally under 400 lines of meaningful change
  - Large PRs get shallow reviews; split by layer (domain / infra / API) if needed
