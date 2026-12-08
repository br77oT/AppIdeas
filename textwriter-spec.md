# TextWriter: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

TextWriter is a local, single-user, tiled markdown editor in the browser. It looks like a terminal multiplexer, but each tile is a text editor. Around the tiles sit a file explorer on the left and optional rails on the right.

The notes are ordinary files in one **home folder** on disk. The app never moves them into a database, so any other editor, sync tool or git can work on the same files.

What it offers:
- **tiles**: several files open at once in an auto-sized, near-square grid, with a cap on how many show and a bar of minimized ones;
- **four views per file**: edit, sections (a brainstorming view that splits the note at every `---` line), split (editor and preview side by side) and preview;
- a **folder editor**: one tile holding every text file in a folder, stacked in one scrolling column;
- a **file explorer** with lazy loading, filter, tags, drag-to-move, trash, duplicate and a "follow the open file" mode;
- instant **filename search** (Ctrl+K) from an in-memory index of the home folder;
- **tags** on files, kept in a small SQLite database so the files are never touched;
- **entries**: quick thoughts that never become a file. They live in their own SQLite database, with titles, tags, checkboxes, images, fade and hide, and a full-page search;
- **Ask Claude**: plain-English edit commands ("add milk to the shopping list") that Claude turns into a plan the server applies. Every change is audited and can be undone;
- **read aloud** through a local speech server;
- **recent files** as a rail and as a bar of chips, with Ctrl+1…8 shortcuts;
- one-file and one-folder **windows** (`?file=` and `?dir=`).

### 1.2 Users

- **The writer**, the main user: someone who keeps many small markdown notes (ideas, lists, drafts) and wants to open several at once, jump between them by keyboard, and capture a thought in a second without deciding where it belongs.
- **Other local tools** that post quick entries. For example, a desktop launcher has a "tw <text>" command that calls `POST /api/entries`. The entries API must stay stable and simple for such callers.

There are no accounts, no auth and no multi-user features. Everything runs on localhost. Only the optional YouTube title lookup reaches the internet.

### 1.3 Goals

1. Open, edit and save a note with no ceremony: autosave about 0.9 s after typing stops, and on blur and close.
2. Several notes visible at once, each remembering its view, scroll and caret across reloads.
3. Find any file in the home folder by name in a few milliseconds, even with tens of thousands of files.
4. Capture a thought in one keystroke (Ctrl+Shift+N, type, Enter), outside the file tree.
5. Brainstorm in sections without changing the file format: the file stays one plain markdown document.
6. Let Claude make small edits safely: it plans, the server applies, every change is logged and reversible.

### 1.4 Non-goals

- Hosting, sharing, accounts, permissions.
- Rich-text (WYSIWYG) editing. The editor is a plain textarea and the file is plain markdown.
- Watching the disk for outside changes. A tile reloads only on request, or after Claude edits the file.
- Editing binary files, or any file outside the home folder.
- Conflict resolution. The last write wins (see section 15).

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Home folder (root)** | The one folder the explorer, search index and every file operation are confined to. Set in the UI and persisted in a small config file next to the server. |
| **Text file** | A file whose extension is one of `.md .markdown .mdx .txt .text .json .yml .yaml .csv`. Only these are listed, indexed and opened. |
| **Tile** | One panel in the grid. Either a **file tile** (one file) or a **folder tile** (folder editor). Each tile has a number, its id, which is stable for the life of the page. |
| **Focus stack** | Tile ids ordered by recency of focus. It decides which tile is "in front" and which tiles the visible cap minimizes. It never changes where a tile sits on screen. |
| **Visible cap** | The most tiles shown at once: 1, 2, 4 or All. Extras are **auto-minimized**. |
| **Minimized tile** | A tile that is hidden but stays mounted, keeping its editor state. It shows as a chip in the minimized bar. |
| **View** | How a file tile shows its file: edit, sections, split or preview. One app-wide choice. |
| **Section** | In the sections view, the text between two divider lines (three or more dashes on a line of their own). Its first heading is its **title**. |
| **Folder editor** | A tile holding every text file in one folder (optionally its subfolders), one block per file. |
| **Draft block** | The blank area under the last file in a folder editor. Text typed there becomes a new file. |
| **File tag** | A lower-case label attached to a file by absolute path, stored in the tag database. |
| **Entry** | A quick thought: optional title, text, tags, images, faded and hidden flags. Stored in the entries database. Not a file. |
| **Dot tag** | Typing `.word` at the start of a word in an entry opens a tag picker. The chosen tag joins the entry and the `.word` leaves the text. |
| **Box** | `[]`, `[ ]` or `[x]` anywhere in an entry's text. It is shown as a real checkbox. |
| **Index** | The server's in-memory list of every text file under the home folder, rebuilt on a timer and patched on every write. |
| **Trash** | The folder `.trash` at the top of the home folder. Deleting moves things there. Deleting inside it is permanent. |
| **Command** | A plain-English instruction to Ask Claude. It produces a **plan** of actions and an **audit entry**. |
| **Claude socket** | A separate local service (default `127.0.0.1:8787`) that runs the local `claude` CLI in headless mode over a WebSocket. No API key. |
| **Speech server** | A separate local text-to-speech service (default `127.0.0.1:4006`) that renders a sentence to mp3. |
| **Solo window** | A browser window opened with `?file=<path>` (one file) or `?dir=<path>` (one folder editor). It has no rails and keeps its own session. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node 22.5 or later, Express 5, ES modules. One process on one port, bound to `127.0.0.1`. It serves the API and the built client.
- **Databases:** Node's built-in `node:sqlite` (no native module), two files next to the server: `tags.db` and `entries.db`, both in WAL mode.
- **Client:** React 19 built with Vite. In production the build goes to `public/` and Express serves it, with an SPA fallback for any non-API GET.
- **Dev mode:** the Vite dev server on its own port proxies `/api` to the API server.
- **Markdown:** `marked` with GitHub-flavoured markdown on and line-break conversion off, used only for the preview.
- **Claude:** a WebSocket client (Node's global WebSocket) to the Claude socket service.
- **Speech:** an HTTP proxy to the speech server; audio plays in the browser through `HTMLAudioElement`.
- **Icons:** inline line icons on a 24-unit grid in Lucide style. They use `currentColor` and never use emoji.
- **Fonts:** embedded woff2 files (Inter, Press Start 2P, Cal Sans, BIZ UDPMincho) plus the system monospace.

Module layout (suggested):
- server: routes and the path guard, file index, tag store, entry store, the Claude command module (prompt, plan, apply, audit, undo), the speech client, YouTube oEmbed lookup, the Claude-in-Browser jump.
- client: app shell (tiles, focus stack, keys), file tile, section editor and section maths, folder editor, file explorer, recent rail, recent bar, entries rail, entry search page, tag autocomplete and dot-tag menu, checkbox rendering, Ask Claude rail, settings panel and settings store, dialogs, search overlay, home-folder picker, speech queue and controls, line-number gutter and textarea text measurement, editor key handling, front-matter helpers, rich-link paste, area labels, icons.

---

## 4. Information architecture

### 4.1 Overall layout

The page fills the window and never scrolls. Top to bottom:

1. **Top bar**: one row, wrapping if the window is narrow (4.3).
2. **Recent bar** (setting, on by default): the 8 most recent files as equal-width chips (8.2).
3. **Main area**, filling the rest, left to right:
   - **Files rail** (7), default 260px. Dragging its right edge resizes it between 160 and 560px; the width is remembered.
   - **Tile grid** (5), flexible.
   - **Entries rail** (9), default 320px. Dragging its left edge resizes it between 220 and 640px; the width is remembered.
   - **Ask Claude rail** (10), 360px.
   - **Recent rail** (8.1), 220px.
   - **Side strip** (setting, on by default): the rail toggles stacked down the right edge (4.4).
4. **Minimized bar** (setting, on by default; shown only when a tile is minimized), along the bottom.

Overlays: the filename search, the home-folder picker, in-app dialogs, context menus, the settings panel, the error toast and the entry search page. The entry search page covers the main area only; the tiles stay mounted underneath.

Rails sit flush against the grid. A resize grip has zero width and overhangs both sides by 3px. A setting, "space beside the rails", turns the grips into a 5px gutter instead.

### 4.2 URL model

- `/`: the full app.
- `/?file=<absolute path>`: a solo file window. One tile, no rails, no recent bar, no entry search. The top bar shows a "full app" button that opens `/` in a window named `textwriter`.
- `/?dir=<absolute path>`: a solo folder window. One folder tile; clicking a file name in it opens that file in its own solo file window.
- `#entries`: the entry search page is open. Opening or closing it replaces the URL (no new history entry). A `hashchange` event opens or closes it.
- Solo windows are opened with a window name derived from the path (`textwriter:<path>` and `textwriter-dir:<path>`), so asking for the same file again focuses the existing window. Sizes are 1000×860 for files and 1100×900 for folders, as popups.
- A solo window must not write the main window's open-tile list, focused path or last folder to browser storage. It shares the same storage, so writing them would overwrite the main window's session.

The tab title is "<file name> — TextWriter", prefixed with "• " while that file has unsaved text. A folder tile in front shows its folder name. With nothing open it is "TextWriter".

### 4.3 Top bar

Left to right:
- **Brand:** the app mark (26px) and the name. The name shows as underscores (`__________`) until the pointer is over the brand; both spellings share one grid cell so nothing shifts. Ctrl+click (Cmd+click) jumps to this project in Claude in Browser (12.6).
- **New file** (file-plus icon): new file in the home folder (Ctrl+N).
- **Find file** (magnifier): opens the filename search (Ctrl+K).
- **Path box**: an underline-only input, placeholder "path", 120 to 280px wide. Enter opens what was typed (5.8).
- **Visible cap** segmented control: 1, 2, 4, All.
- **Counts**: "<open> / <minimized> / <unsaved>", tabular numbers. Tooltip spells it out.
- **Home folder** button: home icon and the folder's base name, at most 220px with an ellipsis. Pushed to the right with an auto margin. Tooltip "Home folder: <path> / Click to change". Opens the picker (7.10).
- **Rail toggles** as one group with 14px margins (hidden in solo windows):
  - **Folder** (rows icon): opens the folder editor on the last folder edited, else the folder of the tile in front, else the home folder.
  - **Entries** (inbox icon): toggles the entries rail.
  - **Claude** (bot icon): toggles the Ask Claude rail.
  - **Recent** (history icon): toggles the recent rail.
  Each has a 1px line on its bottom and right; an active one has an accent bottom line and accent icon.
- **Entry search** (text-search icon; hidden in solo windows): toggles the entry search page (Ctrl+Shift+F).
- **Full app** (external-link icon; solo windows only).
- **Close all** (danger): closes every tile (5.7).
- **Hints** (question mark): while hovered, shows the placeholder hints in the entries and Ask Claude inputs (they are hidden otherwise; see 9.3).
- **Settings** gear: opens the settings panel (11).

Every top-bar button is bare: no fill and no border, icon only, 30px wide, as tall as the path box. Hover brightens the icon; active turns it accent green. Top-bar icons are 16px with a 1.5 stroke.

### 4.4 Side strip

A 34px vertical strip at the far right with the same four rail toggles (Folder, Entries, Claude, Recent), each with a caption. By default the icon and caption are turned 90° and read top to bottom. The **upright** setting keeps them level and widens the strip to 52px. Active toggles get an accent left border and icon. Buttons are separated by 1px lines.

### 4.5 Error toast

A single message box, bottom right, 14px from the edges, max 420px, dark red (`#3a1a1a` fill, `#5a2222` border, `#f0c0c0` text). It disappears after 6 s or on click. Every recoverable error goes here, prefixed with what failed ("save notes.md: …", "rename: …", "claude: …").

### 4.6 Global keys

| Key | Action |
|---|---|
| Ctrl/Cmd+S | Never opens the browser's Save dialog. A press inside a tile saves that tile; a press outside every tile saves the tile in front. In a folder-editor block it saves that block. |
| Ctrl/Cmd+K or Ctrl/Cmd+P | Filename search. |
| Ctrl/Cmd+N | New file in the home folder. Inside a folder tile: new file in that folder. |
| Ctrl/Cmd+Shift+N | Show the entries rail and focus its composer (not in solo windows). |
| Ctrl/Cmd+Shift+F | Toggle the entry search page (not in solo windows). |
| Ctrl/Cmd+1 … 8 | Open the 1st to 8th most recent file (setting, on by default; matched by physical key so any layout works; not in solo windows). |
| F2 | Rename the explorer row under the pointer, or else the file in front. |
| Ctrl/Cmd+C then Ctrl/Cmd+V over an explorer row | Duplicate that row (7.6). |
| Escape | Closes the search overlay, menus and dialogs. |

Leaving the page while any file has unsaved text triggers the browser's "leave site?" warning.

---

## 5. Tiles and the grid

### 5.1 Grid layout

- Tiles sit in **insertion order** and never move on screen when focus changes.
- The grid has `ceil(sqrt(n))` equal columns and `ceil(n / columns)` equal rows, where n is the number of visible tiles. One tile fills the area; four make 2×2; five make 3×2.
- Tiles are separated by a 1px gap that the tiles' outer lines fill, so neighbours share one line.
- With no visible tiles, a centred hint: "No files open." (or "All editors minimized." / "That file is closed." in a solo window), then "Pick a file in the rail, press Ctrl+K to search, or Ctrl+N for a new one." and "A whole folder at once: **Folder** above, the rows button on a folder in the rail, or type `edit` in the open box." Key names are drawn as small boxed keys.
- The **focused** tile is the first non-minimized id in the focus stack. It has a thin dark-green line along its top and bottom edges. With **dim other editors** on (default), every other tile is at 70% opacity.

### 5.2 Opening tiles

- **Opening a file** that already has a file tile brings that tile to the front of the focus stack and un-minimizes it; it never opens a second tile. Otherwise a new tile is appended and put at the front of the stack.
- Opening from a rail also hands the tile the keyboard. A repeated click on the file already in front focuses its textarea again.
- Every file open is recorded as recent (8).
- **Opening a folder editor** works the same way, keyed by folder path. Asking for a folder that is already open brings its tile forward. The folder becomes the "last folder" the Folder button reopens.

### 5.3 Visible cap and minimizing

- The cap (1, 2, 4 or All) is remembered. Whenever more tiles are visible than the cap, the ones furthest back in the focus stack are minimized and marked as **auto-minimized**.
- Raising the cap (or choosing All) brings back only the auto-minimized tiles. Tiles the user minimized by hand stay minimized.
- Minimizing hides a tile but keeps it mounted, so its text, undo history, scroll and caret survive. Scroll positions are re-applied when it comes back, because a hidden element loses its scroll offset.
- Restoring from the minimized bar un-minimizes and focuses.

### 5.4 Restoring the session

- The list of open tiles is saved to browser storage after every change, but only after the first restore pass, so the initial empty render never overwrites it. File tiles are stored as bare path strings; folder tiles as `{path, kind: "dir"}`. Anything else is dropped on read.
- On load, tiles are recreated in their saved order. The focus stack puts the most recently opened first, except the tile whose path was focused before the reload, which goes on top and gets the keyboard back.
- Each file tile restores its own scroll, preview scroll, sections scroll and caret selection (5.6).

### 5.5 File tile anatomy

Top to bottom:

1. **Head** (30px, the same height as rail heads so their bottom lines meet):
   - the tile **number** (accent, bold);
   - the **file name** (white, semi-bold, ellipsis). Double-click turns it into an input with the name's stem selected. Enter or blur commits, Escape cancels; a name with "/" is refused. The rename first saves pending edits, then renames, then every tile and recent entry follows the new path;
   - the **folder path** (dim, ellipsis from the left so the end stays visible). Double-click opens the folder in the desktop file manager;
   - right-aligned actions: **status** text ("unsaved" in amber, "saving…", "error" in red, nothing once saved, "loading…" while loading); the **view** segmented control (pencil, rows, columns, eye); in sections view, **contents list** toggle and **contents position** toggle (side or top); **read aloud** (speaker, or stop while reading); **new file next to this one**; **reload from disk**; **minimize**; **close** (saves first).
2. **Tags row** (33px): a tag icon, the file's tags as green chips with a × each, and an input ("add tag…" or "add…"). Enter or comma adds (comma-separated input splits); Backspace in the empty input removes the last tag; a space in the empty input is ignored; blur adds what was typed; Escape clears and leaves.
3. **Body**: the current view (5.6).
4. **Foot** (30px): "<n> words", "<n> chars", "<n> lines", and in sections view "<n> sections"; a spacer; a hint ("⌘/Ctrl+S save · Ctrl+B bold · Ctrl+I italic", or in sections view "--- on its own line splits · Backspace at the top merges back"). While reading aloud, the hint becomes "reading <i>/<n> · <sentence>" in accent. At the right: the voice picker and the speed stepper (12.2).

**Narrow tiles** (container queries on the tile width):
- under 520px: hide the folder path and the foot hint;
- under 400px: hide the status and the foot counts;
- under 330px: hide the view control;
- under 250px: hide the file name.

**Right-click** anywhere in the tile except a textarea or input (those keep the browser's own spelling and paste menu) opens a menu with every head action: a heading "<n> · <name>", the four views (the current one ticked), contents list and position (sections view), Read aloud / Stop reading, Reload from disk, New file next to this, Open folder, Open in new window, Minimize, Close (danger). The menu stays inside the window and closes on any outside mouse-down, window blur, Escape or resize.

**Quiet icons** (setting): head actions float over the right end of the title with a fade-in gradient and are hidden unless the tile is focused or hovered, so a hidden toolbar never shortens the title. Tag × buttons and the tag input hide the same way.

### 5.6 Views

The view is one app-wide setting (remembered); switching it in any tile switches the choice for tiles opened later, and that tile at once.

- **Edit**: the textarea, optionally with a line-number gutter (5.9).
- **Split**: the editor on the left, a 1px line, the preview on the right, each half the width.
- **Preview**: only the rendered markdown.
- **Sections**: see section 6.

**Preview rendering:**
- YAML front matter at the top of the file is hidden.
- Markdown is GitHub-flavoured; single line breaks are not turned into `<br>`.
- With **rich text** on, a YouTube link is drawn as a chip: a 96×54 thumbnail from YouTube's image host and the title, clamped to two lines (6px rounded border).
- Preview uses the same font family and size as the editor.

**Position memory (Must):**
- Per file: editor scroll, preview scroll, sections scroll, caret selection start and end, and a timestamp. Saved 250 ms after the last scroll or selection change, on page unload, and when the tile unmounts.
- At most 200 files are kept; the oldest by timestamp are dropped first.
- Restored on the first paint after the file loads, and again whenever the tile is un-minimized or the view changes (a remounted textarea starts at the top).
- Focusing a tile must not let `focus()` scroll the textarea to the caret: focus without scrolling, then re-apply the saved scroll.

### 5.7 Loading, saving and closing

States: loading, clean, dirty, saving, error.

- **Load**: `GET /api/file`. On failure the tile shows the error state and the toast "open <name>: <reason>".
- **Autosave**: 900 ms after the last keystroke that leaves the text different from the last saved text. Also on blur when dirty, on Ctrl+S, and on unmount (closing the tile, closing all, changing home folder) if anything is unsaved.
- If a keystroke lands while a save is in flight, the tile goes back to dirty when the save returns.
- **Reload from disk**: asks "Discard unsaved changes and reload from disk?" when dirty, then reads the file again.
- **Outside change by Claude**: when the Ask Claude rail reports a changed path, a tile on that path re-reads the file, unless it has unsaved edits, which win.
- **Save before rename or move (Must):** open editors register a saver by path. A rename or move first saves every editor at that path or under that folder; otherwise the editor would reload from the new path and drop its edits, and its unmount flush would recreate the file under the old name.
- **Open in new window** saves first, because the new window reads from disk.
- **Close all**: if any file is unsaved, confirm "<n> files have unsaved edits. They are saved on close — continue?"; then close every tile (each flushes on unmount).

### 5.8 The path box

- Absolute paths, `~/…` and paths relative to the home folder are accepted.
- The server is asked whether the path is a file or a folder. A folder opens a folder editor; a file opens a file tile.
- `edit` on its own opens the folder editor on the folder of the tile in front (or the home folder). `edit <path>` opens that folder.
- A plain path that does not exist yet still opens a file tile. The load fails with a toast, and typing then saving creates the file.

### 5.9 Editing keys and helpers

Shared by file tiles, section bodies and folder-editor blocks.

- **Ctrl/Cmd+B** wraps the selection in `**…**`; **Ctrl/Cmd+I** in `*…*`. The same text stays selected inside the markers.
- **Tab** with no selection inserts four spaces. With a selection, every line touched is indented by four spaces (a selection ending right after a line break leaves the next line alone).
- **Enter** at the end of a list item continues the list: `-`, `*`, `+`, numbered (`1.` → `2.`), and task items (`- [ ]` → a new `- [ ]`), keeping indentation. Enter on an empty item removes the marker and ends the list.
- **Undo must survive** these edits: replace only the changed span through the browser's own insert-text command, so Ctrl+Z and Ctrl+Shift+Z work. Fall back to setting the value directly only if that fails. Set the caret immediately, not on a later frame, or quick typing would drag the caret back.
- **Scroll to the cursor while typing** (setting): after each keystroke, scroll the least amount that brings the caret's line fully into view. Measure again on the next frame, because Enter and Tab move the caret after the render.
- **Rich paste** (setting): pasting a lone YouTube URL first pastes it as is. When the title arrives from the server, the URL is replaced by `[▶ <title>](https://youtu.be/<id>[?t=<start>])` through the insert-text command, so one Ctrl+Z restores the bare URL. Skip the swap if the text at that spot changed meanwhile. Square brackets and backslashes in the title are escaped. Recognised hosts: youtu.be, youtube.com and youtube-nocookie.com (www, m, music), paths `/watch?v=`, `/shorts/`, `/embed/`, `/live/`, `/v/`; ids are 11 word characters or dashes.

**Line-number gutter** (setting, on by default):
- One number per logical line, placed against the line's first visual row, so a wrapped line gets one number.
- A textarea exposes no line geometry, so offsets are measured in one hidden mirror element that copies the textarea's font, size, weight, spacing, line height, wrapping, tab size, vertical padding and content width.
- Only numbers within 400px above and below the viewport are in the page, so a 50,000-line file costs the same as a short one.
- Re-measure when the text changes (next frame), when the textarea resizes, and when the font settings change. The column shifts with the textarea's scroll.
- The gutter is at least 2 digits wide plus 15px; numbers are right-aligned 8px from its edge, tabular, `#4a4a4a` on `#090909`.

### 5.10 Read aloud from a tile

- The speaker reads from the start of the caret's line to the end. If the caret is at the very start or end, or nothing is left, it reads the whole note. Pressing it again stops.
- The text is made speakable first (12.1), then split into sentences.
- Only one thing plays at a time in the app. A tile that is closed while it owns the playback stops it.

---

## 6. Sections view

A brainstorming view that shows the note as a stack of separately titled textareas. **Nothing new is stored**: the file stays one plain markdown text, and every section edit is a splice into that one text. Undo, autosave and word counts carry on as in the other views.

### 6.1 Parsing (Must)

- Front matter at the top is left alone and is not part of any section.
- A **divider** is a line that is only three or more dashes, optionally with spaces or tabs around them. The newline before a divider belongs to the divider, not to the section above.
- Each section has: start and end offsets in the note; a body start and body end; an index; and, if its first line is a markdown heading (`#` to `######`, then a space), a title, its level, and the title's own start and end offsets.
- The body starts after the heading line, also skipping one blank line under it.
- Trailing spaces stay in the title, or typing a space between two words would be eaten.

### 6.2 Layout

- **Contents list** (toggle, remembered): a 190px column on the left, or a wrapping row across the top (position toggle, remembered; the top row is at most 30% of the tile height and its labels are a fixed 125px wide). Its head shows the section count and a + (new section at the end). Each row: the number, the title (or "untitled" in italic dim), and the body's word count. The active section is tinted. The last row is "+ new section". Rows are zebra-striped. Clicking a row scrolls smoothly to that section and focuses its title.
- On a tile under 460px wide, the side list and per-section word counts are hidden (the top row still shows).
- **Section cards** in one scrolling column. Each card: a head (number in accent bold, the title input with placeholder "Untitled section", "<n>w", and on hover move to top, move up, move down, new section below, delete); then the body textarea, which grows to fit its text so the column scrolls, not the boxes. With line numbers on, each section has its own gutter, numbered from the line the body starts on in the whole note, all gutters the same width.
- The active section (the one holding focus) has a 2px dark-green line on its left.
- Under the last card: "+ new section" (dashed border).
- An empty note shows one section with the placeholder "Write… type --- on a line of its own to start a new section".

### 6.3 Editing

- Typing in a body or title splices the change into the note. Because a split or merge moves text between textareas, the caret is tracked as an offset into the whole note and put back after the render.
- Typing `---` on a line of its own splits the section at once (the parse does it).
- **Title**: typing into an empty title adds a heading line at the top of the section, at the level the note already uses for its first titled section (default level 2). Clearing a title and leaving the field, or pressing Backspace in an empty title, removes the heading line. Enter or Tab moves into the body; Escape leaves.
- **Backspace** at the very start of a body: if the section has a title, step into the title; otherwise merge with the section above (the divider is removed and replaced by one line break).
- **Delete** at the very end of a body merges the next section into this one, unless the next section has a title.
- **Shift+Tab** in a body or title opens a new empty section below and focuses its title.
- **Move up / down** swaps two neighbouring sections' contents, leaving the dividers where they are. **Move to top** lifts a section to the front; the ones above shift down one place. Each slot keeps its own leading and trailing blank lines; only the content moves.
- **Delete section** asks "Delete section <n> — <title>?" when it has any text, then removes it with its divider.
- **New section** inserts a divider after the section (or at the end) and focuses the new title.

---

## 7. Files rail

### 7.1 Head

"FILES" (uppercase muted, letter-spaced), then small icon buttons: **hidden files** (eye or eye-off; remembered), **line counts** (on or off; a setting), **new file in root**, **new folder in root**, **refresh** (drops the cache and reloads the root and every expanded folder).

### 7.2 Filter, folder row and index line

- **Filter** (32px, edge to edge, magnifier inside on the left that turns accent on focus): "filter files… or #tag". Plain text narrows the names shown in expanded folders, case-insensitive; folders always stay visible. Text starting with `#` switches to tag results (7.4).
- **Folder row**: an open-folder icon and the home folder's name (click opens it in the desktop file manager), then a **pencil** (change home folder) and a **crosshair** ("follow the open file", remembered; 7.5).
- **Index line**: "indexing…", "<n> files indexed" (with " (capped)" if the cap was hit), or "index warming up…".

### 7.3 Tags section

A collapsible block ("TAGS" and the tag count; open state remembered). It shows every file tag under the home folder as a chip with its note count, most used first, then by name. Clicking a chip sets the filter to `#tag`; clicking it again clears it. The active chip is green. Empty: "no tags yet — add some under a note's title". At most 140px tall, scrolling.

### 7.4 Tree

- **Lazy**: one folder level is listed per request. Clicking a folder expands or collapses it; clicking a file opens it.
- Listing order: folders first, then files, each in natural order (numbers compared as numbers). Only folders and text files appear; dot-names appear only with hidden files on.
- Each row: an optional row number (setting, on by default; a counter in a 26px column outside the indent), a chevron for folders, a folder or file icon (markdown files get a text icon, json/yaml/toml a braces icon), the name, the line count right-aligned (setting, on by default; files under 2 MB only), and the unsaved dot. Indent is 12px per level.
- Hover reveals actions: on folders, **edit every file in this folder** (opens the folder editor) and **new file here**; on every row, **rename** and **delete**.
- Row states: an **open** file has a 2px accent left border and a faint green fill; the **active** file (the one in front) has a 30% accent wash; folder rows have a faint green rule underneath.
- **Expanded folders** are remembered per home folder and reopened on the next load. A remembered folder that no longer exists is quietly forgotten.
- **Tree scroll** is remembered per home folder. It is restored once the root and all reopened folders have loaded, and not saved while a filter is active.
- **Tag results** (filter starts with `#`): a flat list of every tagged file whose tags contain the query (or every tagged file for a bare `#`), sorted by path. Each row shows the file name over "#tag #tag · <folder relative to home>". Empty: "no notes tagged #<query>".
- Empty folder: "empty".

### 7.5 Follow the open file

With **follow** on, whenever the tile in front changes, the tree walks down from the root to that file: it expands each folder on the way, loading those not yet loaded, waits for them, then scrolls the row into view and flashes it (1.4 s accent wash). Turning follow on reveals the current file at once. Duplicating a file reveals the copy the same way. A folder that fails to load ends the walk without looping.

### 7.6 Row actions

- **New file / new folder**: dialog (13.3) "New file" / "New folder", label "File name" / "Folder name", placeholder `ideas.md` / `drafts`, hint "in <dir> — .md is added if you leave off the extension". Names with "/" are refused ("No slashes — pick a folder in the tree instead"). After creating, the folder expands and reloads, and a new file opens.
- **Rename**: dialog "Rename file" / "Rename folder" with the stem preselected. Saves pending edits under that path first, renames, reloads the parent, then remaps every tile, recent entry and the last folder under the old path.
- **Delete**: confirm "Trash file" / "Trash folder": "Move "<name>" (and everything inside it) to .trash? Toggle hidden files to see the trash and drag things back out." with "Trash". Inside `.trash`: "Delete permanently" … "for good? It is already in .trash, so this cannot be undone." with "Delete". Then close tiles and forget recents under that path.
- **Duplicate**: copies beside the original as "<stem> 2.<ext>", "<stem> 3.<ext>" … (a trailing " <number>" on the stem is stripped first, so duplicating "notes 2" gives "notes 3"). Folders are copied recursively. A file's tags are copied too. Triggered from the context menu, or by Ctrl+C over a row (which flashes it) then Ctrl+V. Text editing wins: a focused field with a selection keeps its Ctrl+C, and a focused field keeps Ctrl+V.
- **Drag to move**: drag a file or folder onto a folder, onto a file (meaning that file's folder), or onto empty tree space (the root). Invalid targets (the current parent, the item itself, its own subfolder) show a "no drop" cursor. The target folder is outlined in accent. On drop: save pending edits under the path, move, reload both folders, remap tiles and recents.
- **Context menu** (right-click): on a file, a heading with its name, then Open, Open in new window, Duplicate, and a divider. Then for the target folder (a folder row, a file's parent, or the root on empty space): "in <folder>", **Edit all files**, **New file**, **New folder**.

### 7.7 Foot

A 30px strip with two buttons filling it edge to edge: **new .md file** and **new folder**, both in the root.

### 7.8 Index and filename search

- **Search overlay** (Ctrl+K): a centred 620px box 12% down the window, over a 55% dark backdrop. Input "Find file by name…"; the query is sent 140 ms after typing stops. Each result shows the name in white and the folder, dim, ellipsised from the left. ↑/↓ move, Enter opens, a click opens, a backdrop click or Escape closes. The hint line reads "searching…", "<n> matches", "<n> files indexed · refreshing" or "building index…", then " · ↑↓ to move · Enter to open · Esc to close".
- **Ranking** (server): name starts with the query = 0; name contains it = 1; otherwise, only if the query contains "/", the full path contains it = 2. Sort by score, then newest modified first. At most 200 results.
- **Cold index**: until the first scan of the current home folder finishes, search falls back to a live walk (depth 8, first 200 name matches).

### 7.9 Index (server)

- Walks the home folder on boot and every `SCAN_MS` (default 5 minutes), to depth 12. It skips dot-names and these folders: `.trash`, `node_modules`, `.git`, `.cache`, `.venv`, `venv`, `__pycache__`, `dist`, `build`, `.next`, `target`, `.idea`. It keeps text files only, up to `MAX_INDEX` (default 250,000; then it is marked truncated).
- Each record: `name`, `path`, `dir`, `mtime`.
- Only one scan runs at a time. A home-folder change during a scan discards that scan's result.
- Every create, save, rename, move, duplicate and delete patches the index at once; deleting or renaming a folder drops everything under it, and renaming or moving a folder triggers a rescan.
- After each scan, front-matter tags are imported from notes not seen before (16 in parallel; 7.11).
- The client polls the index status every 2 s while scanning or not ready, otherwise every 30 s.

### 7.10 Home folder

- The **picker** dialog: "Set home folder", the message "The explorer, search index and every file operation are confined to this folder. It is remembered across reloads and restarts.", a path input (Enter browses to it), links "home" and "↑ <parent>", "<n> folders", then a list of subfolders (click to browse in). Buttons: Cancel, and "Use <name>".
- Browsing uses an endpoint that lists folders only, anywhere on disk, because the picker must reach outside the current home folder.
- **Changing** it: tiles whose path is outside the new folder are listed in a confirm ("<n> open files sit outside that folder and will be closed (saving first). Continue?"). They are closed first, a short pause lets their unmount saves land under the old root, then the server switches, saves the choice, clears and rescans the index, and the rail reloads.
- On boot the home folder is the first usable folder of: the saved config, the `WRITER_ROOT` variable, the OS home.

### 7.11 File tags (server)

- Tags are normalised: trimmed, surrounding quotes and a leading `#` removed, runs of whitespace turned into `-`, lower-cased; empties dropped; duplicates removed, order kept.
- Keyed by absolute path. Setting a file's tags replaces them in one transaction and marks the file as seen.
- Rename, move and trash re-key the file's (or the folder's whole subtree's) tags. Permanent delete drops them. The files themselves are never touched.
- **Front-matter import**: the first 2 KB of an unseen markdown or text note are read. If they start with a `---` front-matter block containing `tags:`, either the inline form (`tags: [a, b]` or `tags: a, b`) or the YAML list form (indented `- a` lines) is imported; otherwise the file is just marked seen. Unreadable files are retried on the next scan. Opening a tile also asks for its tags, which imports first if unseen.
- `GET /api/tags` returns only files under the current home folder, with counts computed from them.

---

## 8. Recent files

Recents are kept in browser storage: the last 60 opened files, newest first, each `{path, at}`. Renames and moves remap them; deletes remove them.

### 8.1 Recent rail

- Head: history icon, "RECENT", **clear list** (bin), **hide** (×).
- A filter, "filter recent…": every word must appear in the path; Escape clears it.
- Rows: a file icon, the name, and under it a fixed 6ch time column ("now", "5m", "3h", "2d", or a short date after 30 days) and the folder's base name. Open files have the accent left border. Hover shows × ("Remove from recents").
- Empty: "Files you open show up here." / "No recent files match."

### 8.2 Recent bar

A strip of the 8 most recent files under the top bar, newest on the left, in fixed 240px columns (the same column width as the minimized bar, so they line up). Each chip: the number 1–8 (accent bold; tooltip adds "Ctrl+<n>" when the shortcut is on), the name, the unsaved dot, and with **times on the recent bar** on, the age ("5m", "3h", "2d", minimum 1m, refreshed every 30 s). The chip in front has a 2px accent underline; open files are brighter. Even chips are slightly lighter.

### 8.3 Minimized bar

The same 240px columns along the bottom. Each chip: the tile number (accent bold), a folder icon for folder tiles, the name, the unsaved dot (for folder tiles: any file inside unsaved), and a × that floats over the name's right end on hover. Click restores. With the **focus trail** setting on, chips (and tree rows) of the last 5 tiles focused before the current one get a green wash that fades with age: 22%, 17%, 12%, 8%, 4.5% accent.

---

## 9. Entries

### 9.1 Purpose

Small ideas that do not deserve a file. They are independent of the file tree and of the home folder, so changing the home folder leaves them alone.

### 9.2 Entries rail

- **Head**: inbox icon, "ENTRIES", the count shown, "<n> hidden" (only when some are hidden; toggles showing them, accent when on; remembered), a **?** that shows the input hints, and **hide** (×).
- **List**: oldest at the top, numbered, so the newest sits right above the composer. It opens scrolled to the bottom and scrolls back to the bottom after each new entry. The rail loads the most recent 300. Odd rows are slightly tinted; hover tints a row. Empty: "Thoughts you jot down here are kept in a database, not a file."
- **Entry row**:
  - the number in a 2ch column;
  - the **title** input (bold, borderless until hover), shown only when the entry has a title or one is being added. Blur saves it; Enter moves to the text; Escape reverts;
  - the **text**: an auto-growing textarea, borderless until hover, dark-green border on focus. If the text contains boxes and the entry is not being edited, it shows as a **box view** instead: each line on its own, each box a real checkbox; a line whose boxes are all ticked is struck through and muted. Clicking anywhere but a box (or Enter on it) switches to the textarea with the caret at the end. Ticking a box saves at once;
  - **images**: thumbnails at most 120×72, each opening full size in a new tab, with a hover × to remove;
  - **tags**, indented 14px under the text: green chips with ×, and an autocomplete input ("tag…" or "add…"); with no tags the line shrinks;
  - **meta line**: the age ("just now", "5m ago", "3h ago", "2d ago", a date after 30 days), "unsaved" in amber while dirty, and on hover "+ title", "fade"/"unfade", "hide"/"unhide", and × (delete).
- **Autosave**: 700 ms after the last keystroke, and on blur. A failed save marks the row dirty again and shows a toast. A dirty row has a 2px amber left border.
- **Fade** dims a row to 45%, back to full strength while hovered or focused. **Hide** takes it out of the rail; shown with "<n> hidden", a hidden row is at 40%, italic, with a left bar. Neither changes `updated` or the text, and the search page still sees every entry. Once set, the "unfade"/"unhide" button stays visible at 70%.
- **Delete** removes the row at once (optimistic), with no confirmation; a failure puts the list back and shows a toast.
- **Drop images**: dropping image files on an entry attaches them to it (dashed accent outline while hovering); dropping anywhere else in the rail adds them to the composer.
- Changes made elsewhere (the search page, other code paths) arrive through an in-page event bus and patch the list; applying them is idempotent.

### 9.3 Composer

Pinned to the bottom, edge to edge, in this order:
- a **drag grip** on its top edge (a small rounded handle; drag up to make the thought box taller, between 48px and 70% of the window; double-click to reset; the height is remembered);
- a **title** input (bold): "title (optional) — two spaces, Shift+Enter twice or Ctrl+Enter sends the line up". Enter moves to the thought;
- the **thought** textarea, three lines, growing to 40% of the window: "a thought — Enter saves, two spaces make the first line the title, .tag adds a tag";
- pending **image** thumbnails, each with ×;
- the **tags** line, doubling as the rail's 30px footer: "tags, comma separated — ;; jumps here", with autocomplete.

Placeholders are invisible until the rail's **?** is on or the top bar's hints button is hovered. Then they show in muted grey and the inputs get a faint green outline.

**Keys and shortcuts in the thought box (Must):**
- **Enter** saves the entry with the title, text, tags (split on commas and spaces) and pending images. **Shift+Enter** adds a line.
- **Two spaces** typed at the end of the still-unbroken first line (with something before them, and no title yet) lift that line into the title; any text after the caret stays in the box.
- **Backspace** in an empty thought while a title exists brings the title back down into the box.
- **Shift+Enter twice**, with nothing typed between, lifts the line into the title instead of leaving a blank line. It only applies while the thought is that single line (the first press's break sits at its end). Modifier keys alone do not break the run.
- **Ctrl/Cmd+Enter** lifts the first line into the title at any time. If a title already exists, focus and select it instead, so nothing is overwritten.
- Typing **`;;`** removes the two semicolons and moves the keyboard to the tags line.
- **`.tag`**: see 9.5. The chosen tag is appended to the tags line (if not already there).
- **Escape** leaves the box.
- In the tags line, Enter saves the entry; Escape clears the line and returns to the thought.

**Saving:** the composer clears and refocuses at once. If the server refuses, everything is put back (text, title, tags, images) and a toast shows. Images are uploaded one by one after the entry exists, the row updating after each. An entry may be images only (the request says so) or title only.

**Draft safety (Must):** the title, text and tags line are mirrored to browser storage on every keystroke and restored on load, so a reload or closed tab does not lose an unsent thought. The key is removed when everything is empty. Pending images cannot be stored and are not.

Ctrl+Shift+N reveals the rail if hidden and focuses the thought box. The request is parked until the rail mounts.

The same shortcuts apply in an older entry's text: Ctrl/Cmd+Enter and Shift+Enter twice lift its first line into the title, unless it already has one (then the title is focused). `.tag` adds the tag to that entry at once.

### 9.4 Tag autocomplete

- Suggestions come from entry tags plus file tags, uses summed, minus tags already on the entry. Prefix matches first, then most used, then by name; at most 8.
- In a tag input, the token is what follows the last comma or space. The list opens on focus and typing.
- **↑/↓** move the highlight (wrapping through "nothing highlighted"). **Tab**, or **→** at the end of the input, takes the highlighted one (or the top one). **Enter** takes a suggestion only once one is highlighted, so a new tag that happens to prefix an old one can still be typed and entered. **Escape** closes the list.
- Each row shows the tag with the typed part plain and the rest bold, and at the right its use count, or "Tab" on the row Tab would take.
- The list is fixed to the viewport (so a scrolling rail cannot clip it), 22px rows, at least 140px wide, and opens upward when there is no room below. Picking uses mouse-down so the input does not blur first.

### 9.5 Dot tags

- In an entry's text or the composer, a `.` at the start of a word (after the start of text, whitespace, an opening bracket or quote, or a dash) followed by letters, digits, `_`, `/` or `-` opens the tag list, filtered by what follows the dot. A bare `.` offers the most-used tags. A dot inside a word (a file name, a decimal) is ignored.
- Only existing tags are offered; the tags line is where new ones are made.
- Keys as in 9.4, except Enter is left alone unless a row is highlighted, so Enter still saves. Escape closes until the caret moves.
- Picking removes the `.word` from the text, and the space before it if the word stood alone, and places the caret where the word was.

### 9.6 Entry search page

Opened by the top-bar button, Ctrl+Shift+F or `#entries`. It covers the main area.

- **Head**: icon, "FIND ENTRIES" in accent, a query input ("search titles and text — every word must match"), and close (Escape). Escape in the query first clears it; Escape in another field is left alone.
- **Filters**:
  - **Checkbox**: Unchecked (at least one unticked box), Checked (at least one ticked box), No checkbox. Any selected state matches.
  - **Tags**: every entry tag with its count, most used first. All selected tags must be present.
  - **Status**: "<n> of <total> entries", a toggle "newest first" / "oldest first", and "clear filters" when filtering.
- **Results**: every entry (the page loads up to 100,000), numbered, zebra-striped, at most 900px wide. Each shows the title (bold), the text as a box view with query words highlighted (`#4a4020` fill, `#ffe9a8` text), images, and a meta line: full date and time, "<checked>/<total> done" (amber, or green when all done), the tags as chips (click to toggle that filter), and "show in rail".
- Ticking a box saves at once; the rail follows through the event bus.
- **Show in rail** closes the page, shows the entries rail, turns on hidden entries if that entry is hidden, scrolls the entry to the middle and flashes it (1.6 s). If the entry is older than the 300 the rail loaded: toast "That entry is older than the rail shows."

---

## 10. Ask Claude

### 10.1 What it does

A right rail with a command box. The user types a plain-English edit, such as "add milk to the shopping list" or "write a note called Trip ideas: Lisbon, Porto". Claude only **plans**: it answers with a JSON list of actions. The server checks and applies them inside the home folder, records everything in an audit log, and can undo.

### 10.2 Rail layout

- **Head**: bot icon, "ASK CLAUDE", a 7px status dot (accent with a slow "breathing" glow when the socket is up, dim when down; no animation under reduced motion), the **?** hints toggle, and **hide**.
- **Recent targets**: the last 5 distinct files Claude wrote to (newest first, ignoring undone commands), as small numbered rounded tiles. The one in front is highlighted. Click opens.
- **Log**: oldest at the top, numbered, the newest right above the input, kept scrolled to the bottom. Each entry:
  - the command (italic, 2px smaller);
  - Claude's one-sentence summary (muted);
  - Claude's clarifying question, if any (amber);
  - an error, if any (red);
  - one line per change: "Appended to" / "Prepended to" / "Created" / "Changed text in" (or "Created" when an append or prepend made a new file), the file as an underlined accent link (opens it), the replaced text struck through on a dark-red block, and the added text on a dark-green block (max 160px, scrolling). A failed action shows "<op> <path>: <reason>" in red;
  - a meta line: the time in the configured date format (11.1), the status ("done" accent, "partly done" amber, "failed" red, "needs more" amber, "no change", "working…"), or "undone <time>"; **retry** on a failed entry (runs the same command again as a new entry, leaving the input alone); **undo** when any change is undoable and the entry is not undone.
  - Undone entries are at 55% opacity. Even rows are slightly darker.
  - Empty: "Commands you run, and exactly what each one changed, are kept here."
- While a command runs, a pending entry shows the command and "Claude is working…" in amber.
- **Target line**: "in current file <name>" when a file is in front, otherwise "in previous file <name>" (the last file written by a non-undone command). This tells the user where a command that names no file will go.
- **Composer**: a drag grip (as in 9.3), a three-line textarea (disabled while running), and a footer with "Enter runs · Shift+Enter new line" and a full-height **Run** button (send icon) flush right. Enter runs; Shift+Enter adds a line; Escape leaves. On failure the command is put back in the box and a toast shows.
- **Undo** asks the browser's confirm: "Undo "<command>"? Files go back to how they were before it."
- After a command or undo, every changed path is announced: the files rail refreshes, and open tiles on those paths reload unless they have unsaved edits.

### 10.3 Server flow (Must)

1. Refuse with 409 "Claude is still working on the last command" if one is running. Only one runs at a time.
2. Build the prompt:
   - every indexed file under the home folder, ranked against the command: lower-case words of the command, minus a stop-word list (articles, pronouns and common verbs such as add, write, put, append, note, list, file, new), with a trailing "s" or "es" stripped. Each matching path token scores 3; each command word longer than 3 letters that appears anywhere in the relative path scores 1; the focused file scores 2 more. Sort by score, then newest;
   - the best 600 relative paths, sorted alphabetically (noting "best 600 matches of N" when cut);
   - "peeks" of up to 6 files: the file the previous successful, non-undone command (in this home folder) wrote to, first, then the best positive-scoring files. Each peek shows the line count, the first 3 lines, an ellipsis and the last 25 lines;
   - the home folder path, the current local time as `YYYY-MM-DD HH:MM`, the focused file and the previous file (relative);
   - the command, JSON-quoted;
   - the reply shape and the rules (10.4).
3. Ensure the Claude socket is up: probe the port (500 ms). If down, start its `ensure_server.py` with python3 from the configured socket folder (detached, waiting up to 20 s), then probe again (1 s). If it is still down, fail with a message saying how to start it.
4. Open a WebSocket and send `{prompt, sessionId: new UUID, resume: false, model}`. Model default "sonnet" (configurable). Collect text from `assistant` frames. A `result` frame ends the job (an error if `is_error`). An `error` frame ends it with a readable reason (when the CLI was not found: "the `claude` CLI was not found — it may have been mid-update; try again"; otherwise the last two lines of stderr, the exit code or the signal). A 5-minute timeout, a socket error or an early close also end it.
5. Parse the plan: strip a code fence if present, take the text from the first `{` to the last `}`, parse JSON. Missing `actions` becomes an empty list. Not JSON → fail with "Claude did not return JSON: <first 200 chars>".
6. Apply each action in order. Each failure is recorded on that change and the rest continue.
7. Status: no actions → "question" (if a question was given) or "nothing"; all failed → "failed"; some failed → "partial"; else "done". Any thrown error → "failed" with the error.
8. Record the duration, write the audit entry, and return it without the before/after bodies.

### 10.4 Prompt rules and actions

Claude is told it is the command line of a personal markdown notes app and must not use tools. It must reply with exactly one JSON object and no prose:

```
{ summary: string,    // one past-tense sentence naming the file
  actions: [ ... ],
  question: string | null }
```

Actions (paths relative to the home folder):
- `{op: "append", path, text}`: add at the end; creates the file if missing.
- `{op: "prepend", path, text}`: add at the top, after any front matter.
- `{op: "create", path, text}`: new file; fails if it exists.
- `{op: "replace", path, find, text}`: change one exact passage.

Rules given to Claude:
- "Add to the X list / X note / X": fuzzy-match an existing file by name; if none plausibly matches, create a readable `<Name>.md` at the top level (unless a folder is named), starting with a `# Title` line.
- Appended list items get a timestamp in the file's existing style; with no style yet, `- <YYYY-MM-DD HH:MM> — <item>`. Keep the user's wording; fix only obvious typos in names.
- "Write X" / "write a note called X" creates that file, or appends if it exists.
- Appended text starts on its own line; do not repeat an existing heading.
- Never delete files or remove content unless the command explicitly asks to change specific text (then use replace).
- If no file is named, use the focused file; if none, the file the previous command wrote to; say which in the summary. Ask only when there is neither.
- If too ambiguous, return no actions and a short clarifying question.

**Applying (server):**
- A path without an extension gets `.md`. Every path goes through the home-folder guard (13.5).
- Append: a missing file becomes the text plus a trailing newline. An existing file gets a newline if it lacks one, then the text with leading blank lines trimmed, ending in a newline.
- Prepend: splits off front matter (only when the file starts with `---` and a newline), puts the text (ending in exactly one newline) after it.
- Create: refuses if the file exists.
- Replace: the file must exist, `find` must be non-empty and occur exactly once ("not found" / "occurs more than once" otherwise).
- Folders are created as needed; the index is patched.
- Each change records: `op`, `path` (absolute), `rel`, `created` (the file did not exist), `text` (the added text, trimmed, or the replacement), `find` (replace only), `before` (the old content, or null for a new file) and `after`. A body over 2 MB is not kept, which makes that change not undoable.

### 10.5 Undo (Must)

- Refuse with 404 for an unknown id and 409 if already undone.
- First check every successful change, newest first: both bodies must have been kept ("<file> was too large to keep an undo copy") and the file must still hold exactly what Claude wrote ("<file> changed after Claude edited it — undo it by hand"). Any failure → 409, nothing changed.
- Then restore newest first: a file Claude created is deleted; others get their before-text back. Patch the index.
- Mark the entry `undoneAt` and rewrite the log.

### 10.6 History

`GET /api/claude/history` returns the newest 200 entries, newest first, without bodies; each change carries `undoable: boolean`.

---

## 11. Settings panel

A 340px dropdown under the gear, right-aligned, at most the window height minus 60px, scrolling. Closed by Escape (which first clears the filter if it has focus and text) or a mouse-down outside. Head: gear icon, "Settings", a **filter** toggle (shows "filter settings…"; every word must appear in the group title or row label; "No settings match."), and close.

Rows are grouped under small uppercase headings, separated by rules. Each toggle row is a checkbox, an icon and a full-sentence label. Rows without a checkbox are indented to line up.

### 11.1 Groups and rows

| Group | Row | Default |
|---|---|---|
| Text | Font size: slider 8–20px | 13px |
| Text | Font (also used by the preview): buttons drawn in their own face: Mono, Inter, Press Start 2P, Cal Sans, BIZ UDPMincho | Inter |
| Text | Smoothing: Normal / Smooth | Normal |
| Editor | Scroll to the cursor while typing | off |
| Editor | Show line numbers | on |
| Editor | Rich text (pasted YouTube links) | off |
| Editor | Dim other editors (70% opacity) | on |
| Editor | Hide panel icons until hover (quiet icons) | off |
| Editor | Visible editors: 1 / 2 / 4 / All | All |
| Files list | Number the files list | on |
| Files list | Line counts in the files list | on |
| Files list | Fixed-width files list (long names are cut, not widening the rail) | on |
| Files list | Focus trail | off |
| Layout | Thick scrollbars | on |
| Layout | Minimized bar | on |
| Layout | Side strip | on |
| Layout | Upright side-strip labels | off |
| Layout | Labels for new users | off |
| Layout | Label every area | off |
| Layout | Space beside the rails (5px) | off |
| Recent files | Show the recent-files rail | on |
| Recent files | Recent bar | on |
| Recent files | Times on the recent bar | off |
| Recent files | Ctrl+1…8 opens the 1st…8th most recent file | on |
| Entries | Show the entries rail | on |
| Ask Claude | Date format: a text box with a live preview | `mm/dd/yyyy hh:mm` |
| Read aloud | Speed: slider 0.5–2.5 in 0.1 steps | 1.0x |
| Read aloud | Voice: picker, then the speech server status | server default |

Notes:
- Press Start 2P is drawn 6px under the set size, because it is very wide. Its tooltip says what it is drawn at.
- Font size and family are CSS variables on the root element. Every font size in the app uses the one variable, so the whole UI scales together. A change fires an app event so line gutters re-measure.
- Smooth turns on grayscale antialiasing and geometric-precision text rendering.
- The **date format** is a tiny pattern language: `yyyy`, `yy`, `mm`/`m` (month, or minutes when next to a colon), `dd`/`d`, `ddd` (short weekday), `hh`/`h` (24-hour, or 12-hour if `am`/`pm` appears), `ss`, `am`/`pm`. Anything else is copied as is.
- The speech server status reads "Checking the speech server…", "Speech server up at <url>", or "Speech server is down. Start it with:" and the configured start command in a selectable code block (amber).
- Sliders have no native track: a flat 6px bar filled with accent up to the thumb, and a 14px accent round thumb.

### 11.2 Area labels and new-user labels

- **Label every area** draws, over everything, a dashed outline and a small tag ("A<n> <name>") on each part of the app, so it can be referred to precisely ("make A33 smaller"). Numbers are fixed per area and never renumber. Repeated areas (tiles) get a letter suffix (A41a, A41b). Tags of small controls sit just below them. Overlapping tags are nudged down. Positions refresh every 400 ms, on resize and on scroll. Groups are colour-coded: top bar yellow `#f0c94c`, files blue `#6cc6f0`, editors green `#6cf06c`, entries orange `#f09a6c`, Claude purple `#c99cf0`, recent pink `#f06ca8`. Tag text is 10.5px bold monospace in black.
- Area numbers: top bar 1–17 and 20 (recent bar); files rail 30–37; editors 40–47 (grid, tile, head, tags, text, contents, foot, minimized bar); entries 50–52 and 55 (search page); Claude 60–64; recent rail 70–72; side strip 80.
- **Labels for new users** adds plain captions in the layout itself (not floating), on: the home folder button, recent bar, files rail, tree, editor tile, minimized bar, entries rail and Ask Claude rail. Each has the same A-number, a name and one sentence (dark yellow strip, `#1a1708` fill, `#d8c98a` text).

### 11.3 Where settings live

All preferences are in browser storage. The settings object is one JSON value under one key; everything else uses separate keys (14.2). All storage access must be wrapped, so blocked or full storage only loses preferences.

---

## 12. Read aloud and other features

### 12.1 Speakable text

Before speaking: drop front matter, fenced code, images; keep inline code's text and link text; read a heading as a sentence (add a full stop if it lacks end punctuation); drop list and task markers, quote markers, horizontal rules, table pipes, bold, italic and strike markers, and HTML tags.

Sentences: collapse whitespace, then split after `.`, `!`, `?` or `…` (optionally followed by a closing quote or bracket) followed by whitespace.

### 12.2 Playback (Must)

- One queue for the whole page with an **owner** (the tile path), so a tile knows whether it is the one reading.
- Each sentence is one request, `GET /api/speak?text=&voice=`. The server renders at speed 1; the browser applies the speed through `playbackRate` with pitch preserved, so one cached clip serves every speed.
- The next sentence is preloaded while the current one plays.
- A token invalidates stale callbacks when playback is stopped or restarted.
- Changing the voice mid-sentence rereads the current sentence in the new voice. Changing the speed restarts the current sentence at the new speed.
- Errors: an audio error → "No speech server. Is it running on port <port>?"; a blocked autoplay → "The browser blocked sound. Click the page once, then press Play again." Both stop playback.
- **Voice picker**: grouped by engine. It shows "loading voices…" and "no speech server" states, and retries on focus when the list was empty. A failed list load is not cached, so a server started later is picked up. If the saved voice is unknown and the server names a default, switch to it.
- **Speed stepper** (tile footer): "−", the value ("1.2x"; click for 1x, wheel to nudge), "+"; limits 0.5 and 2.5.
- Voice and speed are remembered.

### 12.3 Dialogs

In-app replacements for prompt and confirm, returning promises.
- A text dialog: title, optional message, label (uppercase small), input, hint (or a red error), Cancel and a primary button. Enter confirms; Escape or a backdrop click cancels. An empty value shows "Enter a name"; a validator can refuse with a message. With `selectStem`, the name before the last dot is preselected.
- A confirm dialog: title, message, Cancel and a danger-primary button (default "Delete"). Enter confirms and Escape cancels, from anywhere.
- **Anchoring**: a dialog opened within 1 s of a mouse click opens beside the pointer (offset 4px, clamped 8px inside the window). A keyboard-opened dialog is centred 12% from the top. It stays hidden for the first frame while it is measured.

### 12.4 Folder editor

A tile like any other (shares the grid, the cap, minimizing, the minimized bar with a folder icon, and closing).

**Head**: number, a folder icon (accent), the folder name as a button (opens it in the file manager), the parent path (dim), then "<n> unsaved" (amber) or "saved", **save all** (disabled when none), **collapse every file**, **expand every file**, **reload all** (keeps unsaved edits), **open in its own window**, **new file** (green, never hidden), minimize, close.

**Bar** (33px): a filter ("filter by name…", matching the path relative to the folder), "<shown>/<total> files" (with " · capped at 300"), the **height** button (200 / 320 / 480px, cycling), **min/max** (whether the number is a floor or a ceiling), **fit**, **sub** (include subfolders), and hidden files. All remembered app-wide.

**Loading**: lists the folder (and with **sub**, subfolders to depth 4, skipping `.trash` and `node_modules`) through the same list endpoint, at most 300 files. A plain reload keeps the blocks that are still there mounted, so their scroll and collapse state survive. A different folder starts empty.

**File block**:
- Head: the number (3ch, dim), a collapse chevron, a file icon, the name (white semi-bold; click saves then opens the file as a normal tile, or in a solo folder window opens it in its own window), the subfolder path when **sub** is on, the unsaved dot, "<n> words", the status ("saved", "unsaved", "saving…", "error"), **save now** (Ctrl+S), **reload** (refused with a toast while it has unsaved edits that differ from disk), and **open in its own window**.
- The textarea, vertically resizable. **Heights:**
  - **min** (default): starts at the number and grows with the text, up to 80% of the window;
  - **max**: grows with the text up to the number, then scrolls inside;
  - **fit**: exactly as tall as the text; only the list scrolls (the height button is disabled).
  - Nothing is ever shorter than 48px. Measuring sets the height to auto first, so the inner scroll is saved and put back around it.
- Saves 900 ms after the last keystroke, on blur, on Ctrl+S, on "save all" and on unmount. Even blocks have slightly lighter heads and textareas (zebra). The focused block has a dark-green border.
- Same editing keys as a file tile (5.9). No line-number gutter.
- Collapsed blocks show only their head.

**Memory per folder** (the last 40 folders, oldest dropped first): which blocks are collapsed; the list's scroll; each block's inner scroll. The list scroll is re-applied at 0, 120, 300, 600 and 1000 ms after the files appear (they grow as they load), until the user scrolls or clicks, which wins.

**New file**: the green + or Ctrl+N inside the tile (which must not also trigger the app-wide Ctrl+N) asks for a name as in 7.6, creates it, reloads, and puts the caret at the end of the new block.

**Draft block**: a dashed area under the last file, "+ new file", placeholder "Type here to start another file in this folder…". Typing, then pausing 900 ms, creates a file named from the first non-empty line: heading marks removed, lower-cased, non-alphanumerics turned into `-`, trimmed, at most 60 characters, `.md` added (`# Pitch ideas` → `pitch-ideas.md`). A clash adds `-2`, `-3` … (up to 40 tries); an empty slug gives `note-<YYYY-MM-DD>.md`. The head then shows the file's name and "created". Further typing keeps saving to that file. Leaving the area saves, clears it and hands the file over to a block of its own, focused at its end. Ctrl+S leaves it.

**Narrow tiles**: under 560px hide word counts; under 520px hide the file count and the secondary head buttons (they stay in the right-click menu); under 460px hide block status and subfolder paths; under 380px hide the height buttons.

**Right-click** (not on a textarea or input): the heading, Save all (<n>), Reload all from disk, Collapse every file, Expand every file, Minimum/Maximum height · <n>px, Treat it as a maximum, True height (fit to the text), Include subfolders, Show hidden files, New file here, Open folder, Open in new window, Minimize, Close.

### 12.5 Rich-text oEmbed lookup

`GET /api/oembed?id=<11-char id>` checks the id first (so it is not an open fetcher), then calls YouTube's public oEmbed endpoint (5 s timeout) and caches `{id, title, author, thumbnail}` in memory. YouTube 404 or 401 → 404; other failures → 502.

### 12.6 Claude-in-Browser jump (machine convention)

Ctrl+click (Cmd+click; also the macOS Ctrl+click context menu) on the brand cancels the whole gesture in the capture phase, so no other handler or browser default sees it. It then jumps to this project's tile in the "Claude in Browser" tool:
1. `POST /api/cib/focus`. The server reads a launcher token from the user's config folder and asks the local launcher service (default port 16012) to focus the tile for this project's directory, with a 20 s timeout.
2. If that fails, the page posts directly to the tool's host (`localhost:3131/goto?dir=…`, no-cors).
At most one jump per 500 ms. The brand's tooltip gains "Ctrl+click: edit this app in Claude in Browser". Plain clicks are untouched. This is optional machine integration, not a core feature.

---

## 13. Data model, persistence and API

### 13.1 Files on disk

| Path (app root) | Contents |
|---|---|
| `.textwriter.json` | `{root: string}`: the chosen home folder. Pretty-printed. Ignored by git. |
| `tags.db` | File tags (13.2). |
| `entries.db` | Entries, their tags and images (13.3). |
| `claude-audit.jsonl` | One JSON audit entry per line (13.4). |
| `public/` | The built client. |
| `startup-ui.log` | Server output when started by the launcher. |

All of these except the launcher files are git-ignored. Notes live in the home folder, outside the app.

### 13.2 Tag database

```
tags (path TEXT NOT NULL, tag TEXT NOT NULL, PRIMARY KEY (path, tag))
  index on tag
seen (path TEXT PRIMARY KEY)    -- notes whose front matter was already imported
```

`path` is absolute. Order of a file's tags is insertion order (row id). Moving uses an escaped LIKE prefix match on `<path>/%` so a folder's subtree moves together. Moving or dropping clears the `seen` marks under the old path.

### 13.3 Entries database

```
entries (
  id       INTEGER PRIMARY KEY AUTOINCREMENT,
  text     TEXT    NOT NULL,
  created  INTEGER NOT NULL,              -- epoch ms
  updated  INTEGER NOT NULL,              -- epoch ms; title and text edits only
  title    TEXT    NOT NULL DEFAULT '',
  faded    INTEGER NOT NULL DEFAULT 0,
  hidden   INTEGER NOT NULL DEFAULT 0)
entry_tags (id INTEGER NOT NULL, tag TEXT NOT NULL, PRIMARY KEY (id, tag))
  index on tag
entry_images (
  img      INTEGER PRIMARY KEY AUTOINCREMENT,
  id       INTEGER NOT NULL,              -- the entry
  mime     TEXT    NOT NULL,
  data     BLOB    NOT NULL,
  created  INTEGER NOT NULL)
  index on id
```

- `title`, `faded` and `hidden` were added later. On open, missing columns are added, so older databases upgrade in place.
- Entry tags use the same normalisation as file tags (7.11).
- Deleting an entry deletes its tags and images in one transaction.
- An entry as returned by the API: `id: number`, `title: string`, `text: string`, `faded: boolean`, `hidden: boolean`, `created: number`, `updated: number`, `tags: string[]`, `images: number[]` (image ids).
- Listing returns the most recent `limit` entries (by `created`, then `id`), in oldest-first order.

### 13.4 Audit log entry

One line per command in `claude-audit.jsonl`. New entries are appended; an update (undo) rewrites the whole file.

- `id: string`: UUID.
- `at: number`: epoch ms.
- `command: string`.
- `root: string`: the home folder at the time.
- `model: string`.
- `status: "running" | "done" | "partial" | "failed" | "question" | "nothing"`.
- `summary: string`, `question: string | null`, `error?: string`.
- `plan: Action[]`: the actions as Claude sent them.
- `changes: Change[]`: `{op, path, rel, created, text, find?, before?, after?}` or `{op, rel, error}`.
- `ms: number`: duration.
- `undoneAt?: number`.

The client never receives `before` or `after`.

### 13.5 Path guard (Must)

Every client-supplied path (except the folder browser) is expanded (`~` and `~/…`), resolved (relative paths against the home folder), and refused with 403 "path outside root: <path>" if it is not the home folder or inside it. Operations on a single file refuse the home folder itself (400 "path required" when empty).

### 13.6 HTTP API

All JSON unless noted. Errors are `{error}` with a 4xx or 5xx status; a missing file is 404.

**Home folder and index:**
- `GET /api/root` → `{root, home, sep, index}`.
- `POST /api/root {path}` → `{root, index}`. 404 "no such folder", 400 "not a folder". Saves the config and rescans.
- `GET /api/browse?dir=&hidden=1` → `{dir, parent | null, home, dirs: [{name, path}]}`. Folders only, anywhere on disk, natural sort.
- `GET /api/index` → `{count, lastScan, duration, scanning, truncated, ready}`.
- `POST /api/index/rescan` → `{ok, index}`.

**Files:**
- `GET /api/list?dir=&hidden=1` → `{dir, parent | null, entries: [{name, path, type: "dir" | "file", size, mtime, lines?}]}`. `lines` is null for files over 2 MB; counts are cached by path, size and mtime.
- `GET /api/stat?path=` → `{path, name, type: "file" | "dir" | "other", size, mtime}`.
- `GET /api/file?path=` → `{path, name, content, mtime}`. 400 "not a file".
- `POST /api/file {path, content}` → `{ok, path, mtime}`. Creates parent folders.
- `POST /api/create {dir, name, type: "file" | "dir", content?}` → `{ok, path, type}`. `.md` is added to a file name without an extension. 400 "invalid name" for an empty name, "/", "." or "..". 409 "already exists" for a file.
- `POST /api/rename {path, name}` → `{ok, path}`. Same folder, new name; moves tags.
- `POST /api/duplicate {path}` → `{ok, path, type}`.
- `POST /api/move {path, dir}` → `{ok, path, unchanged?}`. 400 "cannot move a folder into itself" / "target is not a folder"; 409 "\"<name>\" already exists there".
- `POST /api/delete {path}` → `{ok, trashed: <new path>}` or `{ok, permanent: true}`. A name clash in the trash gets " (<YYYY-MM-DDTHH-MM-SS>)" before the extension.
- `GET /api/search?q=&dir=` → `{results: [{name, path, dir, mtime}], total, source: "index" | "walk" | "none", index}`.
- `POST /api/open-dir {dir}` → `{ok}`. Opens the folder with the platform's file manager (`xdg-open`, `open` or `explorer`), detached.

**Tags:**
- `GET /api/tags` → `{files: {path: [tags]}, tags: {tag: count}, ready}`.
- `GET /api/tags?path=` → `{path, tags}` (imports front matter first if unseen).
- `POST /api/tags {path, tags: string[]}` → `{path, tags}` (normalised). 400 if `tags` is not an array.

**Entries** (stable: other local tools post here):
- `GET /api/entries?limit=` → `{entries: Entry[], tags: {tag: count}}`. Default 300, clamped to 1–100,000.
- `POST /api/entries {text, tags?, title?, withImages?}` → `{entry}`. 400 "text required" unless text, title or `withImages` is present. A minimal external call is `{text: "<thought>"}`.
- `POST /api/entries/update {id, title?, text?, tags?, faded?, hidden?}` → `{entry}`. Only the fields given change. 400 "id required" for a non-positive or non-integer id; 404 "no such entry".
- `POST /api/entries/:id/images` with raw image bytes and `Content-Type: image/*` (up to 32 MB) → `{entry}`.
- `GET /api/entries/images/:img` → the image bytes with its MIME type, cached as immutable for a year (ids are never reused).
- `POST /api/entries/images/delete {img}` → `{entry}`.
- `POST /api/entries/delete {id}` → `{ok}`.

**Speech:**
- `GET /api/tts` → `{up, url, start}` (`start` is the command that starts the speech server).
- `GET /api/voices` → `{defaultVoice, voices: [{id, engine}]}`. The list is cached 5 minutes; the default comes from the speech server's config.
- `GET /api/speak?text=&voice=` → audio (mp3), `Cache-Control: public, max-age=86400`, `X-TTS-Cache` passed through. Text is trimmed and cut at 800 characters. Errors: 503 when the server is down ("No speech server on <host>:<port>. Start it with: …"), 504 on timeout, 502 when it refuses.

**Claude:**
- `GET /api/claude/status` → `{up, busy, log}`.
- `GET /api/claude/history` → `{entries}`.
- `POST /api/claude/command {command, activePath?}` → the audit entry. `activePath` outside the home folder is ignored. 400 "command required".
- `POST /api/claude/undo {id}` → the updated audit entry.

**Other:**
- `GET /api/oembed?id=` (12.5).
- `POST /api/cib/focus` → `{success, …}` or 502 `{success: false, error}` (12.6).
- Static files from `public/`, then the SPA fallback for any non-API GET.

Request bodies (JSON) may be up to 32 MB.

---

## 14. Live updates and client storage

### 14.1 Live updates

There is no push channel between the server and the page, or between windows.
- **Index status**: polled (7.9).
- **Entries**: one in-page event bus. Every confirmed add, change or delete from the API layer is announced, and every view (the rail, the search page) patches its own list. "Show in rail" and "compose" requests are parked on the bus until the rail mounts.
- **Claude changes**: announced as an app event with the path; tiles reload and the files rail refreshes.
- **Tags**: a tile's tag change bumps a counter that makes the files rail re-read tags.
- **Files changed by other programs**: not detected. The user presses reload on a tile or refresh in the rail.
- **Other windows**: solo windows share browser storage but not live state; each reads files from disk when opened.

### 14.2 Browser storage keys

All keys start with `textwriter.`.

| Key | Meaning |
|---|---|
| `settings` | The settings object (11.1) as JSON. |
| `settings.lineNumbersOn` | One-time migration marker: line numbers became default-on. |
| `openFiles` | Open tiles (5.4). |
| `focusedPath` | Path of the tile in front. |
| `maxTiles` | Visible cap (0 = All). |
| `railWidth`, `entriesWidth` | Rail widths. |
| `recent` | The recent list. |
| `showRecent`, `showEntries`, `showClaude` | Rails shown. |
| `editDir` | Last folder edited. |
| `view` | edit, sections, split or preview. |
| `toc`, `tocPos` | Sections contents shown, side or top. |
| `tilePos` | Per-file scroll and caret (up to 200). |
| `showHidden`, `showTags`, `followActive` | Files rail toggles. |
| `expanded`, `treeScroll` | Open folders and tree scroll, per home folder. |
| `dirEditHidden`, `dirEditDeep`, `dirEditMin`, `dirEditHeightMode` | Folder editor toggles and height. |
| `dirEditClosed`, `dirEditScroll` | Per folder (last 40): collapsed blocks; list and block scroll. |
| `entryDraft` | The unsent entry (title, text, tags line). |
| `entriesShowHidden` | Show hidden entries. |
| `entryDraftH`, `claudeDraftH` | Dragged composer heights. |
| `tts.voice`, `tts.speed` | Read-aloud voice and speed. |

---

## 15. Visual design conventions

### 15.1 Principles

- **Dark, terminal-like and flat:** near-black panels, thin grey lines, one green accent. There is no light theme.
- **Square corners everywhere.** Form controls are forced square. The only exceptions are small: YouTube chips (6px), Claude's recent-target tiles (4px), checkbox thumbs and slider tracks.
- **Flush rows:** neighbours share one border line (segmented controls, tiles in the grid, chips in the recent and minimized bars).
- **One font size.** Every text size derives from one variable (default 13px), so the font-size setting scales the whole UI. Only the Claude command text (−2px), Claude's recent and target lines (−1px), side-strip captions (−2px) and area tags (fixed) differ.
- **Numbered lists everywhere:** tiles, tree rows, recent chips, minimized chips, sections, contents, entries, search results, folder-editor blocks, Claude commands. Numbers are tabular and usually accent bold or dim.
- **Zebra rows:** entries, entry search results, contents list, recent bar chips, folder-editor blocks, Claude log.
- **Thumb-only scrollbars:** transparent track, grey thumb at 45% opacity, 9px; 13px with **thick scrollbars** (default). Thin and auto scrollbars in Firefox.
- **Hidden until hover:** tree row actions, section actions, entry actions, minimized-chip ×, image ×; with quiet icons, tile head actions and rail head buttons too. They fade in over 160 ms.
- **Calm motion:** colour changes on hover 160 ms; overlays fade in 120 ms and boxes rise 6px in 160 ms; menus rise in 100 ms; flashes 1.4–1.6 s; the Claude dot breathes on a 5 s cycle.
- Tooltips on every icon button, written as a sentence that says what a click does and, for toggles, the current state.
- Line icons only, never emoji. The few glyphs left (▶ in rich links, ×, ↑↓ in hints) are text, not icons.

### 15.2 Type

- Default UI and editor font: Inter (embedded, variable weight 100–900), falling back to the system UI stack. Alternatives: the system monospace stack, Press Start 2P (6px smaller), Cal Sans, BIZ UDPMincho (serif fallback). Each embedded font ships with its licence.
- Inline code in the preview uses the system monospace.
- Editor and preview line height 1.65; entries 1.45; dialog messages 1.6.
- Rail titles, section labels, the contents head, settings section headings and dialog labels are uppercase with 0.06–0.08em letter spacing, in muted grey.
- File names in heads are semi-bold white; tile numbers bold accent.
- Preview headings: h1 1.6em with a line under, h2 1.3em with a softer line, h3 1.1em, all white.

### 15.3 Colour

| Role | Value |
|---|---|
| page background, inputs | `#0b0b0b` |
| tile body behind the editor, section cards, file blocks | `#000000` |
| editor and section column background | `#0b0b0b` |
| preview background | `#0d0d0d` |
| panels (top bar, heads, footers, menus, dialogs) | `#161616` |
| rails, bars | `#101010` |
| line | `#222222` |
| soft line, hover fill | `#1c1c1c` |
| control border | `#333333` (inputs, menus), `#444444` (tile buttons) |
| button fill | `#2a2a2a`, hover `#333333` |
| text | `#eeeeee`; editor text `#e6e6e6`; names `#dddddd`; preview text `#dddddd` |
| muted | `#888888` |
| dim | `#555555` |
| placeholder | `#3a3a3a` |
| gutter | text `#4a4a4a` on `#090909` |
| accent | `#6cf06c` |
| accent dim (active fill, tags, selection) | `#1f3a1f`, border `#2f5a2f`, text `#cdf0cd`, tag × `#7fb37f` |
| primary button | fill `#1f3a1f`, border `#2f5a2f`, text `#cdf0cd`; hover `#2a5a2a` |
| warn (unsaved, amber states) | `#f0c36c` |
| error text | `#f08c8c` (tile status), `#f07070` (Claude) |
| danger | fill `#3a1a1a`, hover `#4a2222` and `#5a2222`, text `#f0c0c0` |
| active tree row | accent at 30% (36% on hover) |
| open tree row | 2px accent left border, fill `#141a14` |
| focused tile | `#2f5a2f` lines top and bottom |
| search highlight | fill `#4a4020`, text `#ffe9a8` |
| Claude added text | `#121a12` fill, `#cfe8cf` text; replaced text `#1a1212`, `#e8cfcf`, struck through |
| overlay backdrop | black at 55% |
| shadows | menus 0 8px 24px black 60%; overlays and settings 0 10px 30px black 60%; tag list 0 6px 18px black 50% |

### 15.4 Components

- **Buttons:** 8×14px padding, `#2a2a2a` fill, `#333` border, square. Disabled at 45%.
- **Top-bar buttons:** bare (no fill or border), icon only, 30px wide, as tall as the path box (font size + 13px).
- **Tile head buttons:** 24px square-ish, `#2a2a2a` with `#444` border; segmented view control flush; active is accent-dim.
- **Folder-editor bar buttons:** 22px tall; block buttons 20px.
- **Section action buttons:** 20px, transparent until hovered.
- **Inputs:** 8×10px padding, `#0b0b0b`, `#333` border, accent border on focus.
- **Filter rows:** 32px, edge to edge, no border, magnifier icon 12px from the left, inset dark-green ring on focus.
- **Tag chips (tile and entry):** accent-dim fill, `#2f5a2f` border, `#cdf0cd` text, an × that turns red on hover.
- **Rail tag chips and filter chips:** `#1c1c1c` fill, `#2a2a2a` border, `#bbb` text; count dim; on = accent-dim.
- **Unsaved dot:** 6px amber circle with a fixed footprint; only its opacity changes, so rows never shift.
- **Context menu:** at least 160px (190px for tiles), 4px padding, `#161616` with a `#333` border; items 6×8px; hover accent-dim; separators 1px.
- **Overlay box:** 620px, max 92% of the window; dialogs 520px.
- **Settings panel:** 340px.
- **Checkbox (entries):** 11px square, `#555` border, accent-dim when checked with an accent tick drawn in CSS.
- **Composer grip:** an 11px tall hit strip on the top edge with a 24×3px rounded handle (`#555`, green on hover or drag) and a 1px line that turns green on hover.
- **Toast:** 4.5.

### 15.5 Layout metrics

- Heads (tile and rail) 30px; footers 30px; filter rows and tile tag rows 32–33px.
- Top bar padding 7×10px.
- Files rail 260px default (160–560); entries rail 320px (220–640); Ask Claude rail 360px; recent rail 220px; side strip 34px (52px upright).
- Recent bar and minimized bar columns 240px.
- Contents list 190px; top contents labels 125px.
- Tree indent 12px per level; row number column 26px.
- Folder-editor heights 200 / 320 / 480px; floor 48px; min mode caps growth at 80% of the window.
- Composer box at least 58px, at most 40% of the window; dragged 48px to 70%.
- Entry thumbnails 120×72 at most.

### 15.6 App mark

The favicon and brand mark is a "T": a horizontal bar and a vertical stem from its middle, in accent green (`#6cf06c`), with round caps and joins, on a transparent background (32-unit grid, bar from 5 to 27 at y 7, stem from y 7 to 27, stroke 4.5). In the top bar it is drawn at 26px with a heavier stroke.

---

## 16. Non-functional requirements

### 16.1 Local only, no auth

- The server binds to `127.0.0.1` on one port (the original uses 3141; pick an unused port and record it). No login; single user.
- No secrets in the app. Claude access goes through the local Claude CLI via the socket service; the Claude-in-Browser token is read from the user's config folder at request time and never sent to the page.
- Every file operation is confined to the home folder (13.5). Only the folder browser lists outside it, and it lists folder names only.
- External processes the server may start, all detached: python3 with the Claude socket's ensure script (it outlives the app), and the desktop file manager.
- The app never kills any process.
- The audit log keeps full before and after copies of files Claude changed (up to 2 MB each). Treat it as private data.

### 16.2 Launcher convention

The app root has:
- **`startup-ui.sh`**, an idempotent launcher that sources the machine's shared startup-ui helper library (overridable with `STARTUP_UI_LIB`) rather than re-implementing it:
  - no argument: start the server if it is not up, then open the browser;
  - `-f`: force a restart;
  - `--stop`;
  - `--status`: exit 0 if up, 1 if down;
  - `--port`: print the port;
  - `PORT=<n>`: another port;
  - `NO_OPEN=1`: headless.
  Its health check is `/`. Any HTTP answer counts as up; only a refused connection is down. The library only stops a process whose working directory is this project, and refuses to start when another project holds the port.
- **`start.sh`**: builds the client, stops only its own previous instance (by a pidfile, checked alive), starts the server in the foreground with `WRITER_ROOT` defaulting to the OS home, waits for `/api/root` to answer (up to 12 s), prints the URL, and opens a browser unless `NO_OPEN` is set. Because it stays in the foreground, the launcher runs it **detached** with `NO_OPEN=1` (the library opens the browser) and logs to `startup-ui.log`.
- **`startup-ui.notes.md`**: its first `PORT: <n>` line is machine-read by tooling (a dashboard shows the port and an up/down light from it). It also gives the URL, how to start, stop and check status, how it starts, and the gotchas above.

### 16.3 Configuration (environment)

| Variable | Purpose | Default |
|---|---|---|
| PORT | Server port | 3141 |
| WRITER_ROOT | Home folder for the first run only; afterwards the saved choice wins | the OS home |
| SCAN_MS | Index rebuild interval | 300000 (5 min) |
| MAX_INDEX | Cap on indexed files | 250000 |
| CLAUDE_SOCKET_HOST, CLAUDE_SOCKET_PORT | The Claude socket service | 127.0.0.1, 8787 |
| CLAUDE_SOCKET_DIR | Folder holding its `ensure_server.py` | a machine-specific path (see 18) |
| CLAUDE_CMD_MODEL | Model for Ask Claude | sonnet |
| TTS_HOST, TTS_PORT, TTS_URL | The speech server | 127.0.0.1, 4006 |
| TTS_TIMEOUT_MS | Per-sentence render limit | 30000 |
| SLICKRUN_PORT | The launcher service for the Claude-in-Browser jump | 16012 |
| STARTUP_UI_LIB | The shared launcher library | the machine default |

The dev server runs on 5175 and proxies `/api` to `PORT`.

### 16.4 Robustness

- Every editor saves on blur, on close and before rename or move; the page warns before leaving with unsaved text.
- Tile positions, open tiles, the entry draft and folder-editor state survive reloads.
- Old databases gain new columns on open.
- A file tile whose file vanished shows an error and does not crash; a remembered folder that vanished is forgotten.
- The index tolerates unreadable folders and files (skipped) and a home-folder change mid-scan.
- Claude: one command at a time; each action applies independently; undo checks every file before touching any.
- The speech and Claude status checks tolerate the services being down and say how to start them.
- Browser storage access is wrapped everywhere.
- Server warnings about SQLite being experimental are silenced; other warnings still print.

### 16.5 Performance

- Filename search answers from memory in about 20 ms on a 57,000-file home folder; the first index of that size takes about 9 s.
- The tree loads one folder at a time; line counts are cached by size and mtime and skipped over 2 MB.
- Line-number gutters render only near the viewport.
- Minimized tiles stay mounted but do no measuring.
- The entries rail loads 300 entries; the search page loads all.
- Images are served with immutable caching.
- Speech renders are cached by the speech server and the browser; the next sentence is preloaded.

---

## 17. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton, files and launcher.**
- Express on 127.0.0.1 serving a Vite-built React client; `start.sh`, `startup-ui.sh` and the notes file.
- Home folder with config persistence and the path guard; list, stat, read, write, create, rename, delete-to-trash.
- Files rail (lazy tree, filter, new, rename, delete) and one file tile with autosave.

Exit: notes in a chosen folder can be browsed, opened, edited and saved.

**M2. Tiles.**
- Multiple tiles, the near-square grid, the focus stack, the visible cap, minimizing and the minimized bar.
- Session restore, per-file scroll and caret memory, the tab title, Ctrl+S, the unload warning, close all.
- Edit, split and preview views; editing keys with native undo; the line-number gutter.

Exit: several notes open side by side and come back exactly as left after a reload.

**M3. Index and navigation.**
- The server index, search endpoint and Ctrl+K overlay; the path box with `edit`.
- Recent list, rail, bar and Ctrl+1…8; follow the open file; drag to move; duplicate; context menus; in-app dialogs.
- The home-folder picker.

**M4. Tags.** The tag database, front-matter import, the tile tags row, the rail tags section and `#tag` filtering.

**M5. Sections view.** Parsing, cards and titles, split by typing, merge keys, move, contents list in both positions.

**M6. Folder editor.** Blocks, heights, sub and hidden, save all, per-folder memory, the draft block, solo `?dir=` and `?file=` windows.

**M7. Entries.**
- The entries database and API (keep `POST /api/entries` minimal for outside callers).
- The rail, composer shortcuts, draft safety, autocomplete and dot tags, boxes, fade and hide, images.
- The search page and the event bus.

**M8. Ask Claude.** The socket client with auto-start, prompt and ranking, plan parsing, applying, the audit log, undo, the rail.

**M9. Read aloud.** The speech proxy, speakable text, the queue with preload, the voice and speed controls.

**M10. Polish.** The settings panel and all its options, fonts, quiet icons, focus trail, side strip, area and new-user labels, rich paste and oEmbed, the Claude-in-Browser jump.

---

## 18. Known oddities not to copy

- **Last write wins, silently.** The server returns each file's mtime but nothing checks it. A tile with unsaved edits will overwrite changes made on disk by another program, another window or Claude. Send the mtime the tile loaded with and refuse a stale write (409), as a rebuild of any multi-window editor should.
- **Rename can overwrite.** `POST /api/rename` does not check whether the target name exists, and a plain rename on POSIX replaces an existing file. Refuse with 409, as move does.
- **The README is out of date.** It says "no database" (there are two), and it does not mention images, entry titles, duplicate, the oEmbed lookup, fonts or most settings. Keep one current document.
- **Inconsistent confirmations.** Tile reload, section delete and Claude undo use the browser's native confirm; everything else uses the in-app dialog. Use the in-app dialog everywhere.
- **Entry delete has no confirmation and no undo**, unlike file delete (which goes to the trash). Add a confirm, or a short undo.
- **The rail shows only the newest 300 entries** with no way to load older ones; "show in rail" then fails for older entries. Page in older entries on scroll, or load them on demand.
- **Hard-coded machine paths:** the project directory for the Claude-in-Browser jump (server and client), the default Claude socket folder, and the speech server's start command are absolute paths for one machine. Read them from configuration.
- **Tags for files deleted or renamed outside the app linger forever**; a prune routine exists but is never called. Prune entries whose file is gone after each scan.
- **The audit log grows without bound** and is rewritten in full on every undo, holding full file copies. Cap it, or rotate it, and store bodies separately.
- **Accumulated CSS overrides.** The stylesheet has many later blocks that override earlier rules (an "EXPERIMENT" block, "trial" comments, `!important` resets for the top bar, values noted as "was 44px"). Build from design tokens and one rule per component.
- **Duplicated controls:** the visible cap appears in the top bar and in settings; the rail toggles in the top bar and the side strip; the recent and entries rails in their own buttons and in settings. Keep one source of truth per setting (the original does) and consider dropping the duplicates.
- **The view is app-wide**, so switching one tile to preview switches the default for every tile opened later. Consider remembering the view per file.
- **The folder browser is unrestricted** (any folder on disk can be listed) and no endpoint checks the request's origin. The server binds to loopback, but a DNS-rebinding page could still reach it. Check the `Host` and `Origin` headers on every request.
- **The brand name is masked** as underscores until hovered. It is a deliberate quirk, but it hides the app name from new users; make it optional.
- **Unsaved-state flushes on unmount are fire-and-forget**: a failed final save is silently lost. Report it, or keep the text in storage until the write succeeds.
