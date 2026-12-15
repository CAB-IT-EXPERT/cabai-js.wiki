# 🔑 Server · Account and permissions (14)

[🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [🤖 Server · Assistants and domains (20)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Assistants)

Check your workspace and access first. Use a separate credential for each integration so you can withdraw one without interrupting the others.

Each snippet is a separate example. Supply the variables and IDs for your own integration. Run await inside an async function. Review write, publishing and payment operations before execution. They can change live data.

### [`permissions()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-permissions)

Check the key scopes and the rights your account currently has.

~~~js
await cab.permissions()
~~~

### [`workspace()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-workspace)

Get the ID and name of the current workspace.

~~~js
await cab.workspace()
~~~

### [`summary(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-summary)

Read an overview of usage, activity and subscription.

~~~js
await cab.summary({days: 30})
~~~

### [`dashboard(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-dashboard)

Fetch the dashboard sections available to the current account.

~~~js
await cab.dashboard({days: 30})
~~~

### [`profile()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-profile)

Read your name, phone and email.

~~~js
await cab.profile()
~~~

### [`security()`](https://ai.cab-it.ro/en/docs/sdk-map#fn-security)

Check password and linked Google account status.

~~~js
await cab.security()
~~~

### [`updateProfile(field, value)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-updateProfile)

Change one profile field at a time.

~~~js
await cab.updateProfile("givenName", "Ana")
~~~

### [`activity(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-activity)

List visible activity by page.

~~~js
await cab.activity({assistant: id, p: 1})
~~~

### [`notifications(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-notifications)

Get one page of workspace notifications.

~~~js
await cab.notifications({p: 1})
~~~

### [`notificationFeed(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-notificationFeed)

Read notification feed and status information.

~~~js
await cab.notificationFeed({p: 1})
~~~

### [`markNotification(id, mode)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-markNotification)

Change the state of a single notification.

~~~js
await cab.markNotification(notificare.id, "read")
~~~

### [`tickets(query?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-tickets)

Search support tickets by text and status.

~~~js
await cab.tickets({q: "instalare", status: "open"})
~~~

### [`support(ticket?)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-support)

Read a ticket thread or the list of tickets.

~~~js
await cab.support(tichet.id)
~~~

### [`sendSupport(body)`](https://ai.cab-it.ro/en/docs/sdk-map#fn-sendSupport)

Open a ticket or reply to one.

~~~js
await cab.sendSupport({ticket: tichet.id, body: "Am verificat instalarea."})
~~~

[🗺️ Map](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/SDK-map) · [🤖 Server · Assistants and domains (20)](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Assistants)
