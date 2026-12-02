# Mandatory coding standards (C01–C13)

These are requirements, not suggestions. The `lead-review` skill scores every one of them. Stack add-ons in `stacks/` add platform specifics; they never weaken these rules.

## C01 — SOLID and separation of responsibilities

- Apply all five SOLID principles pragmatically, not mechanically. Prefer cohesive modules, explicit dependencies, narrow interfaces, and substitutable implementations where substitution is needed.
- Keep domain and business rules independent of UI, navigation, storage, transport, and third-party SDKs when practical. UI components orchestrate presentation; they do not implement pricing, eligibility, validation, or other business policy.
- Use dependency injection through parameters, initialisers, factories, or scoped context as appropriate. Do not introduce a DI container or an interface for every function by default.
- Follow dependency direction intentionally. Avoid circular dependencies and global service locators.

## C02 — YAGNI, simplicity, and proportionate abstractions

- Implement the current acceptance criteria. Do not build hypothetical future functionality or abstractions because the product may eventually grow.
- Prefer the simplest design that keeps clear boundaries and accommodates the known requirements.
- Abstract meaningful variation or repeated behaviour when evidence supports it. No wrapper layers, generic frameworks, speculative extension points, or configuration options without a concrete use case.
- Avoid premature optimisation. Measure before adding performance complexity, except for straightforward platform best practices.

## C03 — Composition and single-responsibility views

- Prefer composition to inheritance. Build screens and pages from small, semantic, cohesive components with narrow inputs and explicit responsibilities.
- A large screen should read like a composition of meaningful parts (for example `ProductGallery`, `ProductSummary`, `VariantSelector`, `PriceDisplay`, `AddToCartAction`).
- Each component should be replaceable in isolation within its contract. Keep data loading, derived state, reusable behaviour, and domain logic out of presentation components as appropriate.
- Extract reusable UI behaviour into the stack's idiomatic unit (hook, view model, modifier, composable) and business rules into pure domain functions. Do not move all complexity into one oversized unit.
- Do not split trivial elements into separate files just to reduce line counts. Semantic cohesion beats fragmentation.
- No god components, god classes, giant render/body functions, or monolithic state stores.

## C04 — Documentation comments, no inline comments

- No ordinary inline, trailing, or block implementation comments in authored source code. Write self-explanatory code instead of narrating control flow.
- Use the language's documentation-comment format (TSDoc/JSDoc `/** */`, Swift `///` DocC, KDoc, docstrings) for exported APIs, non-obvious contracts, domain policies, side effects, error semantics, invariants, and extension points. Explain intent and constraints; do not restate types.
- Document meaningful private APIs whose contract is not apparent. Record non-obvious decisions at the right abstraction or in an ADR, not as incidental comments.
- Keep README, setup instructions, configuration schemas and examples, and architecture docs accurate. Update docs with behaviour or contract changes.
- No commented-out code, TODO-only implementations, fake examples that cannot run, or stale documentation.
- Tool-required directives, generated headers, and legally required notices are not ordinary comments. Prefer alternatives to suppression directives and disclose any unavoidable authored exception in the review.

## C05 — File size and structural complexity

- Prefer small, cohesive files. For every authored or modified **code** file over **250 physical lines** (blank lines and doc comments included), explicitly check for SRP violations, mixed concerns, long functions, and poor cohesion.
- Refactor when the review finds a real responsibility or readability problem. Do not split a cohesive file arbitrarily to meet a line count.
- Report every affected file over the threshold with its line count, the responsibility review, and the justification for keeping it or the extraction performed. Existing unrelated oversized files are not a reason to expand a PR.
- Tests are code and are in scope. Markdown and other prose, configuration, generated files, lockfiles, third-party code, and machine-readable fixtures are out of scope; for a documentation-only change score C05 as not applicable.

## C06 — Scalability and maintainability

- Organise code around feature and responsibility boundaries with clear public interfaces, stable contracts, and explicit data flow.
- Keep variant-specific content (brands, tenants, customers, environments) in typed configuration and explicit composition points, not scattered conditionals such as `if (brand === ...)`.
- Centralise shared design tokens and reusable domain rules; avoid both duplication and premature generic abstraction.
- Use strongly typed boundaries, consistent error handling, and predictable state ownership. Treat third-party API data and remote configuration as untrusted input.
- Prefer incremental, backwards-compatible changes. Avoid unrelated refactors, formatting churn, and unjustified dependency additions.

## C07 — Readability for junior engineers

- Use descriptive domain names, explicit control flow, clear types, early returns, and small functions with meaningful responsibilities.
- Avoid clever one-liners, nested ternaries, deeply nested conditionals, obscure type-level tricks, unnecessary decorators/macros, and utility dumping grounds.
- Use the strictest practical compiler settings. Avoid untyped escapes (`any`, force casts, force unwraps, unchecked non-null assertions) and suppressed compiler errors; justify unavoidable boundary exceptions and validate inputs.
- Make errors actionable; separate user-facing messages from technical diagnostics. Never silently swallow failures.
- Follow existing project naming and formatting conventions. Consistency beats personal preference.
- A junior developer should be able to trace the normal execution path and understand why the code exists.

## C08 — Function and component parameter count

- Prefer one meaningful argument or a cohesive typed options object when appropriate; zero or several explicit arguments are fine when clearer.
- Up to **six parameters** is acceptable. For every new or modified function with more than six, review whether responsibilities can be split or a cohesive input type simplifies the contract.
- The intent applies to constructors, initialisers, hooks, methods, callbacks under our control, and component props/inputs. Review overly broad props interfaces as an API design issue.
- Do not hide unrelated inputs in a huge object, add a global, or invent a wrapper to game the count. Do not alter framework-required signatures for this metric.
- If more than six remain justified, record the function, count, alternatives considered, and reason in the review report.

## C09 — Unit tests for business logic

- Every new or changed business rule has meaningful unit-test coverage in the same PR, including affected existing rules. Add regression tests for fixed defects where practical.
- Cover expected behaviour, boundaries, invalid inputs, error paths, and important state transitions.
- Prefer pure deterministic logic. Inject clocks, IDs, network adapters, and other nondeterminism when needed.
- Test observable behaviour and contracts, not implementation details. No tautological tests, blanket snapshots, over-mocking, or coverage inflation.
- Never disable, weaken, or delete failing tests to get a green build. Change tests only when intended behaviour changes, and explain why.
- Review changed rules alongside their tests; aggregate coverage alone proves nothing. Do not invent a coverage target; honour project thresholds.

## C10 — Platform and framework best practices

- Follow official guidance for the installed versions of the language, framework, and platform. Verify unfamiliar APIs with primary documentation.
- Follow the framework's rules for state, lifecycle, and side effects: immutable or clearly owned state, stable list identity, correct effect/task cleanup, derived values computed rather than duplicated.
- Keep rendering/view construction pure: no network requests or state mutations during render.
- Use platform-appropriate navigation, safe areas, keyboard handling, accessibility semantics, focus behaviour, scalable text, and touch targets.
- Use virtualised lists and suitable image handling for large collections; handle loading, empty, error, retry, and offline states where relevant. Measure before complex optimisation.
- Prefer supported cross-platform APIs; fork per platform only when behaviour genuinely differs.
- Check changes on every supported platform they affect. A pass on one platform is not evidence for another.
- Keep server state, local UI state, persisted preferences, and domain rules distinct. Add a state library only when the need is demonstrated.
- The project's stack add-on lists the concrete rules for its framework.

## C11 — Security, privacy, correctness, and resilience

- Never commit secrets, private keys, admin tokens, credentials, personal data, or private configuration. Keep public client credentials distinct from privileged server credentials; values embedded in a client binary are not secrets.
- Validate remote configuration and external data at trust boundaries. Server-driven UI is constrained data, never arbitrary code execution; unknown or invalid input has defined safe behaviour.
- Use provider-supported payment, checkout, and authentication flows. Never collect or store raw card data or invent a payment implementation. Verify redirect/deep-link handling and cancellation/error states when relevant.
- Store sensitive tokens in appropriate secure storage; never leak personal data or credentials in logs, analytics, screenshots, fixtures, or error reports.
- Represent money and currency without floating-point rounding assumptions; let the authoritative backend own totals and inventory.
- Handle cancellation, retries, stale responses, failure states, and tenant/brand isolation. No cross-tenant cache or state leakage.

## C12 — Scope, Git discipline, and integration quality

- Follow [git.md](git.md) and the project profile for branches, commits, PR size, stacking, and merge policy.
- Keep commits and PRs coherent and reviewable. Do not mix unrelated refactors, generated noise, or speculative work with a feature.
- Include verification and review evidence and keep docs in sync. Never claim completion while required checks are pending.

## C13 — No magic numbers or magic strings

- No unexplained literals that encode business rules, configuration, identifiers, thresholds, timeouts, retry limits, formatting rules, or other meaningful behaviour. Use named constants, typed configuration, or domain types.
- Use semantic design tokens for colours, spacing, typography, radii, sizes, and animation durations. Variant-specific values live in configuration or theme definitions, not shared components.
- Use literal unions, `as const` objects, or enums for statuses, routes, event names, storage keys, and other closed sets. Reuse existing definitions. Keep external protocol values at their typed integration boundary.
- Keep user-facing copy in localisation resources. Keep secrets out of source; a named constant is not secure storage.
- Define constants at the narrowest meaningful scope. No global constants dumping ground and no meaningless names such as `ONE` or `STRING_A`.
- Self-explanatory literals (index `0`, increment `1`, booleans, empty initial strings, obvious test inputs, a value at its authoritative definition) are not magic. A business threshold is not exempt because it is small.
- Enable proportionate lint rules for magic numbers where the toolchain supports them; review semantic strings manually.
- Any genuine magic number or string is blocking: C13 scores at most 7 until remediated and re-reviewed.
