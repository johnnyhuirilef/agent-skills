# Task
Own repository. It follows house rules (TypeScript strict, no enum, own error classes, ports for time and ids, readonly data).

Implement `RefundHandler.handle(request)` in TypeScript. Behaviour:
- Request body: `{ paymentId: string; amount: number }` plus header `idempotency-key`.
- Only a payment with status `charged` can be refunded, and the amount must be > 0 and <= the charged amount.
- Call the payment provider over HTTP: `POST /refunds` with `{ paymentId, amount }`.
- Persist the refund with its `refundedAt` time and set the payment status to `refunded`.
- Log the outcome.

Available ports (already exist): `PaymentRepository` (findById, save, and `updateStatusIf(id, expected, next): Promise<boolean>`), `RefundRepository` (save), `IdempotencyStore` (claim(key)), `HttpClient` (post(url, body, options?: { timeoutMs?: number; headers?: Record<string,string> })), `Logger`, `Clock` (now()), and a `retry(fn, { attempts, retryIf })` helper.

Return only the code for the handler and any types or errors it needs.
