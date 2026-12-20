# React Notebook: product and functional specification

Version 2. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

React Notebook is a local, single-user, Jupyter-style notebook for React and TypeScript. A notebook is a vertical list of **cells**. Each cell is a live code editor with an instant preview beside it, so you can try an idea without creating a project or a file per idea.

What a cell can be:
- a **React component** (the default): it default-exports a component and the preview renders it;
- a **script**: plain TypeScript run as a module, with its console output shown;
- a **CSS module**: a stylesheet whose classes other cells import; the preview shows one sample element per class;
- a **Node server**: TypeScript run as a real Node process on the machine (typically a small Express API that component cells call);
- a **text** file (project mode only): a non-code file opened for editing, with nothing to run.

Around the cells the app offers:
- **linking**: cells import each other by name or path, and editing one cell updates the previews of the cells that use it;
- **three linking modes**, including a **project mode** that mirrors a real source folder on disk, so each file becomes a cell and editing the cell edits the file;
- in-browser **TypeScript checking** with real package types;
- **learning tools**: turn any cell into a quiz or hint exercise, run a tests cell against your attempt, and ask Claude to explain a cell, its errors, the concept behind it, or to write a step-by-step tutorial;
- a notebook-wide **Ask Claude** side panel;
- **read aloud** of text blocks and Claude's answers through a local speech server;
- a shared **snippets** library, a **files** flyout for browsing the machine, a **contents** rail, and Tailwind support with class-name completion.

Notebooks are plain JSON files in a `notebooks/` folder, so they can be committed, diffed and copied.

### 1.2 Users

- **The learner** is the main user: a developer practising React and TypeScript, preparing for interviews, or working through a book chapter by chapter. They want to write small components fast, see them run, practise writing them from memory, and ask why something fails.
- **The tinkerer** pointing the notebook at a real project folder (project mode) to look at, preview and edit that project's components one at a time, outside the project's own app.

There are no accounts, no auth and no multi-user features. Everything runs on localhost. Only the cell previews need internet access (the bundler is a hosted service).

### 1.3 Goals

1. Write a component and see it render within about a second of pausing, with no build setup.
2. Cells compose: import one cell from another, and a change ripples to the previews that depend on it.
3. Real TypeScript feedback (errors underlined, counted and listed), including for npm packages, without slowing typing.
4. Practice loops: hide a reference answer, practise from a blank or a skeleton, compare with the answer, run tests against the attempt.
5. Ask Claude about exactly what is on screen (the code, its errors, its linked cells) and keep the answers with the cell.
6. Notebooks are files: autosaved, organised in folders, safe against two tabs or an outside editor overwriting each other.

### 1.4 Non-goals

- Hosting, sharing, accounts, permissions.
- Running cells without internet (the preview bundler is hosted).
- Being a full IDE: no git, no multi-file refactoring, no debugger.
- A production build of the app: the notebook API exists only inside the dev server.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Notebook** | One `<name>.notebook.json` file under `notebooks/`, possibly in a subfolder. It holds a display name, an ordered list of cells, a linking mode, a few per-notebook settings and the notebook's Ask Claude conversation. |
| **Notebook file id** | The notebook's path relative to `notebooks/`, with `/` separators, for example `practice/Hooks basics.notebook.json`. Used in the URL (without the suffix) and in every API call. |
| **Folder** | A subdirectory of `notebooks/`. Folders may be nested and may be empty. Hidden folders (names starting with `.`) are never listed. |
| **Cell** | One file-like unit: a module name, code, a kind, a text block above it, and per-cell flags. |
| **Module name** | The cell's name, shown in its header. Other cells import it by this name. Unique within a notebook (except in project mode, where the file path is the identity). |
| **Kind** | component, script, css, server, or text. Decides what the preview shows. |
| **Text block (note)** | Free prose shown above a cell, between cells. It doubles as the task text for practice. |
| **Linking mode** | How cells reach each other: **all-linked** (every cell lives at `/cells/<Name>`), **directory** (each cell has a directory tag and lives at `/<dir>/<Name>`), or **project** (cells are the files of a real folder, mounted under `/src`). |
| **Sandbox** | One in-browser bundler instance per expanded cell. It holds the cell's file, the cells it links, generated wrapper files and an npm dependency list, and shows a preview iframe. |
| **Preview** | The rendered output of a cell's sandbox. |
| **Console** | The captured `console.*` output of a cell's preview. It can sit below the cell, under the preview, in its own column, or in a dock at the bottom of the page. |
| **Inline log** | The latest value logged by a `console.*` call, drawn as a chip at the end of that source line in the editor. |
| **Compile mode** | When previews rebuild: **auto** (about 1 s after typing pauses), **manual** (only on Run), or **ctrl-s** (on Ctrl+S, otherwise 10 s after typing stops). |
| **Recompile scope** | Whether editing a cell also rebuilds the previews of cells that import it (**all**) or only its own (**current**). |
| **Reference cell / practice cell** | Quiz or hint turns a cell into a hidden **reference answer** and inserts a **practice cell** below it, indented, linked back by id. |
| **Tests cell** | A cell named `<Name>Tests` (or `<Name>Test`), or any cell ending in Tests that imports `<Name>`. A practice or reference cell can run it as a results column. |
| **Reference column (ref)** | Another cell (from this or any notebook) shown read-only beside this cell: its text beside this cell's text, its code (and optionally its preview) beside this cell's code. |
| **Backstage (hidden row)** | A cell whose row is not rendered. It still exists for imports and as a reference column. A header toggle shows hidden rows. |
| **Heavy cell (manual run)** | A cell flagged to compile only on Run, whatever the compile mode. Saved in the notebook so it is safe to open anywhere. |
| **Project directory** | In project mode, the absolute path of the source folder the notebook mirrors. |
| **Project root cell** | In project mode, the app's root file (root.tsx, App.tsx …) whose stylesheet, fonts and layout wrap every component preview. |
| **Opened file** | In project mode, a file opened from the project files panel. It shows at the bottom of the cell list regardless of the filter, until closed. |
| **Snippet** | A named code example in the shared snippets library (one list for all notebooks). |
| **Claude socket** | A separate local service (default `127.0.0.1:8787`) that runs the local `claude` CLI in headless mode over a WebSocket. The app uses it for every Claude question; no API key. |
| **Speech server** | A separate local text-to-speech service (default `127.0.0.1:4006`) proxied by the app for read aloud. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **One process: the Vite dev server.** The backend is a set of Vite dev-server middleware plugins, so the UI and every `/api/*` route share one port and there is no separate backend. The notebook API needs the filesystem, so a static production build cannot work; that is accepted.
- **Client:** React 18 and TypeScript.
- **Sandboxes:** Sandpack (`@codesandbox/sandpack-react`) with its `react-ts` template. Its editor is CodeMirror 6; the app adds its own CodeMirror extensions (lint marks, error line, inline logs, Tailwind completion, keymap), so the CodeMirror packages must be deduplicated to the single copy Sandpack uses.
- **Bundling of previews:** Sandpack's hosted bundler (internet required).
- **Type checking:** the TypeScript compiler's language service running in a **web worker** over an in-memory filesystem. TypeScript's own lib files and package declarations are fetched from the dev server once per page load.
- **Formatting:** Prettier standalone with the TypeScript, estree and PostCSS plugins, loaded lazily on first use.
- **Tailwind:** the installed `tailwindcss` package's design system (server side) for the completion catalogue, and the Tailwind v4 browser build from a CDN inside previews.
- **Server cells:** Node's own TypeScript type stripping (Node 22+/24), run as child processes of the dev server; `express` and `cors` installed in the app so server cells can import them.
- **Claude:** a WebSocket client (Node's built-in global WebSocket) to the Claude socket service.
- **Speech:** an HTTP proxy to the speech service; audio plays in the browser with `HTMLAudioElement`.
- **Dialogs:** native `<dialog>` with `showModal()`.

Module layout (suggested):
- `server/`: notebooks API, project-file scanning and syncing, types API (npm install + declaration bundling), explain (per-cell Claude), ask (notebook Claude), Claude socket client, Tailwind catalogue, TTS proxy, Node runner for server cells, snippets API, files API, the Claude-in-Browser jump.
- `src/`: the app shell, cell, text block, explorer, project tree, contents rail, snippets rail, ask rail, files flyout, reference columns, dialogs, settings menu, read aloud, markdown renderer, storage model (data types, normalisation, sandbox file graph), type checker (main-thread side and worker), Tailwind completion, inline logs, error line, localhost fetch bridge, theme.
- `scripts/`: a generator that derives the dark stylesheet from the light one (see 15.3).

---

## 4. Information architecture

### 4.1 Overall layout

The page itself never scrolls. Top to bottom:

1. **Top bar**, sticky, full width. Its height depends on how its buttons wrap; the app measures it continuously and publishes it as a CSS variable so rails and flyouts sit right under it.
2. **Workspace**, filling the rest of the window. It is a grid of up to three columns:
   - **left column** (optional): the Notebooks panel and, in project mode, the Project files panel under it. Default 280px, drag-resizable between 200 and 640px.
   - **notebook pane** (flexible): the only part that scrolls vertically, so its scrollbar sits against the cells.
   - **right rails** (optional): Contents (260px) and Snippets (300px) side by side, with the Ask Claude panel (340px) across the foot of both.
3. **Console dock** (optional): fixed to the bottom of the window, 240px tall, only while at least one cell's console is docked.

Overlays:
- the **Files flyout**, sliding in from the left edge under the top bar;
- the **Recent notebooks** flyout, opening at the right edge of the left column;
- the **Settings** popover under the gear button;
- modal **dialogs**.

The notebook pane is a centred reading column at most 1220px wide, padded 24/20/80px. **Wide** mode removes the max width and uses a 16/12/80px gutter.

Responsive rules:
- Under 1200px wide, the Contents and Snippets rails are hidden; the Ask Claude panel stays. It then takes the rail's whole height.
- Under 900px wide, everything stacks into one column and the left column loses its sticky, full-height behaviour. The right rails become a strip 45% of the window high.
- Under 769px wide, a cell's editor, preview and console stack on top of each other, and follow mode has no effect.

### 4.2 URL and navigation model

- The open notebook is in the query string: `?nb=<file id without .notebook.json>`, for example `/?nb=practice/Hooks%20basics`. A link opens that notebook directly.
- Opening a notebook from the UI **pushes** a history entry, so Back and Forward move between notebooks. Startup and internal reopen use **replace** or no history change.
- On startup:
  1. List the notebooks.
  2. If the directory is empty and the browser holds notebooks from the legacy localStorage store, migrate them to files (see 13.6) and list again.
  3. Open the notebook named in the URL if it exists; otherwise the most recently modified one.
  4. If the URL named a notebook that does not exist, show the error banner "No notebook "<name>" — opened the most recent one instead."
- The browser tab title is "<notebook name> · React Notebook", or "React Notebook" with nothing open.
- **Scroll memory:** the notebook pane's scroll position is saved per notebook in browser storage and restored when the notebook opens, including after a reload. Previews mount asynchronously, so the restore keeps re-applying each frame as the page grows, until the target fits or 4 s pass. The user's own wheel, touch or key input cancels the restore. Leaving a notebook mid-restore keeps the saved target, not the clamped position. The browser's own scroll restoration is turned off.

### 4.3 Top bar

Left to right:
- **Brand:** "React Notebook" with an atom, 20px bold. The original draws the atom as a text glyph; the rebuild uses the app mark (15.6). Ctrl+click (Cmd+click) on it jumps to this project in the "Claude in Browser" tool (see 12.8); its tooltip says so.
- **open** select: every notebook by display name; choosing one opens it. With nothing open it shows "select a notebook…".
- **new notebook** (primary button with a plus icon).
- spacer.
- **Speech controls** (see 11.4): playback controls while something is being read, the speech status pill, the voice picker and the speed slider.
- **Theme** toggle: sun or moon glyph. Light and dark; the choice is remembered; with no choice the OS preference applies and is followed live.
- **wide** toggle: "⇔ wide" or "⇔ wide: off".
- **Console column** toggle: turns the notebook-wide "column" console placement on and off.
- A tight group of icon toggles, each highlighted when on:
  - **Files** (folder outline): opens the Files flyout.
  - **Ask Claude** (speech bubble): shows the Ask Claude panel and focuses its input.
  - **Notebooks** (▤): shows or hides the Notebooks panel.
  - **Project files** (▦): only in project mode; shows or hides the Project files panel.
  - **Contents** (☰).
  - **Snippets** (✂).
- **Type-checker status** (only while not ready): "loading TypeScript…", "installing types: <pkg>…", or "types: <error>".
- **Save status**: quiet when saved; "saving…" in amber or "save failed" in red.
- **Settings** gear, opening the settings popover (4.10).

### 4.4 Notebooks panel (left column)

**Header** (44px high, light grey):
- **notebooks/** title button: opens the `notebooks/` folder in the desktop file manager.
- Icon actions: **Recent notebooks** (clock), **open folder in file manager** (↗), **refresh list** (⟳), **new folder**, **new notebook** (primary plus), **hide panel** (◂).

**List.** Notebooks grouped by folder:
- Root notebooks first, then each folder in alphabetical order, including empty folders.
- Within a group, most recently modified first.
- Numbering is continuous down the whole list; the number sits at the far right of each row in small muted monospace.
- Each **folder heading** shows a caret, a folder icon and "name/". Clicking it collapses or expands the folder (remembered per browser). A collapsed folder shows its notebook count. Hovering shows **rename** (✎) and **new notebook here** (+). Right-click opens a small menu: "New notebook in <dir>/", "Rename folder", "Open notebooks/<dir>/ in file manager".
- An empty, expanded folder shows "empty — hover the folder and press ＋".
- Each **notebook row** (two lines):
  - a mode icon: link (all-linked), folder (directory) or project; tooltip names the mode;
  - the display name;
  - a meta line: "<n> cell(s) · <relative time>" (just now, 5m ago, 3h ago, 2d ago, else a date);
  - on hover, actions: **rename** (✎), **move to another folder** (⇥), **duplicate** (⧉), **delete** (✕, danger).
  - The active row is tinted blue with a 3px accent bar on its left edge.
  - Rows are keyboard-focusable; Enter or Space opens.
- With no notebooks: "No notebooks yet. Hit ＋ to create one — it's saved as a file in notebooks/."

**Virtual files.** Under the list, for the open notebook, a tree titled "virtual files · <notebook name>" shows each cell as the sandbox file it becomes (for example `/cells/Button.tsx`, `/components/ui/Card.tsx`, or the project tree under `/src`). Each file row shows the cell's number; clicking it scrolls to the cell. Folders collapse (remembered per browser).

**Status line** at the bottom: "saving…", "all changes saved", or "save failed — is the dev server running?".

**Resizer:** a thin strip on the right edge of the column; dragging it resizes the column (200–640px, remembered). It spans the Project files panel too.

**Recent notebooks flyout:**
- Opens to the right of the column, over the notebook pane.
- Title "Recent notebooks" and a close ×.
- A filter box, focused on open: "Filter, Enter opens the top row". Every word of the filter must appear in the name or file id.
- The list is every notebook, most recently changed first, numbered. Rows look like the main list but also show the folder ("folder/ · 3 cells · 2h ago"). The row's tooltip gives the file and the full change time. No match: "No notebook matches that filter."
- Picking a row opens it and closes the flyout. Escape or a click outside closes it. Opening it refreshes the listing first so dates are current.

### 4.5 Project files panel (project mode only)

Sits under the Notebooks panel in the left column. With both panels shown, each gets half the column's height; alone, either takes all of it. Header: "project files · <count>", **new file in the project root** (primary +), **re-read the directory** (⟳), **hide** (◂).

The body is a tree of every file in the project directory (`node_modules` and `.git` left out, at most 3000 files):
- Rows are numbered in tree order, counting only rows that are visible (closed folders are skipped).
- A file that is a cell: clicking scrolls to the cell; if the project filter hides the cell, it is opened at the bottom of the list first (see 7.5). Tooltip "Scroll to cell n of N".
- A file that is not a cell but is text: shown plain; clicking opens it as a cell at the bottom of the list. Only files the scan can open (7.3) should look clickable.
- A binary file (images, fonts, archives, media, pdf, wasm, lock files): listed for orientation only.
- Folder rows collapse (remembered per browser) and show a + on hover: **new file in this folder**.
- Right-click on a file row: "Duplicate <name> here", "Open as a cell" (only if it is not already a cell), "New file in <dir>/".
- With no files: "No files — check the project directory in the notebook header."

### 4.6 Notebook pane

From top to bottom:

1. **Error banner** (when there is one): pink box, red text, rounded 8px. Used for every recoverable error (could not open, could not format, save conflicts, project directory problems). A message must stay until the user dismisses it, a newer one replaces it, or its cause is gone. Refreshing the list or reopening the notebook must not clear it.
2. **Notebook header** (see 4.7).
3. **Project bar** (project mode only, see 7.2).
4. **Cell blocks** in order (see section 5). In project mode the filtered cells come first, then an "opened from files" bar and the opened cells.
5. **Add cell bar**: a full-width dashed button "+ add cell · <default template label>". Click adds the default template at the end; press-and-hold (400 ms) or right-click opens the template menu (5.5).

With no notebook open: a centred empty state, "React Notebook" and "Create a notebook from the panel on the left to get started."

### 4.7 Notebook header

Left: the notebook's display name (28px bold, one line, ellipsis) over its file id (12px muted monospace).

Right: three fixed rows of square, flush buttons, right-aligned (neighbours share a border line, every button 28px tall):

Row 1, notebook settings:
- **Mode** segmented control: "all-linked" (link icon), "directory" (folder icon), "project" (project icon). Clicking project always opens the project directory prompt (7.1).
- **✎ edit all text**: every text block becomes an open textarea.
- **preview ≥ [ ] px**: a number input (step 20, placeholder 160) for the notebook's minimum preview height.

Row 2, editor and preview:
- **compile** cycle: "▶ compile: auto" → "⏸ compile: manual" → "⌨ compile: ctrl-s" → auto. Highlighted when not auto.
- **wrap**: "↩ wrap: on/off".
- **fit**: "↕ fit: on/off".
- **follow**: "⇩ follow: on/off".
- **console** placement cycle: "⬓ console: below" → "◨ console: under preview" → "▥ console: column" → "⤓ console: page bottom".

Row 3, checking and recompiling:
- **types**: "✓ types: on" or "types: off".
- **recompile**: "⟳ recompile: all" or "◉ recompile: current".
- **tailwind**: "✓ tailwind: on" or "tailwind: off" (saved in the notebook).
- **strict**: "✓ strict: on" or "strict: off" (saved in the notebook).
- **hidden rows: n** (only when the notebook has backstage cells): toggles showing them; reads "◧ hidden rows: n" when shown.

Every button has a full-sentence tooltip explaining both states (for example "Auto: the preview recompiles ~1s after you stop typing. Click for manual").

Which settings live where:

| Setting | Stored | Scope |
|---|---|---|
| mode, edit all text, preview ≥, tailwind, strict | notebook file | this notebook |
| compile, wrap, fit, follow, console placement, types, recompile scope, wide, theme, panels | browser storage | every notebook |

### 4.8 Right rails

**Contents rail** (260px, on by default):
- Header (44px): "contents" in small monospace and the cell count.
- One entry per cell, in notebook order: the cell number, the module name (bold, one line), a small tag for a non-component kind ("script", "css", "server", "text"), "hidden" for a hidden answer, "backstage" for a hidden row, and the first two lines of the text block.
- Practice cells are grouped under their reference: the reference's entry shows a "▸ n" disclosure that expands them, indented. A group opens by itself while the current cell is one of its practice cells.
- The cell nearest the top of the notebook pane (40px under its top edge) is highlighted (tint plus a 3px accent bar), updated on scroll and resize.
- Clicking an entry scrolls the pane so the cell sits 16px under the top edge (smooth). In project mode, clicking a filtered-out cell opens it first.
- Empty: "No cells yet."
- In project mode the rail lists only the cells currently shown (filter plus opened).

**Snippets rail** (300px, off by default): see 12.1.

**Ask Claude panel** (340px wide, off by default): see 10.3. It sits across the foot of the other two rails and takes about half their height, or the whole height when neither of the other rails is shown.

### 4.9 Console dock

Shown while at least one expanded, live cell has its console placed in the dock.
- A tab strip: the word "console", then one tab per docked cell (its name, plus a ✕ that hides that cell's console).
- The body shows the front tab's console. Cells that are not rendered (backstage, filtered out, folded practice cells) must not get a tab. Clicking a tab brings it to the front, and so does any mouse-down inside a docked cell.
- While the dock is shown, the notebook pane gets 330px of bottom padding so the last cell can scroll clear of it.
- The console stays connected to its own cell's sandbox although it is drawn in the dock.

### 4.10 Settings popover

A 320px popover under the gear, closed by an outside click or Escape. Labelled rows with the control on the right, grouped under small monospace headings:

- **appearance:** theme (day/night button), wide layout, fit panes to content, wrap long lines, preview follows scroll, console placement (select: below the cell / under the preview / column (every cell) / docked at page bottom).
- **compiling:** compile (select: auto, as you type / manual (Run button) / on Ctrl+S), recompile (all cells / only the edited cell), TypeScript checking.
- **panels:** notebooks, project files ("Project-mode notebooks only"), contents, snippets, ask Claude ("About the whole notebook").
- **file explorer:** sizes in KB, 1 KB at the smallest (on by default); number every row.

On/off rows use a checkbox. These duplicate the header and top-bar toggles; both must stay in sync.

---

## 5. Cells

### 5.1 Anatomy of a cell block

Each cell renders as a **block**:
1. The **text row**: the cell's text block, followed by any reference columns' text (9.6), and the reference picker when it is open.
2. The **cell card**: header, a links row, the body (editor, reference columns, preview, console), the ask panel when open, and the diagnostics list.

A practice cell's block is indented 36px under its reference, with a light-blue L-shaped bracket joining it to the cell above. A backstage row, while shown, has a dashed outline and 85% opacity.

### 5.2 Cell kinds and what the preview shows

| Kind | Header label | Edited file in the sandbox | Preview |
|---|---|---|---|
| component | "⚛ component" | the entry file itself (`/App.tsx`) | the default-exported component |
| script | "≡ script" | `/script.tsx`, behind a generated `/App.tsx` | runs the module; renders the default export if it is a component or element, prints it as formatted JSON if it is anything else, shows nothing if there is none. The console opens automatically for scripts. |
| css | "# css module" | `/styles.module.css` | one sample block per class: the class name in small grey code, then a div with that class showing its own name. With no classes: "No classes yet — add a .name { … } rule." |
| server | "⚙ node server" | `/server.ts` (edited and type-checked only, never bundled) | a server panel instead of a preview (5.12) |
| text (project mode only) | "▤ text" (static, not a picker) | the file at its real path | an `.svg` is shown as an image; anything else has no preview column |

Changing the kind (a select dressed as a header button, highlighted when not component):
- Switching to script opens the console.
- If the cell's code is still exactly a starter for the old kind, it is replaced by the new kind's starter. Compare with every template of that kind, so an untouched default cell is also swapped.

Starter code per kind:
- component: a counter ("Hello, notebook" and a "Clicked n times" button). This is also the "React app" template. The default "React component" template (5.6) starts as a small `Card` with a `title` prop instead;
- script: doubles `[1, 2, 3]`, logs it and default-exports it;
- css: a `.card` rule and a `.title` rule;
- server: an Express app on port 4317 with CORS, JSON body parsing and `GET /hello` returning a JSON message, logging "listening on http://localhost:4317".

### 5.3 Cell header

The header is a wrapping row, light grey (`#fafbfc`) with a bottom line. Left to right:

- **Index** "[i/N]" in small muted monospace.
- **Directory** input (directory and project modes only): monospace, placeholder "dir", then a "/" separator. Commits on blur or Enter; Escape reverts. In directory mode it is a tag; in project mode changing it moves the file on disk.
- **Name** input: monospace 13px bold, 14ch wide, transparent until hovered or focused. Commits on blur or Enter; Escape reverts. After committing it shows the name the notebook actually settled on (it may be cleaned, de-duplicated or rejected). Tooltip: "Module name — other cells import this as <specifier>".
- **Extension**: ".tsx", ".module.css", ".ts", or the project file's real extension, muted.
- Small transparent icon buttons:
  - **Copy import**: copies `import <Binding> from "<specifier>";`; the icon becomes a green check for 1.2 s.
  - **Format** with Prettier (TypeScript parser, or CSS for css cells); pulses while busy. A parse error goes to the banner: "Could not format <name>: <message>".
  - **Compact**: removes blank lines except one directly after a line that closes a block (ends with `}`, optionally followed by `;`, `,`, `)` or `]`). Keeps a trailing newline. It must leave blank lines inside template strings and block comments alone.
- **start** toggle for the heavy-cell flag: "start" when off, "▶ start: manual" (highlighted) when on.
- Right-aligned action group:
  - the **kind** picker;
  - **collapse** (▾/▸);
  - **"▾ n practice"** (only on a reference with practice cells): folds them away;
  - **answer** (only on a practice cell): shows or folds the reference as a column; reads "◧ answer" when shown;
  - **▶ test** (when a tests cell exists): runs it; reads "▶ test again" after the first run;
  - **tests** (after a run): shows or hides the results column; "◧ tests" when shown;
  - **delete** (✕, danger).
- **Error count** "✖ n" on its own row when the cell has TypeScript errors (red on pink).

**Floating learning toolbar.** A second set of buttons floats above the header's top-right edge, taking no space. It fades in (0.35 s) while the pointer is over the header, while one of its buttons has focus, or while the ask panel is open. Three flush groups, each with a soft shadow:
- **Learn:** "ask" (with the saved answer count, "ask (3)"), "quiz" and "hint" (not on practice cells or hidden answers), "explain", "tutorial".
- **Console and view:** "console →" (under the preview), "↓" (below the cell), "⤓" (dock); the active placement is highlighted, and clicking it again hides the console. Then an **eye** toggle for backstage (hide row), and "⊕ ref (n)" to add a reference column.
- **Move:** ↑, ↓ (disabled at the ends), and a compact + add-cell button (same click/hold behaviour as the bottom bar) that inserts below.

### 5.4 Links row

Under the header, when the cell imports other cells: "links:" followed by a pill per import (the target cell's name, blue). An import that resolves to no cell shows its last path segment in a red pill, followed by "— no such cell".

When the preview reports that the bundler could not fetch dependencies, a second warning row lists the packages the sandbox asked for ("(none)" if empty) and explains: one name that isn't on npm fails them all; in all-linked mode every cell's imports count; a sibling cell is imported by its path (`/cells/Name`), not its bare name.

### 5.5 Text blocks

- Above every cell. Empty: a faint "Add text…" button with a dashed border on hover.
- With text: shown as plain pre-wrapped text (14px, line height 1.55). Hover tints it; click turns it into an auto-growing textarea. A ▶ read-aloud button sits beside it on hover.
- Every keystroke is saved to the cell straight away (so autosave persists it even if the block unmounts). Blur leaves editing; Escape restores the text from when editing started.
- **Edit all text** mode keeps every block open as a textarea.

### 5.6 Adding cells and templates

Five templates:

| Template | Kind | Hint shown in the menu |
|---|---|---|
| React component (default) | component | a small component with props, rendered in the preview |
| Vanilla TypeScript | script | plain TS, no export needed — output goes to the console |
| CSS module | css | a .module.css file — import its classes from other cells |
| Node server | server | runs in Node on this machine — an Express API the component cells can call |
| React app | component | a stateful component with a button (the original starter) |

- Click on any + button adds the default template. Press-and-hold (400 ms) or right-click opens the menu: each template with its label, hint and a star; the star makes it the default (remembered per browser). The click that ends a hold does not also add a cell. Escape or an outside click closes the menu.
- A new cell is named the lowest unused `Cell<N>`.
- In project mode, a cell added under another takes that cell's folder; its file is created on the next save (see 7.4).

### 5.7 Renaming, moving and deleting

**Rename (all-linked and directory modes):**
1. Clean the requested name into a module name: non-alphanumerics become word breaks; several words are joined in PascalCase ("data grid" → "DataGrid"); a single word keeps its case ("useFetchJson" stays); leading digits are dropped and the next letter capitalised; at most 40 characters.
2. Make it unique by appending 2, 3 … if taken.
3. Rewrite every import of the old specifier in every other cell to the new one (one pass, longest specifier first, keeping any `.tsx`/`.ts` extension the import was written with), and reload the editors of the cells that changed.

**Change directory tag (directory mode):** clean the path (segments of letters, digits, `_` and `-`), then relink importers the same way.

**Project mode:** name and folder are the file's; changing either moves the file on disk (keeping its extension, including `.module.css`). Folder names must be kept exactly, including characters such as `(`, `)`, `[`, `]` and `.` that route folders use; the module-name cleaning rules do not apply to paths. Importers are not rewritten. Failure goes to the banner: "Could not move <old> → <new>: <reason>".

**Move up / down** swaps with the neighbour in the notebook's stored order.

**Delete:**
- A cell with code asks "Delete <name>?" / "Its code will be lost." (danger). An empty cell is deleted without asking.
- In project mode it asks "Delete <path>?" / "The file is deleted from <project dir>." with "Delete file", then deletes the file on disk.

### 5.8 Collapse, heavy cells and backstage

- **Collapsed** cells mount no sandbox at all (this keeps large notebooks fast). Instead they show the first two lines of their code in muted monospace, with "…" if there is more.
- **Heavy (manual run)** cells behave as if the compile mode were manual, whatever the app setting, and show the Run bar with "this cell runs only on Run — it is marked as heavy".
- **Backstage** cells are not rendered unless "hidden rows" is on. They still resolve as imports and as reference columns. Jumping to a backstage cell from the contents or file trees turns "hidden rows" on.

### 5.9 Editor and preview panes

The cell body is a row of columns: **editor**, then any **reference columns**, then any **tests column**, then **preview** (or server panel), then the **console column** when the notebook-wide placement is "column".

Editor:
- Line numbers, no tabs, soft wrap when **wrap** is on.
- Keymap: **Ctrl/Cmd+S** saves the cell (5.10); **Ctrl/Cmd+D** deletes the line(s) under every selection (merging overlapping ranges, swallowing the line break).
- Non-code extensions (md, txt, yml, toml, xml, csv, env, sh, svg, ini, conf, graphql …) get a plain-text language instead of being highlighted as JavaScript.
- The last editor the user focused is remembered app-wide so tools outside it (the files flyout's "insert path") can act on it.

Sizes:
- **Fixed mode** (fit off): the panes are 340px tall (or the cell's own preview height, or the notebook's minimum if that is larger), and scroll inside.
- **Fit mode:** the editor is as tall as its code and the preview follows its rendered height, so nothing scrolls inside a cell (long lines still scroll sideways unless wrap is on).
- **Preview minimum height:** the notebook's "preview ≥" value (0 = the bundler's 160px default) applies to every preview. A cell's own **⇕ height** button (a small bar above its preview) overrides it: a prompt "Preview height for <name>" accepts pixels or empty to clear, and the button then reads "⇕ height: 600px".
- **Follow mode:** each preview is capped at 80% of the window height and sticks to the top of the viewport while a tall cell's code scrolls past.

When the cell has reference columns, every column gets a small header strip (title over a subtitle: the editor shows the cell name and its sandbox path; the preview shows "preview" and "running output") so the columns line up.

### 5.10 Compile modes and saving a cell

| Mode | Preview rebuild | Type check | Dependency change |
|---|---|---|---|
| auto | 1 s after typing pauses | 500 ms after the last change (2 s if the set of imported packages changed) | 1.5 s after typing pauses |
| manual | only on Run / Ctrl+S; the bundler stays idle on open | as auto | 1.5 s |
| ctrl-s | on Ctrl+S, otherwise 10 s after typing stops | on Ctrl+S, otherwise 10 s | on Ctrl+S, otherwise 10 s |

In manual and ctrl-s modes a **Run bar** shows above the panes: "▶ Run ⌘/Ctrl S" and a hint ("manual compile — the preview updates only when you run" or "ctrl-s mode — save to compile and type-check now; otherwise 10s after you stop typing").

**Saving a cell** (Ctrl+S or Run): apply any pending dependency change at once, recompile the preview (on the next tick if the dependency list was just rewritten), and run the notebook type check immediately.

Must hold while typing:
- Keystrokes go to the notebook state at once (no debounce), so a sandbox remount never reseeds the editor with stale code.
- A sandbox is only rebuilt from scratch (remounted) when something structural changes: the mode, the project entry path, the compile mode, the kind, an external rewrite of the code (rename relink, format, compact), wrap, tailwind or strict mode.
- Dependency changes are applied by rewriting the sandbox's own `package.json` in place, keeping the template's dependencies, after the pause above. Typing an import specifier must never restart the bundler or drop characters.
- Linked cells' code is pushed into the sandbox file by file, never by resetting the edited file. When recompile scope is "current", sibling changes are held back; turning "all" back on applies the accumulated difference at once.

### 5.11 Console and inline logs

**Placement.** A cell's own placement (set from the floating toolbar) wins; otherwise the notebook-wide setting applies:
- **below**: under the whole cell, 140px tall (unbounded in fit mode);
- **right** ("under the preview"): under the preview in the right column;
- **column**: every component, script and css cell gets a third column to the right of the preview, whether or not its own console toggle is on;
- **dock**: in the page-bottom dock (4.9).

Server and text cells have no console.

**Clearing rule.** The console keeps what the module logged on its first run. Logs are replaced only when the module really re-runs and logs again, not on every no-op recompile: a "restart" signal is held back and delivered just before the next console message.

**Size guard.** Before a logged value reaches the console, values whose JSON exceeds 20,000 characters are cut down: at most 40 array items and 60 object keys, depth 3, strings at 2,000 characters (including a value that is one long string), with a note of what was dropped ("… 1360 more items (1400 total; trimmed by the notebook)"). Cyclic values are always trimmed.

**Inline logs.** Every sandbox gets a console hook that wraps `log`, `info`, `warn`, `error` and `debug`. Each call posts `{type: "rn-console", method, path, line, text}` to the notebook page, where `text` is a compact rendering of the arguments (strings plain at the top level and quoted when nested, functions as "ƒ name", errors as "Name: message", elements as "<tag>", arrays and objects to depth 2 and 20 entries, the whole at most 400 characters). The cell:
- accepts messages only from its own preview iframe and for its own file;
- batches them per animation frame (a render loop can log thousands of times a second);
- keeps the latest value per line and a count of calls;
- draws a chip at the end of that line: a "›_" badge, then "×n" if n > 1 ("×999+" above 999), then the value, up to 60ch with an ellipsis; tinted blue for log, amber for warn, red for error; the full text in a tooltip;
- clears the chips only when the module really re-runs (same rule as the console);
- moves chips with their lines as the text is edited, and drops a chip when its line no longer holds a console call.

The source text of every `console.log`-style call is also drawn bold blue in the editor.

### 5.12 Server cells

The preview column becomes a **server panel**:
- A status bar: a dot (green when running), a state line ("running (pid N)", with " — code changed, restart to apply" when the code was edited since start; "stopped (exit N)"; or "not running"), then **▶ start** (or **↻ restart** while running) and **■ stop**.
- An error line under the bar if a request fails.
- A log pane: numbered lines of the process's output, auto-scrolled to the end. Empty: "Runs in Node on this machine. Press start; console output appears here."
- The panel polls the status every second while mounted.

Server cells never enter any sandbox or link graph; a component cell calls them over HTTP at `http://localhost:<port>`. The process id must be unique per notebook and cell, so a duplicated notebook does not share a process with the original.

### 5.13 Diagnostics list

Under an expanded cell with diagnostics: a list in 11.5px monospace on a pale pink strip (at most 140px, scrolls). Each line: "line:col", the message, and "TS<code>" muted. Errors red, warnings amber-brown, info grey. The same diagnostics appear as lint underlines in the editor, with the message on hover.

A bundler error that names a line in the cell's file highlights that whole line in the editor until the next successful build. The highlight must move with edits and must never point past the end of the document.

---

## 6. Linking and the sandbox

### 6.1 Linking modes

| Mode | Where a cell lives in the sandbox | How another cell imports it | What a cell's sandbox contains |
|---|---|---|---|
| all-linked (default) | `/cells/<Name><ext>` | `import X from "/cells/Name"` (or a named import) | every other non-server cell, always |
| directory | `/<dir>/<Name><ext>`, or `/<Name><ext>` with no tag | by that absolute path | only the cells it imports, transitively |
| project | `/src/<file path>` | the project's own relative imports and tsconfig aliases | the files it imports transitively, plus text assets, plus the root wrapper (7.3) |

Extensions: `.tsx` for component and script, `.module.css` for css, `.ts` for server, the real extension for text and project files.

Import specifiers are **root-absolute** (leading "/") so they resolve to the same file whether the importer is the edited entry or a nested dependency; that is what makes transitive links work. A `.tsx` extension is dropped from the specifier; `.module.css` is kept.

Rules:
- On load (all-linked and directory modes only), relative sibling imports such as `./cells/Button` are rewritten to the absolute form.
- Also on load, a **bare** import that names a sibling cell (`import s from "Error.module.css"`, `import x from "utils/Money"`) is treated as a link, never as an npm package. Asking the bundler for a package that does not exist fails every dependency in the sandbox.
- **Switching mode** between all-linked and directory rewrites every cross-cell import from the old path scheme to the new one, so links keep working, and reloads the editors that changed.
- **Leaving project mode** keeps the files' text as ordinary cells and leaves their relative imports as written; it clears the project directory and scan data.

### 6.2 Resolving a cell's links

A cell's links are found by scanning its code for import specifiers that start with `.` or `/` (or, in project mode, with a tsconfig alias prefix). Each is matched against the other cells' sandbox paths. In project mode the match also probes `.tsx .ts .jsx .js .mjs .mts` extensions and `/index` files, relative specifiers resolve against the importing file's folder, and an import of a known text asset resolves to no cell (not an error).

The result feeds the links row (5.4), the sandbox file graph, and the Claude context.

The original scans with patterns rather than a parser. The rebuild should read imports from a real parse, so that:
- `import … from`, `export … from`, side-effect imports and dynamic `import("x")` all count;
- comments and ordinary strings do not;
- renames rewrite import specifiers only, never an equal string elsewhere in the code.

### 6.3 Package dependencies

Bare import specifiers in a cell (and, in all-linked mode, in every cell it carries) become sandbox dependencies at version `latest`. Rules:
- Scoped packages keep two segments (`@scope/name`), others one (`lodash/fp` → `lodash`).
- `react` and `react-dom` are skipped (the template has them).
- Dynamic `import("x")` counts too.
- Names that match sibling cells are dropped (6.1).
- In project mode, any specifier that matches a tsconfig alias is dropped. Test the whole specifier, before it is shortened to a package name; otherwise an alias whose prefix is one symbol and a slash is taken for a package.
- Type-only imports need types (8.3) but should not become sandbox dependencies.
- Node built-ins (`fs`, `node:fs` …) and package-internal names (starting with `#`) are never packages to fetch or install.

### 6.4 Files seeded into every sandbox

- `/index.tsx`, the app's own entry: imports the two shims below, the template stylesheet and `/App`, and renders it inside React's StrictMode, or without it when the notebook turns strict mode off.
- `/localFetch.ts`, the **localhost fetch shim** (6.6).
- `/consoleHook.ts`, the **console hook** (5.11).
- `/App.tsx`: the cell's code for a component cell, or a generated wrapper for the other kinds (5.2), or a re-export shim in project mode (7.3).
- The cell's own file at its entry path, and the linked files.

The sandbox's `files` and dependency list are read only when it mounts. Later changes go through the in-place updates described in 5.10.

### 6.5 Tailwind and strict mode (per notebook)

- **tailwind: on** loads Tailwind's v4 browser build (`@tailwindcss/browser@4` from a CDN) into every preview of the notebook, so utility classes work with no config. There is no `@apply` or config file; the bundler runs no PostCSS. Toggling remounts the sandboxes.
- With Tailwind on, the editor offers **class-name completion** (12.4).
- **strict: on** (the default, and what older files get) renders previews inside StrictMode, so effects mount twice and render runs twice in development. Off seeds the plain entry. Toggling remounts the sandboxes.

### 6.6 Calling localhost from a preview

The preview iframe runs on the bundler's public origin, which browsers' local-network rules stop from fetching `localhost`. So:
- The shim seeded into every sandbox replaces `fetch`. For URLs on `localhost`, `127.0.0.1` or `[::1]` (and only when running inside a frame), it serialises the request (method, headers, text body) and posts `{type: "rn-fetch", id, url, method, headers, body}` to the parent page, then waits for `{type: "rn-fetch-result", id, status, statusText, headers, body}` or `{…, error}` and builds a real `Response` from it (no body for 101, 204, 205, 304). Errors become a `TypeError("Failed to fetch <url>: <error>")`. Other URLs use the real fetch.
- The notebook page listens for `rn-fetch` messages, checks the URL is local, performs the fetch itself and posts the result back to the frame that asked.
- **Must:** the page answers only its own mounted preview frames. It refuses the app's own origin and port under every local name, and allows only the ports of server cells that are running, or ports the user has allowed. Preview code includes third-party packages, so treat every message as untrusted. Do not follow redirects to an address that would itself be refused.
- Server cells still need CORS enabled, because the notebook page and the server cell's port are different origins.

---

## 7. Project mode

### 7.1 Choosing the directory

Clicking **project** in the mode control (or the directory button in the project bar) opens a prompt:
- Title "Mirror a project directory" (or "Project directory" when already in project mode); placeholder `/absolute/path/to/project/src`; button "Scan" (or "Rescan"); validation "Enter an absolute path."
- If the notebook is not yet in project mode and has cells with code, confirm "Replace this notebook's cells?" / "In project mode the cells are the files under <dir>. The N cells here will be removed from the notebook." (danger, "Replace").
- Then flush any pending save, write the notebook with `mode: "project"`, the directory and no cells (or the existing cell metadata if the directory is unchanged), and reopen it, because the cells come from the server's scan.

The server refuses, with a readable message shown in the banner as "Project directory: <reason>":
- a path that is not absolute;
- the filesystem root;
- the whole home directory ("pick a project's source folder");
- anything inside `node_modules`;
- a path that is not a directory;
- a scan that finds more than 500 source files ("point the notebook at a narrower folder").

### 7.2 Project bar

Under the notebook header:
- the **project directory** as a button (click to change it);
- a **filter** input: "filter cells by path — e.g. components  !test  *.css", with a ✕ to clear;
- a **count** "shown/total";
- a **root** select: "auto (<detected path>)" or "auto (none found)", "none", then every component cell's path;
- **⟳ rescan**: flush the save and reopen, picking up new files and edits made elsewhere.

**Filter rules:** terms are split on spaces or commas and matched case-insensitively against each cell's path relative to the project. A term starting with `!` excludes. A term containing `*` is a wildcard matched against the whole path; otherwise it matches anywhere. A cell passes if it matches no exclusion and (there are no inclusions, or it matches one). Hidden cells still take part in imports.

### 7.3 Scanning, cells and previews

**Scan** (server side, on every read of a project notebook):
- Walk the directory, skipping dot-folders, `node_modules`, `dist`, `build`, `coverage`, `public`, `.git`.
- Files become cells by extension:
  - `.tsx .jsx` → component;
  - `.ts .js .mjs .mts` → script;
  - `.css` → css.
- The walk stops after 2000 files of any kind. The rebuild must say so in the banner; the original stops silently.
- Skipped unless opened by name (7.5): declaration files (`.d.ts`), tests, specs and stories (`.test.*`, `.spec.*`, `.stories.*`), config files (`*.config.*`) and `vite-env.d.ts`.
- A file opened by name with a text extension (md, mdx, json, jsonc, txt, svg, html, yml, yaml, toml, xml, csv, env, sh, graphql, ini, conf, cjs, cts) or no extension becomes a **text** cell.
- Dot-files and files in the skipped folders are in the tree but outside the walk, so the original cannot open them. The rebuild should read a file opened by name directly, whatever the walk skips, or show it as not openable.
- Files over 1 MB are skipped.
- `.svg .json .md .txt` files up to 200 KB (except package.json, package-lock.json and tsconfig.json) are loaded as **assets**, keyed by sandbox path, so imports of them resolve.
- tsconfig `compilerOptions.paths` (from tsconfig.json, tsconfig.app.json or jsconfig.json; comments and trailing commas tolerated; only `prefix/*` → `target/*` patterns inside the project) become **aliases**: import prefix → sandbox prefix (for example `@/` → `/src/app/`).
- A **tree** of every file (except `node_modules` and `.git`, at most 3000) is returned for the project files panel.

**Merging with stored metadata:** the notebook file stores only cell metadata, keyed by path. On read:
- every scanned file becomes a cell carrying its code;
- a file already known keeps its stored id, metadata (notes, flags, answers, refs …) and position;
- new files slot in: ordinary components before the first **entry file**, entry files at the end, and files opened from the tree at the very bottom (entry files are those named root, app, main, index, routes, entry.client or entry.server, case-insensitive, not css);
- cells whose file is gone are dropped, with their metadata on the next save;
- a new cell's id is derived from its path (a readable slug plus a hash, `f-<slug>-<hash>`), so ids are stable across scans even before the first save.

**When a scan fails (Must):** show the reason in the banner, keep the stored metadata, and refuse to save the notebook's cells until a scan succeeds. An empty cell list that comes from an error must never replace stored notes, answers and flags.

**Names:** a project cell's name is its file name without extension (and without `.module`); names need not be unique (two folders may both hold `index.tsx`), paths are.

**Previews:**
- The project is mounted under `/src` so its own `App.tsx` or `index.tsx` never collides with the sandbox entry.
- The edited cell sits at its real path. `/App.tsx` is a **shim** that renders it: re-export the default export if there is one; else re-export the first exported PascalCase function, const or class; else render a grey list of what the module does export ("This file exports no component.").
- Script cells use the script wrapper; css cells use the CSS-module wrapper for `.module.css`, or a plain-stylesheet wrapper (sheet loaded globally, one sample element per declared class, up to 80) otherwise; text cells preview only svg.
- Linked copies of project files have alias imports rewritten to sandbox paths, and `import.meta` replaced so `import.meta.env.DEV` is true and `PROD` false. The edited file is left exactly as written.
- A stylesheet's `@import "tailwindcss"` line is dropped from linked copies.
- The sandbox starts from a blank template stylesheet so the project's own styles win.

**The root wrapper.** When a root cell is set (auto-detected: root over app over main over index over entry.client, shallowest path first; or chosen; or "none"), every component and text preview is wrapped in it:
- the root's own import graph is added to the sandbox;
- a transformed copy of the root is generated beside it: router-only elements (`<Meta/>`, `<Links/>`, `<Scripts/>`, `<ScrollRestoration/>`) removed, `<Outlet/>` replaced by a slot where the cell renders, and `<html>`, `<head>` and `<body>` turned into divs (the head's contents kept but hidden; the body's classes kept);
- the generated `/App.tsx` renders the root's `links()` export as `<link>` elements, its `Layout` export (or nothing) around its default export (or straight around the slot when there is no Outlet), and, when Tailwind is on, the root's stylesheets as a `text/tailwindcss` style so `@theme` and `@apply` in them take effect;
- the root cell's own preview shows a dashed placeholder "⟨ outlet — the app's routes render here ⟩".

### 7.4 Saving project notebooks

On every save (PUT) of a project notebook the server must, in this order:
1. check the notebook's own mtime (14) and refuse a stale save before touching any file;
2. give any cell without a path one, from its folder, name and kind (`.module.css` for css, `.ts` for script, `.tsx` otherwise), and create that file;
3. write each cell's changed code to its file, unless the file on disk is no longer the version this client loaded: then leave the file alone and report it as a **conflict**;
4. store the notebook without any code and without the scan-only fields (assets, aliases, tree, error).

**Conflict baseline (Must).** The client sends, for each changed cell, the version (a content hash or mtime) of the file it loaded, and the server compares that with the disk. The original keeps the baseline in server memory and renews it on every scan, so it is lost when the server restarts and moves when another tab reads the notebook. A file deleted elsewhere is also a conflict; saving must not quietly create it again.

The client shows conflicts in the banner: "Not written — changed on disk outside the notebook: <paths>. Rescan to load the disk version (your edit here is kept in the editor until then)." The banner stays while any conflict is open.

### 7.5 Opening, creating and duplicating files

- **Open a file** from the project files panel (click a non-cell text file, or "Open as a cell"): add its path to the notebook's opened list (and to the forced-in list if the skip rules would leave it out), write the notebook straight to disk and rescan, then scroll to the new cell. If the rescan produces no cell (binary or too large), remove it from both lists and alert "Could not open as a cell" / "<path> is not a text file, or is too large."
- **Opened cells** are shown after the filtered list, under a bar "opened from files · n" listing each opened cell (click to scroll, ✕ to close) and **close all**. Closing a forced-in file removes it from the notebook (rescan); closing an ordinary one just returns it to the filter's say.
- Clicking a filtered-out cell in any tree or in the contents rail opens it the same way.
- **New file** (+ on a folder or the root): prompt "New file in <dir>/" with "A .tsx file starts as a component; anything else starts empty.", placeholder `Button.tsx`, validated as a non-empty path with no empty, `.` or `..` segments. A `.tsx`/`.jsx` file starts as a component named after the file stem that renders a div with its name. Then it is opened as above. Creating an existing file fails ("<path> already exists").
- **Duplicate** (right-click): copy beside itself as `name-copy.ext`, then `name-copy2.ext` and so on; a multi-part extension keeps its tail (`a.test.tsx` → `a-copy.test.tsx`). Then open the copy.

---

## 8. Type checking

### 8.1 Behaviour

- On by default; **types: on/off** toggles it (per browser).
- Every cell (except text) goes into one TypeScript program at its sandbox path, so relative and root-absolute imports are checked exactly as they resolve in the sandbox. The original does not tell the checker about tsconfig aliases, so an alias import is treated as a missing package and typed `any`. The rebuild should pass the aliases as path mappings.
- A cell with no `import` or `export` gets an `export {}` appended (so cells do not clash on shared global names); positions are unaffected.
- A css cell is represented by a generated `<path>.d.ts` declaring its real class names (`readonly` string properties), so `styles.cardd` is an error. A wildcard declaration for `*.module.css` covers imports typed before the cell exists.
- In project mode, an ambient declaration file gives svg, png, jpg, jpeg, gif and webp imports a string default, json an `unknown` default, and `*.css` a module.
- Compiler options: target ES2022; libs es2022, dom, dom.iterable and the decorators libs; ESNext modules with bundler resolution; `react-jsx`; strict; esModuleInterop; synthetic default imports; JSON modules; isolated modules; skipLibCheck; allowJs; no emit.
- Results map back to cells by path and show as lint marks, the "✖ n" header count and the diagnostics list (5.13). Each diagnostic has `from`, `to` (clamped to the current document), `line`, `col`, `severity` (error, warning, info), `message` and `code`.
- The checker only reports. Previews run regardless of type errors.
- Text cells are skipped entirely, and their contents are not scanned for packages. A css cell's diagnostics are those of its generated declaration.
- Turning types off clears every diagnostic.

### 8.2 Timing

A check runs after the delays in 5.10. A newer edit supersedes a check in flight (its results are dropped). Ctrl+S runs the next check immediately.

### 8.3 Package types

- On first use the worker is created and the dev server's TypeScript lib files are loaded (the es2022 and dom libs, following their `/// <reference lib>` links). Status: "loading TypeScript…".
- Before each check, every package imported by any non-css cell (plus react and react-dom) must have types. For each package not yet loaded this page: status "installing types: <pkg>…", then `GET /api/types/pkg/<name>`, and if it is not on disk, `POST /api/types/install`.
- The server finds the package in `notebooks/.deps/node_modules` or the app's own `node_modules`. To install one, it runs `npm install --no-audit --no-fund --ignore-scripts --save <pkg>@latest` in `notebooks/.deps/` (creating a minimal private package.json there), with a 3-minute timeout, deduplicating concurrent installs of the same package. If the package ships no declarations it also tries to install `@types/<name>` (`@scope/name` → `@types/scope__name`).
- It then collects `package.json` and every `.d.ts`/`.d.mts`/`.d.cts` of the package and, breadth-first, of its dependencies, peer dependencies and their `@types` packages that are already on disk, into one map of virtual paths (`/node_modules/<pkg>/…`). It returns `{pkg, version, files, packages}` and caches it in `notebooks/.deps/.types-cache/<pkg>.json`, keyed by version.
- A package with no declarations anywhere (or that failed to install) is declared as `any` (`declare module "<pkg>"` and `"<pkg>/*"`), so its imports do not flood the cell with "cannot find module". The failure is shown in the top bar status.
- Installs for several packages run in parallel. A failed package should be tried again on the next Ctrl+S or when its import changes; the original waits for a page reload.
- After that, checking never calls the server; edits stay in the browser.
- **Which names may be installed (Must):** only valid npm names that the user's code really imports, and never sibling cell names, aliases, Node built-ins or `#` names. Wait until the import line is complete. The server applies the same rules itself, checks that the package exists before installing, and installs only on a guarded `POST` (13.4), never as a side effect of a `GET`. Consider asking before the first install of a package.

### 8.4 The checking worker

- The page and the worker exchange messages that carry an id, and each reply repeats it:
  - `set {files}`: add or replace files → `ok`;
  - `remove {paths}` → `ok`;
  - `check {paths}` → `result {diagnostics by path}`;
  - any failure → `error {message}`. The worker sends `ready` once loaded.
- The worker never uses the network. The page fetches the libs and package bundles and passes them in.
- Files live in memory, each with a version that rises only when its text changes, so unchanged files are not analysed again.
- The program's root files are the cells and the stub declarations (under `/stubs/`). Lib and package files come in only when something refers to them.
- Files of deleted or renamed cells are removed before each check.
- A check returns syntax and semantic diagnostics. A chained message is flattened to one text with line breaks.
- The checker's phases are idle, loading, installing, ready and error.
- The worker failing to load, or crashing, must lead to the error phase with a way to retry. It must not leave "loading TypeScript…" on screen.

---

## 9. Learning tools

### 9.1 Quiz and hint

On any cell that is neither a hidden answer nor a practice cell:
1. Pressing **quiz** or **hint** slides the cell body off to the left (0.35 s, fading).
2. Then the cell becomes a **hidden reference answer**: its body is replaced by a striped strip (its sandbox unmounted), and its practice cells unfold.
3. A **practice cell** is inserted directly below. Its name is `<Name>Practice` (made unique), its kind, folder and practice link (`practiceOf`) come from the reference, and its text block says either "Practice: write <Name> from scratch. The answer is hidden above — reveal it when you're done." (quiz) or "Practice: implement <Name> from the skeleton and hints in the comments. The answer is hidden above." (hint).

**Practice starter code** (comments use `//`, or `/* */` for css):
- "Practice (quiz|hint): <Name>", then the reference's text block, line by line, as the task.
- Hint only: "Hints:" with "- the reference uses: <hooks>" (the built-in React hooks the reference calls, in source order) and each line of the reference's **hint** field.
- An import of those hooks from react (or `useState` if none).
- Hint only: every **exported function signature** of the reference (`export function name<T>(…): R` and `export const name = (…) =>`, up to the body, whitespace collapsed, at most 400 characters), each with a body that throws "<name>: not implemented" under a `// TODO`. The default export is skipped. Take signatures from a parse: pattern matching cuts them short at the first brace of a destructured object parameter or an object return type.
- A component reference ends with a default-exported `Demo` saying "Write <Name> above, then use it here." (quiz) or "Wire <Name> up here." (hint). A script reference ends with a `console.log`. A css reference gets a `.todo` rule.

**The hidden-answer strip** reads "answer hidden — practise in the cell below" (or "… the practice cell is folded away (▸ above)") and offers:
- **answer column**: shows the reference's code read-only as a column right there, without un-hiding it (with its own collapse and preview toggles; subtitle "answer — read-only");
- **reveal answer**: un-hides the cell, which slides back in from the left.

**The practice cell** offers **answer** in its header: it adds the reference as a reference column beside the practice code, and then folds or unfolds it.

**Folding practice cells:** the reference's "▾ n practice" button hides all its practice cells (saved as `practiceCollapsed`). Starting another quiz or hint unfolds them.

Practice cells are ordinary cells; the user deletes them when done.

### 9.2 Tests cells

A cell's **tests cell** is, first, a cell named `<Name>Tests` or `<Name>Test`; otherwise any cell whose name ends in Test or Tests and that imports a path ending in `/<Name>`.

When one exists, the cell header shows **▶ test**:
- It adds (or re-opens) the tests cell as a reference column with its preview on, and remounts that column's sandbox each press, so the tests run against the code as it is now.
- The tests column stands on its own, after other references: its results (the preview) come first; its code is hidden behind a **code** toggle.
- **tests** shows or hides the results column after a first run.

### 9.3 Explain and tutorial

**explain** and **tutorial** in the floating toolbar open the cell's ask panel (10.1) and fire a quick question:
- On a practice cell, the hidden reference is sent along as context: explain is told to teach the concept without showing or paraphrasing the solution's code (snippets of at most three generic lines are fine) and to suggest the first thing to write; tutorial builds the solution step by step, revealing it gradually.
- On any other cell, explain teaches the concept behind the cell itself, and tutorial builds it from an empty cell.
- If the cell already has a saved answer for that intent, the header button scrolls to it instead of asking again. The panel's own quick buttons always ask afresh.

### 9.4 Reference columns

Any cell can show other cells (from this notebook or any other) read-only beside it:
- **⊕ ref** opens the **reference picker** under the text row: a filter input ("filter by notebook or cell name…") and two columns, notebooks on the left (with matching cell counts) and the selected notebook's cells on the right (name plus the first line of its text). A notebook whose name matches keeps all its cells; otherwise only cells whose name matches remain. The current cell is never offered. Every other notebook is read once when the picker opens ("loading…" until then; "no matches" when the filter finds nothing). Escape or an outside click closes it. Picking a cell adds the reference (no duplicates).
- The referenced cell's **text** appears as a column beside this cell's text block: a header "<notebook> › <cell>" with collapse, **open that notebook** (↗) and **remove** (✕); then its text, or "(no text — its code is beside this cell's code)", "loading…", "notebook not found" or "cell not found".
- Its **code** appears as a column between this cell's editor and preview: a header (collapse caret, the cell name, a **preview** toggle, and a subtitle with its notebook), then a read-only editor with line numbers. With **preview** on, the referenced cell runs in its own sandbox, built with its own notebook's mode, links and settings, and its preview shows under its code. Without it, no bundler starts, so references are cheap.
- Collapsed references shrink to a strip. Both the collapsed and preview states are saved per reference.
- Referenced notebooks are cached and re-read when the listing reports a newer modification time.
- A backstage cell's text stays hidden from text columns, but its code column still shows.
- **References must follow their target.** They store a notebook file id and a cell id, for cells of the same notebook too. Renaming, moving or duplicating a notebook, or renaming a folder, must update them everywhere: in the original they keep the old path, and then read "notebook not found" or show the old copy. Storing an empty file id for "this notebook" settles the common case, including answer and tests columns.

---

## 10. Claude

All Claude calls go through the **Claude socket** service (10.4). There is no API key.

### 10.1 The per-cell ask panel

Opened with **ask** in the floating toolbar (or by explain/tutorial). It sits under the cell body.

**Head:**
- "ask about this cell" and a health indicator: "● claude" (green), "● claude: not running — starts on first question" (amber) or "● claude: checking…". Health is fetched when the panel opens.
- Quick buttons (pale blue): when a reference is known, "explain the concept" / "explain the task" and "tutorial"; then "explain this code" (or "explain my code" on a practice cell) and "explain the errors (n)", enabled only when the cell has TypeScript errors or the preview shows an error.
- "read aloud: on/off" (12px speaker icon): read every finished answer aloud.
- "arrows: on/off" (when there are answers; on by default, remembered per browser).
- **clear**: forget the saved answers and start a new conversation.
- ✕ close. Closing stops any read in progress.

**Log:** each turn shows the question (with an intent tag "explain" or "tutorial" when it came from a quick question, and a "▶ read" button once answered) over the answer:
- "waiting for Claude…" while queued;
- the answer streaming in as Markdown with a blinking ▍ cursor;
- a red error box on failure.
The newest answer stays scrolled into view while it streams. The log is at most 420px tall.

**Input:** a 2-row textarea, "Ask anything about this cell — why an error appears, what a line does, how to change it… (Ctrl+Enter to send)", and an **ask** button ("asking…" while busy). Ctrl/Cmd+Enter sends.

**Quick question texts:**
- explain this code: "Walk me through what this code does, step by step, and point out anything that is unusual or could be written more clearly." (css: "Explain what each rule in this stylesheet does and how a component would use these classes.")
- explain the errors: "Explain the TypeScript errors in this cell: what each one means, why it happens here, and how to fix it." (or, with only a preview error, "The preview shows an error. Explain what is causing it and how to fix it.")

**Request** (`POST /api/explain`) carries: the question; the cell's code, name, sandbox path and kind; its diagnostics (line, col, message, code); the preview's current bundler or runtime error; the linked cells' code (path and code each); the session id and whether to resume; the reference (name, code, task = its text block, hints, and `self: true` when the reference is the cell itself); and the intent.

**Sessions and saving:**
- One Claude session per panel. The first question starts a new session id; later ones resume it, so follow-ups ("and why does that fix it?") make sense.
- Successful answers are saved into the cell (`answers` plus `askSession`), so reopening the panel or reloading the page shows them instead of asking again, and follow-ups resume the saved session.
- On a failure the session is discarded and the next question starts a fresh one with full context.
- An answer that finishes after the panel was closed should still be saved; the original loses it.
- Only a failure to reach the service turns the health indicator to "not running". Other failures show in the turn alone.
- The request body is capped at 2,000,000 characters.

**Line references and arrows:**
- In answers, "line 12", "lines 3-5", "lines 3 to 5", "line 12:4" and "L12" become highlighted chips (blue, dashed underline). Hover brightens; click moves the editor's cursor to that line and centres it.
- With arrows on, an SVG overlay over the whole cell draws an arrow from each visible line reference to the end of that line in the editor. Each arrow is orthogonal: out to the right of the reference, along a vertical channel just past the further endpoint (channels staggered by 6px per arrow, up to six, so neighbours do not overlap), then left into the line end, with rounded 8px corners and an arrowhead.
- References scrolled out of the log, or whose line is outside the editor's visible area, get no arrow.
- Hovering a reference, or a line in the editor, makes that line's arrows bold and dims the others to near invisible.
- Arrows are re-measured on editor scroll, log scroll, window resize, cell resize, streaming text and editor edits.

### 10.2 What the per-cell prompt says

The server builds one prompt from:
1. Role: a patient programming tutor helping someone learn React and TypeScript in an interactive notebook; the cell's name, path and what kind of file it is (a React component in TSX; a plain TypeScript script; a CSS module whose default export is the class-name map; a Node server script that runs outside the browser sandbox).
2. Style: plain English; concrete, referring to line numbers and quoting exact identifiers; corrected code in short fenced blocks; under about 250 words (700 for a tutorial) unless the question needs more; Markdown with short paragraphs, "-" bullets, inline code and tsx fences; do not restate the whole file.
3. The intent rules from 9.3 (self-reference, practice exercise, or a plain question: prefer pointing at the learner's own code over handing over the reference; quote the reference only if the learner explicitly asks for the answer).
4. The question.
5. The cell's code with line numbers ("  12 | …"), at most 400 lines.
6. For a practice exercise: the exercise (the reference's text block, or "infer it from the reference solution"), the author's hints, and the numbered reference solution (at most 6000 characters), marked hidden from the learner.
7. Up to 30 TypeScript diagnostics as "line L:C — message (TSnnnn)".
8. The preview error, at most 2000 characters.
9. The cells it imports, at most 6000 characters in total. These must be the cells its import graph reaches, in every mode, with aliases resolved, and never a hidden answer (other than as item 6). The original sends every other cell in all-linked mode.

### 10.3 The notebook Ask Claude panel

A conversation about the whole notebook, separate from the per-cell panels, saved in the notebook file (`askThread`).

**Head** (small uppercase, muted):
- Title "ask Claude about this notebook" (or "ask Claude anything" in general mode) and a close ✕.
- A two-button toggle: **notebook** (every question sends the notebook's cells) or **general** (only the conversation so far). Remembered per browser.
- **blunt** toggle: answer in at most two sentences or one short snippet, no background or caveats. Remembered.
- **#** toggle: number the answers as well as the questions. Remembered.
- **explain it**: asks for a short overview ("at most 5 short bullets: what it covers and how the cells build on each other"). Disabled in general mode.
- **clear** (trash icon): after confirmation, deletes the notebook's saved questions and answers.

**Thread:** rows of "you" and "claude" turns. Questions are numbered 1, 2, 3 in a gutter; answers show the same number only with # on. Answers render as Markdown; an error shows in red; an empty answer shows the status ("starting Claude…", "queued, position n") or "…". The thread follows a growing answer unless the reader has scrolled up (more than 40px from the bottom). With more than one answer, floating ▲ ▼ buttons jump from one answer's top to the previous or next (smooth, or instant under reduced motion).

**Input:** a textarea that grows with its text up to 40% of the window ("Ask about this notebook… (Enter sends, Shift+Enter for a new line)", or "Ask anything…" in general mode), and **ask**, which becomes **stop** while busy (aborts the request; an answer with no text yet then reads "stopped").

**Request** (`POST /api/ask`): `{notebook (name), cells (text), question?, history [{role, text}], general?, blunt?}`.
- `cells` is every non-backstage cell as "## Cell i: <path or name>", its text block and its code in a fence. Hidden answers (`answerHidden`) must be left out as well; the original sends them.
- The server keeps the last 8 turns (1000 characters each), the first 60,000 characters of cells and the first 4000 of the question. The turns go along in both modes; the cells only in notebook mode.
- With no question it is the overview request; the thread then shows "Explain this notebook." as the question.
- The prompt tells Claude to work only from the material and what it knows (no tools, no files, no commands), to write for a side panel (plain and direct, no preamble or sign-off, 2–4 sentences or up to 5 bullets unless asked for detail), and to name a cell when it means one. Blunt mode appends an override for maximum brevity.

The panel is remounted per notebook, which also aborts an answer under way. Opening it from the top bar focuses its input.

### 10.4 The Claude socket client (server side)

- **Health:** a TCP connect to the socket port within 500 ms. `GET /api/explain/health` → `{up, url, dir}`.
- **Auto-start:** before a job, if the port is closed, run the socket service's own idempotent `ensure_server.py --port <port> --quiet` with python3, detached, waiting at most 20 s; then check the port again. If it is still down, fail with the start command in the message.
- **Protocol** (one job per WebSocket connection):
  - send `{prompt, sessionId, resume, model?}`;
  - receive `{type: "accepted"}` or `{type: "queued", position}`;
  - receive `{type: "assistant", message: {content: [{type: "text", text}]}}` repeatedly (streamed text);
  - finish with `{type: "result", is_error, result}` or `{type: "error", reason}`.
- Errors map to codes: `socket-down`, `claude-error`, `job-failed` (a "watchdog" reason reads "The Claude socket server timed out waiting for Claude."), `timeout` (5 minutes by default). A close before a terminal frame is a failure.
- **Streaming to the browser:** both `/api/explain` and `/api/ask` answer with Server-Sent Events, one JSON object per `data:` line:
  - `{type: "queued", position}`
  - `{type: "text", text}` (repeated; append)
  - `{type: "done", text}` (the whole answer; replaces the streamed text)
  - `{type: "error", error, code}`
- **Cancelling (Must):** when the browser disconnects from `/api/ask` or `/api/explain` (stop, closing the panel, leaving the notebook), the server ends the job by closing its WebSocket, whether the job is queued or running. Detect this from the response stream closing before it has finished; the request stream is already done once its body is read. In the original, stop only ends the display and the job runs on.

### 10.5 Markdown rendering

A deliberately small renderer for Claude's answers. It builds elements, never raw HTML, so model output cannot inject markup.

**Blocks:**
- Fenced code: the fence may be indented; the language is kept as a data attribute. A fence with no end runs to the end of the text, so a streaming answer renders properly.
- Headings, levels 1–4: 1–2 render as one size, 3–4 as a smaller one.
- Lists: "-", "*" or "•" for bullets, "1." or "1)" for numbers. A line indented two or more spaces continues the item above.
- Paragraphs: consecutive lines are joined with a space.

**Inline:** code first, then bold (`**`), then italic (`*`). Underscores are not emphasis.

**Not supported, shown as typed:** links, tables, quotes, rules, images.

**Line references** (10.1) are matched case-insensitively in text, never inside code: "line 12", "lines 3-5" (hyphen or dash), "lines 3 to 5", "lines 3 and 5", "line 12:4", "L12". The first number is the target.

The rebuild should also do these, which the original gets wrong:
- keep a numbered list's own numbers when a blank line or a code block interrupts it (the original starts again at 1, which spoils step-by-step tutorials);
- nest indented lists, and keep bullets and numbers apart when they mix;
- allow inline code inside bold.

---

## 11. Read aloud

### 11.1 What can be read

- A **text block** (▶ beside it on hover).
- A **per-cell answer** (▶ read beside its question), or every answer automatically as it finishes when "read aloud: on".
- One thing reads at a time; starting another stops the first, wherever it was.

### 11.2 Sentences and highlight

- Walk the rendered element's text nodes, skipping anything inside `<pre>` (code blocks are not read).
- Join them, inserting a virtual line break whenever the nearest block-level ancestor (p, li, h1–h6, pre, div) changes, so a sentence never spans two blocks.
- Split each line into sentences with the platform's sentence segmenter (fallback: a punctuation regex), trimming whitespace so the highlight hugs the words.
- Map each sentence back to a DOM range. The current sentence is highlighted with the CSS Custom Highlight API in pale yellow, without touching the markup; browsers without it still get audio. The sentence's element is scrolled into view (nearest).

### 11.3 Playback engine

- One reader for the whole page. Each sentence is an audio clip from `/api/speak?text=…&voice=…`.
- Clips are always rendered at 1× and sped up in the browser (`playbackRate`, pitch preserved), so one cached clip serves every speed and a speed change applies mid-sentence.
- The next sentence is preloaded while the current one plays. A run token discards callbacks from a stopped read.
- Pause, resume, stop, and **seek** to sentence i: while paused, seeking only moves the highlight (it plays on resume); otherwise it plays at once.
- A clip that fails to load marks the speech server down and stops. A play() refused by the autoplay policy sets the status to **blocked** ("click the page, then ▶").

### 11.4 Speech controls (top bar)

- **Playback** (only while reading): pause/play, a range slider over the sentences (dragging or arrow keys; the jump is applied once the slider rests for 150 ms, so scrubbing does not request every sentence), "i/n", and stop ■.
- **Status pill**: a dot and "speech" (green up; grey unknown), "speech: down" (red) or "speech: click the page, then ▶" (amber). Its tooltip gives the command that starts the speech server. Click re-checks. The status is polled every 15 s while any control is mounted.
- **Voice picker**: grouped by engine (for example Kokoro, Piper), loaded once the server is up; "voices…" or "no speech server" otherwise. With no stored choice it shows the server's default voice. Applies from the next sentence. Remembered.
- **Speed slider**: 0.5× to 2.5× in 0.05 steps, shown as "1.00×"; double-click resets to 1×. Remembered.

### 11.5 Server proxy

- `GET /api/speak?text&voice`: text trimmed and capped at 800 characters; forwarded as `/api/tts?text&voice&format=mp3&speed=1`; 30 s timeout; responds with the audio, cached publicly for a day, and an `X-TTS-Cache` header passed through.
- `GET /api/voices` → `{defaultVoice, voices: [{id, engine}]}`. The list is cached for 5 minutes; the default comes from the speech server's config (null if unavailable).
- `GET /api/speech/health` → `{up, url}` (TCP check within 400 ms).
- Errors are `{error, code}`: 400 `bad-request` (no text); 503 `tts-down` (with the start command), `tts-failed` (the server refused) or `timeout`.
- The speech server is **not** auto-started.

---

## 12. Other features

### 12.1 Snippets library

A rail with a filterable library of named code examples, shared by every notebook and stored in `notebooks/snippets.json`.
- Header: "snippets", a count ("n", or "shown/total" while filtering, "…" while loading) and a square + to add.
- A filter input ("filter — name, description or code"); every space-separated term must appear in the name, description or example.
- An inline form for add and edit: name, description, and a monospace example textarea; "add" or "save" (disabled without a name) and "cancel". Name and description are trimmed.
- A numbered, zebra-striped list. Each snippet: its number, its name (bold, one line), and hover actions **copy** (copies the example; "copied!" for 1.2 s), **edit** (✎) and **delete** (✕, confirms "Delete snippet <name>?" / "This removes it from the library for every notebook."). Below: the description and the example in a monospace box (at most 220px, scrolls). Clicking the head folds the example away.
- Empty: "No snippets yet — press ＋ to add one."; no match: "Nothing matches."
- Every change writes the whole list back. Write errors show in red under the filter.

### 12.2 Files flyout

Files on this machine, sliding in from the left edge (520px wide, 1040px when a preview sits beside the list; 0.2 s slide). Opening it focuses the search box. Closes on Escape, on its toggle, or on a click outside it.

**Head:** "files", then **back** and **forward** (Ctrl+Left / Ctrl+Right, except inside a text box that has text), **up one folder**, close.

**Places:** buttons **home**, **Downloads**, **project** (the app's root), then up to 8 **typed places**, each in its own tint with a × to remove it. A folder typed into the path box and loaded successfully (and not one of the fixed three) becomes a typed place.

**Path row:** an editable path (Enter loads it; a leading tilde means the home folder; relative paths are relative to the app's root) and **copy** (copies the current folder's path; "copied").

**Search row:** "Search names in this folder and below…" and **↑ up**. Searching (200 ms after typing stops; a newer keystroke cancels the walk under way) shows "searching…", then "n found", plus "(stopped early: <reason>; search a smaller folder)" when truncated.

**Sort:** "A–Z", "size", "date". The active sort shows ↑ or ↓; pressing it again reverses; another starts its usual way (A to Z, biggest first, newest first). Folders always stay above files; ties go by name (numeric-aware). Remembered.

**List** (zebra rows, numbered when "number every row" is on):
- a caret on folders opens them in place (indented 16px per level) and closes them again;
- a coloured type icon (folder amber, code violet, data green, doc slate, pdf red, image pink, media orange, archive brown, notebook teal);
- the name ("/" after folders) and, in search results, the folder it is in;
- meta: size (B/KB/MB, or KB with 1 KB as the minimum when that setting is on) and a relative time, with the full date in a tooltip. The relative time goes on to months and years.
- Clicking a folder goes into it; clicking a file previews it. Empty folder: "Empty folder."

**Preview:** the file name (plus "(first 200 KB)" when truncated); a placement switch **under / left / right** (remembered); **copy path**; **insert path** (puts the path, as a quoted string, at the cursor of the cell editor last typed in, then closes the flyout; disabled when there is none); ×. Binary files show "Not a text file, so there is nothing to show."; text shows in a `<pre>`.

The current folder is remembered across reloads; back/forward history lasts until reload.

### 12.3 Dialogs

- Every confirmation, prompt and alert is an in-page modal, never the browser's native ones.
- Callers await `confirm(title, message?, confirmLabel?, danger?)` → boolean, `prompt(title, message?, initial?, placeholder?, confirmLabel?, validate?)` → string or null, and `alert(title, message?)`.
- One host shows queued requests one at a time.
- Look: at most 420px wide, rounded 10px, a soft shadow, a dim backdrop; a 15px title, a 13px muted message, a full-width input, actions on the right ("Cancel" and the confirm label; alerts show only "OK").
- Prompts select their initial text so typing replaces it, and validate inline: an error message under the field keeps the dialog open (for example "A notebook with that name already exists."). The confirm button is autofocused for confirms and alerts; the input for prompts.
- Escape, a click on the backdrop, or Cancel resolves as cancelled. Danger turns the confirm button solid red.

### 12.4 Tailwind class completion

Active only when the notebook has Tailwind on, and never in css cells. While active it replaces the editor's other completion sources.

**Where it offers classes.** The cursor must be between the quotes of a string or template that is:
- the value of a `className` or `class` attribute; or
- an argument of a class-joining helper: `cn`, `cx`, `clsx`, `classnames`, `classNames`, `cva`, `tw`, `twMerge`, `twJoin`. The helper is recognised by the last part of its name (so `utils.cn` counts), and may also be a template tag.

The string may sit inside arrays, objects, conditionals, logical or other binary expressions, templates and arrow functions. The search looks at most 10 syntax levels up.

**When.** The word being completed runs from the last space, tab or line break to the cursor. Nothing is offered:
- inside a template's `${…}` expression;
- inside an unfinished arbitrary value (`[…`);
- on an empty word, unless completion was asked for with the keyboard or the word follows a variant.

**Matching and order:**
- Variants are split off at the last ":" outside square brackets; the rest is matched against the utilities.
- The catalogue (about 23,000 utilities) is first narrowed by a plain substring test, so typing stays quick.
- Utilities come before variants; negative utilities rank lower.
- Choosing a variant inserts it with its colon ("hover:") and reopens the list for what follows.
- After "/", the list is that class's own modifiers (for example the opacity steps of a colour).

**Display:** no type icons. Colour utilities show a small swatch, found by the longest theme colour name in the class, with or without a "/50" ending. An info popup shows the CSS the class generates, in 11px monospace, at most 460px wide. It is fetched on demand and cached per class.

**Catalogue:** `GET /api/tailwind/classes`, fetched when the first editor with Tailwind mounts, and tried again later if that fails. The server builds it once (about 1 s) from the installed tailwindcss design system (its theme and utilities) and keeps it in memory, so it matches the installed version. A failed build is retried on the next request. It holds:
- `classes: string[]`: every utility;
- `mods: string[][]`: the distinct modifier lists;
- `classMods: number[]`: for each class, its index in `mods`, or -1 for none;
- `variants: string[]`: bare names such as hover, group-hover, md;
- `colors: {name: value}`: theme colours.

**Generated CSS:** `GET /api/tailwind/css?c=<class>[,<class>…]`, at most 20 classes, restricted to a safe character set. The answer must have one entry per class asked for, in order, with null for an unknown or refused one. Commas inside arbitrary values must survive, so repeat the parameter instead of splitting on commas.

### 12.5 Notebook management flows

- **New notebook:** prompt "New notebook" (or "New notebook in <dir>/"), initial "Untitled", placeholder "Name, or folder/name for a subdirectory". A name containing "/" puts it in that folder, and only the last part becomes the display name. Validation rejects an empty name or one whose file exists. The new notebook has one starter component cell, all-linked mode, strict on, Tailwind off. Then it opens.
- **File names:** each "/"-separated segment is trimmed, characters other than word characters, spaces, "." and "-" become "-", leading and trailing dashes are dropped, at most 60 characters; empty, "." and ".." segments are removed; an empty base becomes "untitled". The suffix `.notebook.json` is added.
- **Rename:** prompt with "Name, or folder/name to move it". Write the new display name (never including the folder) into the file, then move the file to match. If it was open, reopen it at the new path. References to it follow (9.4).
- **Move:** prompt "Move "<name>" to folder", initial the current folder, blank for the top level; folders are created as needed.
- **Duplicate:** "<name> copy", "<name> copy 2" … in the same folder; opens the copy. The copy gets fresh cell ids, with practice links and its references to its own cells mapped to them, and no Claude sessions, so nothing is shared with the original.
- **Delete:** confirm "Delete "<name>"?" / "The file <file> will be removed from disk." (danger). If it was open, open the most recent remaining notebook.
- **New folder:** prompt "New folder", "folder, or parent/folder to nest it"; segments must start with a word character and contain only letters, digits, spaces, ".", "_" and "-"; must not already exist.
- **Rename folder:** every notebook inside moves with it; cannot move a folder inside itself or onto an existing one. The open notebook follows.
- **Reveal:** open `notebooks/` (or a subfolder) in the desktop file manager (`xdg-open`, `open` or `explorer`). Only a browser on the same machine may trigger it; otherwise the banner explains "This only works when the browser is on the same machine as the dev server."

### 12.6 Theme

- Light and dark themes. The choice is stored per browser; with no stored choice the OS preference applies and is followed live.
- The current theme is set as a `data-theme` attribute on the root element; the sandbox editors and previews use the matching Sandpack theme.

### 12.7 Legacy migration

Earlier versions kept notebooks in browser storage under one key. On a start with an empty `notebooks/` directory, each stored notebook is written to a file (all-linked mode, default settings) and the old key is removed.

### 12.8 Claude-in-Browser jump (machine convention)

Ctrl+click (Cmd+click; also the macOS Ctrl+click context menu) on the top-bar brand cancels the whole gesture in the capture phase and jumps to this project's tile in the "Claude in Browser" tool:
1. `POST /api/cib/focus`. The server reads a launcher token from a file in <config-dir> when asked, never sends it to the browser, and asks the local launcher service (default port 16012) to focus the tile for this project's directory, with a 20 s timeout.
2. If that fails, the page posts directly to the tool's host (`localhost:3131/goto?dir=…`, no-cors).
At most one jump per 500 ms. Plain clicks are untouched. This is optional machine integration, not a core feature.

---

## 13. Data model, persistence and API

### 13.1 Files on disk

Everything lives under `notebooks/` in the app root:

| Path | Contents |
|---|---|
| `notebooks/<folders…>/<Name>.notebook.json` | One notebook (13.2). Pretty-printed JSON (2-space indent) with a trailing newline. |
| `notebooks/snippets.json` | `{snippets: [{id, name, description, example}]}`. Missing file = empty list. |
| `notebooks/.deps/` | A private npm package (`notebook-deps`) where package types are installed, plus `.types-cache/<pkg>.json` bundles. |
| `notebooks/.run/<cellId>.mts` | The code of each server cell as last started. |

Dot-folders are never listed as notebook folders.

Notebook paths are validated on every request: the base name must match "starts with a word character, then word characters, spaces, dots or dashes, ending in `.notebook.json`"; every folder segment must start with a word character and contain only word characters, spaces, dots and dashes. Nothing may resolve outside `notebooks/`.

### 13.2 Notebook file

Top-level fields:
- `name: string`: display name (falls back to the file's base name).
- `mode: "linked" | "directory" | "project"`: default "linked".
- `cells: Cell[]`: in project mode, metadata only (no `code`).
- `askThread: AskTurn[]`: the notebook Ask Claude conversation.
- `textEditAll: boolean`: every text block open for editing.
- `tailwind: boolean`: load Tailwind into previews.
- `strictMode: boolean`: default true (absent in older files means true).
- `previewMinHeight: number`: px; 0 = default.
- `projectDir: string`: absolute path (project mode).
- `projectFilter: string`: the cell filter (project mode).
- `projectRoot: string`: "" auto, "none", or a relative path (project mode).
- `projectExtra: string[]`: files forced in despite the skip rules (project mode).
- `projectOpen: string[]`: files opened from the tree, in opening order (project mode).

Returned by the server on read but never stored: `projectAssets: {sandboxPath: text}`, `projectAliases: {prefix: sandboxPrefix}`, `projectFiles: string[]`, `projectError: string`.

Cell fields:
- `id: string`: a UUID, or a path-derived id in project mode.
- `name: string`: module name.
- `code: string`.
- `kind: "component" | "script" | "css" | "server" | "text"`.
- `dir: string`: directory tag ("" = root).
- `path: string`: project-relative file path (project mode), else "".
- `note: string`: the text block above the cell.
- `collapsed: boolean`.
- `showConsole: boolean`.
- `consoleSide: "" | "right" | "below" | "dock"`: "" follows the notebook-wide setting.
- `answerHidden: boolean`: a hidden reference answer.
- `hint: string`: author hints for practice, one per line.
- `practiceOf: string`: id of the reference cell, for a practice cell.
- `practiceCollapsed: boolean`: practice cells folded under this reference.
- `answers: {question, answer, intent?: "explain" | "tutorial"}[]`: saved ask-panel answers.
- `askSession: string`: the Claude session id those answers belong to.
- `manualRun: boolean`: heavy cell.
- `previewHeight: number`: px; 0 = use the notebook setting.
- `hidden: boolean`: backstage.
- `refs: {file, cellId, collapsed?, preview?}[]`: reference columns.

Ask turn fields: `id: string`, `role: "you" | "claude"`, `text: string`, `error?: string`, `at: number` (epoch ms).

**Normalisation on load (Must).** Files may be hand-edited or written by older versions, so every read fills in missing fields with defaults and drops malformed entries:
- the legacy cell field `label` becomes `name`;
- names are cleaned and made unique (not in project mode, where the file name is the name);
- unknown kinds become component; unknown console sides become "";
- answers without string question and answer are dropped; refs without string file and cellId are dropped;
- ask turns with an unknown role are dropped; missing ids and times are filled;
- relative sibling imports are made absolute (not in project mode).

A file that cannot be parsed is still listed (with its base name and 0 cells) so the user can see and fix it.

### 13.3 Browser storage (per-user preferences)

| Key | Meaning |
|---|---|
| `rn:theme` | light or dark |
| `rn:wide`, `rn:fit`, `rn:wrap`, `rn:follow` | layout toggles (on/off) |
| `rn:consoleSide` | below, right, column or dock |
| `rn:compileMode` | auto, manual or save |
| `rn:recompileScope` | all or cell |
| `rn:typecheck` | on/off |
| `rn:defaultCell` | default template id |
| `rn:explorer`, `rn:explorer-width`, `rn:project-tree`, `rn:toc`, `rn:snippets`, `rn:askRail` | panels shown, left column width |
| `rn:collapsedDirs`, `rn:collapsedVfs`, `rn:collapsedProjectTree` | collapsed folders in the three trees |
| `rn:scroll:<file>` | scroll position per notebook |
| `rn:explainArrows`, `rn:readAloud` | ask panel toggles |
| `rn:ttsVoice`, `rn:ttsRate` | read-aloud voice and speed |
| `rn:ask-general`, `rn:ask-blunt`, `rn:ask-answer-numbers` | notebook Ask Claude toggles |
| `rn:filesMinKb`, `rn:filesNumbered` | files flyout settings |
| `rn:filesPath`, `rn:filesPlaces`, `rn:filesSort`, `rn:filesPreview` | files flyout folder, typed places, sort, preview placement (the original uses other names, see 18) |

All storage access must be wrapped, so blocked or full storage only loses preferences. Put it behind one small helper; the original wraps only some of it.

### 13.4 HTTP API

All endpoints are JSON unless noted. Errors are `{error}` (plus `code` where stated) with a 4xx or 5xx status.

**Request guard (Must), on every `/api/*` route, reads included:**
- Accept only **local requests**: the socket's remote address is loopback, the `Host` header is the app's own localhost name and port, the `Origin` header is absent or exactly the app's own origin, and `Sec-Fetch-Site` is absent, "same-origin" or "none". Anything else gets 403 "Only available on this machine".
- A request with a body must have `Content-Type: application/json`; otherwise 415. Cap body sizes.
- A `GET` never changes anything: no installs, no processes, no writes.
- Put the guard in one place, ahead of all routes, so a new route cannot miss it. This matters most for the routes that run code, install packages, read files or change project files.

**Notebooks** (`/api/notebooks`; `:file` is the URL-encoded file id):
- `GET /api/notebooks` → `{notebooks: [{file, name, cellCount, mode, modified (mtime ms)}], dirs: [folder ids]}`. Notebooks newest first; folders sorted.
- `GET /api/notebooks/:file` → the notebook (in project mode merged with a fresh scan). Header `X-Notebook-Mtime`.
- `PUT /api/notebooks/:file` with the whole notebook as the body → `{file, conflicts: [paths]}`. Creates folders as needed. Request header `X-Notebook-Mtime`: if the file's current mtime differs, refuse with 409 "Notebook changed on disk since it was loaded", before writing anything. The rebuild must require the header when the file exists (the original then writes unchecked), and refuse a create when the name is taken. In project mode the body also carries the file versions of 7.4. Responds with the new mtime in the same header.
- `DELETE /api/notebooks/:file` → `{ok}`.
- `POST /api/notebooks/:file/rename {file: target}` → `{file}`. 409 "A notebook with that name exists".
- `POST /api/notebooks/mkdir {dir}` → `{dir}`.
- `POST /api/notebooks/rename-dir {from, to}` → `{dir}`. 409 if the target exists; 400 "Can't move a folder inside itself".
- `POST /api/notebooks/reveal {dir?}` → `{ok, dir}`. 500 "No file manager available".
- Project mode (each 400 "Not a project-mode notebook" otherwise):
  - `POST …/:file/project-rename {from, to}` → `{ok}`;
  - `POST …/:file/project-duplicate {path}` → `{path}`;
  - `POST …/:file/project-create {path, content?}` → `{ok}`;
  - `POST …/:file/project-delete {path}` → `{ok}`.
  - Every path must stay inside the project directory after symlinks are resolved. The same goes for scan reads and for writes on save.
- 400 "Invalid notebook filename" for a bad path; 404 "Notebook not found".

**Types:**
- `GET /api/types/libs` → `{files: {"/lib/<name>": text}}`.
- `GET /api/types/pkg/<name>` → `{pkg, version, files: {"/node_modules/…": text}, packages: [names]}`. 400 for an invalid npm name. `packages` must list only packages whose files are in the answer. Returns what is on disk; 404 when not installed.
- `POST /api/types/install {pkg}` → the same shape, after installing under the rules in 8.3.

**Tailwind:** `GET /api/tailwind/classes` → `{classes, mods, classMods, variants, colors}`; `GET /api/tailwind/css?c=a&c=b` → `{css: [string|null]}` (12.4).

**Claude:**
- `GET /api/explain/health` → `{up, url, dir}`.
- `POST /api/explain` (body in 10.1) → SSE stream (10.4). 400 if there is no question.
- `POST /api/ask` (body in 10.3) → SSE stream.

**Speech:** `GET /api/speak`, `GET /api/voices`, `GET /api/speech/health` (11.5).

**Server cells:**
- `POST /api/node/start {id, code}`: write the code to `notebooks/.run/<id>.mts`, stop any previous process for that id, and start `node --no-warnings <file>` with the app root as working directory (so the app's packages resolve) and colour output off → status.
- `POST /api/node/stop {id}`: SIGTERM, then SIGKILL after 1.5 s if still alive (it is the app's own child) → status.
- `GET /api/node/status?id=` → `{running, pid, exitCode, log: [lines]}`.
- Ids are 1–80 word characters or dashes. Output (stdout and stderr) is split into lines and kept in a ring buffer of 400 lines, with "[notebook] started pid N" and "[notebook] exited (code N | SIGNAL)" markers. All server-cell processes are stopped when the dev server closes.

**Snippets:** `GET /api/snippets` → `{snippets}`; `PUT /api/snippets {snippets}` replaces the list (entries without an id are dropped; every field coerced to a string).

**Files on this machine:**
- `GET /api/files?path=` → `{path, root (app root), home, entries: [{name, kind: "dir"|"file", size, mtime}]}`. Hidden entries skipped; folders first, then by name; broken links skipped.
- `GET /api/files/read?path=` → `{path, text, truncated, size, binary}`. At most the first 200,000 bytes; `binary` when the bytes read contain a NUL.
- `GET /api/files/search?path=&q=` → `{path, results: [{name, path, rel, kind, size, mtime}], truncated, reason}`. Every word of `q` must appear in the path relative to the searched folder. Breadth-first (shallow folders first), skipping hidden folders, `node_modules` and `__pycache__`, not following symlinks, stopping at 200 results ("first 200 shown") or 5 s ("out of time"), and stopping when the browser disconnects.
- Paths: a leading tilde means the home folder; absolute paths are taken as given; anything else is relative to the app root. 404 when missing.

**Machine integration:** `POST /api/cib/focus` → `{success, …}` or 502 `{success: false, error}` (12.8).

---

## 14. Saving, concurrency and live updates

There is no push channel between tabs. Instead:

**Autosave.**
- Any change to the open notebook marks it "saving…" and schedules a write 600 ms after the last change. A load from disk does not trigger a save.
- A cell update whose values are identical to the current ones is ignored, so an editor echoing reloaded code never rewrites the file.
- The pending save is flushed before opening another notebook, before renames, moves and folder renames, and on page hide (with `keepalive`, so it outlives the page).
- After a successful save the notebook list is refreshed (cell counts and dates).
- **One write at a time per file (Must).** If a change arrives while a save is under way, wait for it, take its new mtime, then save again. Otherwise a tab can be refused for its own earlier write.
- **No edit is dropped (Must).** An edit stays pending until the server confirms it. A failed save is retried (with growing pauses, and on the next change). If the flush before opening another notebook fails, say so and stay, or let the user choose to leave without saving. Conflicts reported by a flush are shown like any others.

**Optimistic concurrency (Must).**
- The client remembers, per file, the mtime from the last read or write and sends it with every write.
- If the server refuses with 409 (another tab, an editor or a script changed the file), the client reloads the disk version and shows "<file> changed on disk — reloaded it; your last edit here was not saved." The message must survive the reload (4.6). The rebuild should keep the refused edit and offer it, for example as a copy.
- Any other failure shows "save failed".

**Project files.** Edits made to project files outside the notebook are protected separately: a cell write onto a file that has changed since this client loaded it is skipped and reported as a conflict (7.4). **⟳ rescan** loads the disk version.

**Manual refresh.** The explorer's ⟳ re-lists notebooks; files moved by hand on disk appear then. Reference columns re-read their notebooks when the listing shows a newer mtime.

---

## 15. Visual design conventions

### 15.1 Principles

- A quiet, light, tool-like look: white panels on a very light grey page, thin grey lines, one blue accent.
- **Square, flush button rows** in every header and toolbar: neighbours share a single border line; the hovered or active button is raised above its neighbours. Buttons elsewhere (dialogs, panels) have 6px corners.
- **Cells as one column of cards:** each card is square-cornered, with only the first card's top corners and the last card's bottom corners rounded (10px), so the notebook reads as one stack.
- **Numbered lists** everywhere: notebooks, contents, snippets, project files, cells ("[i/N]"), question numbers. Numbers are muted monospace.
- **Zebra rows** in the snippets list and the files flyout.
- **Thumb-only scrollbars:** transparent track, a grey thumb at 45% opacity with 10px rounded ends, vertical bars 20px wide, horizontal 16px. Thin auto scrollbars in Firefox.
- Controls that would clutter stay hidden until hover: the floating learning toolbar, notebook row actions, folder actions, snippet actions. They fade in over 0.3–0.35 s and keep their space so nothing jumps.
- Tooltips on every icon and toggle, written as full sentences that state the current state and what a click does.
- Calm motion: hover colour changes 0.18 s; flyouts slide 0.2 s; the quiz slide 0.35 s; smooth scrolling, instant under reduced motion. The rebuild should respect reduced motion everywhere; the original does so only for the answer jumps and the recent flyout.
- Light and dark themes, switchable, following the OS until chosen.

### 15.2 Type

- UI: the system font stack (-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif).
- Monospace (ui-monospace, SF Mono, Menlo, Consolas) for: cell names, directory tags, extensions, indices, file ids, rail titles, settings headings, numbers, diagnostics, snippets, the collapsed-cell preview.
- Sizes: brand 20px bold; notebook title 28px bold; empty-state title 22px; dialog title 15px; text blocks 14px (line height 1.55); default buttons and cell names 13px; header toggles, rail entries' text, meta lines and settings rows 12px; counts, indices, pills, inline logs and diagnostics 11–11.5px; rail kind tags 10px.

### 15.3 Colour

**Light tokens:**

| Role | Value |
|---|---|
| page background | `#f4f5f7` |
| panels, cards, top bar | `#ffffff` |
| header strips (cell, rail headers) | `#fafbfc` |
| ink | `#1a1d21` |
| muted text | `#5b636d`, lighter `#7a828c`, faint `#8a919b`, placeholder `#b0b6be` |
| lines | `#dde0e4` (outer), `#eceef1` and `#f2f3f5` (inner), control borders `#c8ccd2` |
| hover fill | `#eef0f3` (rows `#f7f8fa`) |
| accent (primary buttons, current-row bar, arrows) | `#3b7ddd`, hover `#2f6ac4` |
| active toggle | fill `#e3ecfd`, border `#8fb0ec`, text `#24457e` |
| current row | fill `#e9f0fd` with a 3px inset accent bar on the left |
| link pills, line refs, quick buttons | fill `#e3ecfd` / `#eef3ff`, text `#24457e`, border `#c9d8f5` |
| danger | text `#b42318`, fill `#fde8e8`, border `#e3a0a0`; solid `#d92d20` |
| saving | amber `#8a6d1f` |
| ok | `#1f7a3a` (copied check), `#2e9e5b` (speech up), `#16a34a` (claude up) |
| warn | `#d99a1b` (speech blocked), `#b45309` (claude down) |
| read-aloud highlight | `#ffe98a` |
| console calls in code | bold `#1a56db` |
| inline log chip | text `#1c3d73`, fill `#eaf1fd`, border `#c5d8f7`, badge `#1a56db` with white "›_"; warn amber (`#fff6dc`, badge `#c27c00`); error red (`#fdecec`, badge `#c62828`) |
| practice bracket | `#c9d8f5` |
| hidden answer strip | diagonal stripes of `#fafbfc` and `#f1f3f6`, 10px each |

**File type icon colours:** folder `#c79a1e`, code `#8a63c9`, data `#2f9e6e`, doc `#5f7f9e`, pdf `#d05248`, image `#d0739b`, media `#d9822b`, archive `#a0795a`, notebook `#1f9aa8`.

**Dark theme.** Derive every colour from the light one by an HSL lightness flip, keeping hue and roughly keeping saturation:
- neutrals (saturation under 0.18) invert into a compressed range, so white becomes about `#141414`–`#181b21` and black becomes a light grey (`#ccd1d7`);
- mid-strength accents (lightness 0.33–0.68) keep their lightness, nudged up 0.06 (max 0.72), so blue stays blue (`#5c90db`, with dark text on primary buttons);
- pale tints become deep tints of the same hue (the active toggle fill becomes `#0a2250`);
- dark accent text becomes light.

The original generates its dark stylesheet from the light one with a script; a rebuild should use colour tokens and two token sets instead. A few hand-written dark tweaks cover the explorer action buttons, the files flyout and Claude's turns in the Ask Claude panel.

### 15.4 Components

- **Buttons:** 13px, 5×10px padding, 1px `#c8ccd2` border, white fill; hover `#eef0f3`; disabled 40% opacity. Primary: accent fill, white text. Danger: red text and pale red fill on hover; solid red when primary.
- **Header toggles:** 28px tall, 12px text, square, flush.
- **Cell header buttons:** 24px tall, 12px text, 0 8px padding, square.
- **Floating learning groups:** white, square, with a soft shadow (0 2px 6px at 8% black), positioned 33px above the header's top-right corner.
- **Cell card:** white, 1px `#dde0e4` border, a faint shadow (0 1px 3px at 5%), 20px gap between cells. The sandbox's own frame is removed so edges are not doubled.
- **Text block:** borderless; a 6px rounded hover tint; the editing textarea has a blue border.
- **Links row:** 11px on `#f7f9fc`, with pill-shaped (10px radius) name chips.
- **Banners:** 8px corners, 10×14px padding, 13px text.
- **Rails:** 44px headers on `#fafbfc` with a monospace title and a count; entries 8×12px with a hairline divider.
- **Kind tags:** 10px text on `#eef0f3`, 4px corners.
- **Speech pill:** 8px dot plus label; border shown only on hover.
- **Settings popover:** 320px, square, 1px border, shadow 0 8px 24px at 14%.
- **Dialog:** 420px max, 10px corners, shadow 0 16px 48px at 22%, backdrop 35% dark.
- **Files flyout:** white, right border, shadow 4px 0 18px at 14%.
- **Ask Claude panel:** white with a thick 10px light-grey (`#e6e9ed`) frame and 16px padding; uppercase 11px head with 0.06em letter spacing. Questions are `#fafbfc`, answers a warm `#fffaf0`, joined edge to edge with their question; numbers are 15px accent blue on `#e9f0fd` in a 32px gutter.
- **Server panel:** dark in both themes (`#1e1f22`, bar `#26282c`), 12px text, green dot `#3ddc84`, errors `#ff8a80`.
- **Column shares:** code 3 parts, preview 2; a reference column 3, or 5 with its preview on; a tests column 2, or 5 with its code shown.
- **Console dock:** white, 1px top border, a light grey tab strip.
- **Line arrows:** 1.5px accent strokes at 55% opacity; hot 2.5px at 100%; dim 8%.

### 15.5 Layout metrics

- Top bar padding 10×20px, items 12px apart.
- Left column 280px default (200–640).
- Contents rail 260px; snippets rail 300px; Ask Claude panel 340px.
- Notebook column max 1220px; padding 24/20/80px (wide: 16/12/80px).
- Fixed pane height 340px; default preview minimum 160px; console below a cell 140px; console dock 240px (and 330px extra bottom padding on the pane).
- Files flyout 520px (1040px with a side preview).
- Practice indent 36px.
- Right rails hidden under 1200px; one column under 900px.

### 15.6 App mark

The favicon is a blue (`#3b7ddd`) rounded square (7/32 corner radius) with a white atom: three ellipses (rx 11, ry 4.3 on a 32 grid, 1.6px stroke) at 0°, 60° and 120°, and a white nucleus dot. The top-bar brand should use this mark beside the name.

---

## 16. Non-functional requirements

### 16.1 Local only, no auth

- The app binds to localhost on one port (the original uses 5177; pick an unused high port and record it). It has no login and is single-user.
- No secrets: Claude access goes through the local Claude CLI via the socket service.
- Every endpoint accepts requests only from the app's own page on this machine (13.4). With no login, this guard is the only thing between any website the user visits and the machine, so it must be tested for every route, including cross-site form posts.
- Preview code is untrusted. It must not be able to reach the app's own API, directly or through the localhost fetch bridge (6.6).
- Project mode refuses the folders listed in 7.1 after resolving symlinks, and never reads or writes outside the chosen directory.
- External processes the server may start:
  - `npm install` in `notebooks/.deps/` (types);
  - `node` for server cells;
  - python3 with the Claude socket's `ensure_server.py` (detached; it outlives the app);
  - the desktop file manager (detached).
- The app must never kill processes it did not start. Server-cell processes are tracked by the child handle the server spawned; they are signalled only through that handle and stopped when the dev server closes.

### 16.2 Launcher convention

The app root has two files:
- **`startup-ui.sh`**, an idempotent launcher that sources the machine's shared startup-ui helper library rather than re-implementing it:
  - no argument: start the server if it is not up, then open the browser;
  - `--status`: exit 0 if up, 1 if down;
  - `--stop`;
  - `--port`: print the port;
  - `-f`: force a restart;
  - `NO_OPEN=1`: headless.

  It runs the dev server with the port fixed and strict (it must exit, not hop to the next port, when the port is taken).
- **`startup-ui.notes.md`**:
  - its first `PORT: <n>` line is machine-read by tooling;
  - it also covers the URL, how to start, stop and check status, the log file, the companion services (speech server and Claude socket, their ports, whether they auto-start, how to start them), environment overrides, the server-cell notes (`notebooks/.run/`, the example server's port) and the localhost-fetch caveat.

The server is started **detached** and logs to `vite-dev.log` in the app root. Startup failures land there, not in the terminal.

### 16.3 Configuration (environment)

| Variable | Purpose | Default |
|---|---|---|
| PORT | the app port (launcher) | 5177 |
| CLAUDE_SOCKET_HOST, CLAUDE_SOCKET_PORT, CLAUDE_SOCKET_URL | the Claude socket service | 127.0.0.1, 8787, ws://host:port |
| CLAUDE_SOCKET_DIR | where its `ensure_server.py` lives | searched in a few known places |
| CLAUDE_SOCKET_TIMEOUT_MS | per-job limit | 5 minutes |
| TTS_HOST, TTS_PORT, TTS_URL | the speech service | 127.0.0.1, 4006 |
| TTS_TIMEOUT_MS | per-sentence render limit | 30 s |
| SLICKRUN_PORT | the launcher service for the Claude-in-Browser jump | 16012 |
| STARTUP_UI_LIB | path to the shared launcher library | the machine default |

### 16.4 Robustness

- Every notebook read is normalised, so hand-edited and old files open.
- Autosave survives switching notebooks and closing the tab (flush with keepalive). Browsers limit the size of keepalive requests, so large notebooks need a fallback, such as a draft in browser storage.
- Stale writes are refused (mtime check) and project-file conflicts are reported, never silently overwritten.
- The type checker never blocks the preview; an untyped or uninstallable package degrades to `any`.
- A failed Claude turn resets the session so the next question starts clean.
- Health checks (Claude, speech, server cells) tolerate the dev server or a companion being away, keeping the last known state.
- Editor decorations (error line, inline logs, lint marks) are always clamped to the current document, so a shrinking document can never crash the editor.
- Editor extensions and keymaps must be created once per editor mount. Handing a changed extension list to a live editor would add a second copy (doubled keymap, conflicting autocompletion config) and can take the page down during hot reload.

### 16.5 Performance

- Collapsed cells and hidden answers mount no sandbox. Reference columns start a bundler only when their preview is on.
- Typing never remounts a sandbox (5.10); keystrokes reach state immediately, disk writes are debounced (600 ms).
- Linked-file updates are skipped when their content hash is unchanged.
- Console values are size-guarded (5.11); inline logs are batched per frame.
- Prettier, the TypeScript worker and the Tailwind catalogue load lazily.
- Package types are fetched once per page load; checking itself is fully in the browser.
- The notebook list reads every file to count cells; acceptable for hundreds of notebooks.

---

## 17. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton, files and launcher.**
- A Vite dev server with a notebooks middleware: list, read, write, delete, rename, folders, path validation.
- `startup-ui.sh` and the notes file, detached logging.
- Top bar, Notebooks panel (grouped, numbered, rename/move/duplicate/delete, folders, recent flyout), in-page dialogs.
- The request guard (13.4), ahead of every route.
- `?nb=` routing with history, scroll memory, autosave with flush and mtime conflict handling, normalisation.

Exit: notebooks can be created, organised and edited as plain JSON files, safely across two tabs.

**M2. Cells with live previews.**
- Sandpack cells (component kind), text blocks, add/move/delete/collapse, templates menu.
- The compile modes and Ctrl+S, the Run bar, in-place dependency updates.
- Fixed and fit sizing, preview heights, wrap, follow, wide.

Exit: a notebook of independent components previews as you type without dropped keystrokes.

**M3. Linking.**
- All-linked and directory modes, link resolution, the links row, transitive graphs, link sync and recompile scope.
- Rename and directory relinking, mode switching with import rewriting, bare-name link handling.
- The virtual files tree.

Exit: editing a cell updates every preview that imports it.

**M4. Other kinds and the console.**
- Script, css and server cells (with the Node runner and server panel); the localhost fetch bridge with its frame and port limits.
- Console placements (below, right, column, dock), the clearing rule and size guard, inline logs and the console-call highlight.
- Tailwind and strict-mode toggles.

Exit: a component cell can call a server cell's API; logs appear beside their lines.

**M5. Type checking.**
- The worker and libs endpoint, package-type installation and caching, css-module declarations.
- Lint marks, the error count, the diagnostics list, the error line, status in the top bar.

**M6. Learning tools.**
- Quiz and hint with starters and the slide animation; hidden-answer strip, answer column, practice folding.
- Tests cells; reference columns and the picker; backstage rows; the contents rail.

**M7. Claude.**
- The socket client with auto-start; `/api/explain` and `/api/ask` with SSE.
- The per-cell ask panel with saved answers, quick questions, line references and arrows.
- The notebook Ask Claude panel.

**M8. Read aloud.** The speech proxy, sentence segmentation and highlight, the playback engine and the top-bar controls.

**M9. Project mode.**
- Directory validation, scanning, aliases and assets, metadata merge, write-back with conflicts.
- The project bar (filter, root, rescan), the root wrapper, the project files panel, opening/creating/duplicating files, text cells.

**M10. Extras.**
- Snippets rail; files flyout; Tailwind completion; format and compact; settings popover; dark theme; legacy migration; the Claude-in-Browser jump.

---

## 18. Known oddities not to copy

### 18.1 Saving and data

- **Warnings that vanish.** The messages about a stale write and about project-file conflicts are set, then cleared at once by the reload or list refresh that follows. Keep them up (4.6).
- **Edits lost on a failed flush.** Opening another notebook drops the pending save before it is confirmed; if that write fails, the edit is gone and the status goes back to saved. A failed autosave is not retried until the next change. See 14.
- **Overlapping saves.** A save that starts while another is under way sends the old mtime, so a tab can be refused for its own write. See 14.
- **A stale project-mode save still writes files.** On PUT, the project files are written before the notebook's mtime check can refuse the request with 409. Check first, then write (7.4).
- **Project conflict detection forgets.** Its baseline lives in server memory and is renewed by any scan, so after a server restart, or once another tab has read the notebook, an old edit can overwrite a newer file. Files deleted elsewhere come back on the next save. See 7.4.
- **A failed scan can wipe metadata.** It is returned as an empty cell list, and a later save can store that list over the notes, answers and flags. See 7.3.
- **Folder names are cleaned in project mode**, so a file in `app/(auth)/` is recorded under `app/auth`. Renaming it, or adding a cell below it, then uses the wrong folder. See 5.7.
- **References do not follow** renames, moves, folder renames or duplicates, and duplicated notebooks share cell ids, server processes and Claude sessions with the original. See 9.4 and 12.5.
- **Folder in the display name.** A notebook created as `folder/Name` keeps the whole text as its display name, and moving it later nests it wrongly. See 12.5.
- **Old notebook files** lack newer fields until they are next saved. Normalisation covers it, but a rebuild could write a schema version to make migrations explicit.
- **Scroll memory never forgets:** a `rn:scroll:<file>` key is kept for every notebook ever opened, including deleted and renamed ones. Prune keys for files that no longer exist.

### 18.2 Imports, types and previews

- **The README contradicts the code on all-linked mode.** The README says each sandbox contains only the cells it transitively imports; in all-linked mode the code puts every cell into every sandbox (only directory and project modes are transitive). Decide on one behaviour (transitive is cheaper) and document it.
- **Type installs accept any bare name**, including half-typed names and the names of sibling cells, so junk packages such as "cell", "cells" and "src" get installed. Follow the rules in 8.3.
- **Imports are found by pattern**, so imports in comments count as packages, re-exports are missed, and Node built-ins in server cells are sent to the types installer. See 6.2 and 6.3.
- **Aliases are only half supported.** A tilde-and-slash alias ends up in the sandbox's dependency list as a package named with a bare tilde, and the type checker treats every alias as an untyped package. See 6.3 and 8.1.
- **The type checker does not recover.** A failed start or a failed package stays failed until reload, and a worker that cannot load leaves "loading TypeScript…" up for good. See 8.4.
- **Hint skeletons are cut short** when a function takes a destructured object or returns an object type. See 9.1.
- **Compact edits template strings:** it removes blank lines inside them, which changes what the code does. See 5.3.
- **Some project files look openable but are not:** dot-files and files in skipped folders. See 7.3.
- **Empty dock tabs** appear for docked cells that are not rendered. See 4.9.
- **Server-cell shutdown handlers** register their own SIGINT and SIGTERM handlers that exit the process immediately after signalling children, which can pre-empt the dev server's own shutdown. Hook into the server's close instead.

### 18.3 Claude

- **Hidden answers leak into the notebook Ask Claude panel.** It leaves out backstage cells (`hidden`) on the assumption that hidden cells are reference answers, but the hidden *answers* (`answerHidden`) are sent. Leave those out too, as the README promises. The per-cell panel can also send them, as "imported" cells, in all-linked mode (10.2).
- **Stop does not stop the job**, and closing the per-cell panel during an answer loses it. See 10.1 and 10.4.
- **Any failed answer reads as "claude: not running".** See 10.1.
- **Numbered lists restart at 1** after a code block. See 10.5.

### 18.4 Interface and leftovers

- **The notebook Ask Claude "clear" uses the browser's native confirm**, unlike every other confirmation. Use the in-page dialog.
- **Copied-in leftovers from a Python notebook app:** the files flyout stores its path, typed places, sort and preview placement under `python-notebook.*` keys; the file-type icons include a "python" kind; and "insert path" is commented as producing a Python string. Use the app's own `rn:` prefix and drop the Python specifics.
- **Hard-coded machine paths:** the project directory for the Claude-in-Browser jump, the first candidate for the Claude socket folder, and the speech server's start hint are absolute paths for one machine. Read them from configuration.
- **Duplicated controls:** most toggles exist in the notebook header, the top bar and the settings popover (the console column has two separate buttons). Pick one home per setting, or at least keep one source of truth.
- **Confusing heavy-cell label:** the per-cell flag that means "compile only on Run" is labelled "start" / "▶ start: manual", which reads like a run button. Label it as what it is (for example "run on demand").
- **The emoji-style glyphs** (⚛ in the brand, ☀/☾, ▤, ☰, ✂, ⚙ and others) stand in for icons. Use the SVG app mark and simple line icons instead.
- **Inconsistent corners:** default buttons are rounded 6px but square in every header; banners 8px; dialogs 10px. Pick one rule.
