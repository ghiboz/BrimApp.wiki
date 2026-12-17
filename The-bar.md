# The bar

The bar is a floating "pill" on the edge of the screen, with a glass effect on Windows 11 (a solid background on Windows 10). It never appears in Alt+Tab or in the taskbar.

## Showing and hiding it

- **Show**: move the mouse to the edge and **rest it there** a moment. It doesn't appear while you just pass by, while you're dragging something (like a scroll bar), or while an app is full screen.
- **Hide**: move the mouse away; it slides out after a short delay.
- **The handle**: while the bar is hidden, a thin blue line near the edge marks where it will appear. The mouse passes through it, so it never steals a click. Its **thickness** and **color** are in [Settings](Settings) → General → **Hidden bar: the line on the edge**.
- **From anywhere**: click Brim's icon in the notification area.

> Dragging files? Rest a little longer on the edge: the bar appears and you can drop them on it (see [File tray](File-tray)).

## Pinning it

The **pin** at the bottom of the bar keeps it open.

- **Pinned: reserve screen space** (on by default): the bar takes its strip of screen like the taskbar does. Maximized windows and desktop icons move aside, so nothing ends up underneath.
- With the option **off**, the pinned bar simply stays on top of everything without moving anything. It may cover the edge of maximized windows.
- When an app goes **full screen** (a video, a game), the bar steps aside by itself.

You'll find the option in the bar's menu and in the notification area menu.

## Left or right

Right-click the bar (or click the **Brim logo** at the top) and choose **Move to left edge** / **Move to right edge**. It works on the outer edge of any monitor.

**More than one monitor**: [Settings](Settings) → General → **Monitor**.

- **Follow the mouse** (default): hidden, the bar opens on the monitor whose outer edge you rest the mouse on; pinned, it stays on the **main** monitor.
- **1, 2, 3…** (numbered left to right, with their resolution): the bar always stays on that monitor, even when Windows moves windows around (a monitor switched off, a resolution change). If that monitor is not connected, the bar uses the main one until it comes back. Hidden, it opens on that monitor's edge even if another monitor is beyond it: the line on the edge shows where to rest the mouse.

## The bar's menu

Click the **Brim logo** at the top of the bar, or right-click anywhere on the bar:

| Item | |
|---|---|
| **Brim 0.x.y.z** | the version you're running |
| **News, tips and updates ↗** | opens [brim.ghiboz.com](https://brim.ghiboz.com) |
| **What's new in 0.x ↗** | opens the [release](https://github.com/ghiboz/BrimApp/releases) of the version you're running on GitHub, with what changed |
| **Move to left edge / right edge** | |
| **Pinned: reserve screen space** | see above |
| **Settings…** | all the options, see [Settings](Settings) |
| **Quit Brim** | |

## Panels

Clicking a tool's icon opens its **panel** next to the bar, aligned with the icon; the open tool has a small marker. A panel closes with **Esc**, with a click outside, or by clicking the icon again.

**Keep a panel open**: move the mouse over it and click the small **pin** in its top-right corner. Now it stays visible when you click elsewhere (e.g. Now playing while you work); the bar stays open with it. Opening another tool, **Esc** or the pin again close it. Some panels grow with their content (the calendar, for example) up to the height of the screen, then scroll.

## The labels next to the bar

Some tools show a small label next to the bar, even when it's hidden:

| Label | From | Click |
|---|---|---|
| 🔴 **0:42** | [Recorder](Recorder), while recording | opens the recorder |
| **12:30 · Pizza** | [Countdown](Countdown), while running | opens the countdown |
| **Time's up · Pizza** | [Countdown](Countdown), when it ends | stops the alarm |
| **Leave 16:10 · Dinner** / **Leave now** | [Travel time](Travel-time), when it's time to go | closes the reminder for that event |
| **40% · Transcribing** | [Library](Library-and-transcripts), while working | opens the library |

Only one label is shown at a time: a recording comes first, then the reminder to leave, then the countdown, then the library.

A small **badge** on an icon shows a count or a state: how many files are in the tray, the progress of a transcription, and so on.
