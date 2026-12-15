# 🌐 Vanilla JavaScript · A chat button that belongs to your site

Imagine a customer reading a product page. One clear button can open a conversation right there. You control its placement, label and appearance.

## Install from CAB AI Studio

1. Open the right assistant. Confirm the name and the website it belongs to.
2. Authorize the exact domain that serves the page. Check the preview and public host separately.
3. Save and publish the assistant. Open **Installation and code**.
4. Copy the complete snippet. Preserve its public identifier, revision, integration and session URL if present.
5. Paste it once before the closing body tag, or into the layout shared by your pages. Check that the theme and tag manager do not both install it.
6. Reload a published page in a fresh browser session. Wait for the widget before using its methods.

~~~mermaid
sequenceDiagram
    participant V as Visitor
    participant P as Your page
    participant W as CAB AI widget
    V->>P: Visit a product page
    P->>W: Load the Studio snippet
    W-->>P: cabai:ready
    V->>P: Choose Ask about this item
    P->>W: open()
    W-->>V: Conversation appears
~~~

## Add your own button

Start with [the two browser files](https://github.com/CAB-IT-EXPERT/cabai-js/tree/main/examples/vanilla). The page contains a placeholder for your Studio snippet. Load the button script after the button exists.

~~~html
<button id="help" type="button" disabled>Ask about this item</button>
<script>
  function wireChat() {
    const button = document.querySelector('#help')
    button.disabled = false
    button.onclick = () => window.CABAI.open()
  }
  if (window.CABAI) wireChat()
  else window.addEventListener('cabai:ready', wireChat, { once: true })
</script>
~~~

The widget can finish loading before or after this code runs. The check handles the first case, while the event handles the second.

## Add a helpful suggestion

In Studio, enable the optional prefill permission and publish it. Attach the following function to a deliberate visitor action. A draft belongs to the visitor, so leave it unchanged if prefill is unavailable.

~~~js
async function askAboutHeadphones() {
  const chat = window.CABAI
  chat.open()
  try {
    const { allowed } = await chat.getPermissions()
    if (allowed.includes('prefillMessage')) {
      await chat.prefillMessage('Which headphones are in stock?')
    }
  } catch {
    // The visitor can still type a message of their own.
  }
}
~~~

## Final check

Open the page twice. Confirm one widget appears. Try keyboard focus, a narrow mobile viewport and a change of language. Remove an optional permission, save and verify that the action stops. Keep server API credentials out of page source and browser storage.

[View the browser methods](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Widget) · [Installation guide](https://ai.cab-it.ro/en/integrations)
