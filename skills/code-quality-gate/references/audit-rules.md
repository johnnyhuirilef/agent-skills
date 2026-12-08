# Audit Rules

Run each rule as one pass over every changed file. The **Check** line says how to look. The audit also re-checks R1-R14 (`write-rules.md`) and runs N1-N8 (`naming.md`).

Same four lines as the write rules, plus **Check**. When a rule and its example seem to conflict, the rule text wins.

## R15. A port needs a real implementer
- **Guards against:** interfaces that exist only for a mock.
- **Bad:** a `Notifier` interface whose only implementation lives in the tests.
- **Good:** the port has at least one production implementation.
- **Does not mean:** banning new interfaces. The interface needs something real behind it.
- **Check:** for each new port, search its method names repo-wide. Only the port and its spec means the sole implementer is a test double.

## R16. Repeated lists go out of sync
- **Guards against:** two copies of the same list that drift apart.
- **Bad:** a README that lists a directory's folders by hand.
- **Good:** one source; the others link to it or are generated from it.
- **Does not mean:** banning summaries. A summary links to the source and does not copy it.
- **Check:** for each enumeration the diff adds or edits (fields, states, names), count its copies and mark which ones the compiler checks.

## R17. The fingerprint and the stored value come from the same object
- **Guards against:** a hash or signature that describes a different value from the one stored.
- **Bad:** `hash(input)` and then `save(normalize(input))`.
- **Good:** `const value = normalize(input)`, then `hash(value)` and `save(value)`.
- **Does not mean:** computing everything on one line. Both only need to come from the same object.
- **Check:** for each hash, signature, dedup key, or ETag, trace its input and the persisted value back to one variable.

## R18. A new root field is a domain decision
- **Guards against:** contract changes that stall the merge in a design discussion.
- **Bad:** adding `retryCount` at the root of a public object to fix an internal bug.
- **Good:** fix it without touching the contract, or raise the design question first.
- **Does not mean:** never adding fields. Add them with an explicit decision.
- **Check:** list every field the diff adds to a public type, DTO, event, or response; each needs a stated reason.

## R19. The source's name does not enter the contract
- **Guards against:** a contract tied to one provider.
- **Bad:** `stripeCustomerId` in a generic payments interface.
- **Good:** `externalCustomerId`; the provider stays in the adapter.
- **Does not mean:** hiding the provider inside the adapter. There the real name is correct.
- **Check:** search contract types for vendor names, mixed languages, and flat fields that copy the source's grouping.

## R20. One problem solved two ways
- **Guards against:** two mechanisms for the same job in the same code.
- **Bad:** a hand-written `try/finally` when the base class already uses `finalize` for that.
- **Good:** return to the pattern that already exists.
- **Does not mean:** banning improvements to the existing pattern. If it improves, change every place.
- **Check:** for each operation the diff performs (parse, map an error, retry, bound a window), search how the repo already does it.

## R21. Swallowed errors without a signal
- **Guards against:** failures that vanish with no log and no response.
- **Bad:** `catch {}` or `catch (e) { return null }` with nothing recorded.
- **Good:** every `catch` rethrows, logs, or returns an error the caller can see.
- **Does not mean:** every `catch` must log. The error only needs to leave some signal.
- **Check:** grep every `catch`, `.catch(`, and error-tuple guard in the diff; read what each does with the error.

## R22. Documentation describes a mechanism that no longer exists
- **Guards against:** stale docs that mislead more than missing docs.
- **Bad:** a comment or README that names an option the change removed.
- **Good:** update the docs in the same commit that changes the mechanism.
- **Does not mean:** rewriting docs the change does not touch.
- **Check:** for each renamed or removed name, search it in `README*`, `AGENTS.md`, `CLAUDE.md`, config files, and `.env.example`.

## R23. Required configuration nobody reads
- **Guards against:** dead config users must fill in for nothing.
- **Bad:** a required `timeoutMs` option no code reads.
- **Good:** the code uses that option, or it is removed.
- **Does not mean:** banning options reserved for the future, if they are optional and documented.
- **Check:** for each config key, search readers outside config and tests. Then the reverse: every secret or variable the code demands has a way to be injected.

## R24. An unreachable `throw` means the type is too wide
- **Guards against:** runtime defences for cases the type allows but that never happen.
- **Bad:** `if (typeof id !== 'string') throw ...` when `id` is always a string.
- **Good:** a more precise type, so the compiler rules that case out.
- **Does not mean:** removing validation of external data. User or network input is still validated.
- **Check:** for each new `throw` or defensive branch, ask whether any caller can reach it.

## R25. Derived numbers are computed in code
- **Guards against:** hand-written numbers that go stale.
- **Bad:** `expect(items).toHaveLength(41)`, or a title that says "41 rules".
- **Good:** `expect(items).toHaveLength(RULES.length)`, or text without the fixed number.
- **Does not mean:** banning literals in tests. An expected value that comes from the specification is written literally.
- **Check:** for each numeric literal in code, docs, or comments, search for a constant or computation that already holds it.

## R26. Derived margins need slack
- **Guards against:** brittle tests that fail by milliseconds.
- **Bad:** `expect(elapsed).toBe(timeout)`.
- **Good:** `expect(elapsed).toBeGreaterThanOrEqual(timeout)` with a reasonable margin.
- **Does not mean:** margins so wide the test can no longer fail.
- **Check:** look for exact equality on time, size, or count values that the runtime computes.

## R27. Migrating a mechanism cleans up what the old one left
- **Guards against:** two live mechanisms at the same time.
- **Bad:** adding the new config system and keeping the old file reader.
- **Good:** the migration removes the old mechanism's code, config, and docs.
- **Does not mean:** breaking compatibility without notice. A deprecated path may stay, with an exit date.
- **Check:** for each replaced mechanism, search its old entry points, config keys, and docs.

## R28. Different outcomes use different log levels
- **Guards against:** errors lost among informational messages.
- **Bad:** `logger.info('payment failed')`.
- **Good:** `logger.error(...)` for the failure and `logger.info(...)` for the success.
- **Does not mean:** adding logs where there were none. The rule is about the level of existing ones.
- **Check:** read each log call in the diff next to the branch it sits in.

## R29. A broad assertion on shared state
- **Guards against:** tests that depend on what other specs left behind.
- **Bad:** `expect(registry.size).toBe(1)` on a global registry.
- **Good:** `expect(registry.has(myKey)).toBe(true)`.
- **Does not mean:** banning counts. Counting is fine when the state belongs to the test.
- **Check:** for each assertion on a size, count, or full collection, find out who else writes to it.

## R30. Created and never called
- **Guards against:** dead code the reviewer still has to read.
- **Bad:** an exported helper no code uses.
- **Good:** use it in the same change, or delete it.
- **Does not mean:** deleting a public API that users call from outside the repo.
- **Check:** search each new symbol outside its file and its spec. Before reporting, search inside the same file too.

## R31. A test that cannot fail: mutate the line and run it
- **Guards against:** tests that pass with or without the fix.
- **Bad:** writing the test and seeing it green, nothing more.
- **Good:** break each new line on purpose (a mutant) and check that some test fails.
- **Does not mean:** mutating the whole file. Mutate the lines the change touched.
- **Check:** back up the file, mutate one changed line, run the covering test, restore, and confirm `git status` is clean. If every mutant survives, suspect the harness first.

## R32. Each clause of a compound predicate needs a case that isolates it
- **Guards against:** clauses that can be deleted with nothing failing.
- **Bad:** `if (a && b)` with one test where both are true and one where both are false.
- **Good:** one case with `a` true and `b` false, and one with `a` false and `b` true.
- **Does not mean:** testing every combination. One case per clause is enough.
- **Check:** for each `&&`, `||`, or multi-clause `WHERE`, find the case where that clause alone decides the outcome.

## R33. Use the real token, not an invented one
- **Guards against:** false results from a replica that does not behave like the original.
- **Bad:** testing with a home-made injection token that imitates the framework's.
- **Good:** import and use the real token, class, or constant.
- **Does not mean:** banning test doubles. A double is valid when registered under the real identifier.
- **Check:** for each identifier a test registers or compares, confirm it is imported from the real source.

## R34. A rule applied to half its cases
- **Guards against:** fixes that cover one variant and leave the siblings broken.
- **Bad:** the fix handles class providers and forgets factory providers.
- **Good:** list every variant the rule covers and test each one.
- **Does not mean:** widening the PR. If a variant stays out on purpose, say so.
- **Check:** for each new rule or branch, enumerate the sibling paths that should follow it and check them one by one.

## R35. Cardinality and content are separate assertions
- **Guards against:** tests that count calls but never look at what was sent.
- **Bad:** only `expect(send).toHaveBeenCalledTimes(1)`.
- **Good:** also `expect(send).toHaveBeenCalledWith(expectedMessage)`.
- **Does not mean:** always two assertions. If only the content matters, that one is enough.
- **Check:** for each call-count assertion, look for the matching content assertion.

## R36. A type change breaks tests the CI does not run
- **Guards against:** specs that no longer compile and nobody notices.
- **Bad:** changing a signature and running only a test runner that does not type-check.
- **Good:** also run the type checker over the specs that touch that type, and the suites CI skips (E2E, integration, manual).
- **Does not mean:** type-checking the whole monorepo on every change.
- **Check:** for each changed type or contract, list the specs that use it and whether CI runs them.

## R37. A coverage threshold measures the denominator
- **Guards against:** believing a green CI proves the fix.
- **Bad:** "coverage is still 90%, so the fix is tested."
- **Good:** check that a test runs the fixed line and fails without it.
- **Does not mean:** ignoring coverage. It is a signal, not a proof.
- **Check:** for each fixed line, name the test that fails without it (R31).

## R38. A mock proves what the code calls, not what the library does
- **Guards against:** green tests with a mock that does not behave like the real library.
- **Bad:** a synchronous mock of a client that is really asynchronous.
- **Good:** test against the real library (real server, in-process injection, container) when its behaviour matters.
- **Does not mean:** banning mocks. They verify what the code calls.
- **Check:** for each mocked dependency whose behaviour the change relies on, ask whether a test exercises the real one.

## R39. A comment about a third party is verified in the third party's code
- **Guards against:** false comments about how a dependency works.
- **Bad:** `// the database rejects this value`, without checking.
- **Good:** read the code or run the dependency at the installed version, then write the comment.
- **Does not mean:** citing third-party code in every comment. Having checked is enough.
- **Check:** for each comment that claims a dependency's behaviour, find the evidence.

## R40. A rule the author states and breaks in the same commit
- **Guards against:** a comment or doc promising something the change itself does not keep.
- **Bad:** the comment says "every value is preserved" and a case in the same commit drops one.
- **Good:** one test for each promise the comment makes.
- **Does not mean:** stop stating rules. A stated rule must be true.
- **Check:** list each promise in new comments, docs, and test names; find the test that holds it.

## R41. A shape change moves where a `throw` is caught
- **Guards against:** errors escaping the handling that used to catch them.
- **Bad:** a synchronous `throw` before the promise is created, inside `Promise.allSettled(items.map(fn))`. The error escapes the `allSettled`.
- **Good:** an `async fn`, or wrap the call so the error becomes a rejection.
- **Does not mean:** wrapping everything in `try/catch`. Check where each `throw` lands after the change.
- **Check:** for each refactor that moves code between sync and async, or between callback stages, trace where each `throw` ends up.

## R42. A change that moves or deletes state shared with a third party is tested on each of the third party's exit paths
- **Guards against:** fixing the normal path and breaking the others.
- **Bad:** the fix moves a header from one object to another, and the test covers only the normal response.
- **Good:** one case for each exit of the third party that reads that state (normal response, direct socket write, streaming).
- **Does not mean:** testing the third party's whole API. Only the exits the changed state passes through.
- **Check:** list the third party's exit paths that read the changed state; each needs a case.

## R43. If something did nothing on the base and now throws, that is a contract change: test it with the resource already sent or closed
- **Guards against:** new errors in edge states that used to be ignored.
- **Bad:** a call that did nothing once the response was sent, and now throws "headers already sent".
- **Good:** a case with the resource already sent, closed, or released, comparing the result with the base.
- **Does not mean:** throwing is always wrong. If the new error is the intended behaviour, decide it and document it.
- **Check:** for each new `throw`, compare with the base: what did that path do before?

## R44. One array or object passed to two owners that can change it separately gets a copy, and a later change is tested through each owner
- **Guards against:** a change made by one owner showing up in the other.
- **Bad:** the fix stores the same list in a cache and in the response. A later step adds an item to the cache and the response gets it too.
- **Good:** each owner gets its own copy, and a test changes the value through one owner and checks the other is unchanged.
- **Does not mean:** always copying. A value nobody changes later, or that must look the same on both sides, may be shared.
- **Check:** for each value stored in two places (cache and response, state and event), find who can change it afterwards.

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
