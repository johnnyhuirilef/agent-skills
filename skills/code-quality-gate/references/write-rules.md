# Write Rules

Apply these while writing, in the same pass. The audit checks them again.

Each rule has four lines; rules with a **Check** line say how the audit finds them. **Guards against** names the failure it prevents. **Bad** and **Good** are generic examples. **Does not mean** marks the most common misreading. When a rule and its example seem to conflict, the rule text wins. Rules marked **(strict)** block the change when violated.

## R1. Declarative names: the name says what the thing is
- **Guards against:** having to read the implementation to understand a name.
- **Bad:** `const data = load()`.
- **Good:** `const pendingInvoices = loadPendingInvoices()`.
- **Does not mean:** long names. A short name the repo already uses is correct.

The audit expands this rule into N1-N8 (`naming.md`).

## R2. Low cyclomatic complexity: more than 8 branches is two jobs in one function
- **Guards against:** functions nobody can test case by case.
- **Bad:** a function with a 6-case `switch` and 4 nested `if`.
- **Good:** split the work, or use the helper the repo already has for that flow.
- **Does not mean:** splitting a function only to lower the number. The split must follow a real job.

## R3. Low entropy: no single-use abstraction that adds more lines than it saves
- **Guards against:** code the reviewer pays for line by line and gets nothing back.
- **Bad:** a `HeaderMerger` class with an interface and a factory, used in one place.
- **Good:** three lines where they are used.
- **Does not mean:** banning abstractions. One used in two or more places, or one that hides something hard, is allowed.

## R4. Type safety: no `any`, no `as T`, no `!`
- **Guards against:** errors the compiler would see and a cast hides.
- **Bad:** `const user = data as User`.
- **Good:** a type guard, or a more precise type in the signature.
- **Also:** a caught error is `unknown`. Narrow it with `instanceof` or a type guard (`if (error instanceof ProviderError)`), never `error as ProviderError`.
- **Does not mean:** breaking a foreign repo's style. If neighbour code uses the same cast, follow it. `as const` is not a cast.

## R5. Immutable data (strict)
- **Guards against:** a shared mutation breaking another consumer.
- **Bad:** `function merge(base, extra) { base.push(...extra); return base }`; `items.sort(byTotal)` on an array the function received.
- **Good:** `function merge(base, extra) { return [...base, ...extra] }`; `items.toSorted(byTotal)`, `toReversed()`, `with(i, v)`, `{ ...order, status }` (ES2023; on older targets copy first: `[...items].sort(byTotal)`).
- **Does not mean:** banning mutation of a local value created in the same function that never leaves it.
- **Check:** grep the diff for `.sort(`, `.reverse(`, `.splice(`, `.push(`, `.pop(`, `.shift(`, `.unshift(`, `.fill(`, `delete `, `Object.assign(` with a non-literal target, and assignments to a parameter's property (`param.x =`). Each must act on a value created in the same function and never shared.

## R6. No effects in the domain: ports such as `Clock` and `IdGenerator` (strict)
- **Guards against:** domain logic that cannot be tested without a real clock or real randomness.
- **Bad:** `new Date()` or `randomUUID()` inside a business rule.
- **Good:** receive a `Clock` or an `IdGenerator` and substitute them in the test.
- **Does not mean:** imposing it on a foreign repo. It is a house style.
- **Check:** grep domain and calculation code for `new Date(`, `Date.now(`, `Math.random(`, `randomUUID(`, and `performance.now(`.

## R7. Seam awareness
- **Guards against:** tests that cannot substitute a dependency without hacks.
- **Bad:** a module that imports and calls a global HTTP client directly.
- **Good:** know, before writing, where the test will substitute that dependency.
- **Does not mean:** injecting everything. Only what a test needs to substitute.

## R8. Early return and guard clauses
- **Guards against:** deep nesting that hides the main path.
- **Bad:** `if (user) { if (user.active) { ...whole body... } }`.
- **Good:** `if (!user?.active) return;` then the body without nesting.
- **Does not mean:** many `return` statements scattered through the logic. Guards go at the top.

## R9. Own errors, not native ones
- **Guards against:** errors the caller cannot tell apart.
- **Bad:** `throw new Error('not found')`.
- **Good:** `throw new InvoiceNotFoundError(id)`.
- **Does not mean:** creating error classes in a foreign repo. There, use the error type the repo uses.

## R10. No `enum`: `as const` tuples
- **Guards against:** the extra code an `enum` emits and its typing problems.
- **Bad:** `enum Status { Open, Closed }`.
- **Good:** `const STATUS = ['open', 'closed'] as const` and `type Status = (typeof STATUS)[number]`.
- **Does not mean:** rewriting a foreign repo's `enum`s. It is a house style.

## R11. Comments explain only the why
- **Guards against:** comments that repeat the code, or that justify an odd shape instead of changing it.
- **Bad:** `// increment the counter` above `count++`.
- **Good:** `// The framework replaces raw headers at writeHead, so the value is copied first.`
- **Does not mean:** no comments. A why the code cannot show needs its comment.

## R12. Use the installed libraries
- **Guards against:** hand-writing what a project dependency already solves.
- **Bad:** a custom `groupBy` in a project that already depends on a utility library that has one.
- **Good:** import it from that library (for example `radashi`, `ts-pattern`, `type-fest`, `neverthrow`, when installed).
- **Does not mean:** adding those libraries to a foreign repo. There the rule is N/A.

## R13. Stateless code
- **Guards against:** data that leaks from one call into the next.
- **Bad:** a module-level `let cache = {}` that a function fills and never clears.
- **Good:** state enters by parameter, or lives in an instance with a clear lifecycle.
- **Does not mean:** banning module constants. What is banned is state that changes.

## R14. Read the documentation when in doubt
- **Guards against:** claiming how an API works from memory.
- **Bad:** "this runtime function honours option X", without reading it.
- **Good:** read the documentation or the source of the installed version, and cite it.
- **Does not mean:** trusting documentation over code. When the two disagree, run it and measure.

## R45. Check-then-act on shared state is one atomic operation
- **Guards against:** lost updates and resurrected records when two requests interleave between the read and the write.
- **Bad:** `const token = await repo.findById(id); if (token.status === 'active') await repo.save({ ...token, status: 'revoked' })`.
- **Good:** one conditional write that repeats the predicate (`UPDATE ... WHERE id = $1 AND status = 'active'`), or a compare-and-set on a version.
- **Does not mean:** locking everything. State that only one request can own needs no atomicity.
- **Check:** for each read followed by a write of the same record or key (find + save, get + set, exists + insert, an upsert after a check), confirm the write repeats the read's predicate or uses a version or lock.

## R46. Every outbound call has a timeout, and only idempotent operations are retried
- **Guards against:** a hung dependency holding the request until the platform kills it, and a retry that charges or sends twice.
- **Bad:** `http.post(chargeUrl, body)` with no timeout, inside a generic retry loop.
- **Good:** an explicit timeout per call; retries only for idempotent operations or with an idempotency key, with capped backoff and jitter.
- **Does not mean:** retrying every error. Retry only failures that can succeed later (timeouts, 5xx, throttling), never validation errors.
- **Check:** for each new HTTP, database, queue, or SDK call, find its timeout. For each retry, find the idempotency guarantee and the filter on retryable errors.

## R47. Validate before any effect
- **Guards against:** an effect that happens before a validation fails (a claimed idempotency key, an audit row, an enqueued job), which turns the legitimate retry into a rejection or leaves a half-done operation.
- **Bad:** `await idempotency.claim(key); const input = schema.parse(body);`.
- **Good:** parse and validate first; then claim the key, write the audit, and enqueue.
- **Does not mean:** validating what needs the effect's result. Every check that depends only on the input runs before the first effect.
- **Check:** for each handler in the diff, list its effects in order and mark where the last input validation sits.

## R48. Declarative code: say what the result is, not how to build it step by step
- **Guards against:** loops with counters, flags and accumulators that hide the intent and grow a branch per change.
- **Bad:** `let total = 0; for (const p of payments) { if (p.status === 'approved') { total += p.amount } }`.
- **Good:** `const total = sum(payments.filter(isApproved), (p) => p.amount)`; `Array.from({ length }, pick)` instead of a push loop; `find`/`some` instead of a flag variable; `Promise.allSettled(items.map(run))` instead of a loop of awaits.
- **Does not mean:** banning `reduce`, which is a real reduction, or replacing it with a `for` to satisfy a linter. A loop stays when it reads better: early exit over an async sequence, `for await`.
- **Check:** grep the diff for `for (`, `while (`, `forEach(`, and `let`; each one needs a reason the expression form is worse.

## R49. Rules as data: a variation per case lives in a table, not in a branch per case
- **Guards against:** an `if`/`switch` arm per kind (payment method, country, type) that every new kind has to edit.
- **Bad:** `if (method === 'gift') return 8; if (method === 'card') return 18;`.
- **Good:** `const BUY_ORDER_LENGTH = { gift: 8, card: 18 } as const satisfies Record<Method, number>`, or a discriminated union of rules (`{ kind: 'percent', rate } | { kind: 'flat', amount }`) read by one pure function. Configuration that varies per tenant or merchant is data in config or storage, not code.
- **Does not mean:** a rules engine for two cases with different logic. When the cases differ in behaviour, not in values, keep the code and match on the union (R50).
- **Check:** for each `if`/`switch` on a kind, ask whether the arms differ only in values. If so, it is a table.

## R50. Matching on a union is exhaustive
- **Guards against:** a new member of a union silently falling through a `default`, or returning `undefined`.
- **Bad:** `switch (rule.kind) { case 'percent': ...; default: return 0 }`.
- **Good:** `match(rule).with({ kind: 'percent' }, ...).with({ kind: 'flat' }, ...).exhaustive()`, a `Record<Union, ...>` table with `satisfies`, or a `const unreachable: never = rule` in the last branch.
- **Does not mean:** a `default` is always wrong. It is right for open input (strings from the network) that is not a union.
- **Check:** for each `switch`, `match`, or lookup on a union type, find what proves every member is handled.

## R51. Absence is not zero
- **Guards against:** inventing data. `?? 0`, `|| 0`, or `?? []` on a value that can be missing turns "unknown" or "not configured" into a fact the caller trusts.
- **Bad:** `const fee = feeRules[method]?.rate ?? 0` when a missing rule is a configuration error.
- **Good:** a missing value is an explicit case: an own error, a `Result` error, or a union member (`{ kind: 'unknown' }`). Use a default only when the specification defines it.
- **Does not mean:** never defaulting. An optional field whose specification says "absent means zero" may default to zero, with that line of the spec in mind.
- **Check:** grep the diff for `?? 0`, `|| 0`, `?? []`, `?? ''`, and `|| []`; each needs the spec line that defines the default.

## R52. Readonly in the types (strict)
- **Guards against:** mutation the compiler could have refused. R5 relies on discipline; `readonly` makes the type enforce it.
- **Bad:** `function priceCart(items: CartItem[]): PricedLine[]`.
- **Good:** `function priceCart(items: readonly CartItem[]): readonly PricedLine[]`; `type Cart = Readonly<{ id: string; items: readonly CartItem[] }>`; `ReadonlyMap`, `ReadonlySet`, `as const` for constant tables.
- **Does not mean:** freezing objects at runtime, or `Readonly<>` on a builder that is meant to be mutated locally.
- **Check:** for each new or changed signature and exported type, look for array, map, set, or object parameters and results without `readonly`.

## R53. Pure core, effects at the edge (strict)
- **Guards against:** calculation code that logs, persists, reads the environment or the clock, so it cannot be tested or reused without its infrastructure.
- **Bad:** `function priceCart(cart) { const tax = Number(process.env.TAX_RATE); logger.info('pricing'); ... }`.
- **Good:** `priceCart(cart, promotions, taxRate)` only computes and returns a value. The use case or handler reads configuration, calls the clock, saves, publishes, and logs around it: `const priced = priceCart(cart, promotions, config.taxRate); await orders.save(...)`.
- **Does not mean:** no effects anywhere. Handlers, use cases, and adapters are where effects belong; keep them thin and sequential.
- **Check:** for each function that computes a value, list its calls to loggers, repositories, HTTP or SDK clients, event buses, `process.env`, the clock, and randomness. Any hit means the calculation and the effect are split.

## R54. No effects on import (strict)
- **Guards against:** tests that open connections or read the environment just by importing a module, and behaviour that depends on import order.
- **Bad:** a module whose top level does `const client = await connect(url)`, `setInterval(flush, 1000)`, `process.on('exit', ...)`, or `const TAX_RATE = Number(process.env.TAX_RATE)` inside calculation code.
- **Good:** the top level only declares constants, types, functions, and classes. Connecting, timers, listeners, and reading configuration happen in a function the composition root calls once.
- **Does not mean:** banning one configuration module that parses the environment at startup and is imported only by the composition root.
- **Check:** read each changed module's top level for `await`, `connect(`, `setInterval(`, `setTimeout(`, `.on(`, `process.env`, and calls that are not declarations.
