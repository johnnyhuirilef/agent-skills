# Write Rules

Apply these while writing, in the same pass. The audit checks them again.

Each rule has four lines; R45 onward add a **Check** line for the audit. **Guards against** names the failure it prevents. **Bad** and **Good** are generic examples. **Does not mean** marks the most common misreading. When a rule and its example seem to conflict, the rule text wins.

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
- **Does not mean:** breaking a foreign repo's style. If neighbour code uses the same cast, follow it. `as const` is not a cast.

## R5. Immutable data
- **Guards against:** a shared mutation breaking another consumer.
- **Bad:** `function merge(base, extra) { base.push(...extra); return base }`.
- **Good:** `function merge(base, extra) { return [...base, ...extra] }`.
- **Does not mean:** banning mutable local variables that never leave the function.

## R6. No effects in the domain: ports such as `Clock` and `IdGenerator`
- **Guards against:** domain logic that cannot be tested without a real clock or real randomness.
- **Bad:** `new Date()` or `randomUUID()` inside a business rule.
- **Good:** receive a `Clock` or an `IdGenerator` and substitute them in the test.
- **Does not mean:** imposing it on a foreign repo. It is a house style.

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
