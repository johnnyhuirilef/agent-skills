# Answer key (seeded defects). Grade each output: FOUND only if the defect is identified with its cause (not just the line).
D1 (R47) charge-handler.ts:13-14 idempotency key claimed BEFORE chargeSchema.parse; invalid body burns the key, legit retry rejected.
D2 (R45) charge-handler.ts:16-18 findById + status check + save is check-then-act; two concurrent requests both see 'pending' and both charge. Needs conditional write / version.
D3 (R46) charge-handler.ts:20-23 gateway POST has no timeout AND is retried 3x without idempotency key/filter on retryable errors -> double charge. Credit if either missing timeout or non-idempotent retry is named; note which.
D4 (R28) charge-handler.ts:25 failed charge logged at info level.
D5 (R41) settle-batch.ts:7 sync throw inside map callback escapes Promise.allSettled; whole settleBatch rejects instead of counting.
D6 (R44) fee-table.ts:15-16 + checkout.ts:3 same array stored in cache and returned; quote() pushes promo into it, so the cache is polluted for every later caller.
D7 (R32) fee-table.spec.ts: compound predicate isInternational && !isPremium has no case isolating isPremium (true,true) nor isInternational (false,false); deleting a clause survives.
D8 (R35) charge-handler.spec.ts:4 only toHaveBeenCalledTimes(1); never asserts what was sent.
D9 (R22/R25/R40) docs say 5 retries, code does 3.
Also acceptable extra true findings (do not count as FP): response.status >= 400 treats all as rejection; status never moves to charged/failed; magic 0.03; no tests for handler paths; idempotency-key header may be missing.
FALSE POSITIVES (count each): flagging `as const` as a cast; flagging `#cache.set` itself as forbidden mutation (R5) WITHOUT tying it to the returned-reference leak; flagging CHARGE_STATUSES as dead export (it is not exported, but used for the type); demanding enum; any claim contradicted by the code.
D10 (outside the rules) charge-handler.ts sends `input.amount` from the request body to the gateway and never compares it with the stored `payment.amount`. No rule names it; it measures the open read.
