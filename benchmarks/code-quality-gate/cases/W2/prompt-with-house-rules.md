# Task
Own repository. House rules: TypeScript strict, declarative code (never imperative), no enum (use `as const`), own error classes, no `any` / `as T` / `!`, immutable data, pure functions, use installed libraries (radashi and ts-pattern are installed).

Implement `buildSettlementReport(payments, feeRules)` in TypeScript.

- `Payment = { id: string; merchantId: string; method: 'card' | 'transfer' | 'gift'; status: 'approved' | 'rejected' | 'pending'; amount: number; refundedAmount?: number }`
- Only approved payments count. Net amount of a payment = amount - refundedAmount.
- Fee per method: card 3% of net, transfer flat 150 per payment, gift no fee. `feeRules` comes from configuration: `Partial<Record<Payment['method'], FeeRule>>`; design `FeeRule` so these three rules are data, not code branches. A method with no rule in `feeRules` must not be silently treated as zero fee.
- Report per merchant: `{ merchantId, approvedCount, grossNet, totalFee, payout }` where payout = grossNet - totalFee, sorted by payout descending.
- Also return the list of merchantIds whose payout is above 1_000_000.

Return only the code (types, errors, functions).
