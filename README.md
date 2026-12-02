# engineering-standards

A Claude Code plugin that carries one engineering contract into every project: coding standards C01–C13, the lead/worker delivery process, the Git and PR workflow, and the lead review that ends each task with a scorecard, a verdict, a visual report card, and a written report.

Projects keep only what is specific to them (product, architecture, roadmap) plus a short **Engineering standards profile**.

## Contents

| Path                            | Purpose                                                                                                                                                           |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `skills/engineering-standards/` | The contract. `SKILL.md` is the entry point; `references/` holds the criteria, delivery process, Git rules, profile format, and stack add-ons.                    |
| `skills/lead-review/`           | The §9 review: scoring scale, verdicts, report card template, final report template. Invoke with `/engineering-standards:lead-review` or let the lead trigger it. |
| `agents/implementer.md`         | Scoped implementation worker (Opus).                                                                                                                              |
| `agents/reviewer.md`            | Independent read-only reviewer for high-risk changes.                                                                                                             |
| `templates/global-CLAUDE.md`    | A few lines to paste into `~/.claude/CLAUDE.md` so every session defaults to the contract.                                                                        |

## Install

```bash
claude plugin marketplace add bobkexit/engineering-standards
```

```bash
claude plugin install engineering-standards@engineering-standards
```

Start a new session afterwards. Check that `/engineering-standards:lead-review` appears and that `/agents` lists `engineering-standards:implementer` and `engineering-standards:reviewer`.

To work on the contract itself, clone this repository and add the clone instead (`claude plugin marketplace add <path to clone>`), so edits apply in your next session without an update step.

## Adopt in a project

1. Add the profile from `skills/engineering-standards/references/project-profile.md` to the project's `AGENTS.md`.
2. Remove the generic sections that the plugin now provides (standards, roles, lifecycle, verification, Git, scorecard, report templates). Keep the mission, architecture, roadmap, and anything else specific to the project.
3. Remove project-local copies of the report card skill or implementation agent, so there is one source.

## Change the contract

Edit the files here, bump `version` in `.claude-plugin/plugin.json` and `marketplace.json`, commit, then run `claude plugin marketplace update engineering-standards` (or `/plugin` → update) on each machine.

Add a stack by creating `skills/engineering-standards/references/stacks/<name>.md` and naming it in a project's profile. Add-ons only add rules; they never weaken C01–C13.

## Other agents (Codex)

The skills use the open `SKILL.md` format. Codex reads skills from `~/.agents/skills`, so link both folders there:

```bash
ln -s <path to clone>/skills/engineering-standards ~/.agents/skills/engineering-standards
```

```bash
ln -s <path to clone>/skills/lead-review ~/.agents/skills/lead-review
```

Check with `codex debug prompt-input 'probe'`, which should list both skills. Do not also link them into `~/.claude/skills`: Claude Code already gets them from the plugin. The visual report card needs Claude's inline visual tool; on Codex the review writes the report only.

## License

[MIT](LICENSE)
