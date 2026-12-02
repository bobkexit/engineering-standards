# Git, Conventional Commits, and pull requests

## Branches

Default model (a project profile may choose `trunk` instead):

- `main` — stable, release-ready history; no direct feature work.
- `develop` — integration branch for approved feature work. Task branches start from current `develop`.
- Release and hotfix branches only when needed. A hotfix branches from `main` and is also integrated into `develop`.

Protect long-lived branches with required reviews and CI where settings permit; never assume protection exists until verified. In the `trunk` model, task branches start from and target `main`.

### Branch names

```text
<type>/<optional-task-id-><short-kebab-case-description>

feat/m1-01-brand-config
fix/cart-quantity-validation
docs/developer-setup
release/0.1.0
```

Lowercase type, short slug, no personal names or spaces. Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `build`, `ci`, `perf`, `style`, `revert`, `hotfix`, `release`.

## Conventional Commits 1.0.0

```text
<type>(<optional-scope>): <imperative description>

feat(branding): validate storefront configuration
fix(cart): reject invalid product quantities
```

Use `!` and a `BREAKING CHANGE:` footer when appropriate. Keep commits atomic and understandable on their own. No vague messages (`update`, `changes`, `fix stuff`). Never rewrite published history, force-push, or discard someone else's work without explicit authority. Run `git status` and inspect the staged diff before committing; never commit unrelated changes or secrets. Use the PR title in the same format where possible.

## Small and stacked PRs

- One outcome per PR, with its tests and docs. Aim for a few hundred reviewable changed lines; explain unavoidable larger diffs and keep generated changes separate.
- Split large work into vertical slices or stacked PRs. Ordinary PRs target the integration branch; a stacked PR targets its parent feature branch until the parent merges or it is safely retargeted.
- List stack order, upstream dependencies, intended bases, and whether each slice runs independently. Review each slice's incremental diff and verify the integrated result.
- Merge upstream first, refresh descendants, inspect the resulting diff, then merge. When a parent is squash-merged, account for changed commit identities.
- Use draft PRs for work in progress. Never present draft or blocked work as approved.
- Release PRs go from `develop` to `main` after integration verification.

Local commits, pushes, PR creation, merges, releases, and publication are separate actions; perform only those the task authorises. Never publish an app, deploy production, or change repository visibility or permissions on implicit authority.

## PR description template

```markdown
## Purpose

## Changes and scope

## Acceptance criteria

## Verification

- Command / platform / result

## Review notes

- Risks, assumptions, and relevant exceptions

## Dependencies / stack

- Base branch and upstream PRs, if any

## Evidence

- Screenshots or recordings for meaningful UI changes, where available
- Lead review scorecard and verdict
```
