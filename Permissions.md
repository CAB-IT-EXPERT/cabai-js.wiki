# 🔐 Who can do what?

Imagine a website that offers help with delivery. Anyone can open chat. An authorized website button can begin a product search. A verified shopper can see their own order. A staff integration can update a draft. Each operation has a different audience.

| Task | Where to configure it | What to verify |
| --- | --- | --- |
| Display the public widget | Studio → Installation and code | Correct assistant, published revision and domain |
| Let page scripts use an optional method | Vanilla JS permissions | Select the method, save and publish |
| Look up a private record | Store backend and signed session | Verified visitor and ownership of the specific record |
| Automate administrative work | API key permissions | A server-only credential with the required scope |
| Enable a feature for the assistant | Plan, assistant rights and skill settings | All applicable rights remain active |

## Why is there an extra browser permission?

A visitor can ask an enabled assistant a question while the site's JavaScript has no permission to initiate the same operation. The second control lets you decide which actions other scripts running on your site can trigger. For example, grant a product suggestion button access to a public catalog while keeping order lookup disabled.

## Make your button adapt

Once the widget is ready, check optional access and always handle refusal. This example starts a stock enquiry only when a visitor asks.

~~~js
async function showStockFor(sku) {
  const chat = window.CABAI
  if (!chat) return false
  try {
    const { allowed } = await chat.getPermissions()
    if (!allowed.includes('showStock')) return false
    await chat.showStock(sku)
    return true
  } catch {
    return false
  }
}
~~~

Show a normal support link when this returns false. The list describes optional permissions at that moment. A permission can change between the check and the action.

## Test granting and withdrawing access

1. Use a test domain and a non-sensitive product. Leave the optional stock method disabled. Confirm that your fallback appears.
2. Select the method in Studio. Save and publish the assistant, then reload the test page. Confirm the button works.
3. Leave the old page open. Clear the permission and save. Try the action again. A disabled method must stop working even from an existing page.
4. Check a fresh page. The assistant’s primary chat function should still be usable if it remains published and authorized.
5. Where a signed session is required, verify that a missing or expired session cannot reveal any private detail.

## Keep personal data on the correct side

Obtain the visitor’s identity from your authenticated server session. Use the approved storefront origin for widget sessions. A signed widget session is one part of a private lookup. Your CRM still needs to check the customer and the particular record. Avoid placing private tokens in HTML, analytics, screenshots or issues.

[Order lookup](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Order-status) · [Vanilla JavaScript](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Browser) · [API permissions](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Accounts)
