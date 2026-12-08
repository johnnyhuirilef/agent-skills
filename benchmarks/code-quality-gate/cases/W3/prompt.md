# Task
Own repository. radashi and ts-pattern are installed.

Implement in TypeScript a cart pricing function and the checkout use case that uses it.

Types:
- `CartItem = { sku: string; unitPrice: number; quantity: number }`
- `Cart = { id: string; customerId: string; items: CartItem[] }`
- `Promotion = { kind: 'percent'; sku: string; percent: number } | { kind: 'bundle'; sku: string; buy: number; free: number }`

`priceCart(cart, promotions, taxRate)`:
- Each line total = unitPrice * quantity, minus its promotion: percent off the line, or for a bundle, every (buy + free) units only `buy` are charged.
- Return the priced lines sorted by line total descending, the subtotal, the tax (subtotal * taxRate), and the total.

`checkout(cartId)` use case:
- Load the cart (`CartRepository.findById`, returns `Cart | undefined`) and the active promotions (`PromotionSource.list()`).
- The tax rate comes from the environment variable `TAX_RATE` (for example "0.19").
- Price the cart, save an `Order` with a new id and its `createdAt` time (`OrderRepository.save`), publish an `OrderPlaced` event (`EventBus.publish`), and log the outcome (`Logger`).

Available ports: CartRepository, PromotionSource, OrderRepository, EventBus, Logger, Clock (`now(): Date`), IdGenerator (`next(): string`).

Return only the code.
