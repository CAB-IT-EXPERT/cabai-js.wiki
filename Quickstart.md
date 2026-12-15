# 🚀 Your first five minutes with CAB AI

Start with a visitor's question. A shopper has 100 RON to spend. A salon client needs a later appointment. Both tasks run on your computer, using the same SDK you can download for a website.

![Interactive shop demo](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/start.png)

## 1. Get the code

Choose [Download ZIP](https://github.com/CAB-IT-EXPERT/cabai-js/archive/refs/heads/main.zip), extract the archive and open the directory that contains `package.json`. If you use Git, run the following commands instead.

~~~sh
git clone https://github.com/CAB-IT-EXPERT/cabai-js.git
cd cabai-js
~~~

Install [Node.js](https://nodejs.org/) 24. A terminal opened in the right folder can run all three commands below. The package uses Node’s built-in modules.

~~~sh
node --version
node verify.cjs
npm test
~~~

The first command should show a version starting with 24. The second compares the SDK, loader and two maps with the recorded checksums. The last runs isolated examples with invented records. No cloud account is used.

## 2. Open the demonstration

~~~sh
npm start
~~~

Open the local address printed by Node. Keep the terminal open while you use the page. A different port can be chosen on each start. The page uses a local server, so opening the HTML file directly will skip the simulator.

| Click | Expected result |
| --- | --- |
| Shop → Show headphones under 100 RON | Air Studio appears at 89.90 RON |
| Add to cart | A green confirmation appears with one item |
| Appointments → What’s free on Tuesday? | Three start times appear |
| 10:00 → Change time → 11:30 | A confirmation shows the old and new times |
| Change time again | 10:00 is free and 11:30 is taken |

The questions are scripted. The SDK performs the catalog and calendar operations in memory. All tabs share one demo process. **Reset** replaces the demo data. Stop it with Ctrl+C.

## 3. Choose a production path

~~~mermaid
flowchart LR
  A[Your website] --> B{What do you need?}
  B --> C[Public chat]
  B --> D[Private records]
  C --> E[Studio snippet]
  D --> F[Authenticated backend]
  F --> G[Node.js SDK]
  E --> H[Authorized domain]
~~~

Start with the [browser guide](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Browser) if all you want is a chat button. Use the [Node.js guide](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Node) if your site needs server operations. A store can combine both. For live usage, check your assistant’s publication, plan, domain, enabled skills and available responses.

**Next** · [Explore shopping](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Shop) or [Move an appointment](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Appointments).
