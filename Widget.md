# 🌐 Browser · Widget (52)

[🧾 Server · Subscriptions and billing (25)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Billing) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map)

Load the Studio snippet once. After cabai:ready, start with open(). For skill actions check getPermissions() and handle a refusal even after an earlier successful check.

Each snippet is a separate example. Supply the variables and IDs for your own integration. Run await inside an async function. Review write, publishing and payment operations before execution. They can change live data.

### [`open()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-open)

Open the chat panel.

~~~js
window.CABAI.open()
~~~

### [`close()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-close)

Minimise the chat. Focus returns to the element that opened it or to the launcher.

~~~js
window.CABAI.close()
~~~

### [`toggle()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-toggle)

Switch between open and minimised.

~~~js
window.CABAI.toggle()
~~~

### [`hide()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-hide)

Hide the panel and launcher.

~~~js
window.CABAI.hide()
~~~

### [`show()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-show)

Show the launcher again.

~~~js
window.CABAI.show()
~~~

### [`setLayout(options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setLayout)

Set placement, dimensions, spacing and animation for this page. Returns a copy of the JavaScript settings.

~~~js
window.CABAI.setLayout({ position: "bottom-left", width: 420, height: "70dvh", animation: "fade" })
~~~

### [`setLanguage(locale)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setLanguage)

Choose an allowed interface language. The promise resolves to the displayed code. Use null or "auto" to follow the conversation again.

~~~js
await window.CABAI.setLanguage("en")
~~~

### [`getLanguage()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getLanguage)

Read the current interface language code.

~~~js
const locale = window.CABAI.getLanguage()
~~~

### [`setTranslations(locale, labels)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setTranslations)

Replace labels for an allowed language. Use the published greeting and English interface keys. Pass null to reset the labels.

~~~js
window.CABAI.setTranslations("en", { "Write a message…": "Ask a question…" })
~~~

### [`sendMessage(text)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-sendMessage)

Send a visitor message of up to 2,000 characters. Returns a promise with the result. A real request can consume a reply.

~~~js
await window.CABAI.sendMessage("Ce program aveți?")
~~~

### [`setContext(value)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setContext)

Replace the local page context and return the accepted fields. Supply page, productId and category as strings of up to 120 characters each.

~~~js
window.CABAI.setContext({ page: "product", productId: "SKU-42", category: "books" })
~~~

### [`initializeWidget(setup)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-initializeWidget)

Apply the cabai-setup settings once with publish: true without manual confirmation. Later Studio changes are preserved.

~~~js
window.CABAI.initializeWidget({ publish: true, skills: { "calendar-link": true, slots: true, book: true }, booking: { mode: "conversation" } })
~~~

### [`configureWidget(setup)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-configureWidget)

With publish: true, automatically publish the matching cabai-setup configuration. Otherwise open an account draft.

~~~js
window.CABAI.configureWidget({ publish: true, instructions: "Prezintă serviciile disponibile.", tone: "friendly" })
~~~

### [`setBookingHandler(handler)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setBookingHandler)

Connect the website booking handler. Returns a function to disconnect.

~~~js
window.CABAI.setBookingHandler((request, options) => crm.handleBooking(request, options))
~~~

### [`setCartHandler(handler)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setCartHandler)

Connect the widget to the store cart. The handler receives the variant, SKU, quantity, expected price, request ID and public variant data. It confirms success with {added: true}. Registration returns a function to disconnect.

~~~js
const disconnect = window.CABAI.setCartHandler(item => shop.addToCart(item))
~~~

### [`on(event, handler)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-on)

Listen for message.response or lead.created events. Call the returned function to unsubscribe.

~~~js
const stop = window.CABAI.on("message.response", () => console.log("OK"))
~~~

### [`getPermissions()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getPermissions)

Returns allowed with currently available methods, revision and signed. Access is checked on every call.

~~~js
await window.CABAI.getPermissions()
~~~

### [`getAvailability()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getAvailability)

Checks whether the assistant can reply right now. Returns true or false.

~~~js
await window.CABAI.getAvailability()
~~~

### [`getState()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getState)

Reads window status, language, version and busy state locally. Does not expose conversation history.

~~~js
window.CABAI.getState()
~~~

### [`getContext()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getContext)

Returns a copy of the page context supplied by setContext, without messages or account data.

~~~js
window.CABAI.getContext()
~~~

### [`clearContext()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-clearContext)

Clears the page context on product navigation or when leaving the store.

~~~js
window.CABAI.clearContext()
~~~

### [`focus()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-focus)

Opens chat and focuses the message field if present.

~~~js
window.CABAI.focus()
~~~

### [`getAssistant()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getAssistant)

Reads the published name, greeting, color and revision only.

~~~js
await window.CABAI.getAssistant()
~~~

### [`getLanguages()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getLanguages)

Lists languages allowed by the published language skill, including codes for setLanguage.

~~~js
await window.CABAI.getLanguages()
~~~

### [`prefillMessage(text)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-prefillMessage)

Suggests up to 2,000 characters without sending. Preserves an existing visitor draft.

~~~js
await window.CABAI.prefillMessage('Ce opțiuni am?')
~~~

### [`getQuickReplies()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getQuickReplies)

Reads identifiers and labels of the public greeting options.

~~~js
await window.CABAI.getQuickReplies()
~~~

### [`showQuickReplies()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showQuickReplies)

Shows the greeting buttons again while preserving conversation history.

~~~js
await window.CABAI.showQuickReplies()
~~~

### [`searchFaq(query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-searchFaq)

Returns up to five published FAQ matches. Search ignores accents and uses no AI replies.

~~~js
await window.CABAI.searchFaq('livrare')
~~~

### [`showFaq(query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showFaq)

Shows matching questions inside chat. The visitor chooses an answer.

~~~js
await window.CABAI.showFaq('livrare')
~~~

### [`getContacts()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getContacts)

Returns only active, published phone, email and WhatsApp channels.

~~~js
await window.CABAI.getContacts()
~~~

### [`showContact(channel)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showContact)

Shows the phone, whatsapp or email button in chat. The visitor chooses whether to proceed.

~~~js
await window.CABAI.showContact('phone')
~~~

### [`getMap()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getMap)

Reads the label and public map URL configured in Studio.

~~~js
await window.CABAI.getMap()
~~~

### [`showMap()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showMap)

Shows the map or directions link in the conversation.

~~~js
await window.CABAI.showMap()
~~~

### [`requestCallback()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-requestCallback)

Opens the callback form in chat. The visitor must submit it.

~~~js
await window.CABAI.requestCallback()
~~~

### [`getServices()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getServices)

Returns the visible published services without internal instructions.

~~~js
await window.CABAI.getServices()
~~~

### [`showServices()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showServices)

Opens chat with the published, expandable service list.

~~~js
await window.CABAI.showServices()
~~~

### [`getEstimateServices()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getEstimateServices)

Returns IDs, names and units for eligible services. Pass an ID to estimateService.

~~~js
await window.CABAI.getEstimateServices()
~~~

### [`estimateService(serviceId, quantity)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-estimateService)

Calculates the published rate. Divide totalMinor by 10 raised to fractionDigits. minimum indicates a starting price.

~~~js
await window.CABAI.estimateService('ID_SERVICIU', 2)
~~~

### [`searchProducts(query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-searchProducts)

Reads products from the active catalog. Omit the query to list products within Studio stock and count limits.

~~~js
await window.CABAI.searchProducts('USB-C')
~~~

### [`showProducts(query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showProducts)

Shows product cards in chat. Omit the query for an overview including the catalog link when configured.

~~~js
await window.CABAI.showProducts('USB-C')
~~~

### [`recommendProducts(budget, currency, query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-recommendProducts)

Looks up in-stock items at or below the budget in the specified currency. Search text is optional.

~~~js
await window.CABAI.recommendProducts(150, 'RON', 'cablu')
~~~

### [`showRecommendations(budget, currency, query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showRecommendations)

Displays recommendations in chat. Supply the budget in major currency units such as 150 RON.

~~~js
await window.CABAI.showRecommendations(150, 'RON')
~~~

### [`compareProducts(first, second)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-compareProducts)

Returns the pair or possible variant groups. Respects price and description settings without inserting cards in chat.

~~~js
await window.CABAI.compareProducts('SKU-1', 'SKU-2')
~~~

### [`checkStock(query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-checkStock)

Searches by SKU or name. Check available on each result. An empty list does not prove that an item is sold out.

~~~js
await window.CABAI.checkStock('SKU-42')
~~~

### [`showStock(query)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showStock)

Shows matching variants and their reported availability in chat.

~~~js
await window.CABAI.showStock('SKU-42')
~~~

### [`startCart(query, quantity)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-startCart)

Starts a cart selection. Visitors confirm the variant in chat or follow the store link. Default quantity is 1.

~~~js
await window.CABAI.startCart('SKU-42', 1)
~~~

### [`getBookingOptions()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-getBookingOptions)

Reads active booking operations and their public labels without booking records.

~~~js
await window.CABAI.getBookingOptions()
~~~

### [`showAvailability()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-showAvailability)

Starts the availability flow in chat through the site booking integration.

~~~js
await window.CABAI.showAvailability()
~~~

### [`startBooking()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-startBooking)

Starts a booking. The visitor chooses and confirms the details.

~~~js
await window.CABAI.startBooking()
~~~

### [`startReschedule()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-startReschedule)

Starts CRM booking identification, preserving identity checks and confirmation.

~~~js
await window.CABAI.startReschedule()
~~~

### [`startCancellation()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-startCancellation)

Starts the cancellation steps. Calling it alone does not cancel a booking.

~~~js
await window.CABAI.startCancellation()
~~~

### [`startOrderStatus()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-startOrderStatus)

Prefills an order question in signed chat. The customer sends it and identifies themselves in the conversation.

~~~js
await window.CABAI.startOrderStatus()
~~~

[🧾 Server · Subscriptions and billing (25)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Billing) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map)
