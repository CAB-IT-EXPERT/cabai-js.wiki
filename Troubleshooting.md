# 🧭 Find the first step that failed

Start with the smallest reproducible case. A working demo confirms that the examples run locally. A connected site also depends on publication, domain, access and the merchant's backend.

| Symptom | First check | Next action |
| --- | --- | --- |
| The terminal cannot find the package | Confirm the current folder contains `package.json` | Extract the archive first and open a terminal there |
| The demo page does not respond | Check that the Node process is still open | Rerun `npm start` and use the new printed address |
| Shopping or appointments show old results | Check for another open demo tab | Reset once, then test in one tab |
| The live chat is missing | View the public page as a visitor | Confirm one complete Studio snippet and the approved host |
| Two launchers appear | Inspect the theme, plugins and tag manager | Remove one duplicate installation on your preview site |
| Your own chat button stays disabled | Confirm that the button exists before the script runs | Check for the initial widget and the ready event |
| Browser method is missing from allowed | Check the selected assistant and published settings | Compare current plan, skill, permission and session |
| Products appear without a cart action | Inspect stock, variant IDs and the cart destination | Connect the store action and test a confirmed addition |
| The cart remains empty | Inspect the merchant basket in the same session | Check the selected variant, price, quantity and handler response |
| The calendar shows a different hour | Compare service timezone and timestamp offsets | Test the same visit near a clock change |
| An order cannot be verified | Confirm the signed session and ownership in a test CRM | Use a known mock order, then a different visitor |
| A draft changed while saving | Compare the revision with the current one | Read again and review the latest draft |
| A previous integration stopped working | Review revocations and key expiry | Test the minimal allowed read on the server |

## Isolate a browser issue

Open [the Vanilla example](https://github.com/CAB-IT-EXPERT/cabai-js/tree/main/examples/vanilla) on the same approved test host. Use your generated snippet and a single button. If it works, restore your theme scripts one by one. Check for blocked loader requests, a missing ready event or a cached layout. Keep the approved origin exactly as configured.

## Isolate a server issue

Run the [permissions example](https://github.com/CAB-IT-EXPERT/cabai-js/blob/main/examples/node/check.cjs) on your server. Verify that the process received the credential, without logging its value. Use the CAB AI origin with no duplicate API path. If access is present, check the resource and assistant identifiers for the operation you are testing.

## Ask for help

Include the SDK release, browser or Node version, a short description of the action, the expected result and the observed behavior. Use fictitious records and remove sensitive information from screenshots. For account-specific problems use [CAB AI support](https://ai.cab-it.ro/en/contact).

[Installation](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Quickstart) · [Access](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Permissions) · [Upgrade guide](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Releases)
