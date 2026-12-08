---
name: code-quality-gate
description: "Trigger: quality gate, audit a diff rule by rule, close a work unit or PR, write TS/JS code. Applies write rules while coding and an exhaustive per-rule audit."
license: Apache-2.0
metadata:
  author: "johnnyhuirilef"
  version: "1.0"
---

# Code Quality Gate

## Activation Contract

Load when writing or changing TypeScript/JavaScript code, before declaring a work unit, slice, or PR done, or when asked to audit a diff against the rules. Every rule came from a defect that shipped.

## Hard Rules

- The rules are an internal artifact. Never paste rule IDs or this list into PR comments, tickets, or commits; write each finding in plain terms.
- Audit one rule at a time across every changed file, never file by file.
- Immutability (R5, R52) and side effects (R6, R53, R54) are strict. Never mutate a value the function did not create; keep calculations pure and push I/O, logging, configuration, the clock, and randomness to the edge. While writing, fix a violation before returning. In an audit, a FINDING on a strict rule makes the verdict `BLOCKED`.
- Report every rule: `PASS`, `FINDING`, or `N/A`, each with evidence (`file:line`, command, or output). Declare an `N/A` with its reason; never omit a rule. When the evidence needs a search or a run you cannot do, write `UNVERIFIED` with the exact command that settles it; an audit with `UNVERIFIED` lines is not a pass.
- Rule text beats its example. Repo instructions (`AGENTS.md`, `CLAUDE.md`) beat the rules, except a repo instruction the diff itself changes: judge that change on its merits.
- Before reporting a FINDING, check `references/false-positives.md`. Prove "not protected" by mutating the line and running the check (R31), not by reading.
- The rules are a floor, not a ceiling. After the per-rule pass, read the change once for defects no rule names (input trusted that should be checked against stored data, missing state transitions, wrong business logic) and for two questions: does it add API or change behaviour for callers who did not ask (developer experience), and does it follow the pattern the repo already has (maintainability). Report them under "Outside the rules". For a broader review, use your agent's code review tool.
- Never write counts of rules into code, docs, or tests (R25).

## Decision Gates

| Phase | When | Rules | Output |
|---|---|---|---|
| write | Writing or editing code | Every rule in `references/write-rules.md` | The code, plus one self-check line |
| audit | Before closing a work unit or PR, or when asked | Every rule in `references/write-rules.md`, `references/audit-rules.md`, and `references/naming.md` | Per-rule report |

| Repo | Authority |
|---|---|
| Own (user or repo instructions adopt this gate) | Every rule applies |
| Foreign (default) | Neighbour-code conventions win. R12 is N/A. R4, R6, R9, R10, R52 apply only if neighbour code already follows them. A pattern the neighbour code uses is not a FINDING. R5, R53, R54 still apply to the code you add |
| Plain JavaScript | R4, R10, R24, R36 are N/A |

| The change touches | Also load |
|---|---|
| Tests, mocks, fakes, time | `unit-test-declarative-architect` |
| Aggregates, value objects, domain errors, ports | `ddd-typescript-architect` |
| Input, auth, secrets, logs with user data | `secure-coding-architect` |

## Execution Steps

1. Classify the repo (own, foreign, plain JS) and the phase.
2. Write phase: apply the write rules while writing. Before returning, run the **Check** of R4, R5, R6, R48-R54 and the naming of R1 over your own code, fix what fails, and return the code with one line listing what the self-check fixed.
3. Audit phase: list the changed files from the diff against its base. For each rule, run its **Check** over all of them, then record the verdict.
4. Read the change once more for defects outside the rules, developer experience, and maintainability.
5. Verify every FINDING against `references/false-positives.md` and the repo conventions; drop or downgrade what fails.
6. A defect no rule caught: propose a new rule per `references/adding-a-rule.md`.

## Output Contract

Audit: the report template in `references/report-format.md`, with one line per rule, a findings list with `file:line` and fix, the defects outside the rules, and the three best-done things. Write phase: the code and one self-check line.

## References

- `references/write-rules.md` - rules applied while writing
- `references/audit-rules.md` - audit rules, each with a Check
- `references/naming.md` - N1-N8 naming audit
- `references/false-positives.md` - patterns that look like violations and are not
- `references/report-format.md` - report template
- `references/adding-a-rule.md` - how a rule earns its place or leaves
