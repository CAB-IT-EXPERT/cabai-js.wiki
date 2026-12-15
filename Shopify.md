# 🛍️ Shopify · Beta

Start on a preview copy of your theme. This example installs chat and passes a product ID to the widget. Product discovery, cart actions and order lookup are separate features to configure and test.

## Prepare a safe preview

1. In CAB AI Studio publish the assistant and authorize the host that will display your preview.
2. Duplicate the theme you want to test. Open the code editor for that copy.
3. Check for an existing installation. A theme extension, script manager or shared layout may already load the widget.
4. Take the [Liquid example](https://github.com/CAB-IT-EXPERT/cabai-js/blob/main/examples/shopify/widget.liquid) and replace the public ID placeholder in the first assignment only. Keep the guard that prevents the placeholder being used.
5. Insert the block once before the closing body tag in `layout/theme.liquid`. Save the preview and open two different product pages.

## What changes between pages?

~~~mermaid
flowchart LR
  A[Product page] --> B[Liquid product ID]
  B --> C[Browser context]
  C --> D[Assistant]
  D --> E[Connected catalog]
  E --> F[Product and variant]
~~~

Liquid serializes the product ID as a string. The widget gets the context after it is ready. The ID should match a product in your chosen catalog. When a product has multiple variants, selecting a variant for the cart is a separate step. Never infer a purchasing decision from the page being viewed.

## Before publishing the theme

- Compare product IDs and available variants across the two test pages.
- Test an unavailable item and a product with no image.
- Confirm the actual cart contents in a test shop after an explicit click. A conversation reply alone is insufficient proof of a basket update.
- Check mobile layout, language and behavior after a product page navigation.
- If signed sessions are required, use the generated Studio configuration and your own backend. Keep private credentials out of Liquid.

The repository includes an integration example. Verification in a merchant's own theme and store remains necessary. The local demo sends no requests to Shopify.

[Shopping walkthrough](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Shop) · [Order status](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Order-status)
