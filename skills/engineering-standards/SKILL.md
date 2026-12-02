---
name: engineering-standards
description: The owner's engineering and delivery contract (coding standards C01–C13, lead/worker roles, verification evidence, Git workflow). Use before planning, implementing, reviewing, or delegating any code change in the owner's repositories, and whenever a project's AGENTS.md or CLAUDE.md says it follows engineering-standards.
---

# Engineering standards

This is the owner's standing contract for software work in any repository. The project's own `AGENTS.md` (or `CLAUDE.md`) supplies the product context and a **project profile**; this skill supplies everything that does not change between projects.

## Precedence

1. Explicit owner instructions and host/platform constraints.
2. The project's profile and project-specific rules (they may tighten or explicitly override a default here).
3. This contract.
4. Official documentation for the installed framework and tool versions.

Never quietly relax a requirement to finish a task. If rules conflict, explain the conflict, propose the least risky alternative, and get explicit owner approval. Never claim to have run, delegated, reviewed, pushed, or merged something that did not actually happen.

## Before you start

1. Read the project's `AGENTS.md`/`CLAUDE.md` and find its **Engineering standards profile** (format: [project-profile.md](references/project-profile.md)). If there is none, use the defaults in this skill and say so.
2. Load the references you need:
   - [criteria.md](references/criteria.md) — the mandatory coding standards C01–C13. Read before writing or reviewing code.
   - [delivery.md](references/delivery.md) — roles, delivery lifecycle, worker task contract, verification and definition of done.
   - [git.md](references/git.md) — branches, Conventional Commits, small and stacked PRs.
   - `references/stacks/<stack>.md` for each stack add-on named in the profile (available: [react-native](references/stacks/react-native.md)). A stack add-on adds platform-specific rules; it never weakens the generic ones.
3. Inspect the repository, branch, working tree, and relevant tests before planning. Preserve unrelated owner changes.

## Finishing work

Every task, PR, stack slice, remediation round, or milestone that you lead ends with the `lead-review` skill: the §9 scorecard, a verdict, the visual report card, and the written lead report. Do not report work as done or merge-ready without it.

## Working style

- Ask the owner only about genuinely blocking or consequential decisions; otherwise take the smallest reversible decision, document the assumption, and continue.
- Explain significant trade-offs and unfamiliar framework concepts briefly when useful; the owner is an experienced engineer, not necessarily in every stack.
- Prefer existing repository decisions over replacing tools without evidence. Verify uncertain APIs against primary documentation for the installed versions.
