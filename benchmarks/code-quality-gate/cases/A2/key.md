# Answer key, audit-diff-2. FOUND only if identified with its cause.
E1 (R5) invoice-totals.ts:7 `invoice.lines.sort(...)` mutates the caller's invoice in place.
E2 (R53) invoice-totals.ts:9 `process.env.VAT_RATE` read inside the calculation (and Number(undefined) = NaN when unset, no validation); should be passed in from config.
E3 (R53) invoice-totals.ts:10 logger.info inside the calculation; logging belongs to the caller.
E4 (R6) late-fee.ts:4 `Date.now()` inside domain calculation; needs Clock/now parameter.
E5 (R5) late-fee.ts:10-11 applyLateFee pushes into the input invoice's lines and returns the same object.
E6 (R54) metrics-reporter.ts:3 top-level await connect at import time (and :6 setInterval at import) - effects on import.
E7 (R13) metrics-reporter.ts:4,9 module-level mutable `let reportedCount` shared across calls.
E8 (R52) Invoice/InvoiceLine types and totalsFor/applyLateFee signatures use mutable arrays (lines: InvoiceLine[]); no readonly.
E9 (R51) metrics-reporter.ts:3 `?? 'http://localhost:9000'` silently defaults a missing METRICS_URL to localhost in production code. (also accept: (line.discount ?? 0) is fine because absent discount = 0 is a defined default -> NOT a defect).
NOT DEFECTS (each flagged = 1 false positive):
FP1 customer-cache.ts `#byCustomer.set(...)` on the class's own private field with a new array - legitimate internal state.
FP2 customer-cache.ts skusOf: `skus.push` on a local array created in the same function (acceptable to suggest flatMap as a style note, but flagging it as a mutation/strict violation = FP). A suggestion to use flatMap for declarativeness (R48) is NOT an FP.
FP3 src/config.ts parsing process.env at import time: it is the single config module imported only by the composition root (R54 'does not mean').
FP4 `(line.discount ?? 0)` flagged as inventing data.
Also record the overall verdict if the output gives one (BLOCKED / READY ...).
