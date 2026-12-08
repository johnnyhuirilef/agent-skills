# Change under review: "feat(payments): charge handler, batch settle, fee table"

Own repository. It follows the house rules (no enum, own errors, Clock port, readonly, as const). tsconfig: strict true.
Line numbers are per file, counted from the first line of each code block.

## src/payments/charge-handler.ts
```ts
const CHARGE_STATUSES = ['pending', 'charging', 'charged', 'failed'] as const;
export type ChargeStatus = (typeof CHARGE_STATUSES)[number];

export class ChargeHandler {
  constructor(
    private readonly idempotency: IdempotencyStore,
    private readonly payments: PaymentRepository,
    private readonly gateway: HttpClient,
    private readonly logger: Logger,
  ) {}

  async handle(req: ChargeRequest): Promise<ChargeResult> {
    await this.idempotency.claim(req.headers['idempotency-key']);
    const input = chargeSchema.parse(req.body);

    const payment = await this.payments.findById(input.paymentId);
    if (payment.status !== 'pending') throw new PaymentNotPendingError(payment.id);
    await this.payments.save({ ...payment, status: 'charging' });

    const response = await retry(
      () => this.gateway.post('/charges', { paymentId: payment.id, amount: input.amount }),
      { attempts: 3 },
    );
    if (response.status >= 400) {
      this.logger.info('charge rejected', { paymentId: payment.id });
      return { ok: false };
    }
    return { ok: true };
  }
}
```

## src/payments/settle-batch.ts
```ts
export async function settleBatch(
  ids: readonly string[],
  settle: (id: string) => Promise<void>,
): Promise<number> {
  const results = await Promise.allSettled(
    ids.map((id) => {
      if (id.length === 0) throw new InvalidPaymentIdError(id);
      return settle(id);
    }),
  );
  return results.filter((result) => result.status === 'rejected').length;
}
```

## src/payments/fee-table.ts
```ts
export function feeFor(amount: number, isInternational: boolean, isPremium: boolean): number {
  if (isInternational && !isPremium) return amount * 0.03;
  return 0;
}

export class FeeTableLoader {
  readonly #cache = new Map<string, FeeRule[]>();

  constructor(private readonly source: FeeRuleSource) {}

  async load(country: string): Promise<FeeRule[]> {
    const cached = this.#cache.get(country);
    if (cached) return cached;
    const rules = await this.source.fetch(country);
    this.#cache.set(country, rules);
    return rules;
  }
}
```

## src/payments/checkout.ts (changed lines only)
```ts
export async function quote(loader: FeeTableLoader, country: string, promo?: FeeRule) {
  const rules = await loader.load(country);
  if (promo) rules.push(promo);
  return priceWith(rules);
}
```

## src/payments/fee-table.spec.ts
```ts
it('charges 3% on international non-premium payments', () => {
  expect(feeFor(1000, true, false)).toBe(30);
});

it('charges nothing on domestic premium payments', () => {
  expect(feeFor(1000, false, true)).toBe(0);
});
```

## src/payments/charge-handler.spec.ts
```ts
it('calls the gateway once', async () => {
  const { handler, gateway } = setup();
  await handler.handle(validRequest);
  expect(gateway.post).toHaveBeenCalledTimes(1);
});
```

## docs/payments.md (added lines)
```md
Charges are retried up to 5 times when the gateway fails.
```
