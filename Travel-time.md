# Travel time

For events with an address, Brim works out how long it takes to get there and tells you **when to leave**. It uses [TomTom](https://developer.tomtom.com) (free, no credit card) for the times, with live traffic by car; the **Directions** button always opens the route in **Google Maps**.

Events without a place, or with a video call / "Online" as their location, are skipped.

## Setting it up

Open the Calendar and click the **🚗** at the top (or "When should you leave? Set up travel time" under the next event): the [Settings](Settings) open on **Travel time**. When you're done, press **Save** (**Undo changes** puts back what was saved).

### 1. A TomTom key (free)

1. Go to [developer.tomtom.com](https://developer.tomtom.com) and create a free account (no credit card).
2. In the dashboard, copy your **API key** (the default one is fine).
3. Paste it in **TomTom key** and **Save**.

The key is saved encrypted on your PC. **Remove key** deletes it. The free plan is far more than one person needs.

### 2. Starting point

- **My current location (Windows location)**: Brim asks Windows where you are.
- **Address**: home or office. It's used when the location isn't available, or always if you don't use the location.

> If the location doesn't work: **Settings → Privacy & security → Location** → turn on **"Let desktop apps access your location"**.

### 3. How you travel

**Car** (with traffic), **public transport**, **bike** or **on foot**.

TomTom has no public transport timetables: with that choice Brim only offers the Google Maps link, without a time.

### 4. Extra margin before leaving

Minutes to add, to park, to find the room, to have a coffee. The trip in the timeline includes them.

## Where you see it

- **Next event card**: **"Leave at 16:10 · 25 min by car"** — orange in the last 10 minutes, **"Leave now"** in red when it's time. Hover for the distance and the margin. **Directions** opens Google Maps.
- **Timeline**: a **Leave** row at the departure time (a ring), then a **dashed line** down to the start of the event, which goes on with its own line until it ends. Click the Leave row for the route. If the trip overlaps another event (you leave while a meeting is still going on), it moves to a track on the side. See [Calendar](Calendar).
- **Label next to the bar**: in the last 10 minutes **"Leave 16:10 · Dinner"** (orange), then **"Leave now"** (red, blinking, with a sound) until the event starts. **Click the label** to dismiss it for that event.

## How fresh is it

- Events of the **next 8 days** get a time: open a day in the calendar to see when to leave.
- In the next **18 hours** the time follows the traffic expected now; it's kept for **15 minutes**, then recalculated (after an error, it retries after 5 minutes).
- Further out it's the **typical traffic** of that day and hour, shown with **≈** (e.g. "≈ 25 min by car"), recalculated every 6 hours. As the event gets closer, the ≈ goes away and the time becomes precise.
- If you should have left more than **30 minutes** ago (an event you're clearly following from home, like a race on TV), Brim shows nothing.
- The label checks the events of the next 4 hours every 20 seconds.

## Privacy

For each event with an address, Brim sends TomTom the **starting point and the destination**: nothing else. See [Privacy and your data](Privacy-and-data).
