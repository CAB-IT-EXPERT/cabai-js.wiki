# 📚 Server · Training and installation (30)

[🤖 Server · Assistants and domains (20)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Assistants) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [💬 Server · Conversations and integrations (27)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Connections)

Connect your knowledge sources and install the widget. Confirm that the published assistant is using the intended content and never include server credentials in a page.

Each snippet is a separate example. Supply the variables and IDs for your own integration. Run await inside an async function. Review write, publishing and payment operations before execution. They can change live data.

### [`setInstructions(id, revision, instructions)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setInstructions)

Save private instructions in the draft.

~~~js
await cab.setInstructions(id, rev, "Citează ghidul de instalare.")
~~~

### [`setContact(id, revision, channel, value)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setContact)

Set phone, WhatsApp or email for an active skill.

~~~js
await cab.setContact(id, rev, "email", "contact@example.test")
~~~

### [`serviceSuggestions(id, language?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-serviceSuggestions)

Review suggested services extracted from indexed pages.

~~~js
const {services} = await cab.serviceSuggestions(id, "ro")
~~~

### [`setServices(id, revision, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setServices)

Save the service list, source mode and instructions in the draft.

~~~js
await cab.setServices(id, rev, {mode: "website", context: "Răspunde pe scurt."})
~~~

### [`setEstimate(id, revision, options?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setEstimate)

Set how the assistant estimates prices.

~~~js
await cab.setEstimate(id, rev, {source: "website", fallback: "contact"})
~~~

### [`previewEstimate(id, query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-previewEstimate)

Preview an estimate using the configured rates.

~~~js
await cab.previewEstimate(id, {serviceId, quantity: "3", lang: "ro"})
~~~

### [`setWebSearch(id, revision, options?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setWebSearch)

Set web search access and permitted websites.

~~~js
await cab.setWebSearch(id, rev, {domains: ["bnr.ro", "ecb.europa.eu"]})
~~~

### [`setLanguageSkill(id, revision, settings)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setLanguageSkill)

Choose permitted reply languages and detection settings.

~~~js
await cab.setLanguageSkill(id, rev, {languages: "all", defaultLanguage: "ro", autoDetect: true, showSelector: true})
~~~

### [`setCommerce(id, revision, settings)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setCommerce)

Configure the store integration for a draft revision.

~~~js
await cab.setCommerce(id, rev, {provider: "shopify", endpoint: "https://magazin.myshopify.com", cart: "off"})
~~~

### [`shopSettings(id, options?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-shopSettings)

Read the current store settings.

~~~js
const shop = await cab.shopSettings(id)
~~~

### [`configureShop(id, patch, options?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-configureShop)

Apply store changes and selected capabilities.

~~~js
await cab.configureShop(id, {operations: {products: {enabled: true, settings: {limit: 3, onlyInStock: true}}}})
~~~

### [`checkCommerce(id)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-checkCommerce)

Check the saved product source and availability.

~~~js
await cab.checkCommerce(id)
~~~

### [`commerceCart(id, handler, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-commerceCart)

Prepare the adapter for your own shopping cart.

~~~js
const handle = cab.commerceCart(id, addVerifiedItem, {origin: "https://magazin.example"})
~~~

### [`setCallback(id, revision, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setCallback)

Configure how the assistant accepts callback requests.

~~~js
await cab.setCallback(id, rev, {recipientMode:"custom",email:"echipa@example.test"})
~~~

### [`callbackRequests(id, query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-callbackRequests)

List submitted callback requests.

~~~js
await cab.callbackRequests(id, {page:1,sort:"newest",q:"ofertă"})
~~~

### [`setMap(id, revision, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setMap)

Save the location used by the map action.

~~~js
await cab.setMap(id, rev, {label: "Vezi harta", embedUrl: "https://www.google.com/maps?q=Cluj&output=embed", destination: "Cluj"})
~~~

### [`setQuickReplies(id, revision, buttons)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setQuickReplies)

Save the quick reply buttons in the draft.

~~~js
await cab.setQuickReplies(id, rev, [{id: "orar", type: "reply", label: "Program", messages: [{text: "La ora 9."}]}])
~~~

### [`setWebsiteFaq(id, revision, source)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setWebsiteFaq)

Configure answers from website content.

~~~js
await cab.setWebsiteFaq(id, rev, {enabled: true, site: site.id})
~~~

### [`updateKnowledge(id, source, key, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-updateKnowledge)

Update an existing knowledge entry.

~~~js
await cab.updateKnowledge(id, "program", cerere, {revision: rev, question: "Când?", answer: "La ora 9."})
~~~

### [`deleteKnowledge(id, source, key, revision)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-deleteKnowledge)

Remove a knowledge entry.

~~~js
await cab.deleteKnowledge(id, "program", cerere, rev)
~~~

### [`documents(assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-documents)

List the documents available to the assistant.

~~~js
await cab.documents(id)
~~~

### [`uploadDocument(assistant, name, binary, options?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-uploadDocument)

Upload a document within the workspace limits.

~~~js
await cab.uploadDocument(id, "Orar.txt", Buffer.from("Deschidem la 9."), {training: true, cite: true})
~~~

### [`searchDocuments(assistant, q)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-searchDocuments)

Find relevant text in the assistant’s documents.

~~~js
await cab.searchDocuments(id, "deschidem")
~~~

### [`configureDocument(assistant, id, revision, options, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-configureDocument)

Change how a document can be used or cited.

~~~js
await cab.configureDocument(id, doc.id, doc.revision, {training: true, cite: true, instructions: "Indică orarul."}, true)
~~~

### [`changeDocument(assistant, id, revision, action, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-changeDocument)

Apply a document action to an existing file.

~~~js
await cab.changeDocument(id, doc.id, doc.revision, "unpublish", true)
~~~

### [`installation(assistant, query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-installation)

Read installation details for your assistant.

~~~js
await cab.installation(id)
~~~

### [`checkInstallation(assistant, website, check)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-checkInstallation)

Verify a published widget visit using its check ID and website ID.

~~~js
await cab.checkInstallation(id, site.id, checkId)
~~~

### [`code(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-code)

List shared snippets and read the selected source.

~~~js
await cab.code({script: fragmentId})
~~~

### [`saveCode(id, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-saveCode)

Share code, compare its fingerprint or remove it.

~~~js
await cab.saveCode(id, {version: 0, title: "Lansator", origin: site.origin, source: "window.CABAI.open()"})
~~~

### [`widgetSession(assistant, origin)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-widgetSession)

Create a signed session for a verified website origin.

~~~js
await cab.widgetSession(id, "https://atelier.example.test")
~~~

[🤖 Server · Assistants and domains (20)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Assistants) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [💬 Server · Conversations and integrations (27)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Connections)
