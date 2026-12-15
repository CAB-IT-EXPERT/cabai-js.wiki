# 🤖 Server · Assistants and domains (20)

[🔑 Server · Account and permissions (14)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Accounts) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [📚 Server · Training and installation (30)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Training)

Start with the intended assistant and its authorized domain. Fetch a fresh revision before editing a draft. Review any changes in Studio before publishing.

Each snippet is a separate example. Supply the variables and IDs for your own integration. Run await inside an async function. Review write, publishing and payment operations before execution. They can change live data.

### [`assistants()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-assistants)

List available assistants and their domains and status.

~~~js
await cab.assistants()
~~~

### [`createAssistant(input)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-createAssistant)

Create an assistant within the plan limits.

~~~js
await cab.createAssistant({bot: "Recepție", greeting: "Bună ziua!"})
~~~

### [`configuration(id)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-configuration)

Read the current draft, revision and publication details.

~~~js
await cab.configuration(id)
~~~

### [`initializeAssistant(id, setup)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-initializeAssistant)

Apply the initial setup once. Repeating it preserves subsequent Studio edits.

~~~js
await cab.initializeAssistant(id, manifest)
~~~

### [`configureAssistant(id, setup?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-configureAssistant)

Apply deliberate changes after installation.

~~~js
await cab.configureAssistant(id, {actions: [{operation: "temperament", settings: {tone: "concise"}}]})
~~~

### [`changeAssistant(id, operation, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-changeAssistant)

Edit a draft section or publish a revision.

~~~js
await cab.changeAssistant(id, "publish", {revision: rev, confirm: true})
~~~

### [`selectAssistant(id, revision)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-selectAssistant)

Select the assistant for an available plan slot.

~~~js
await cab.selectAssistant(id, rev)
~~~

### [`deleteAssistant(id, revision, confirm?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-deleteAssistant)

Remove a specific assistant after confirming the revision.

~~~js
await cab.deleteAssistant(id, rev, true)
~~~

### [`domains(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-domains)

Search the workspace domain registry.

~~~js
await cab.domains({widget: "detected"})
~~~

### [`addDomain(origin)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-addDomain)

Register a site origin and get its ID and version.

~~~js
await cab.addDomain("https://atelier.example.test")
~~~

### [`editDomain(website, version, origin, confirm?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-editDomain)

Update an existing origin using the current version.

~~~js
await cab.editDomain(site.id, site.version, "https://nou.example.test", true)
~~~

### [`deleteDomain(website, version, confirm?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-deleteDomain)

Remove a registered domain after confirmation.

~~~js
await cab.deleteDomain(site.id, site.version, true)
~~~

### [`bindDomain(id, revision, website, confirm?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-bindDomain)

Connect an existing website to an assistant.

~~~js
await cab.bindDomain(id, rev, site.id, true)
~~~

### [`unbindDomain(id, revision, website, confirm?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-unbindDomain)

Disconnect the website from this assistant.

~~~js
await cab.unbindDomain(id, rev, site.id, true)
~~~

### [`assets()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-assets)

List image IDs available to this member.

~~~js
await cab.assets()
~~~

### [`uploadAsset(binary, fit?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-uploadAsset)

Upload an image and get its asset ID.

~~~js
await cab.uploadAsset(imagine, "contain")
~~~

### [`downloadAsset(id)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-downloadAsset)

Get the stored image as a Response.

~~~js
await (await cab.downloadAsset(imagineId)).arrayBuffer()
~~~

### [`deleteAsset(id, confirm?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-deleteAsset)

Delete an unused image after confirmation.

~~~js
await cab.deleteAsset(imagineId, true)
~~~

### [`setOrderStatus(assistant, revision, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setOrderStatus)

Save the lookup path, customer questions and instructions in the draft.

~~~js
await cab.setOrderStatus(id, draft.revision, {path, fields, instructions})
~~~

### [`orderStatusLookup(assistant, handler, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-orderStatusLookup)

Build the server handler that checks an order with your store.

~~~js
const lookup = cab.orderStatusLookup(id, findOrder, {origin, path})
~~~

[🔑 Server · Account and permissions (14)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Accounts) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [📚 Server · Training and installation (30)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Training)
