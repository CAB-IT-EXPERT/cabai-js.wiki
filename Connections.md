# 💬 Server · Conversations and integrations (27)

[📚 Server · Training and installation (30)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Training) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [🧾 Server · Subscriptions and billing (25)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Billing)

Connect service data, conversations, shopping and scheduling. Test with invented records. Check the visitor’s identity on your server before reading a private record.

Each snippet is a separate example. Supply the variables and IDs for your own integration. Run await inside an async function. Review write, publishing and payment operations before execution. They can change live data.

### [`conversations(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-conversations)

List accessible conversations.

~~~js
await cab.conversations({assistant: id})
~~~

### [`conversation(id, query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-conversation)

Read the messages of a conversation.

~~~js
await cab.conversation(fir.id, {assistant: id})
~~~

### [`replyConversation(id, body, requestId, assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-replyConversation)

Send a human response to a conversation.

~~~js
await cab.replyConversation(fir.id, "Am verificat solicitarea.", cerere, id)
~~~

### [`changeConversation(id, action, assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-changeConversation)

Update the state of a conversation.

~~~js
await cab.changeConversation(fir.id, "close", id)
~~~

### [`liveMessaging(assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-liveMessaging)

Check if live messaging is enabled.

~~~js
await cab.liveMessaging(id)
~~~

### [`setLiveMessaging(assistant, enabled, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setLiveMessaging)

Update live messaging for the assistant.

~~~js
await cab.setLiveMessaging(id, true, true)
~~~

### [`connections(assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-connections)

List available integrations and their status.

~~~js
await cab.connections(id)
~~~

### [`manageConnection(assistant, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-manageConnection)

Update a connection using an allowed action.

~~~js
await cab.manageConnection(id, {provider: "hubspot", action: "grant", mode: "read", confirm: true})
~~~

### [`connectHubSpot(assistant, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-connectHubSpot)

Connect a HubSpot account on the server.

~~~js
await cab.connectHubSpot(id, {credential: process.env.HUBSPOT_ACCESS_TOKEN, revision: 0, confirm: true})
~~~

### [`leads(assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-leads)

List customer enquiries.

~~~js
await cab.leads(id)
~~~

### [`createLead(assistant, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-createLead)

Save a new customer enquiry.

~~~js
await cab.createLead(id, {name: "Ana", email: "ana@example.test", request: cerere})
~~~

### [`syncLead(assistant, id, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-syncLead)

Synchronise an enquiry with the connected CRM.

~~~js
await cab.syncLead(id, contact.id, true)
~~~

### [`catalog(assistant, query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-catalog)

Search catalog products using the supplied filters.

~~~js
await cab.catalog(id, {q: "gravură", currency: "RON", pageSize: 5})
~~~

### [`syncCatalog(assistant, items, revision, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-syncCatalog)

Replace the product list with the supplied items.

~~~js
await cab.syncCatalog(id, produse, catalog.version.revision, true)
~~~

### [`importCatalog(assistant, binary, format, revision, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-importCatalog)

Import a catalog file for the assistant.

~~~js
await cab.importCatalog(id, fisier, "xlsx", catalog.version.revision, true)
~~~

### [`calendarAvailability(assistant, start, end)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-calendarAvailability)

Read available calendar slots.

~~~js
await cab.calendarAvailability(id, inceputISO, sfarsitISO)
~~~

### [`bookings(assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-bookings)

List bookings for the assistant.

~~~js
await cab.bookings(id)
~~~

### [`bookCalendar(assistant, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-bookCalendar)

Create a confirmed calendar booking.

~~~js
await cab.bookCalendar(id, {title: "Consultare", start: inceputISO, end: sfarsitISO, request: cerere, confirm: true})
~~~

### [`cancelBooking(assistant, id, confirm)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-cancelBooking)

Request cancellation of a booking.

~~~js
await cab.cancelBooking(id, rezervare.id, true)
~~~

### [`bookingCapabilities(assistant)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-bookingCapabilities)

Check which booking operations are currently permitted.

~~~js
await cab.bookingCapabilities(id)
~~~

### [`setBookingFlow(assistant, revision, settings)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-setBookingFlow)

Save the route, fields and allow or contact policy for each operation.

~~~js
await cab.setBookingFlow(id, rev, {path: "/cabai/bookings", policies: {cancel: {mode: "allow"}}})
~~~

### [`bookingAdapter(assistant, handlers, options?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-bookingAdapter)

Connect your own server functions to booking requests.

~~~js
const crm = cab.bookingAdapter(id, handlers)
~~~

### [`bookingWidget(assistant, handlers, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-bookingWidget)

Prepare the widget integration with your booking adapter.

~~~js
const handleBooking = cab.bookingWidget(id, handlers, {origin: site})
~~~

### [`bookingBrowserSession(assistant, options)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-bookingBrowserSession)

Identify a returning browser for booking requests.

~~~js
const {browser, setCookie} = cab.bookingBrowserSession(id, {origin: site, cookie, path: "/cabai/bookings"})
~~~

### [`calendarStatus(id)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-calendarStatus)

Read the calendar connection status.

~~~js
await cab.calendarStatus(id)
~~~

### [`manageCalendar(id, body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-manageCalendar)

Manage a calendar integration.

~~~js
await cab.manageCalendar(id, {action: "authorize", revision: 0, confirm: true})
~~~

### [`calendar(id, body?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-calendar)

List simulated slots or confirm a simulated booking.

~~~js
await cab.calendar(id, {slot, request: cerere, confirm: true})
~~~

[📚 Server · Training and installation (30)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Training) · [🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [🧾 Server · Subscriptions and billing (25)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Billing)
