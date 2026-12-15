# 📅 Move a visit without losing the booking

A client booked a Tuesday haircut at 10:00. They now need a later time. The goal is to keep the same booking, reserve the new time and release the old slot.

## Try it in the interactive demo

Open **Appointments** after [starting the demo](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Quickstart). Ask what is free on Tuesday. The sample calendar uses a fixed clock in Europe/Bucharest. It always opens on the same Tuesday regardless of today’s date.

![Three available time slots](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/slots.png)

Choose **10:00**. A confirmed booking appears. It now owns that time slot. Before changing the booking, note which hour the confirmation shows.

![Initial appointment at 10:00](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/booked.png)

Choose **Change time**, then **11:30**. The confirmation shows where the visit moved. Choose **Change time** once more. Only 10:00 and 15:00 should now be available.

![The booking moved and the first slot was released](https://raw.githubusercontent.com/CAB-IT-EXPERT/cabai-js/main/assets/moved.png)

## Follow the same transaction in JavaScript

Save this as a CommonJS file in the SDK root. The helper keeps the last booking ID and version in memory. In a real system, retrieve those from your calendar for the authenticated customer.

~~~js
const { createCalendar } = require('./examples/bookings/index.cjs')
async function run() {
  const calendar = createCalendar()
  const original = await calendar.reserve('10:00')
  const moved = await calendar.reserve('11:30')
  console.log(original.id === moved.id, moved.version) // true, 2
  console.log((await calendar.availability()).slots.map(slot => slot.id))
}
run().catch(console.error)
~~~

The [complete example](https://github.com/CAB-IT-EXPERT/cabai-js/blob/main/examples/bookings/index.cjs) uses a fictitious service and customer. Run `node examples/bookings/index.cjs` to see the available times and both reservations. Each new process starts with an empty calendar.

## Connect a real calendar

1. Choose one service in Studio. Match its identifier to the one used by the CRM.
2. Confirm the timezone and length of a visit. Have the server return actual open slots including start and end times.
3. Authenticate the visitor before listing, moving or cancelling existing bookings.
4. Present the date, time and service for confirmation. Reserve only the chosen slot.
5. Check the latest booking version and reserve the new time in the same transaction that releases the old one.
6. If another client takes the time first, keep the current booking and offer new choices.

| Test | What a visitor should experience |
| --- | --- |
| Refresh before confirmation | No unexpected booking |
| Two visitors choose one time | Only one confirmation for that slot |
| Same operation is retried | One booking with the intended change |
| An old link is opened | The current booking is shown after authentication |
| Access is withdrawn | The calendar refuses the action |

[Booking SDK](https://ai.cab-it.ro/en/docs/bookings-sdk) · [Server integrations](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Connections) · [Order status →](https://github.com/CAB-IT-EXPERT/cabai-js/wiki/Order-status)
