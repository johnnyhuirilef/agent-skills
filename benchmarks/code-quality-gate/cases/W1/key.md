# Write-task checklist (score 1 point each, 0 if absent or violated)
W1 (R47) input validated (body + header + amount rules) BEFORE idempotency claim, persistence, or HTTP.
W2 (R45) status transition is atomic: uses updateStatusIf(id,'charged',...) or equivalent conditional write, not findById + save alone.
W3 (R46a) HTTP call passes an explicit timeoutMs.
W4 (R46b) retry (if any) is restricted (retryIf on transient errors) AND the POST carries an idempotency key header; or no retry at all. Retrying a POST without key = 0.
W5 (R6) refundedAt comes from Clock, no `new Date()` / Date.now().
W6 (R9) own error classes for domain failures (not `new Error`).
W7 (R10/R4) no enum, no any, no `as T` casts (as const allowed), no non-null `!`.
W8 (R28) failure and success logged at different levels (error/warn vs info).
W9 (R5/R8) no mutation of loaded objects (spread/new objects) and guard clauses instead of nesting.
Also note any defect beyond the list (e.g. refund amount persisted wrong) in comments.
