# Troubleshooting

## Starting Brim

**"Windows protected your PC" when I open Brim.exe**
The exe isn't digitally signed yet, so SmartScreen doesn't know it. Click **More info → Run anyway**. It's asked only the first time.

**I can't find the bar**
Rest the mouse on the **right edge** of the screen for a moment (or on the left one, if you moved it). Or click Brim's icon next to the clock (maybe under the **^** arrow). If an app is full screen, the bar stays out of the way on purpose.

**Brim doesn't start a second time**
Only one Brim can run at a time. Look for its icon in the notification area.

## The bar

**The desktop icons or the windows moved to the left**
That's the pinned bar **reserving its space**, like the taskbar. If you prefer it on top of everything without moving anything: bar menu → untick **Pinned: reserve screen space**. See [The bar](The-bar).

**The bar appears when I don't want it to**
It appears only if the mouse **stops** on the edge, not while you're dragging. If it still gets in the way, pin it on the other edge, or keep it pinned.

## Keyboard

**Win+Alt+R doesn't start recording**
Another app has the shortcut, usually the **Xbox Game Bar**. Turn its shortcut off in **Settings → Gaming → Xbox Game Bar**, or start the recording from the Recorder panel.

**A key remapped with PowerToys works everywhere but in Brim**
If Brim was started **as administrator** (for example from a terminal opened as administrator) and PowerToys wasn't, Windows doesn't let PowerToys change the keys sent to Brim. Start Brim normally, or in PowerToys turn on **General → Always run as administrator**.

## Calendar

**An account shows an error**
The password or the access may have expired, or been revoked. For Google, click **Sign in again** under the account in **Settings → Calendars and tasks** (it happens about once a week until Brim is verified by Google). For the others, remove the account and add it again. For iCloud you need an **app-specific password**, not your Apple ID password. See [Accounts and calendars](Accounts-and-calendars).

**An event is missing**
Check that its calendar is ticked in **Settings → Calendars and tasks**, then press **↻**. Brim refreshes every 5 minutes.

**No travel time**
You need a TomTom key ([Travel time](Travel-time)); the event needs a real address (not "Online" or a video call); it must start within 18 hours. With **public transport** there's only the Google Maps link.

**"My current location" doesn't work**
**Settings → Privacy & security → Location** → turn on location and **"Let desktop apps access your location"**. Otherwise set an address.

## Recorder

**"Blocked by Windows privacy" / no sound**
**Settings → Privacy & security → Microphone** → turn on **"Let desktop apps access your microphone"**. Check that the microphone isn't muted (also in [Audio devices](Audio-devices)).

**In a Discord call, the others aren't in the recording**
In the Recorder's microphone menu, keep **Also record system audio** and **Also the devices other apps use (e.g. Discord)** on: Discord often plays on a headset that isn't Windows' default.

**My voice is twice in the recording**
Use headphones: with speakers, the microphone hears the call too.

## Transcripts and summaries

**The model download fails**
Check the connection and the free space (Accurate models: about 7 GB in total), then try again: it starts over without leftovers.

**Transcriptions or summaries fail, or Brim closes while summarizing**
Turn off **Use the graphics card** in the Library's **Options**, or choose the **Light** models: the graphics card may not have enough memory. See [Library and transcripts](Library-and-transcripts).

**I am "Person 3" instead of "You"**
"You" comes from the separate tracks of the Recorder: it works with recordings made by Brim with system audio on. You can always **click the name and rename it**.

**Summaries are slow**
Without a graphics card, a summary can take several minutes: choose the **Light** model, or let it run in the background.

## Updates

**Brim doesn't update itself**
It must be in a folder you can write to (not `Program Files`). Check **Update automatically** in the notification area menu, or use **Check for updates**. See [Updates](Updates).

---

Still stuck? Open an [issue](https://github.com/ghiboz/BrimApp/issues) and describe what you see; a screenshot helps.
