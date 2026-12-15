# 🎧 From a budget to a basket

A visitor wants headphones for under 100 RON. They need a useful answer, a clear price and a way to buy the exact item they picked. Try the entire decision with the [local example](https://github.com/CAB-IT-EXPERT/cabai-js/tree/main/examples/shop).

## 1. See what the visitor sees

Start `npm start` in the SDK directory and open **Shop**. Choose the headphones question. The sample catalog contains three models.

| Product | Price | Available | Outcome |
| --- | ---: | --- | --- |
| Air Mini | 69.00 RON | No | Excluded, even though it is cheaper |
| Air Studio · Cloud blue | 89.90 RON | Yes | Shown to the visitor |
| Air Pro | 159.00 RON | Yes | Above budget |

![Air Studio recommended within budget](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/shop.png)

The demo searches by product description. The example then checks availability, currency, decimal scale and the strict upper limit. With two decimal places, `8990` represents 89.90 RON. For an inclusive limit such as “at most 100 RON”, use an inclusive comparison in your own filter.

## 2. Add the selected variant

Choose **Add to cart**. The SDK checks the product, the selected variant and expected price before the local basket changes.

![One item confirmed in the demo basket](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/cart.png)

Run this in a CommonJS file at the project root to see how a retry is handled.

~~~js
const { createShop } = require('./examples/shop/index.cjs')
const { randomUUID } = require('node:crypto')
const shop = createShop()
const attempt = randomUUID()
console.table(shop.search())
console.log(shop.add(attempt).quantity) // 1
console.log(shop.add(attempt).quantity) // still 1
console.log(shop.add().quantity)        // 2, a new action
~~~

Reuse the same request ID when retrying the same action. Generate a fresh ID when the customer explicitly asks for another item. Run `npm test` to see the stale-price case too.

## 3. Connect a store

In Studio, choose the correct assistant, configure its store skills and connect the catalog. Check that the identifier for each variant is stable. Add the cart integration separately. A list of products can work even when no cart is available.

~~~mermaid
flowchart LR
  A[Visitor request] --> B[Catalog search]
  B --> C[Stock and budget]
  C --> D[Visitor confirms variant]
  D --> E[Merchant validates basket]
  E --> F{Accepted?}
  F -->|Yes| G[Show cart]
  F -->|No| H[Refresh product]
~~~

For a custom backend, map the confirmed variant to your own inventory and the authenticated basket. Recheck stock, price and quantity at the time of the request. Confirm success only after the store records the change. If a price changes, show the current amount and ask for confirmation again.

**Before launch** · Test one out-of-stock item, one price change, two different visitors, a repeated click and a disabled cart permission. The offline example never opens a checkout.

[Store SDK](https://ai.cab-it.ro/en/docs/store-sdk) · [Browser methods](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Widget) · [Appointments →](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Appointments)
