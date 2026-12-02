# Project profile

Each repository that adopts engineering-standards adds this section to its `AGENTS.md` (or `CLAUDE.md`). It holds only what differs between projects. Everything else comes from the plugin.

```markdown
## Engineering standards profile

This project follows the owner's **engineering-standards** contract (Claude Code plugin `engineering-standards`). Load the `engineering-standards` skill before planning, writing, reviewing, or delegating code, and finish every task with the `lead-review` skill. If the plugin is unavailable, ask the owner for it instead of working without the contract.

- **Stack add-ons:** react-native
- **Branch model:** main + develop
- **Lead / worker models:** Claude Code — Fable 5.2 / Opus 5.5; Codex — Astra / Sol
- **Verification commands:** `npm run lint` · `npm run typecheck` · `npm test` · <E2E / platform smoke commands>
- **Platforms to verify:** iOS simulator, Android emulator
- **Overrides:** none
```

## Fields

| Field                 | Values                                                               | Default when omitted                         |
| --------------------- | -------------------------------------------------------------------- | -------------------------------------------- |
| Stack add-ons         | Names of files in `references/stacks/`                               | None; generic rules only                     |
| Branch model          | `main + develop` or `trunk`                                          | `main + develop`                             |
| Lead / worker models  | Host-specific model names                                            | Most capable available / lowest-cost capable |
| Verification commands | The repository's real scripts                                        | Discover from the repository                 |
| Platforms to verify   | Targets the change must be checked on                                | Every platform the project ships             |
| Overrides             | Explicit, owner-approved deviations, e.g. `C05 threshold: 300 lines` | None                                         |

Overrides must be specific and owner-approved. A blanket "ignore C04" is not an override; it is a conflict to raise with the owner.
