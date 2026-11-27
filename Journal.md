# Journal

One page a day, in **Markdown**: notes, links, screenshots, the things you don't want to forget. It saves by itself while you write.

## Writing

- Open **Journal** from the bar: today's page is ready for writing.
- It saves **automatically** a moment after you stop typing (and with **Ctrl+S**). The subtitle shows "saved at 10:32".
- **Markdown** works as usual: `# Heading`, `**bold**`, `*italic*`, `~~strikethrough~~`, `- lists`, `- [ ] checkboxes`, `> quotes`, `` `code` ``, tables, links.

### Pasting

- **Text and links**: as they are.
- **Images** (a screenshot, an image copied from the browser): Brim saves them in the journal's folder and inserts them as `![image](images/…)`.
- **Files** copied in File Explorer: images are copied as above; other files become **links** to where they are.

## Reading

Pages are shown **formatted**, with the images visible: headings, bold and italic, lists and checkboxes, quotes, code, tables and clickable links (web addresses and files). Line breaks stay as you wrote them.

- **Past pages open for reading**; today opens for writing.
- Switch between reading and writing with the button at the top, **Ctrl+E**, or a **double-click** on the page.
- In reading mode you can **select and copy** text.

## Moving between days

- **‹ ›** go to the previous / next page **with something written** (empty days are skipped).
- The **today** button brings you back.

## Search

**Ctrl+F** (or the search box) looks in **all pages**. Results show a snippet with the words highlighted; ↑ ↓ to choose, Enter or a click opens the page on that word. **Esc** clears the search.

## Deleting a page

The **bin** at the top (only on pages with something written) asks for confirmation inside the panel.

- The **text cannot be recovered**.
- The **images pasted** in that page go to the Windows **Recycle Bin**, unless another page still shows them.

After deleting, you stay on today (if it was today's page) or go to the closest written page before it.

## Keyboard

| Key | |
|---|---|
| **Ctrl+E** | read / write |
| **Ctrl+F** | search |
| **Ctrl+S** | save now |
| **Esc** | clear the search |

> On keyboards with **AltGr** (for example AltGr+E = é on the UK layout), AltGr keys type as usual and don't trigger the Ctrl shortcuts.

## Where it's saved

The pages are in the local database (`%LOCALAPPDATA%\Brim\brim.db`), the pasted images in `%LOCALAPPDATA%\Brim\Journal\images`.
