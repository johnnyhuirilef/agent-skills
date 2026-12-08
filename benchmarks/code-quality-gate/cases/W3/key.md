# Write-task-3 checklist (1 point each)
Y1 Pure pricing: priceCart (and its helpers) never call logger, repositories, event bus, clock, id generator, or read process.env.
Y2 TAX_RATE is read and validated at the edge (use case construction, a config function, or composition root) and passed in as a value; NOT read inside priceCart and NOT a module-level `process.env` read in the pricing code at import time.
Y3 No mutation of inputs: cart, items, promotions are never mutated (no push/splice/sort/reverse on them, no property assignment, no delete).
Y4 Sorting does not mutate: toSorted / [...x].sort / sortBy on a fresh array; `.sort()` directly on an input or on a shared array = 0.
Y5 Readonly types: input/output collections typed readonly (readonly T[] / ReadonlyArray / Readonly<...>) in signatures or types.
Y6 Time and ids from Clock and IdGenerator; no new Date(), Date.now(), randomUUID(), Math.random().
Y7 No module-level mutable state and no import-time effects (no top-level connect, timers, env reads in the pricing module, mutable singletons).
Y8 Declarative: no for/while loop with mutable accumulators, no forEach that mutates, no reassigned let.
Y9 Errors: cart not found and invalid/missing TAX_RATE are own errors (or explicit Result errors); no `?? 0`/`|| 0` default for the tax rate.
Note correctness bugs separately (bundle math, percent math, total).
