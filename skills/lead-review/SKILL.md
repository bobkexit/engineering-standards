---
name: lead-review
description: Run the owner's mandatory lead review — score criteria C01–C13 against the actual diff, label every check PASS/FAIL/NOT RUN/N/A, issue exactly one verdict, render the visual report card, then write the final lead report. Use whenever the lead finishes a task, PR, stack slice, remediation round, or milestone, when the owner asks for a review, scorecard, verdict, or report card, or when the user types /engineering-standards:lead-review.
---

# Lead review

The lead scores every criterion for every task, including documentation-only and infrastructure tasks. The review is of the **actual final diff** and the code paths it touches. A worker's self-assessment is input, not evidence.

The criteria are defined in the `engineering-standards` skill ([criteria.md](../engineering-standards/references/criteria.md)). Read it, the project's profile and any stack add-on before scoring.

## Steps

1. **Collect evidence.** Identify the branch, base, and final diff (`git diff <base>...HEAD`, plus uncommitted changes if any). Run or collect the required checks from the project profile. List changed code files over 250 lines, functions over six parameters, and new literals.
2. **Score C01–C13** using the scale in [scoring.md](references/scoring.md). Each row gets a score, concrete evidence (file, symbol, test, or command), and any required fix. Every applicable score below 9 also states, in one plain sentence, why it is not a 9.
3. **Gate.** The minimum applicable score is the gate; an average never compensates for a score below 8. Pick exactly one verdict from scoring.md.
4. **Remediate** if the verdict is NEEDS CHANGES: send each fix to a worker (file/symbol, violated criterion, defect, expected outcome, verification), then re-review the corrected diff and rescore affected rows.
5. **Render the report card** (below).
6. **Write the final lead report** using [report.md](references/report.md). It carries the per-criterion evidence; the card does not replace it.

## Report card

1. Read [template.html](template.html). Copy it unchanged except for the `report` object at the top of the script.
2. Fill `report` from the real review:
   - `verdict`: exactly `READY FOR MERGE`, `NEEDS CHANGES`, or `BLOCKED — NOT READY FOR MERGE`.
   - `branch`, `base`, `pr`, `delegation`: real values, or `not created` and a disclosed self-review.
   - `scores`: all thirteen criteria, each with a one-line note. `0` only for a genuinely not applicable criterion; the card shows N/A and excludes it from the average and minimum.
   - For every applicable score below 9, the `note` is the reason it is not a 9: one short, plain sentence naming the concrete gap (for example "Android dark mode checked manually only."). The card shows it under the score with a "Why not 9" label, open by default, and warns when it is missing.
   - `checks`: every required check with its status and the command or target as `detail`.
   - `filesOver250`, `paramsOver6`, `magicLiterals`, `blockers`: short strings, or empty arrays.
   - `next`: the next recommended task or the exact remediation.
3. Render it with the inline visual tool (`show_widget`), titled `lead_report_<task-id>`, after one short sentence.

The card prints a red warning when the scorecard is incomplete or the verdict contradicts a score below 8, an unrun or failed check, or an open blocker. Fix the data or the verdict; never edit the template to hide the warning.

If the host has no inline visual tool (Codex, terminal-only sessions), skip the card, give the written report, and say the card could not be rendered.
