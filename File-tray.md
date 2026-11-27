# File tray

A place to put files for a moment: while you move them between windows, collect attachments for an email, or keep at hand what you're working on.

The tray keeps **references**: the files stay where they are. Dragging them out **copies** them, it doesn't move them.

## Putting files in

- **Drag files onto the bar**: the tray icon lights up, drop them anywhere on the bar. While you drag, the bar appears after a slightly longer rest on the edge.
- **Drag them into the panel**.
- **Ctrl+V** in the panel pastes:
  - files copied in File Explorer,
  - an **image** (e.g. a screenshot) → saved as a file,
  - **text** → saved as a text file.

  Images and text become files in `%LOCALAPPDATA%\Brim\Tray`.

The tray icon shows a small **number** with how many items there are.

## Taking files out

- **Drag a file** out of the panel into a folder, an email, a chat, any app.
- **Select several** with Ctrl+click or Shift+click and drag them together.
- Drag **all of them** at once with the handle at the top.

## The rest

| | |
|---|---|
| **Double-click** | opens the file |
| 📂 button | shows it in its folder |
| **Del** / × | removes it from the tray (the file stays where it is) |
| **Clear** | removes everything from the tray |

Files and folders get the same icons as in File Explorer; images get a thumbnail.

## Where it's saved

The list is in `%LOCALAPPDATA%\Brim\filetray.json`, so the tray is still there after a restart.
