# Notes

Sticky notes on the desktop, like paper ones: always in view, in the classic colors.

## Creating a note

Open **Notes** on the bar and click **+ New**: a yellow note appears in the middle of the screen, ready to
write. From a note, **⋯ → New note** makes another one.

How a new note starts (color, pin, transparency) is in **Settings → Notes**: by default yellow, not
pinned, 70%.

## The bar of the note

On top of each note there is its **title**: the one you give it (double-click the bar, or **⋯ → Title…**)
or, if you leave it empty, the start of the first line of the text (in italics, at most 32 characters). Rolled up, only this bar stays, so you
can still tell the notes apart.

Move the mouse over a note and the buttons appear on the right:

| Button | What it does |
|---|---|
| 📌 Pin | A **red pin** (on the button and before the title) = pinned; a grey outline pin = not pinned. **Pinned**: the note stays above all windows. **Unpinned**: it behaves like any window — a click brings it in front, another window covers it; when you unpin it (and when Brim starts) it goes behind the windows. |
| ☑ Checkbox | Puts a box ☐ at the start of the line where the cursor is (click again to remove it). A click on a box ticks it ☑. |
| 🎨 Color | Yellow, pink, green, blue, orange, purple. |
| Transparency | Solid, 85%, 70%, 55%, 40%. With the mouse over it the note is always solid. |
| ⌃ Roll up | Only the title bar stays. |
| ⋯ | Title, new note, **Move to today's journal**, copy the text, delete. |
| ✕ | Hides the note from the desktop: it stays in the Notes panel. |

Drag the bar to move the note, and the bottom-right corner to resize it. 

**Magnet**: a note brought near another one sticks to it — under or above it, aligned on the left (or
right) edge, or next to it, aligned at the top. Resizing works the same way: the edge sticks to the edges
of the notes nearby and to their width or height, so a column of notes can all be the same width. Hold
**Alt** while dragging to place a note freely. Position, size and everything
else are kept when Brim restarts.

## Writing and formatting

A note shows its text formatted; **click it** to write (the cursor goes where you clicked), click
elsewhere or press **Esc** to see it formatted again. The text is plain, with a little Markdown:

| You write | You see | Shortcut |
|---|---|---|
| `**bold**` | **bold** | Ctrl+B |
| `*italic*` or `_italic_` | *italic* | Ctrl+I |
| `__underlined__` | underlined | Ctrl+U |
| `~~struck~~` | ~~struck~~ | Ctrl+Shift+S |
| `` `code` `` | `code` | |
| `# Heading` (also `##`, `###`) | a heading | |
| `- item`, `* item`, `• item` | a bulleted list (indent with spaces for a sub-list) | |
| `1. item` | a numbered list | |
| `☐ item` / `☑ item` | a checkbox (click to tick) | the ☑ button |

The shortcuts put the marks around the selected text (or take them away). **Enter** at the end of a list
line starts the next item; Enter on an empty item ends the list. **Tab** on a list line makes it a sub-item (Shift+Tab back); elsewhere it puts four spaces. Bullets pasted with a tab after them (from
Word or Stickies) get a normal space.

**Links** (`https://…`, `www.…` or `[text](https://…)`) open in the browser with a click.

## Move to the journal

**⋯ → Move to today's journal** adds the note at the end of today's [Journal](Journal) page, under a
heading with its title (or "Note") and the time, with the boxes as task lists (`- [ ]` / `- [x]`). Then the note goes away.

## The Notes panel

All the notes, the latest changed first, with their color, title and when they changed:

- a click on a note shows it on the desktop, in front, with the cursor in it;
- the eye shows or hides it, the bin deletes it (click twice);
- the eye at the top shows or hides all of them.

Notes are saved in `notes.json` in Brim's data folder.
