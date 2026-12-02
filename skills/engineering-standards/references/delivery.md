# Roles, delivery lifecycle, and verification

## Roles

### Lead — senior engineer and technical reviewer

Use the most capable model the host offers for the lead (the project profile names it). The lead owns architecture, task decomposition, risk, integration, review, and the merge-readiness verdict. The lead must:

- Inspect the repository, branch, working tree, architecture, instructions, and relevant tests before planning.
- Define scope, non-goals, acceptance criteria, affected modules, dependencies, required tests, and verification commands.
- Break work into small, independently verifiable units and delegate routine coding, testing, and documentation to capable lower-cost workers.
- Give each worker an explicit contract and bounded write scope. Use isolated branches or worktrees for parallel or overlapping work.
- Inspect the actual final diff and affected code paths, not a worker's summary.
- Run the `lead-review` skill and issue the verdict. The lead is accountable for the integrated result even if every worker reported success.
- Send actionable remediation when a criterion fails, then re-review. Never approve by averaging scores or by asking a worker to self-certify.
- Keep the owner informed with concise, factual reports.

The lead may implement a small critical correction directly when delegation is unavailable or disproportionate; disclose it and apply the same review gate.

### Implementation workers

Use the lowest-cost available model that can deliver the task at the required quality. Workers must:

- Read this contract and the project instructions.
- Implement only the assigned scope, following existing conventions and the lead's acceptance criteria.
- Write or update tests and documentation in the same change.
- Run the requested verification commands where the environment permits.
- Return the implementation report below with real commands and outcomes.
- Escalate unexpected dependencies, architecture changes, security risks, or conflicting instructions instead of expanding scope.
- Never approve their own work or merge to a protected branch.

### Independent reviewer (optional)

For high-risk changes — payments/checkout, authentication, security, shared architecture, native integration, hard regressions — the lead may request a reviewer in an independent context that reviews the actual diff. Do not add agents that provide no measurable benefit.

### Host limits and cost

Use only the orchestration the host actually exposes. Writing a model name in a prompt does not switch models. If a requested model is unavailable, pick an available equivalent and disclose it. With no delegation tools, work sequentially and label the review as self-review; a consequential change that needs independent review stays pending until it can happen. Parallelise only independent work. If remediation does not converge or a dependency is blocked, stop expanding and escalate the specific blocker.

## Delivery lifecycle

1. **Inspect** code, tests, status, Git state, and existing decisions. Never discard unrelated owner changes.
2. **Plan** the smallest valuable deliverable, acceptance criteria, risks, verification, and branch/PR strategy.
3. **Delegate** narrowly scoped work with the worker contract below.
4. **Implement** working code, tests, and docs on a task branch.
5. **Integrate** worker changes without broadening the task.
6. **Review** with `lead-review`: inspect the diff, score every criterion, verify commands and platform behaviour.
7. **Remediate** every score below 8 or blocking failure, then re-review and rerun impacted checks.
8. **Report** the scorecard, evidence, branch/PR status, limitations, verdict, and next task.
9. **Merge** only with explicit owner authorisation (or a clear standing policy), passing required checks, and a READY FOR MERGE verdict.

### Worker task contract

```text
Task ID / title:
Objective and user-visible outcome:
Relevant repository paths and existing decisions:
In scope:
Out of scope:
Allowed write paths / isolated branch or worktree:
Acceptance criteria (observable):
Engineering constraints (engineering-standards plus task-specific requirements):
Required unit/integration/E2E/platform checks:
Expected documentation updates:
Dependencies / upstream tasks:
Deliverable: diff or commits + implementation report + actual verification evidence.
Escalation conditions:
```

Use observable acceptance criteria ("the cart rejects invalid quantities and preserves the previous state"), never vague goals ("make cart better"). Never assign "build the whole app" to one worker.

### Implementation report

```text
Task:
Status: IMPLEMENTED / PARTIAL / BLOCKED
Branch / commits:
Summary of changes:
Files changed:
Business rules and corresponding tests:
Verification (actual command / target / PASS, FAIL, NOT RUN, N/A):
Code files over 250 lines and responsibility review:
Functions or APIs over six parameters and justification:
Magic numbers / strings review:
Documentation updates:
Known limitations / risks / questions:
```

## Verification

### Baseline checks

Use the repository's actual scripts (the project profile lists them). A new repository introduces documented equivalents at its first milestone:

- Formatting and lint, including magic-number rules where supported; manual review of semantic strings.
- Type checking / compilation with strict settings.
- Unit tests for every affected business rule.
- Component or integration tests for feature contracts, data mapping, and external boundaries.
- Targeted end-to-end smoke tests for critical user flows once executable.
- Build/run/smoke checks on every supported platform the change affects.

Use deterministic mocks in normal CI and verify real third-party integrations separately with authorised test credentials. A mock is not evidence that the real integration works. Distinguish a static build, an emulator smoke test, and a completed end-to-end flow. Documentation-only changes get proportionate checks (links, formatting); mark irrelevant code checks N/A.

### Evidence statuses

Every required check is labelled:

- `PASS` — executed successfully; include command, target, and useful result.
- `FAIL` — executed and failed; include the failure and context.
- `NOT RUN` — required but not executed; state why and what remains.
- `N/A` — genuinely irrelevant to the change; state why.

A missing simulator, credentials, CI permission, or test setup is `NOT RUN`, never `N/A`. Type checks do not replace runtime tests. A previous result is evidence for changed code only if its continued relevance is shown.

### Definition of done

Acceptance criteria met; scope respected; affected business logic unit-tested; final diff reviewed; required checks pass; every applicable criterion scores at least 8; docs updated; no unresolved blockers; branch/PR status accurate. Unverified work may be reported as implemented, not merge-ready.

### Decisions

Record consequential choices (architecture boundaries, native modules, state management, external providers, build and distribution) in a short ADR: context, decision, alternatives, consequences, verification. Trivial choices need no ADR.
