# 🧩 WordPress and WooCommerce

A shop owner wants a chat bubble on each published product page. A theme update should leave the installation intact. Choose a single installation method.

## Option A · Paste the Studio code

1. Publish your assistant and authorize the domain where visitors browse.
2. Copy the full **Installation and code** snippet in Studio. Keep all generated attributes.
3. In a staging copy, use an existing approved footer script manager. Insert the code in the site-wide footer, once.
4. Clear the page cache for your test page. Open a logged-out session and visit a product page.
5. Ask a general question and check the language and mobile placement. If the launcher appears twice, remove the duplicate install before continuing.

## Option B · Use the included plugin

The [small PHP plugin](https://github.com/CAB-IT-EXPERT/cabai-js/blob/main/examples/wordpress/cabai.php) covers a basic assistant with a public identifier. For signed sessions or multiple assistants, adapt your complete Studio snippet instead.

1. Copy the file to `wp-content/plugins/cabai/cabai.php`.
2. Set the public identifier in the site's private configuration before WordPress starts.
3. Activate the plugin under **Plugins**. Confirm that your theme calls `wp_footer()` and that the script appears only once.

~~~php
define('CABAI_PUBLIC_ASSISTANT', 'YOUR_PUBLIC_ASSISTANT_ID');
~~~

The ID is visible in the rendered page. Keep all API credentials on the server.

## Connect a WooCommerce catalog

In Studio, pick the WooCommerce product source and supply the details required for the authorized shop. Start with one available product, one unavailable variant and one product with no image. Publish the selected shopping skills. Test a search and a stock question before enabling cart changes.

![What the customer can ask](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/shop.png)

## Test the handoff

Use a test store and check that a confirmed addition appears in the same shopper's basket. Try two browser sessions to confirm isolation. Verify that a price or stock change is shown before a second confirmation. No payment is needed for this check.

Deactivating the plugin removes its hook. If the launcher remains after clearing caches, look for a separate theme or tag-manager installation.

[Next · Shopping](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Shop) · [Connected installation](https://ai.cab-it.ro/en/docs/platforms)
