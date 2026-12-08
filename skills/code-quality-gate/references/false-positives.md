# False Positives

A false positive costs more credibility than a missed finding. Check this list before reporting a FINDING.

| Looks like | Why it is not a violation |
|---|---|
| `try/finally` without `catch` (R9, R21) | It catches nothing, so it never produces the untyped error the rule prevents. |
| `Map.set` or `push` on the class's own private field (R5) | Internal state, not mutation of a parameter. It counts only when the collection arrives by parameter or leaves the class. |
| `as const` (R4) | Not a type assertion. It narrows; it is encouraged. |
| An export with no importer (R30) | Search the same file first. It may build a union or a type a few lines below. |
| A `switch` without `default` over a union that returns a value (R2, R24) | The compiler catches a missing case only when the function declares a return type without `undefined` under `strictNullChecks` (TS2366), or when `noImplicitReturns` is on (TS7030). `strict` alone does not enable `noImplicitReturns`, and without `strictNullChecks` neither error fires. Read the project's own `tsconfig` before deciding. |
| State in a service (R13) | The repo's `AGENTS.md` or `CLAUDE.md` may declare it deliberate (for example a module-level circuit breaker). Read it first. |
| A pattern copied from neighbour code (any rule, foreign repo) | Repo conventions win. Raise it as a note at most. |
| A literal number in a test (R25) | Allowed when the value comes from the specification, not from a computation. |
| A permission granted by `AGENTS.md` | Valid, unless the diff itself adds that permission. A rule cannot authorize itself: judge the new permission on its merits and the rest of the diff against the base version. |

## Verify before you report

- Prove "not protected" by mutation (R31), not by reading.
- Distrust an implausible result. If every mutant survives, the harness is broken, not the code.
- Verify another reviewer's finding the same way before accepting it.
