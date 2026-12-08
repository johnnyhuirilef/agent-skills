# Change under review: "feat(billing): invoice totals, late fees and a metrics reporter"

Own repository. It follows the house rules. tsconfig: strict true, target ES2023.
Line numbers are per file, counted from the first line of each code block.

## src/billing/invoice-totals.ts
```ts
import { logger } from '../infra/logger';

export type InvoiceLine = { sku: string; amount: number; discount?: number };
export type Invoice = { id: string; customerId: string; lines: InvoiceLine[]; issuedAt: Date };

export function totalsFor(invoice: Invoice) {
  invoice.lines.sort((a, b) => b.amount - a.amount);
  const net = invoice.lines.reduce((sum, line) => sum + line.amount - (line.discount ?? 0), 0);
  const vatRate = Number(process.env.VAT_RATE);
  logger.info('computed invoice totals', { invoiceId: invoice.id, net });
  return { topLine: invoice.lines[0], net, vat: net * vatRate, total: net * (1 + vatRate) };
}
```

## src/billing/late-fee.ts
```ts
const DAY_MS = 86_400_000;

export function lateFeeFor(invoice: Invoice, feePerDay: number): number {
  const daysLate = Math.floor((Date.now() - invoice.issuedAt.getTime()) / DAY_MS) - 30;
  if (daysLate <= 0) return 0;
  return daysLate * feePerDay;
}

export function applyLateFee(invoice: Invoice, fee: number): Invoice {
  invoice.lines.push({ sku: 'LATE_FEE', amount: fee });
  return invoice;
}
```

## src/billing/customer-cache.ts
```ts
export class CustomerInvoiceIndex {
  readonly #byCustomer = new Map<string, Invoice[]>();

  add(invoice: Invoice): void {
    const current = this.#byCustomer.get(invoice.customerId) ?? [];
    this.#byCustomer.set(invoice.customerId, [...current, invoice]);
  }

  invoicesOf(customerId: string): readonly Invoice[] {
    return this.#byCustomer.get(customerId) ?? [];
  }
}

export function skusOf(invoices: readonly Invoice[]): string[] {
  const skus: string[] = [];
  invoices.forEach((invoice) => invoice.lines.forEach((line) => skus.push(line.sku)));
  return skus;
}
```

## src/billing/metrics-reporter.ts
```ts
import { metricsClient } from '../infra/metrics';

const client = await metricsClient.connect(process.env.METRICS_URL ?? 'http://localhost:9000');
let reportedCount = 0;

setInterval(() => client.flush(), 10_000);

export function reportInvoice(invoice: Invoice): void {
  reportedCount += 1;
  client.gauge('invoices.reported', reportedCount);
}
```

## src/config.ts (imported only by src/main.ts, the composition root)
```ts
import { z } from 'zod';

const ConfigSchema = z.object({ VAT_RATE: z.coerce.number().min(0).max(1) });
export const config = ConfigSchema.parse(process.env);
```
