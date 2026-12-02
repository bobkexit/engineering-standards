# Scoring scale and verdicts

## Scale

| Score | Meaning                                                                     | Merge implication      |
| ----- | --------------------------------------------------------------------------- | ---------------------- |
| 0     | Not applicable to this specific change, with a concrete explanation         | Excluded from the gate |
| 1–3   | Severe violation, broken design, or serious correctness risk                | Block                  |
| 4–5   | Major deficiencies requiring substantial correction                         | Block                  |
| 6–7   | Below required quality; specific improvements needed                        | Block                  |
| 8     | Acceptable: meets the requirement with no blocking deficiency               | Pass                   |
| 9     | Excellent: clean, robust, well supported by evidence                        | Pass; target           |
| 10    | Exemplary for this scope: no meaningful improvement without overengineering | Pass; target           |

Target 9–10 while respecting YAGNI. An 8 is acceptable and needs no churn just to raise it, but every applicable score below 9 states why it is not a 9: one short, plain sentence naming the concrete gap, not a restatement of the criterion. Do not reward elaborate abstractions, extra dependencies, or test counts. A short file or a passing test alone does not earn a 10.

**Zero means genuinely not applicable** — not unknown, untested, inconvenient, or poor. If an applicable criterion cannot be verified, explain the missing evidence, give a provisional score of at most 7, and mark the task blocked. A missing required check blocks merge even when static scores are high. If every criterion is 0, no meaningful review happened; reconsider scope before issuing a verdict.

## What to inspect

| ID  | Requirement                                | Evidence                                                                                    |
| --- | ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| C01 | SOLID and responsibility boundaries        | Cohesion, dependencies, UI/domain/data separation, justified interfaces                     |
| C02 | YAGNI and simplicity                       | Scope, complexity, unused abstractions or dependencies, present need                        |
| C03 | Composition and small semantic views       | Component/hook responsibilities, meaningful extraction, narrow contracts                    |
| C04 | Documentation comments; no inline comments | Diff, doc-comment contracts, README/ADR updates, disclosed exceptions                       |
| C05 | Small files; >250-line review              | Changed code-file line counts, cohesion analysis, extraction or justification               |
| C06 | Scalability and maintainability            | Feature boundaries, variant handling, data flow, error handling                             |
| C07 | Junior-friendly readability                | Naming, control flow, types, consistency, traceable execution path                          |
| C08 | Small parameter lists; >6 review           | Changed signatures and prop contracts, alternatives, justification                          |
| C09 | Unit tests for business logic              | Rule-to-test mapping, edge cases, executed test evidence                                    |
| C10 | Platform and framework best practices      | State and lifecycle rules, accessibility, performance, API compatibility, platforms checked |
| C11 | Security, privacy, correctness, resilience | Trust boundaries, secrets, payment/data handling, isolation, failure cases                  |
| C12 | Git workflow and integration quality       | Commit/branch/PR scope, verification, dependencies, documented status                       |
| C13 | No magic numbers or strings                | Changed literals, named constants, domain types, design tokens, localisation, lint evidence |

Example row: `C05: 8/10 — ProductScreen.tsx is 278 lines; two responsibilities extracted; retained file is 214 lines.` Scores describe the final diff, never planned changes.

## Verdicts

Use exactly one:

- **READY FOR MERGE** — every applicable criterion ≥ 8; all required checks pass; acceptance criteria met; no unresolved blockers; needed stack dependencies satisfied. A recommendation, not permission to merge.
- **NEEDS CHANGES** — a criterion below 8, or an actionable defect, failed check, or unmet acceptance criterion. Remediate and re-review.
- **BLOCKED — NOT READY FOR MERGE** — required verification, access, owner decision, upstream dependency, or independent review is missing and cannot be resolved in the current environment. State the exact unblock condition, and still list any actionable fixes.

For every below-threshold score name the file/symbol, violated requirement, defect, expected outcome, and required verification. Separate mandatory fixes from optional polish. Never grant a conditional READY FOR MERGE to bypass missing evidence.
