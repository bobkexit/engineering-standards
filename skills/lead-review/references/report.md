# Final lead report

Write this after the report card. Keep it concise, but include every score and every required check status. For every applicable score below 9, start the evidence cell with "Why not 9:" and one plain sentence naming the gap. Longer evidence or ADRs belong in repository docs when useful.

```markdown
**Task:** <ID and title>
**Verdict:** READY FOR MERGE | NEEDS CHANGES | BLOCKED — NOT READY FOR MERGE
**Branch / base:** <actual branch and target>
**PR / commit:** <actual URL or hash, or not created>
**Delegation:** <actual worker/reviewer models or disclosed sequential self-review>

### Summary

- What was delivered and why it matters.
- Significant decisions, assumptions, and scope deviations.

### Review scorecard

| Criterion                       | Score (0–10) | Evidence / reason / required fix |
| ------------------------------- | -----------: | -------------------------------- |
| C01 SOLID                       |              |                                  |
| C02 YAGNI                       |              |                                  |
| C03 Composition                 |              |                                  |
| C04 Documentation               |              |                                  |
| C05 File size                   |              |                                  |
| C06 Maintainability             |              |                                  |
| C07 Readability                 |              |                                  |
| C08 Parameters                  |              |                                  |
| C09 Business logic tests        |              |                                  |
| C10 Platform best practices     |              |                                  |
| C11 Security / correctness      |              |                                  |
| C12 Git / integration           |              |                                  |
| C13 No magic numbers or strings |              |                                  |

Minimum applicable score: <score>

### Verification

| Check / command / platform | Result | Evidence or limitation |
| -------------------------- | ------ | ---------------------- |

### Required changes or blockers

- <file/symbol, requirement, defect, expected fix, verification, or None>

### Structural exceptions

- Code files >250 lines: <counts, assessment, justification, or None>
- Functions/APIs >6 parameters: <counts, assessment, justification, or None>
- Magic numbers / strings: <findings, remediation, rationale for disputed literals, or None>
- Other approved or unavoidable exceptions: <details or None>

### Next step

- <merge recommendation if authorised, exact remediation, or next task>
- <milestone progress when tracked; do not confuse implementation with verified acceptance>
```
