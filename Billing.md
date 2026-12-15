# 🧾 Server · Subscriptions and billing (25)

[💬 Server · Conversations and integrations (27)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Connections) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [🌐 Browser · Widget (49)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Widget)

Use these calls only from an authorized backend. Some operations affect real subscriptions or payments. Start with a read and review the amount and account before making a change.

Each snippet is a separate example. Supply the variables and IDs for your own integration. Run await inside an async function. Review write, publishing and payment operations before execution. They can change live data.

### [`usage(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-usage)

Read usage for the selected period.

~~~js
await cab.usage({assistant: id, days: 30})
~~~

### [`downloadUsage(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-downloadUsage)

Download usage data as CSV.

~~~js
await (await cab.downloadUsage({days: 30})).text()
~~~

### [`downloadUsageExcel(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-downloadUsageExcel)

Download usage data as an Excel workbook.

~~~js
await (await cab.downloadUsageExcel({days: 30, group: 'week', lang: 'ro'})).arrayBuffer()
~~~

### [`setUsageThresholds(thresholds)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setUsageThresholds)

Set thresholds for usage alerts.

~~~js
await cab.setUsageThresholds([80, 95, 100])
~~~

### [`subscription()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-subscription)

Check the current subscription.

~~~js
await cab.subscription()
~~~

### [`limits()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-limits)

Read the account limits.

~~~js
await cab.limits()
~~~

### [`nextPayment()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-nextPayment)

Read the next payment details.

~~~js
await cab.nextPayment()
~~~

### [`packages()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-packages)

List available packages.

~~~js
await cab.packages()
~~~

### [`offers()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-offers)

Find offers available to the customer.

~~~js
await cab.offers()
~~~

### [`purchase(quote)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-purchase)

Start a purchase for a selected product.

~~~js
await cab.purchase({...oferta, confirm: true})
~~~

### [`manageSubscription(input)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-manageSubscription)

Apply a subscription action.

~~~js
await cab.manageSubscription({...contract, contract: contract.id, action: "prepay", confirm: true})
~~~

### [`payments(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-payments)

List payment records.

~~~js
await cab.payments({p: 1})
~~~

### [`paymentMethods()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-paymentMethods)

List available payment methods.

~~~js
await cab.paymentMethods()
~~~

### [`changePaymentMethod(input)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-changePaymentMethod)

Change the selected method for a payment.

~~~js
await cab.changePaymentMethod({target: "current", item: comanda.id, previous: "bank", choice: "platform"})
~~~

### [`checkout(order)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-checkout)

Start checkout for a payment.

~~~js
await cab.checkout(comanda.id)
~~~

### [`groupCheckout()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-groupCheckout)

Start checkout for a group of payments.

~~~js
await cab.groupCheckout()
~~~

### [`billing()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-billing)

Read billing details.

~~~js
await cab.billing()
~~~

### [`billingLocations(query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-billingLocations)

Find locations for a billing address.

~~~js
await cab.billingLocations({type: "city", cc: "RO", region: "10", q: "Sector 2"})
~~~

### [`updateBilling(details)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-updateBilling)

Update customer billing information.

~~~js
await cab.updateBilling({...profilFacturare, address: "Strada Exemplu 2"})
~~~

### [`invoices()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-invoices)

List invoices and pro forma documents.

~~~js
await cab.invoices()
~~~

### [`invoice(id)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-invoice)

Read a specific billing document.

~~~js
await cab.invoice(factura.id)
~~~

### [`downloadInvoice(id, format?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-downloadInvoice)

Download an available PDF, XLSX, XML or ZIP as a Response.

~~~js
await (await cab.downloadInvoice(factura.id, "pdf")).arrayBuffer()
~~~

### [`wallet(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-wallet)

Read balances and transactions for the local experimental wallet.

~~~js
await cab.wallet()
~~~

### [`startWallet(input)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-startWallet)

Start a wallet operation.

~~~js
await cab.startWallet({kind: "topup", currency: "RON", amount: "20.00", request: cerere, confirm: true})
~~~

### [`simulateWallet(operation, outcome, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-simulateWallet)

Apply a test outcome in the local simulator only.

~~~js
await cab.simulateWallet(operatie.id, "confirmed", true)
~~~

[💬 Server · Conversations and integrations (27)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Connections) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [🌐 Browser · Widget (49)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Widget)
