# MDLook — Feature Guide

Everything MDLook can render, with examples you can copy and edit.

---

## Markdown Syntax

### Text Formatting

| Syntax | Result |
|--------|--------|
| `**bold**` or `__bold__` | **bold** |
| `*italic*` or `_italic_` | *italic* |
| `***bold italic***` or `___bold italic___` | ***bold italic*** |
| `++underline++` | underline (MDLook extension) |
| `~~strikethrough~~` | ~~strikethrough~~ |
| `==highlight==` | highlighted text (yellow background) |
| `=={green}highlight==` | highlighted in a named colour or any hex |
| `` `inline code` `` | monospace inline code |

### Paragraphs & Line Breaks

A blank line creates a new paragraph. A single line break (pressing Enter once) renders as a visible line break (`<br>`) within the same paragraph.

```
First line
Second line (same paragraph, visible break)

New paragraph after blank line.
```

### Headings

```
# H1 — document title / top-level section
## H2 — major section
### H3 — sub-section
#### H4 — minor sub-section
##### H5
###### H6
```

All headings become **collapsible sections** in Read mode. Click the heading text or the left border line to toggle. Nested headings collapse hierarchically — collapsing an H2 hides all its H3/H4 children. Dragging across a heading selects its text instead of collapsing it.

### Table of Contents

Write `[TOC]` (or `[toc]`) alone on its own line to insert an auto-generated, collapsible table of contents. It lists all headings as clickable links. Clicking a TOC link auto-expands any collapsed parent sections before scrolling.

```
# My Document

[TOC]

## First Section
### Sub-section
## Second Section
```

### Links & Images

```
[link text](https://url.com)
![alt text](image-url.png)
```

To set how wide a picture is drawn, add a bar and a number of pixels after its name: `![alt text|300](image-url.png)`. The height follows in proportion. Other Markdown programs ignore the number and show the picture at its own size. Inside a table, write the bar as `\|`.

To give a picture a caption, put the text in quotes after its address: `![alt text](image-url.png "Cover of *Outrageous* (1989)")`. The caption is drawn under the picture, centred and as wide as the picture, and takes bold, italic, colour, code and links. Other Markdown programs show that text as a tooltip instead.

Bare URLs auto-link automatically: `https://example.com` becomes a clickable link. A comma, a full stop or a closing bracket right after the address stays outside the link, and an address written as `<https://example.com>` is shown without the angle brackets.

Relative paths resolve against the folder the document is in, so `![](photo.png)` shows an image stored beside the file, and `[notes](notes.md)` opens that document in MDLook. Links to other file types open in whatever app Windows uses for them.

### Lists

**Bullet list:**
```
- First item
- Second item
- Third item
```

**Numbered list:**
```
1. First step
2. Second step
3. Third step
```

**Task list (checkboxes):**
```
- [ ] Unchecked task
- [x] Completed task
```

Checkboxes can be ticked directly in the preview. Clicking one edits the document; Save writes it to disk.

**Nested lists** — indent with 2+ spaces:
```
- Parent item
  - Child item
  - Another child
- Back to parent
```

### Blockquotes

```
> Single line quote

> Multi-line quote
> continues here
```

### Horizontal Rule

Any of these on a line by themselves:
```
---
***
___
```

### Tables

```
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

Tables render with styled headers, alternating row backgrounds, and horizontal scroll on narrow screens.

A row is one line, so a line break inside a cell is written as `<br>`. Each line of such a cell stays whole, and the column widens to fit the longest one:

```
| Year | Charts |
|------|--------|
| 1999 | US: #57<br>UK: #7<br>US Catalog Album Sales: #18 |
```

A bar inside inline code stays in the cell: `` `|foo|=bar` `` is one cell, not three. GitHub and some other programs split the cell there anyway; for a file that has to look the same everywhere, write the bar as `\|`.

### Code Blocks

````
```language
your code here
```
````

Each code block shows the language label and a **Copy** button in the header.

**Supported languages for syntax highlighting:** `js`, `javascript`, `python`, `py`, `css`, `html`, `xml`, `json`, `bash`, `sh`, `sql`, `c`, `cpp`, `java`, `ruby`, `go`, `rust`, `ts`, `typescript`, `php`, `swift`, `kotlin`, `yaml`, `toml`, `ini`, `diff`, `markdown`, `md`, `r`, `lua`, `perl`, `scala`, `dart`, `powershell`.

### Mermaid Diagrams

````
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Do something]
    B -->|No| D[Do other thing]
```
````

Renders as visual diagrams via Mermaid.js. Supports flowcharts (`graph`), sequence diagrams (`sequenceDiagram`), Gantt charts (`gantt`), pie charts (`pie`), class diagrams, state diagrams, and more. Adapts to dark/light theme automatically. Full syntax reference: https://mermaid.js.org

### Math (KaTeX)

**Inline math** — wrap with single `$`:
```
The formula $E = mc^2$ is well known.
```

Prices stay text: a `$` followed by a space, or a closing `$` followed by a digit, does not start or end a formula, so `US$ 20` and `$5 and $10` read as written.

**Block math** — wrap with `$$` on separate lines:
```
$$
\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

Block math renders centered with display-mode sizing. Uses KaTeX — see https://katex.org/docs/supported for full LaTeX command reference.

### Colored Text

**Token names** (adapt to light/dark theme automatically):
```
{color:pink}adaptive pink text{/color}
{color:green}adaptive green text{/color}
```

**Available tokens:**

| Token | Light theme | Dark theme |
|-------|-------------|------------|
| `pink` | #d63384 | #ff79c6 |
| `green` | #198754 | #50fa7b |
| `purple` | #6f42c1 | #bd93f9 |
| `orange` | #c96442 | #ffb86c |
| `cyan` | #0a8c9e | #8be9fd |
| `red` | #dc3545 | #ff5555 |
| `yellow` | #a87d04 | #f1fa8c |
| `blue` | #0d6efd | #89b4fa |

**Fixed colors** (same in both themes):
```
{color:#ff79c6}hex color{/color}
{color:red}CSS named color{/color}
{color:rgb(80,250,123)}rgb color{/color}
```

### Highlight Colours

Plain `==text==` highlights in yellow. Add a colour in braces to pick another:

```
=={green}reviewed== and =={blue}pending== and =={#ff6600}custom==
```

The eight token names above work here too, each with a dark-theme twin, and any hex or CSS colour is accepted. The highlight picker sits next to the highlight button in the Edit toolbar.

### Color Swatches

Any `#hex` code in text auto-renders a small colored square inline before the code. Works with 3, 6, or 8-digit hex values.

```
The accent color is #c96442 and the background is #f5f4f0.
```

A number like `#122` is also a valid colour code, so it gets a swatch too. Put a backslash in front, `\#122`, and it stays plain text.

### Footnotes

**Reference in text** — use `[^id]` where id is a number or name:
```
This claim needs a source[^1]. Another reference[^note].
```

**Definition** — place anywhere in the document (removed from flow, rendered at bottom):
```
[^1]: Full source citation here.
[^note]: Explanation of the referenced concept.
```

Renders superscript linked numbers in text and a "Footnotes" section at the document bottom with back-links (↩).

### Escaping Special Characters

Prefix with backslash to render literally:
```
\*not italic\*
\# not a heading
\[not a link\]
\<not a tag\>
```

Inside inline code nothing needs escaping: `` `<table>` `` shows the text `<table>`, and a backslash in code stays as written.

---

## App Features

### Keyboard Shortcuts

| Shortcut | Action | Mode |
|----------|--------|------|
| `Ctrl + 1` | Read mode | All |
| `Ctrl + 2` | Edit mode (split-pane) | All |
| `Ctrl + 3` | Source mode (raw Markdown) | All |
| `Ctrl + B` | Bold | Edit |
| `Ctrl + I` | Italic | Edit |
| `Ctrl + U` | Underline | Edit |
| `Ctrl + Shift + X` | Strikethrough | Edit |
| `Ctrl + Shift + H` | Highlight | Edit |
| `Ctrl + S` | Save file | Edit |
| `Ctrl + P` | Print / export to PDF | All |
| `Ctrl + F` | Find | All |
| `Ctrl + +` / `Ctrl + -` | Text size bigger / smaller | All |
| `Ctrl + 0` | Text size back to 100% | All |
| `F1` | Help and changelog | All |
| `F5` | Reload the file from disk | All |
| `Ctrl + Alt + T` | Expand or collapse all sections | Read |
| `Esc` | Exit Zen mode / close panel | All |
| `Space` | Teleprompter: pause / resume | Read (when active) |
| `↑` / `↓` | Teleprompter: speed ±1 | Read (when active) |
| `Shift+↑` / `Shift+↓` | Teleprompter: speed ±10 | Read (when active) |

### Editor Toolbar

The Edit mode toolbar provides one-click buttons for: Bold, Italic, Underline, Strikethrough, Highlight, Highlight colour, Text colour, Inline code, Code block, Link, Image, Bullet list, Numbered list, Task list, Blockquote, Horizontal rule, Table, Heading (H1–H4).

The top bar also includes: **New window** (blank document), **Open** (browse for a `.md` file, with an arrow for recent files), **Export** (HTML or Print/PDF), **Save** (save edited file to disk), **?** (Help & Changelog), theme toggle, and Zen mode.

### Collapsible Sections

In Read mode, every heading wraps its content in a collapsible section. Visual indicators:

- **▸ triangle** before heading — click to toggle
- **Left border line** — click anywhere on it to toggle
- **Dashed orange border** — indicates collapsed state
- **Badge** — shows hidden content count, e.g. "(3 blocks)"
- **▲ All / ▼ All buttons** — collapse or expand every section at once (top-right corner)
- **`Ctrl + Alt + T`**: the same from the keyboard. Expands everything if any section is collapsed, otherwise collapses everything

### Outline Panel

Click the **☰** button (top-right in Read or Edit mode) to open the outline sidebar. Lists all headings as a clickable navigation tree. In Read mode, clicking an outline item auto-expands any collapsed parent sections. In Edit mode, the outline updates live as you type and clicking scrolls the preview pane to the heading.

### Word Count

The Edit footer shows lines, words and characters for the document. Select text and it reports the selection instead. In Read mode, selecting text shows the same count in a small pill at the bottom.

### Context Menu

Right-click anywhere in Read or Edit mode to open a custom context menu with quick actions (Copy, Select All, and formatting options in Edit mode). The default context menu is replaced by a custom one throughout the app.

### Reading Typeface

The document text is set in Literata, a serif designed for long-form reading on screen. Press `F1` and use the switch under **Reading** to change it to Inter, a sans-serif. The choice applies to Read mode and to the Edit preview at once, and is remembered.

### Text Size

Press `F1` and use the **minus** and **plus** buttons under **Reading**, or hold `Ctrl` and press `+` or `-` anywhere in the app. `Ctrl+0` goes back to 100%.

It scales the text everywhere together: the document, the toolbar, the outline and the panels, from 80% to 160%. Useful on a large screen kept at a low display scale, where most apps end up small.

### Dark / Light Theme

Click the **🌙/☀️** button in the top bar to toggle themes. All colors — including color tokens, Mermaid diagrams, code blocks, and UI elements — adapt automatically. The theme you pick is remembered for every document, and so is the reading width (wide or narrow, `Ctrl+Shift+W`).

### Drag & Drop Images

In Edit mode, drag an image file onto the editor, or paste an image from the clipboard, to embed it in the document. The file carries the picture inside itself (as base64 text), so it does not depend on a path and travels with the document.

The editor does not show that long block of text. It shows a short marker instead, such as `![photo.png](embedded-image-1)`. Move the marker to move the picture, delete it to remove the picture. Text copied out of the editor takes the real picture along. The Source tab shows the file exactly as it is on disk.

### Export HTML

Click the **⤓** button to export the rendered document as a standalone HTML file with all styles, fonts, KaTeX, and Mermaid included.

### Copy HTML

**Export → Copy HTML** puts the document's HTML on the clipboard: the tags themselves, not a whole page. Use it for a field that expects HTML source, such as a CMS body box or a newsletter editor. MDLook's own furniture is stripped first, so the Copy button it draws on code blocks does not travel with the text.

This is different from **Export HTML**, which writes a complete web page with styles and fonts, meant to be opened in a browser.

### Print and PDF

`Ctrl+P` (or **Export → Print / PDF**) opens the print dialog. Every tab prints the finished document as it stands, unsaved edits included, in the light colours even when the dark theme is on. Floating controls, the toolbar and the outline are left out of the printed page.

### Zen Mode

In Edit mode, click the **Zen** button to hide the preview pane and focus on writing. Press `Esc` to exit; the hint stays on screen the first time, and returns whenever you move the mouse.

### Teleprompter

In Read mode, click **▶ Auto** in the right sidebar to start auto-scrolling. A floating control bar appears at the bottom with speed adjustment (1–100), pause/resume, and stop. Keyboard: `Space` to pause/resume, `↑`/`↓` for fine speed adjustment (±1), `Shift+↑`/`Shift+↓` for coarse (±10), `Esc` to stop. Default speed is 5 (comfortable reading). Stops automatically at the end of the document.

### Split-Pane Divider

In Edit mode, drag the center divider to resize editor/preview panes. **Double-click** the divider to reset to 50/50.

### Find

Press `Ctrl+F` to open the Find bar. Highlights all matches and lets you navigate between them with arrow buttons or `Enter` / `Shift+Enter`. Works across Read, Edit, and Source modes.

### Files Changed on Disk

MDLook watches the open file. If it changes in another app, the document reloads. If you had unsaved edits, a bar appears offering **Reload** or **Keep mine** instead of overwriting your work. `F5` reloads on demand, and also rereads images that changed beside the document.

### Windows Integration

**Open a file:** Drag a `.md` file onto `MDLook.exe`, or double-click any `.md` file after associating it.

**Standalone mode:** Run `MDLook.exe` without a file and it opens a start page listing your recent documents. Use the **Open** button in the toolbar to browse for a file, or the arrow beside it for the recent list. The start page keeps its own size and position, like any document window.

**Where is this file:** Press `F1` and look under **Current File Location**. **Copy path** puts the folder on the clipboard; **Show in Explorer** opens that folder in Windows Explorer with the file already selected.

**File association:** Press `F1` and use **Set as default** at the top of the Help panel to register MDLook as the handler for `.md` files, with its own document icon. The same switch turns it off.

**Recent files:** Beyond the menu beside **Open**, right-clicking the MDLook icon on the taskbar shows the same list in Windows' own jump list.

**One window per document:** Each file opens in its own window and remembers its size, position and maximized state. Opening a file that is already open brings that window to the front instead of duplicating it. A document opened for the first time comes up maximized; to have it open at the size and place of the last window you moved instead, switch **Where a document opens the first time** to **Last window** in the Help panel.

**Settings:** The portable copy keeps its settings in a file beside `MDLook.exe`, so a folder on a USB stick carries them with it and leaves nothing behind.

### Unsaved Changes Warning

The app warns before closing or navigating away if you have unsaved edits in the editor.
