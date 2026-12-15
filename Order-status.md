# 📦 Where is my order?

An order lookup should answer one question without exposing another customer’s purchase. CAB AI handles the conversation. Your application identifies the visitor and looks up the order in your own system.

## Set up the conversation

1. In Studio open **Support**, enable the order status skill for the assistant and check that the plan permits it.
2. Decide which identifiers your shop can actually verify. For example, an order reference and delivery postcode. Avoid asking for payment details.
3. Configure the requested fields, the local lookup path and clear instructions through the SDK. Review the draft, enable the optional browser action if you need it and publish.
4. Configure signed widget sessions from your backend for the approved storefront. Order status requires a signed session. Authenticate the customer independently on the store.
5. Test using two invented customers in your own staging CRM.

~~~mermaid
sequenceDiagram
    participant U as Shopper
    participant W as Widget
    participant S as Store server
    participant C as CRM
    U->>W: Where is my order?
    W->>U: Ask for missing identifiers
    U->>W: Provide the order reference
    W->>S: Lookup with ticket
    S->>C: Find order for authenticated customer
    C-->>S: Customer-facing shipment status
    S-->>W: Authorized answer
    W-->>U: Your parcel is in transit
~~~

## Adapt your data

The following example assumes a configured Node.js client, an assistant ID and a merchant function named `findOwnedOrder`. Implement that function using the authenticated customer and every required identifier. Adapt the origin and local path to your store.

~~~js
const lookup = cab.orderStatusLookup(assistantId, async ({
  identifiers, customerId, signal
}) => {
  const row = await findOwnedOrder({ identifiers, customerId, signal })
  if (!row || row.customerId !== customerId) return null
  return {
    customerId: row.customerId,
    reference: row.reference,
    status: row.publicStatus,
    details: { deliveryWindow: row.publicDeliveryWindow }
  }
}, { origin: 'https://store.example', path: '/support/orders' })
~~~

Call the returned handler from your local route with the request body and server-verified `requestOrigin`, `customerId` and optional cancellation signal. Never accept a customer ID directly from the chat. Return only customer-facing fields. Keep internal comments, addresses and full CRM records out of the response.

## Handle difficult cases

- **Missing information** · Ask for the missing field in plain language. Offer a support route if the customer cannot find it.
- **No authorized match** · Use the same neutral reply for a missing order and one owned by another user.
- **CRM unavailable** · Explain that you cannot check right now. Preserve uncertainty instead of guessing the status.
- **Permission removed** · Stop the lookup even if the visitor opened the chat earlier.

The local shop demo tests a cart only. This guide requires a merchant backend before a real order can be checked.

[Detailed order setup](https://ai.cab-it.ro/en/docs/order-status-sdk) · [Permissions](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Permissions) · [Node.js](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Node)
