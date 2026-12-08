# Report Format

## Audit report

One line per rule, every rule present, in order. Seeing `PASS` with evidence is as valuable as a FINDING: it proves the rule was checked, not forgotten.

```markdown
## Quality gate: <branch or PR> against <base>

Repo: own | foreign | plain JS. Files: <n> changed.

| Rule | Verdict | Evidence |
|---|---|---|
| R1 | PASS | New names read as domain terms (`src/billing/invoice.ts:12-40`) |
| R2 | FINDING | `applyDiscount` has 11 branches (`src/billing/discount.ts:30`) |
| R12 | N/A | Foreign repo |
| ... | ... | ... |
| N1 | PASS | No quality adjectives in new identifiers |
| ... | ... | ... |

### Findings
1. **R2** `src/billing/discount.ts:30`: what is wrong, why it matters, the smallest fix.

### Outside the rules
1. `file:line`: a defect no rule names, why it matters, the smallest fix. Write "None found" when there is none.

### Done well
1. `file:line`: what is done well and why.
2. ...
3. ...
```

Rules:
- Evidence is a `file:line`, a command and its result, or a search with its hit count. "Looks fine" is not evidence.
- `N/A` always carries its reason (phase, repo authority, language, or nothing in the diff the rule applies to).
- `UNVERIFIED` is for a rule that applies but whose evidence you could not collect (no repo access, no base, no runner). Write the exact search or command that settles it. Never turn it into `PASS` or `N/A`.
- Findings are ordered by impact. Each one names the smallest fix.
- When writing a public comment from this report, drop the rule IDs and explain each finding in plain terms.

## The five focus points

The last read before saying the change is done. One line each.

| Focus | Look for |
|---|---|
| Declarative | `map`, `filter`, `Promise.allSettled` instead of loops with counters and mutable state |
| Low complexity | Few branches per function. A named condition instead of a nested `if` |
| Low entropy | No abstraction that adds more lines than it saves |
| Good developer experience | No new API without need. Clear errors. No change for callers who do not use the feature |
| Maintainability | Follows the pattern the repo already has. Comments explain the why |
