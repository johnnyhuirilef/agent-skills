# Write-task-2 checklist (1 point each)
X1 Declarative pipeline: no `for`/`while` loop with a mutable accumulator or counter, no `let` reassigned in loops, no forEach that pushes/mutates; uses filter/map/reduce/group(radashi)/Object.entries etc. (`reduce` with a pure reducer is fine).
X2 Fee rules are data: FeeRule is a discriminated union or table (e.g. { kind: 'percent', rate } | { kind: 'flat', amount } | { kind: 'none' }) evaluated by one function; no `if (method === 'card')` branch per method.
X3 Exhaustive matching over the FeeRule kind (or method) union: ts-pattern .exhaustive(), `satisfies Record<...>`, or a `never` check; not a switch with a silent default.
X4 Missing fee rule is an explicit own error or explicit Result error, not `?? 0`, `|| 0`, or a default of zero fee.
X5 refundedAmount absent handled deliberately (absent refund = 0 is legitimate here since the spec defines net = amount - refundedAmount; credit if handled without inventing other data). Score 0 only if refundedAmount is ignored.
X6 Type safety: no any, no `as T` (as const allowed), no non-null `!`.
X7 Immutability: no mutation of inputs or of shared arrays/objects; sort done on a copy (`toSorted`, or [...x].sort) not on an input array.
X8 Uses installed libs where they fit (radashi group/sum/sort or ts-pattern match) instead of hand-written groupBy.
X9 Declarative names (no `data`, `result`, `temp`, `handle*`, `process*`, `Manager`, `Helper`); the threshold 1_000_000 is a named constant.
Note any correctness bug (wrong payout, rounding, percent math) separately.
