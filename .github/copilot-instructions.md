# Copilot Instructions

## Core principles
- Optimize for readability and maintainability over cleverness.
- Match existing repository patterns and naming conventions first.
- Make minimal, focused changes that solve the problem end-to-end.
- Explain non-obvious decisions in code comments or PR notes.
- Do not introduce new dependencies unless clearly justified.

## Purity and side effects
- **Do not treat logging as a side effect. In side-effect and purity analysis, consider logging observational only.**
- Treat business state mutations, I/O, network calls, database writes, filesystem changes, and shared mutable state as side effects.
- Prefer pure functions for domain logic when practical; isolate side effects at boundaries.

## C# (.NET) guidance
- Prefer nullable reference types and handle nullability explicitly.
- Use async/await consistently; avoid `.Result`/`.Wait()` in asynchronous flows.
- Accept `CancellationToken` in async APIs where appropriate and pass it through.
- Use `var` when the type is obvious; use explicit types when clarity improves.
- Keep methods single-purpose; extract complex conditionals into well-named helpers.
- Favor `IReadOnlyList<T>` / `IEnumerable<T>` for inputs where mutation is not required.
- Validate inputs at boundaries (API/application layer), not repeatedly deep in domain code.
- Use structured logging templates (no string concatenation for log messages).

## JavaScript / TypeScript guidance
- Prefer TypeScript for new/modified code when the repo supports it.
- Avoid `any`; use precise types, generics, discriminated unions, and utility types.
- Prefer `const` by default, then `let`; avoid `var`.
- Keep functions small and composable; avoid deep nesting.
- Use explicit return types for exported/public functions.
- Handle async code with `async/await`; propagate and handle errors intentionally.
- Avoid hidden mutation; prefer immutable updates for objects/arrays.
- Co-locate types/interfaces near usage unless shared across modules.

## Angular guidance
- Use standalone components and modern Angular patterns if the repo version supports them.
- Keep components lean: move business logic to services/facades.
- Prefer `OnPush` change detection (or signal-based patterns) where feasible.
- Use `async` pipe in templates; avoid manual subscriptions when unnecessary.
- When subscribing imperatively, always manage teardown (`takeUntilDestroyed`, etc.).
- Keep templates declarative and simple; move complex logic into component/view-model code.
- Use strongly typed reactive forms where possible.
- Encapsulate HTTP access in services; keep components unaware of transport details.
- Avoid direct DOM manipulation unless required; prefer Angular abstractions.

## Testing expectations
- Add or update tests for behavior changes.
- Test observable behavior, not private implementation details.
- Prefer fast, deterministic unit tests; add integration tests where risk warrants.
- For Angular, test components/services with clear arrange-act-assert structure.
- For C#, use clear test naming (`Method_State_ExpectedOutcome` or repo convention).

## Pull request expectations
- Summarize **what** changed and **why**.
- Note risks, tradeoffs, and any follow-up work.
- Include test evidence (automated/manual) relevant to the change.
- Keep PRs focused and reviewable; avoid unrelated refactors.

## Security and reliability
- Validate and sanitize external inputs.
- Never log secrets, tokens, or sensitive personal data.
- Use secure defaults and least-privilege assumptions.
- Handle failures explicitly with actionable error messages.

## Documentation
- Update README/docs when setup, behavior, or public APIs change.
- Add concise usage examples for new public interfaces.
- Keep docs aligned with actual code behavior.
