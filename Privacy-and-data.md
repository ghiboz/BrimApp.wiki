# Privacy and your data

In short: Brim has **no server, no account and no statistics**. Your data stays on your PC.

## Where everything is

Everything is in **`%LOCALAPPDATA%\Brim`** (paste it in File Explorer's address bar). You can back it up, copy it to another PC or delete it.

| File / folder | What's inside |
|---|---|
| `settings.json` | the bar: edge, pinned, tools, updates |
| `brim.db` | clipboard history and journal pages (SQLite database) |
| `Clips` | images from the clipboard |
| `Journal\images` | images pasted in the journal |
| `filetray.json`, `Tray` | the file tray, and the images/texts pasted into it |
| `accounts.json`, `Tokens` | your calendar and Todoist accounts (passwords and tokens encrypted) |
| `travel.json` | travel time settings (TomTom key encrypted) |
| `audio.json` | audio device combos |
| `library.json` | library options |
| `Recordings` | recordings, transcripts, summaries |
| `Models` | speech, voice and language models |

Passwords, tokens and keys are encrypted with **Windows data protection (DPAPI)**: only your Windows user on this PC can read them.

## What never leaves your PC

- **Recordings, transcripts, who speaks, summaries**: made by models that run on your computer.
- **Clipboard, journal, file tray**.
- **The spectrum** in Now playing listens to the sound only while the panel is open, to draw it; nothing is recorded.

## When Brim uses the network

Only for what you ask it to do:

| What | Where | What is sent |
|---|---|---|
| Calendars and tasks | Google, iCloud, iCal addresses, Todoist | your sign-in, to read events and tasks; ticking a task completes it in Todoist |
| Travel time | TomTom | starting point and destination of events with an address |
| Weather | Open-Meteo | the coordinates of the chosen place (or of where you are); the city name when you search a place |
| Directions | Google Maps, in your browser | only when you click the button |
| Models | Hugging Face, GitHub | a download, the first time you use them |
| Updates | GitHub | a check of the latest release (shortly after start, then every 3 hours), then the download; nothing about you |

**No crash reports and no telemetry**: if Brim runs into an error it shows it on screen and sends nothing.

You can disconnect any account from **Settings → Calendars and tasks**, remove the TomTom key from **Travel time**, and turn off automatic updates from the notification area menu.

## Permissions

Brim asks for the **microphone** only to record, and for the **location** only if you choose it as the starting point for travel times. Both can be turned off in Windows' **Privacy & security** settings.
