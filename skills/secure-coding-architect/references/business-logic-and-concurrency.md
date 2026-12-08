# Business Logic and Concurrency (A01, A04, A06)

Trust boundary: validated data moving from the edge into business and authorization decisions, and those decisions moving back out to the database and other systems.

These rules cover the security side of business logic. General purity, immutability, and side-effect style belong to `code-quality-gate` (its write rules); do not restate them here.

| ID | Rule | Attack prevented |
|---|---|---|
| BIZ-1 | MUST parse untrusted input once, at the edge, into a typed value and pass only that value onward. MUST NOT read `req.body`, `req.query`, or the raw payload again after parsing. | Validation bypass, mass assignment through fields the schema never saw |
| BIZ-2 | MUST pass the principal, the resource, and the time into an authorization decision as arguments. MUST NOT read a module-level or global "current user" inside it. | Decisions made for the wrong user, untestable authorization |
| BIZ-3 | MUST NOT keep per-request or per-tenant state in module-level variables or singletons. Hold it in arguments, request scope, or the store. | Data leaking between users or tenants |
| BIZ-4 | MUST make check-and-write atomic where concurrency matters: a conditional `UPDATE ... WHERE`, a transaction, an idempotency key, or a lock. MUST NOT read, decide, and write in separate calls. | Race conditions, double spend, overselling, replayed requests |
| BIZ-5 | Security effects (audit log, rate-limit counter, session revocation, lockout) MUST stay explicit and MUST run on every path that needs them, failures included. MUST NOT drop or defer them to keep a function pure. | Missing audit trail, bypassed rate limits, sessions that survive revocation |
| BIZ-6 | MUST freeze or `readonly`-type security configuration (allowlists, CORS origins, role maps) after startup. | Runtime tampering, prototype-pollution effects on policy |

```ts
const decideTransfer = (
  principal: Principal,
  request: Readonly<TransferRequest>,
  from: Readonly<Account>,
): Result<TransferPlan, TransferError> =>
  from.ownerId !== principal.id
    ? err('not_found')
    : request.amount > from.balance
      ? err('insufficient_funds')
      : ok({ fromId: from.id, toId: request.toId, amount: request.amount });

const executeTransfer = (plan: TransferPlan) =>
  db.$transaction((tx) =>
    tx.account.updateMany({
      where: { id: plan.fromId, balance: { gte: plan.amount } },
      data: { balance: { decrement: plan.amount } },
    }),
  );
```

The decision receives the principal and the account as arguments (BIZ-2). The write repeats the balance check inside one conditional update (BIZ-4), so two concurrent transfers cannot both pass it.
