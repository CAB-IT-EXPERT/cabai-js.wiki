# 🟢 Node.js · Connect your application

Use the server SDK when a visitor asks about something private or your team wants to integrate an internal workflow. Start by checking your own permissions. The first call is read-only.

## 1. Choose the file

Download the [full SDK](https://github.com/CAB-IT-EXPERT/cabai-js/archive/refs/heads/main.zip) for the demos and tests, or save the [standalone Node.js file](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/cab-ai-client.cjs) beside your script. The standalone file uses Node's built-in modules. The examples target Node.js 24.

## 2. Grant the minimum access

In My Account or the client dashboard, open the API key management area. Name the integration after its job, such as **Catalog preview**. Choose the read permissions needed for that job. For the first check start with `workspace.read`. Store the credential in your server environment as `CAB_CLIENT_API_TOKEN`. Keep a separate key for each system that you may need to revoke.

## 3. Make one read

In the complete archive run `node examples/node/check.cjs` after configuring your server environment. To use the standalone file, create `check.cjs` beside it.

~~~js
const { client } = require('./cab-ai-client.cjs')
async function check() {
  const cab = client({
    origin: 'https://ai.cab-it.ro',
    credential: process.env.CAB_CLIENT_API_TOKEN
  })
  const { scopes } = await cab.permissions()
  if (!scopes.includes('workspace.read')) {
    throw new Error('Workspace read access required')
  }
  const workspace = await cab.workspace()
  console.log('Workspace read succeeded:', Boolean(workspace))
}
check().catch(error => {
  console.error(error.status || 'Check configuration and access')
  process.exitCode = 1
})
~~~

The origin is the host. The SDK adds the API path. Do not append a second API prefix. Avoid printing the credential or entire customer records to logs.

## 4. Turn a check into a workflow

~~~mermaid
flowchart LR
 A[Authenticated visitor] --> B[Your server]
 B --> C{Allowed for this customer?}
 C -->|Yes| D[Specific SDK operation]
 C -->|No| E[Decline request]
 D --> F[Return only needed fields]
~~~

Keep each browser endpoint narrow. A route for one visitor's current order should check the authenticated session, select a permitted record, and return a small status object. Do not accept an arbitrary SDK method from the browser.

## 5. Handle edits

Read the latest configuration before an edit. Save the returned revision and change only fields owned by the integration. If another admin saved first, read again and reconcile the change. Review the draft before publishing. Retrying a stale update can overwrite work in Studio.

[Server reference](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [Access and sessions](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Permissions) · [Troubleshooting](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Troubleshooting)
