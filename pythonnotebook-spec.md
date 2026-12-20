# Python Notebook: product and functional specification

Version 2. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:

- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

Python Notebook is a local, single-user notebook for learning and practising Python in the browser. Each notebook is a list of cells. Each cell has code, optional prose above and below it, and the output of its last run. All the cells of one notebook share one long-lived Python process (the kernel), so a name defined in one cell is visible in every later cell.

The kernel is a real CPython process running in the project's own virtualenv, so any package that pip can install works: matplotlib, LangGraph, FastAPI and so on. A cell can also start a web server (FastAPI under uvicorn) that keeps running in the background, write a file to disk, or run a shell command.

Around that core the app adds learning tools:

- practice notebooks with questions, hints, reference answers and a Claude coach;
- test-case cells that check a function against a list of cases;
- reading prose and code aloud through a local text-to-speech server;
- an "ask Claude" chat per cell and per notebook;
- a snippet library, full-text search across notebooks, a file browser and a package manager;
- code aids: library icons and docs on import lines, hover cards, function folding, a column of variable values, print lines tagged with their source, and a minimap.

It is the Python twin of an earlier JavaScript notebook (ReactNotebook), with a Python kernel in place of an in-browser bundler.

### 1.2 Users

- One person, on their own machine, learning Python or working through interview-style problems and LLM/agent tutorials.
- The same person authoring notebooks for themselves: writing the prose, the questions and the reference answers.
- Local tools (a Claude bridge, a TTS server, a code explainer) that the app talks to when they are present.

### 1.3 Goals

- Must: run Python cells against a persistent per-notebook kernel, with output streamed as it happens.
- Must: save every change to plain JSON files on disk without a save button.
- Must: make notebooks good to read: titles, prose with code links, folding, groups, a contents rail.
- Must: support practice work: questions, hints, answers that can be revealed a line at a time, and test cases.
- Should: degrade quietly when optional local services (Claude bridge, TTS, explainer) are absent.

### 1.4 Non-goals

- Not multi-user, not hosted, no accounts, no auth.
- Not Jupyter-compatible. It does not read or write .ipynb and does not use the Jupyter protocol.
- No cell-level sandboxing. The kernel runs with the user's full permissions.
- No collaborative editing and no version history beyond per-cell "versions" (variants).
- No production build. The API exists only inside the dev server.

---

## 2. Concepts and glossary

| Term | Meaning |
| --- | --- |
| Notebook | A `<name>.notebook.json` file under `notebooks/`, possibly in a subfolder. Holds metadata and cells. |
| Notebook type | `standard`, `testing` (practice, labelled "▤") or `folder` (labelled "directory" in the UI). |
| Cell | One unit of code plus its title, prose, outputs and per-cell state. |
| Cell mode | `python` (run in the kernel), `file` (save the code to a file in the project folder) or `shell` (run with bash). |
| Kernel | One Python process per notebook. Holds the shared namespace. Started lazily on first run. |
| Execution count | The `[n]` number a cell shows after it ran. Increments per run, resets on restart. |
| Output | One item a run produced: a stream chunk (stdout/stderr), a rich display, or an error. |
| Note / after | The prose above a cell (`note`) and below it (`after`). Plain text with a few marks (5.8). |
| Variant ("version") | An alternative copy of a cell's code with its own outputs. One is live. |
| Text variant | An alternative copy of a cell's note or after text. |
| Group | A run of adjacent cells under one title that folds, runs and reads as a unit. |
| Group set | A named alternative within a group: cells tagged with a set are only shown and run when that set is chosen. |
| Exercise | A question attached to a cell: prompt, starter code, reference solution, explanation, hints. |
| Test-case cell | A cell flagged `runAbove`: running it first runs the cell above, then checks it. |
| Column mode | A layout that shows a problem cell and its test-case cell side by side as columns. |
| Stash | A saved copy of a cell's code or notes, set aside so the cell can be reset. |
| Snippet | A reusable named piece of code in a shared library across notebooks. |
| Project folder | A per-notebook working folder, `projects/<slug>` once the notebook has a file or shell cell. The kernel runs there; file cells write there. |
| Served app | A web app a cell started with `serve(app)`. Runs on a background thread in the kernel. |
| Coach | Claude, reached through a local socket bridge, used for hints, checking, explaining and chat. |
| Print shorthand | A line starting `p. ` that the kernel runs as `print(...)`. |
| Console prompt | The `›` line under a cell: run a line in the kernel without adding a cell. |
| Line tag | The "line 5" mark at the end of a printed line, naming the code that printed it. |
| Code aid | An optional mark in or beside the code (icon, colour, fold arrow, value). All are set in one flyout. |
| Exit line | A line reading `exit` at the left margin: the cell stops there. |

---

## 3. Recommended stack and runtime shape

- Front end: React 18 with TypeScript, built and served by Vite.
- Code editor: CodeMirror 6 with Python language support, language-data for other file types, autocomplete, and the One Dark theme at night.
- Back end: the API is a set of Vite dev-server middleware plugins. The rebuild may instead use a small Node HTTP server, but must keep one process serving both the UI and `/api`.
- Kernel: a Python 3 script, one process per notebook, spawned by the Node side and spoken to over stdin/stdout with newline-delimited JSON.
- Python environment: a `.venv` at the project root. `requirements.txt` lists black, matplotlib, langgraph, langchain-core, langchain-openai, grandalf, markdown, fastapi and uvicorn, plus the packages the bundled example projects use (pdfplumber, boto3, reportlab, moto, pytest). The kernel itself needs only the standard library.
- Storage: plain JSON files on disk. No database.

Runtime shape:

```
browser (React UI)
   |  HTTP + nd-json streams, same origin, local only
Node dev server (Vite + API middleware)
   |-- notebooks/*.notebook.json, notebooks/snippets.json
   |-- one Python kernel process per open notebook (nd-json over stdio)
   |-- pip (packages), black/ruff (format)
   |-- library info: installed metadata, PyPI, library sites' icons
   |-- optional: Claude socket bridge (WebSocket :8787)
   |-- optional: TTS server (:4006)
   |-- optional: Code Explainer (:11397)
   '-- optional: SlickRun (:16012) for the logo jump
```

- Must: the server binds 127.0.0.1 only, on a fixed port with strict-port behaviour (fail rather than drift to another port).
- Must: all kernels are stopped when the server shuts down.

---

## 4. Information architecture

### 4.1 Page layout

One page. From top to bottom and left to right:

- Top bar (fixed height 51 px, sticky).
- Workspace: a three-column grid.
  - Left: the explorer rail (notebook tree, variables, kernel status). 340 px by default.
  - Middle: the notebook pane, which scrolls on its own.
  - Right: the right rails column. On top, the side column (240 px, or the docs panel's width while that is open) and snippets (280 px) side by side. Across the foot of both, the ask Claude rail (320 px). The column is as wide as the wider of the two rows; a hidden rail takes no width.
- The side column stacks, top to bottom: library docs (5.27), Q&A (5.13), project files (5.17), contents (5.12). Each shows only when it is on.
- Dock: a bar fixed to the bottom of the window (27 px closed, 288 px open) with the REPL, inspector and servers panes.
- Minimap: a small map of the notebook fixed at the bottom right (5.28).
- Overlays: the file flyout (slides in from the left under the top bar), the recent flyout (beside the explorer), the code aids flyout (from the right), the settings and packages drawers (from the right), the search results dropdown, modal name dialogs, popovers and hover cards.

Responsive rules:

- Must: at 1400 px and below the snippets rail is hidden.
- Must: at 1180 px and below the side column is hidden (contents, Q&A, project files and docs); the ask rail then takes the whole right column.
- Must: at 900 px and below everything stacks in one column. The explorer becomes a block capped at 50vh, the right rails 70vh high, the recent flyout takes the full width, and the page scrolls as a whole.
- Must: at 1150 px and below, column mode stacks its columns and its drag handles go away.
- Must: above 900 px the body does not scroll; only the notebook pane does.

### 4.2 URL and navigation

- Must: the open notebook is in the query string as `?nb=<id>`. The id is the notebook's path under `notebooks/` without `.notebook.json`, spaces written as `_`, slashes kept. When reading the URL, `_` matches a space or an underscore, and the full file name is accepted too.
- Must: opening a notebook pushes a history entry; Back and Forward move between notebooks.
- Must: on load, open the notebook in the URL, else the most recently modified notebook.
- Must: remember the scroll position per notebook (the 10 most recent notebooks) and restore it on open.
- Must: the browser tab reads "<notebook> · Python Notebook".
- Must: leaving a notebook (opening another, Back, closing the tab) first saves any edit still waiting for the autosave.

### 4.3 Top bar

Left to right:

- Brand: the logo (28 px, see 8.6) and "Python Notebook". Ctrl+click (Cmd+click) on it jumps to the project's tile in the user's Claude-in-Browser tool (5.21).
- "open" label and a select listing every notebook.
- Search box, placeholder "search cells… Ctrl+K".
- A yellow + icon button (new notebook) and ▤ (new practice notebook).
- Spacer.
- Speed slider ("SPEED", 0.5–2× in steps of 0.25), shown only when the TTS server is up.
- Rail toggles, one touching strip of buttons tinted yellow, stronger yellow while the rail shows: file flyout, ask Claude, notebook list (explorer), contents, snippets (snippets only above 1400 px).
- Night/day toggle (☾ / ☀).
- ❖ code aids (5.26).
- ⬢ packages.
- ⚙ settings.
- Kernel pill and save status, shown here only when the explorer rail is hidden (otherwise they live at the foot of the explorer).

- Must: every boxed control in the bar is 30 px high. Labels never wrap. When the bar runs short, the select and the search box shrink first (90 px at the least).
- Must: rails shown by default: explorer, contents, snippets. Ask Claude is off by default.
- Save status reads "saving…", "saved" or "save failed". At the foot of the explorer the failure reads "save failed — is the dev server running?".

### 4.4 Right rails

- Side column: library docs, Q&A, project files and contents, stacked with a rule between them.
- Snippets (5.14).
- Ask Claude (5.11), at the foot of the right column, 48% of its height, or all of it when the top row is empty.

---

## 5. Features and screens

### 5.1 Notebook list and management (explorer rail)

Header row:

- "notebooks/" label. Clicking it opens the notebooks folder in the OS file manager. It is also a drop target (drop a notebook to move it to the top level).
- "recent": a flyout beside the rail that lists every notebook, newest change first, numbered, with its own filter. Enter opens the top match; Escape closes it.
- ◎ follow: a toggle, on by default. While on, the folders of the open notebook stay unfolded and its row stays in view.
- ⟳ refresh the list.
- ⊞ new folder, ▤ new practice notebook, + new notebook.

Below it:

- A filter field. A notebook matches when its name or path holds every word typed. Folded folders are ignored while filtering.
- The tree:
  - Folders, with a count of notebooks inside and hover actions + (new notebook here), ▤ (new practice here), ⊞ (new folder here), ✕ (delete the folder, only when empty). Folders fold; folded state is remembered. Folders sort by name.
  - Notebook rows, below the folders, most recently changed first: an icon (▢ standard, ▤ practice, a folder icon for directory notebooks), the name (ellipsised), and a meta line "N cells · 3h ago" (practice: "N questions"; directory: "N files"). Hover actions: ✎ rename, ⧉ duplicate, ✕ delete. The active row has a pale accent background and a 3 px accent bar on its left edge. On touch screens the active row keeps its actions showing.
  - Must: dragging a notebook row onto a folder moves it there.
- For directory notebooks, the folder tree panel (5.18).
- The variables panel (5.15), folding, its open state remembered.
- Foot: the kernel pill and the save status.

Rail sizing:

- Must: default width 340 px, minimum 240 px, and it never leaves less than 320 px for the notebook.
- Must: drag its right edge to resize; double-click the edge to reset. The width is remembered.

Actions:

- Create: ask for a name in the name dialog (5.20). New notebooks start with one default cell. New practice notebooks start with one question cell. The new notebook opens at once.
- Rename: the dialog writes the new name into the notebook and moves the file to match the new slug. Must refuse if the target file exists.
- Duplicate: copies to "X copy", then "X copy 2", and so on, in the same folder. Must: the copy gets its own project folder and its own cell ids.
- Move and rename: the notebook keeps its project folder.
- Delete: asks to confirm, then deletes the file. The kernel for that notebook is stopped.
- Folders: create a folder; delete it only when it is empty ("That folder is not empty").

### 5.2 Notebook header

- h1 with the notebook name (prefixed ▤ for practice). The heading takes at most 60% of the width; the toolbar wraps instead.
- The file name in small monospace grey, as a link to the notebook's `?nb=` address. A plain click does nothing; the link is there to copy or to open in another tab.
- "type" select: standard, testing, directory. Choosing directory asks for a full folder path (starting with `/` or `~`). For a directory notebook, a button shows the folder path and opens the same dialog to change it.
- Changing standard to testing gives each code cell an exercise whose starter is its current code. Changing back keeps the exercises, so nothing is lost.
- Toolbar (22 px buttons, butted together, right-aligned, in rows that wrap):
  - ▶▶ run all, ■ interrupt (enabled only while busy), ⟲ restart, ⟲▶ restart & run all. Run all and restart & run all are disabled for directory notebooks.
  - ⌫ clear outputs (also blanks the counts), [ ] reset counts.
  - ✎ edit all text: every note and after becomes an open text box at once.
  - ▤ files: show the project files (hidden for directory notebooks). ❝ Q&A: show the answers rail.
  - ⇕ expand: every cell shown whole, no inner scrollbars, output not height-capped.
  - ⎙ print last: the trailing bare value of a cell is printed with `print()` rather than shown as a repr (5.4).
  - ▸ fold defs / ▾ open defs: folds or opens every function and class in every cell. Only when function folding is on (5.26).
  - Console select: where output sits relative to the code (under, right, left, or the browser default from settings).
  - Wrap select: line wrapping in editors (default from settings, on, off).
  - ▥ columns: column mode, shown only when the notebook has any test-case cells.
  - ↝ links: show code links from prose to code (5.8). ↝ all, shown only while links are on: draw every wire, not only the hovered one.
  - Aa names: colour proper nouns and code words in the prose.
  - Testing notebooks only: ▤ prints (show what a function printed during each test case), ◎ hide answers (blanks every revealed solution), ↺ reset answers (every question back to its starter), ✎ author (edit questions, 5.10), and the coach pill: "● coach: …" while checking, "ready" or "down".

### 5.3 Info panel

Under the header, a folding panel headed "Info" with three fields: Purpose, Audience and Overview (the notebook's description).

- Must: each field renders as Markdown, including fenced `html` blocks (sanitised), and switches to a text box on click. The box grows with its text, saves on blur, and Escape cancels.
- Must: an empty field shows a faint italic invitation to add it.
- Must: folded state is saved in the notebook (`descriptionCollapsed`).

### 5.4 Cells: running Python

Running:

- Must: running a cell sends its code to the notebook's kernel and streams results back as they happen. Output batches are flushed to the screen every 60 ms.
- Must: the previous output stays on screen until the new run produces its first output, so the cell does not flash empty.
- Must: cells never run concurrently in one kernel. Requests queue on the server.
- Must: a run that takes longer than 10 minutes is interrupted and reports "Cell exceeded 10 minutes and was interrupted." Time spent waiting for typed input does not count.
- Must: interrupt sends SIGINT. The cell ends with status "aborted" and the message "KeyboardInterrupt: execution was interrupted".
- Must: if the kernel process dies mid-run, the cell gets a `KernelExit` error and the kernel pill shows not started.
- Must: a run belongs to its notebook. If the user opens another notebook while it runs, its output is still saved to the cell that started it.

What a run shows:

- stdout as plain monospace text, stderr in the danger colour on a pale red background.
- The value of a trailing bare expression, after a grey `‹` mark, so it is set apart from what was printed. `_` holds the last value.
- A trailing multi-line string counts as a comment and shows nothing.
- Rich values: anything with `_repr_png_`, `_repr_svg_`, `_repr_html_` or `_repr_markdown_` (shown as plain preformatted text); matplotlib figures (PNG at 110 dpi, tight bounding box); PIL images. Otherwise `repr()`.
- Must: open matplotlib figures are shown as PNGs after every cell and then closed. The kernel forces the Agg backend.
- `display(obj)` is available everywhere and shows one value at that point.
- Echo mode (per cell, the "echo" tool button): every top-level expression statement shows its value, not only the last.
- Print-last mode (per notebook, ⎙): a non-rich trailing value is printed instead of shown as a repr, and a trailing assignment to a plain name shows the assigned value.
- Must: prints, stderr and rich output appear in the order they happened, even though they travel on different channels. The kernel puts a barrier between rich output and prints, and lets one stream drain when the main thread switches between stdout and stderr.

Line tags on printed output (a code aid, on by default):

- Must: each printed line ends, at the right, with a small underlined tag naming the line that printed it: "line 5", or "cell 1:7" when the print ran in a function defined in another cell.
- Should: after the tag, " · " and the names or expressions the print was given, at most 40 characters. Plain strings, numbers and keyword arguments are left out; expressions inside f-strings are included.
- Must: clicking a tag scrolls to that line and marks it.
- With "line number on every row" off, the tag shows only where the printing place changes. Repeated tags are dimmer.
- Must: tags are saved with the output. They are left off beyond 3,000 lines. Output written straight to the file descriptor counts as coming from the last tagged line.
- Must: tags refer to cells by id, not by name, so two cells with one name do not mix up.

Errors:

- Must: the traceback hides the kernel's own frames. Cell frames are labelled `<cell NAME>` and show the source line.
- Must: an exception type can opt out of showing frames (a "quiet" flag), so a failing test run shows only the summary.
- Must: on `ModuleNotFoundError` the error carries the missing module, and the cell offers a one-click "pip install X" button. Import names map to pip names for the common mismatches (cv2 → opencv-python, PIL → pillow, sklearn → scikit-learn, yaml → pyyaml, bs4 → beautifulsoup4, dotenv → python-dotenv, and about ten more). Installing runs pip, invalidates import caches and re-runs the cell.
- Must: an error tail under the code shows the last three lines of the traceback and the first cell frame, with the exception name and quoted parts in bold. The failing line is highlighted red in the editor. A new failing run scrolls the editor to that line and the output to the start of the traceback; reopening a notebook does not scroll.
- `exit()` and `quit()` stop only the cell, shown as "SystemExit: code" on stderr.

Typed input:

- Must: `input()` and `getpass()` work. A text box appears under the running cell, even when the cell is folded: the prompt, a field (masked for `getpass`), send and cancel.
- Must: Enter sends. Escape, or Ctrl+D in an empty field, cancels: the code gets an EOFError "input cancelled" and the output shows the prompt followed by `^D`.
- Must: the prompt and the answer are echoed to stdout as a terminal would (stars for `getpass`).
- Must: interrupt works while waiting. If the browser goes away, every pending and later `input()` of that run gets an end of file, so the queue is never stuck.
- Must: the box appears wherever the code was started: a cell, a test-case cell in column mode, the REPL or the console prompt.
- `input()` from a thread other than the main one raises RuntimeError.

Console prompt (a code aid, on by default):

- Must: under every Python cell, run or not, a `›` line with the placeholder "type Python to run here" ("running…" while busy). Not under file or shell cells.
- Enter runs the line in the notebook's kernel, Shift+Enter adds a line, Up and Down walk this cell's earlier lines, Escape clears.
- Must: the typed line shows after `›` in bold, its value after `‹`, and a grey `‹ None` when nothing came back.
- Must: the exchange is saved in the cell's outputs and replaced by the cell's next run.

Shorthands:

- Must: a line starting `p. ` followed by a valid expression runs as `print(expression)`. The editor marks such lines with an orange italic "print()" at the right edge.
- Must: a line that is exactly `exit`, `exit.` or `exit()` at the left margin stops the cell there: only the lines above it are sent. The editor shows the exit line hatched, greys everything below it, and puts a "× remove exit" button on the line.
- Should: if the code contains `uvicorn.run(`, print a tip that `serve(app)` is the better choice in a notebook.

Execution marks (left of the cell name):

- "not run" (italic, warn colour, and the header bar is hatched diagonally) for a cell that never ran or was cleared.
- `[*]` running, `[⋯]` queued, `[ ]` cleared, `[n]` done. Running and queued in the warn colour, error in red.
- The count belongs to the kernel, so REPL lines, console lines and the install helper raise it too.

Counters:

- Must: each cell shows "ran N · edited M". An "edited" badge marks a cell whose code changed since its last run.

### 5.5 Cell modes: file and shell

The mode select in the cell header switches between python, file and shell.

File cells:

- Must: a path input appears. Running the cell ("▶ save") writes the code to that path inside the project folder and reports "saved <path> (N lines)". A `.py` file is also compile-checked and syntax errors are reported.
- Must: sync is two-way, and is checked before and after every run in the notebook:
  - the cell changed and the file did not: the cell is written to disk;
  - the file changed and the cell did not: the cell's code takes the disk version;
  - both changed, or the kernel is new and cannot tell: neither side may be lost silently. Ask, or report a conflict.
- Must: every caller that runs code (cells, REPL, console prompt) applies the disk versions the kernel sends back.
- Must: modules imported from the project folder are dropped from `sys.modules` when their file's mtime changes, so the next import picks up the edit.
- Must: without a project folder, report "file cells need a project folder: set one in the files panel".
- Should: syntax highlighting follows the file's extension.

Shell cells:

- Must: run the code with `/bin/bash` in the project folder, stdin closed, the venv's bin first on PATH, `APP_DIR` set to the app root, and `VIRTUAL_ENV`/`MPLBACKEND` removed. Output streams. A non-zero exit prints "(exit status N)". Interrupt stops the command and the cell ends "aborted".

Project folder:

- Must: a notebook has no project folder until it first gets a file or shell cell. It then gets `projects/<slug>`, where the slug is the notebook id with `/` turned into `-` and other characters outside letters, digits, `_`, `.` and `-` into `_`. It can be changed per notebook (`projectDir`).
- Must: the kernel changes into the project folder before each run and puts it on `sys.path`. Without one, cells run in the app root. The app root is always on `sys.path`, so `notebooks/lib` helpers can be imported.
- Must: a project folder or file path that cannot be used (no permission, a folder where a file should be) is reported as a cell error. It must not end the kernel.

### 5.6 Served apps

A cell can start a web app that keeps running between cells.

- Must: `serve(app, port=None, host="127.0.0.1", name=None)` runs the ASGI app under uvicorn on a background daemon thread and returns a handle.
  - The name defaults to the variable name the app was assigned to.
  - The socket is bound before returning, so a busy port raises OSError in the cell.
  - With no port: a re-run under the same name keeps its previous port; otherwise a free port is picked.
  - Another served app on the requested port is stopped first.
  - Waits up to 10 seconds for startup. States: starting, running, stopped, error.
  - The handle shows as a small HTML card with the URL and a docs link (the app's own docs URL, if it has one), and has `stop()`, `start()`, `restart()`, `.url` and `.docs`.
- Must: `stop_server(name)` stops one; `stop_server()` stops all.
- Must: start, stop, restart and forget can be sent from the UI while a cell is running (they skip the cell queue).
- Must: uvicorn's log lines, and any output printed while no cell is running, go to a per-kernel server log (ring buffer of 500 lines with sequence number, time, server name, level and text).
- Must: restarting or stopping the kernel stops all its servers.

### 5.7 Cell layout and chrome

From top to bottom, a cell is:

1. Title row: number (a small grey square), fold chevron (minimise the whole block), title input ("Add a title…", max 90 characters, hidden until hover when empty), when folded the count "(N lines, M of text)", the text-above and text-below toggles (one control in two halves; dashed when off), and ▶ read (reads the title and text aloud).
2. The note above (5.8) and its versions bar.
3. The versions bar for code (5.9), when the cell has variants.
4. Cell header (wraps):
   - execution mark, name input (monospace bold, about 34 characters wide, max 40);
   - mode select, file path input for file cells, a "files" button;
   - ▶ run (pale accent) / ▶ save for file cells / ■ stop while running;
   - on test-case cells, "show code" / "hide code" (their code is hidden to begin with);
   - small stroked icon buttons: run with tests, run below, format, wrap, echo (python mode only), explain, ask (with a count of questions), stash (not on test-case cells), and "stashed (n)" when there are stashes;
   - "ran N · edited M" and the "edited" badge;
   - right-hand actions: collapse code ▾, ⌫ clear output, ↑ move up, ↓ move down, ⧉ new version (only when there are none yet), ⊞ group with the cell above (only when ungrouped and not first), + add a cell below, ▤ add a files cell, ✕ delete.
5. The exercise panel (5.10), for question cells.
6. Code and output, in one of the layouts below. Collapsed code leaves a two-line preview; the output stays.
7. Error tail under the code when the last run failed.
8. The input box while code waits for typed input.
9. The stash list (5.16), the cell chat (5.11) when open, and the note below.

Layouts for code and output (console place, set per notebook or by default in settings):

- under: output below the code, capped at 70vh with its own scrollbar (uncapped when expand is on).
- right or left: a split, code in one column and output in the other; an empty output column says so.
- column mode, for a problem cell followed by its test-case cell: one frame with columns "your code", "answer", "console", "test cases", "results", "notes".
  - Default relative widths: 1.2, 1.1, 0.8, 1.1, 1.1, 1. Widths are shared by every row and remembered in the browser.
  - Dragging a column's right edge trades width with the next column (minimum 0.25). A double-click evens the two out.
  - A row of touching toggles above the columns shows or hides each one. The results toggle is green when every case passed; red with "N failed" when not. "reset widths" restores widths and shows every column.
  - The answer column appears only when the answer is revealed, per problem.

States:

- Must: a running cell has a warm amber border and glow; a failed cell a red border.
- Must: a test-case cell is indented 32 px, butted against the cell above with a dashed top border, and tints its output green when every case passed, red when any failed.
- Must: after a test-case run, the cell minimises on success and opens on failure (not in column mode). A failure un-hides the results column.
- Must: cells are separated by 44 px; folded ones by 10 px.

Editor:

- Must: CodeMirror with line numbers, tab size 4, Python highlighting (or the file type's), no active-line highlight, max height 60vh unless expanded. One Dark at night. Folding is limited to functions and classes (5.26).
- Keys:
  - Tab accepts a completion.
  - Mod-S runs the cell alone.
  - Mod-Enter runs the cell with its test cases.
  - Shift-Enter does the same and stays, or, when the setting says advance, moves to the next cell past the test cases, adding a cell at the end of the notebook.
  - Shift-Alt-X or Ctrl-Alt-X runs with tests from anywhere in the cell.
  - Mod-D deletes the line; Mod-Shift-/ toggles a triple-quoted block comment around the selection.
- Must: "next cell" is found by cell id. Folded, files and collapsed cells are skipped.
- Line decorations: the error line, the focused line after a jump, the spoken line while reading code aloud, print shorthand lines, exit lines (8.4).
- Should: "return to my cursor" (a setting): an error moves the cursor to the broken line, and the next clean run puts it back where it was.
- Must: the most recently focused editor is remembered app-wide, so snippets and file paths can be inserted there.

Run variants:

- Run this cell; run with tests (this cell, then its test-case cell below); run from here (this and every cell below); Ctrl+click on run runs every cell above, then this one; run group; run all; restart & run all.
- Running a test-case cell runs the cell above it first.
- Must: multi-cell runs go one at a time and stop at the first failure. Cells still queued go back to idle, also when another run replaces the batch.
- Must: cells in a hidden group set are neither shown nor run. Files cells are never run.

Adding cells:

- The first cell of a new notebook holds an example; later ones start empty. New names take the lowest unused "Cell N", "Question N" or "Files N".

Formatting:

- Must: "format" sends the code to the server, which tries black, then ruff. If neither is installed, it answers with a message and an install offer. If the code has a syntax error, it says so without an install offer.

### 5.8 Text blocks (note and after)

A text block is plain text with a few marks, not Markdown. Line breaks are kept as typed. (Markdown is used in the Info panel, in chat answers, and in `.md` previews.)

- Must: click to edit; the text box grows with its content, commits on blur, Escape cancels. A block that holds an html or svg block is edited through a ✎ button that appears on hover, since clicks there belong to the figure.
- Must: fenced `html` and `svg` blocks render as sanitised HTML.
- Must: a line that is only a YouTube link becomes a pill with a red play mark. A plain click on a YouTube link plays the video inline in a 16:9 youtube-nocookie embed (max 748 px wide) under the text, with speed buttons from 1× to 2× (default 1.5×, remembered). Ctrl, Cmd, Shift or middle click opens a tab.
- Must: a word that names a `def` or `class` in the notebook shows as a code link: the word in monospace purple on a pale purple ground with a dotted underline, followed by the line number. Clicking it scrolls to and highlights the line. This works whenever links are on, whatever "Aa names" is set to.
- Must: with links on, hovering a code link draws a thin purple wire from the word down the cell's left margin to that line of code, ending in an arrowhead and a dot. "↝ all" draws every wire, fainter.
- Must: any element with a `data-code="name"` attribute (in HTML blocks, diagrams or HTML output) opens a popover under it, listing the lines that mention or define the name, each "cell · line" plus the code, each a jump. "not found in the code" when there are none.
- Should: "Aa names" colours capitalised proper nouns green (semibold) and code-looking words purple monospace.
- Should: text versions: a tab row with ⧉ to copy the current text as a new version.
- Must: while the block is read aloud, the sentence being spoken is highlighted without reflowing the text.
- Empty note: an invisible row that becomes a faint dashed placeholder on hover.

### 5.9 Variants (versions)

- Must: ⧉ on a cell creates a copy of the current code as a new version. A "versions" tab row shows each with its run count `[n]`. Each version keeps its own code, outputs and execution count.
- Must: clicking the live tab renames it inline (max 30 characters); ▸ moves to the next; ≠ diff shows a line diff (longest common subsequence) between another version and the live one (live on the right), with both line numbers, a - or + sign, and "N removed, M added" or "The two versions are identical."; + copy; ✕ delete (not the last).

### 5.10 Practice notebooks and exercises

A practice (testing) notebook is made of question cells. Each has an exercise. A cell whose exercise is blank behaves as an ordinary cell.

Exercise fields: prompt, starter code, solution, explanation, hints (one per line). Prompt and explanation show light formatting: paragraphs, bullets, bold, italics, inline code and fenced code.

Learner view:

- Must: the prompt renders above the code and can be read aloud.
- Must: the action bar: ◆ hint (count of hints used), ✓ check my answer, ✎ ask…, ◐ reveal a line, ◉ show / ◎ hide answer, ↺ reset code, ⌫ clear coach, ■ stop.
- ✎ ask… opens a box; Ctrl/Cmd+Enter sends.
- Hints: written hints are given first, in order; once they run out, the coach writes the next one. Must never give away the solution.
- Check my answer: the coach evaluates the code (and its last output) against the question and the reference answer. The reply opens with CORRECT, CLOSE or NOT YET, shown as a coloured verdict.
- Reveal a line: the answer box shows the solution with hidden lines masked by ▒ blocks (3 to 32 wide, the indent kept), revealing one more line per click. The header reads "answer — x of y lines".
- Show answer: the whole solution, with "⇥ use as my answer" (copies it into the editor), hide, the explanation, and "▸ walk me through it" (coach walkthrough).
- Must: coach messages carry a tag (hint, check, walkthrough, coach) and verdict colours. Reveal state lasts only for the session.
- Must: when Claude is not reachable, a note says so, and that hint and check will try to start it. Written hints work without it.

Author view (✎ author in the header):

- Must: fields to edit the question, starter code, reference answer, explanation, and hints one per line.

New question cells are named "Question N" with starter "# your answer here".

Test cases:

- A test-case cell (`runAbove`) usually calls `check(fn, cases)` from `notebooks/lib/cases.py`. That helper, shipped with the app:
  - takes cases as `(args, expected)` pairs; prints each input, the result and ✔ or ✘, with "expected …" on a failure;
  - on an exception, shows the frames of the solver's own code;
  - copies inputs before the call so in-place edits do not change the printed input;
  - supports `unordered=True` (compare ignoring order), `linked([...])` and `tree([...])` (LeetCode level order) for linked lists and trees, and `Raises(ExceptionType)` as an expected value;
  - catches what the function printed during each case and shows it indented under the case ("printed:" then "│ line"), unless the notebook's prints toggle is off (the kernel sets `NOTEBOOK_CASE_PRINTS=0`) or `prints=False` is passed;
  - ends with "N/M passed" and raises a quiet `CasesFailed` when any case failed.
- In column mode the prints go to the console column, under each case.
- Should: also ship `fakellm.py` (a scripted stand-in LLM client for offline agent exercises) and `graph_draw.py` (draws a compiled LangGraph graph as a dark SVG, one pastel per branch).

### 5.11 Ask Claude (chat)

Two places: a chat panel per cell (opened from the ask tool button) and the ask rail for the whole notebook.

- Head: "ask Claude about this cell", "ask Claude about this notebook", or "ask Claude anything" when the rail is in general mode.
- Buttons: a two-icon notebook/general toggle (rail only), blunt (shorter, franker answers), # answer numbers, "explain it" (a one-click walkthrough of the cell or notebook, disabled in general mode), "read answers aloud" checkbox (on by default), trash (clear the thread, with confirm).
- Thread: numbered questions and "claude" answers. Claude is told to open with a reworded "Q: …" line; that line shows above the answer with copy and "+ snippets". Answers render as Markdown and have their own ▶/■ read button. The thread follows the bottom while an answer streams. In the rail, with more than one answer, ▲ ▼ jump between answers.
- "+ snippets" saves a snippet named after the reworded question, holding the answer's code blocks, or the answer as comments when it has none.
- Input: Enter sends, Shift+Enter is a newline. ask / ■ stop.
- Must: ■ stop, and closing the page, cancel the job at the bridge too, not only in the browser.
- Must: the per-cell thread is saved in the cell (`chat`); the rail thread is saved in the notebook (`askThread`).
- Must: the blunt, auto-read, numbers and general settings are per browser.
- Must: each question carries context: for a cell, its title, the text above and below, the code, the mode and the last output; for the notebook, all cells (each output clipped to 1,000 characters), clipped to 40,000 characters in all; plus the last 6 turns, each clipped to 600 characters.
- Should: with auto-read on, each answer is read aloud when it completes (prose only, code blocks skipped).

### 5.12 Contents rail

- Header "CONTENTS" with ▶ read the whole notebook aloud.
- Numbered rows, one per cell title (or name). A folded group shows as one bold row with its member count; an open one has its title above its first row, and its rows are indented.
- Must: the active row is the cell that has crossed 25% of the viewport height, or, while reading aloud, the cell being read. It has the accent background and a left bar.
- Must: click a row to scroll to its cell. Drag the dotted grip to reorder cells; a 2 px accent line shows where it will land, and dropping between two cells of a group joins that group. Click the number to type a new position. Double-click to rename (max 90 characters).
- Each row shows an execution badge ("not run" when it never ran) and a ▶ that reads that section aloud.

### 5.13 Answers rail (Q&A)

- Header "questions & answers" with ✕. Whether it shows is saved per notebook (`answersPane`).
- Must: one section per shown cell that has at least one question, in notebook order. The heading (title or name) scrolls to the cell and opens its chat. Then each question in bold and its answer as Markdown (the reworded "Q:" line removed) with ▶/■ read, or the error when there is no answer.
- The notebook-wide thread is not listed here.
- Empty: a line that starts "Nothing asked yet".

### 5.14 Snippets

A shared library of code pieces, stored in one file for all notebooks.

- Must: a sticky header with the title, a yellow + and ✕, and under it every tag as a filter chip. Each tag gets one of 12 hues from a hash of its name, moving to the next free hue when taken.
- Must: each snippet shows its number, name, tags, description and a 4-line syntax-highlighted preview ("+N more lines"). List rows are zebra-striped. A click opens the whole code and the actions.
- Actions: insert (at the cursor of the last-focused editor, else as a new cell at the end), copy ("copied" for 1.2 s), edit, delete (button turns into "really delete?").
- Form: code editor (Mod-Enter saves), name, description, tags, save, format, cancel. A new snippet starts from the editor's current selection and the active tag filter.
- Tag field: Enter, a comma or leaving the field adds a chip (max 40 characters, a leading # dropped, no repeats); Backspace in an empty field removes the last. Known tags are suggested.
- Saving a snippet that the active filter would hide clears the filter.
- Must: a change in one place (for example "+ snippets" in a chat) refreshes the rail (a page-wide "snippets changed" event). Nothing can be saved before the list has loaded.

### 5.15 Variables panel

- Must: lists the kernel's user names: name, type and a short summary (repr capped at 140 characters, or the `__name__` of modules, functions and types). Hides dunders, the injected helpers and `_`. Sorted case-insensitively.
- Must: the kernel's variables are fetched after each run and when a notebook opens; this panel, the inspector and the variable column share them.

### 5.16 Stashes

- Must: "stash" asks for a name (name dialog, "solution N" or "notes N" by default) and saves the cell's current code, or its notes column, with a timestamp. Stashing code resets it to the exercise starter (or empty) and clears the outputs. Stashing notes clears only the notes.
- Must: "stashed (n)" opens a numbered, zebra-striped list, newest first: number, name, "solution" or "notes", date. A row opens to show the text with restore and delete. Delete asks first. Restoring asks before overwriting work that is not itself stashed.

### 5.17 Files: flyout, files cells, project files

File flyout (toggle in the top bar):

- Must: slides in from the left edge under the top bar, 520 px wide (or the window width), above the dock. Escape or a click outside closes it. With a preview beside the list it widens to 1040 px.
- Top: back, forward and up buttons; place buttons home (blue), Downloads (green) and project (purple), plus up to 8 typed places (folders the user typed), each in its own tint with a × to remove it.
- Path input (Enter goes there) with copy. A search box (focused on open) that searches names below the current folder (200 ms debounce), with "N found" and why a search stopped early.
- Sort by name A–Z, size (biggest first) or date (newest first); pressing the sort in use reverses it. Folders always come first.
- Rows: a caret that opens a folder in place, a file-type icon coloured by kind (folder, python, code, data, doc, pdf, image, media, archive, notebook, other), name, the folder a search hit is in, size, and age ("3h ago", the full date as tooltip). Zebra-striped. Clicking a folder enters it.
- Clicking a file previews it (first 200 KB) under, left of or right of the list, with "copy path", "insert path" (a JSON-quoted path put at the last editor's cursor; this closes the flyout) and ×. A binary file says it is not text.
- Keys: Ctrl+Left / Ctrl+Right for back and forward, except in a text box that holds text.
- Settings affect it: show sizes in KB, number the rows.
- Remembered: the folder, the typed places, the sort and the preview side.

Files cell (a cell kind that is a file listing, added with ▤):

- Up, a path input, refresh, "N entries", the resolved path, a table of name, size and time. Folders open in place, and the cell keeps the new path. A file opens a preview under the list; `.md` files render as Markdown with a rendered/source toggle.

Project files rail (▤ files in the header):

- The notebook's project folder as a tree; folders show with a trailing /. `__pycache__` and `node_modules` are hidden.
- The folder path in an input (to change it; `..` refused), refresh, "open folder" (OS file manager), "copy path", and the full path.
- A file that is already a cell is in the accent colour and jumps to it; any other text file opens as a new file cell. Too big a file is refused.
- With no folder yet: an explanation and a "use projects/<slug>" link. The tree refreshes after each run.

### 5.18 Directory notebooks

A directory notebook turns a folder on disk into a notebook: every text file is a cell in file mode, and a `.py` cell can be run as Python.

- Must: the folder is an absolute path (a leading `~` means the home folder). Refuse the filesystem root, the home folder itself and anything inside `node_modules`.
- Must: walk the folder, skipping `node_modules`, `__pycache__`, `venv`, `dist`, `build`, `target`, `coverage` and hidden entries, lockfiles and `*.notebook.json`.
- Limits: 200 KB per file, 150 cells, 4 MB total, 5000 files walked. When files are left out, the notebook shows "N more not loaded: click one below to open it".
- With more than 12 files, cells start with their code collapsed.
- Must: cell ids are stable per relative path (a short hash of the path), so prose and state attached to a cell survive a rescan.
- Must: the stored notebook JSON keeps everything except the code; code always comes from disk.
- Must: on save, a file is written only if its content on disk still matches what the client last loaded (compare hashes). Otherwise the file is reported as a conflict and not overwritten; the UI says which files conflicted. New files are written.
- Must: running a cell saves the notebook first, so the kernel reads what is on screen.
- Folder tree panel, under the notebook list (folds; the fold is remembered):
  - Head: the folder's name, + new file, ⟳ read the folder again (the disk's version replaces what is on the page).
  - Rows with file-type icons. A file that is a cell jumps to it; any other text file opens as a new cell and is greyed until then. Folders open in place and have a hover + for a new file inside.
  - Right-click menu: Rename (in place, the name before the extension selected, Enter or blur commits, Escape cancels) and Move to trash.
  - Must: renaming never overwrites. Deleting always goes to the OS trash (`gio trash`), never an outright delete.

### 5.19 Search

- Must: the search box (Ctrl+K focuses it) searches every notebook's cells as you type (120 ms debounce).
- Index: in memory, rebuilt per file when its mtime or size changes. Fields and weights: cell name 8, title 8, exercise prompt 2, note 2, code 3, after 1. Hints and reference answers are not indexed, so a search never spoils an exercise.
- Must: the code of directory notebooks is searched too, read from disk, since their stored file leaves it out.
- Query: words and "quoted phrases". A cell matches only if it contains every term. Score is the sum over fields of occurrences times weight, plus 1 when the notebook name matches.
- Results (max 80): a dropdown, each hit showing the cell name, the notebook, a copy button for the cell's code, and the best-matching line (max 200 characters, with its line number for code), the terms marked. Foot: "80 of 120 cells · M notebooks · X ms". None: "No cell has all of those words."
- Keys: ↑ ↓ move, Enter opens, Escape closes.
- Must: choosing a hit opens the notebook and scrolls to the cell and line.
- Must: a new query cancels the one in flight.

### 5.20 Name dialog

- Must: a modal dialog used for new notebook, rename, new folder, new file, directory path and stash names. It validates as you type (empty, characters not allowed, name already taken) and shows the resulting path, "saved as notebooks/…". Escape or a click on the backdrop cancels.

### 5.21 Integrations with local tools

All optional. The app must work without any of them.

Claude bridge (coach, ask, OpenAI shim):

- The app talks to a local "Claude in browser socket" service over WebSocket, `ws://127.0.0.1:8787` by default.
- Must: check it with a quick TCP probe (700 ms). The coach pill and offline notes depend on it.
- Should: a "start" action launches it via its own `ensure_server.py` script (only when the host is local).
- A question is sent as `{prompt, sessionId, resume: false}`. Frames back: queued ("waiting, N job(s) ahead"), accepted ("thinking…"), assistant text, tool use ("using X…"), result (the final text), error. Statuses show in the chat while it works.
- Timeouts: 3 minutes for coach and ask; 5 minutes for the OpenAI shim.
- Must: when the caller goes away, end the job at the bridge. Watch the response's connection for this; a finished request body says nothing about the client.

OpenAI-compatible shim:

- Must: `/v1/models` and `/v1/chat/completions`, so notebook code using an OpenAI client (for example `langchain-openai` with `base_url` set to the app) is answered by Claude through the bridge. The model is "claude-socket". See 6.9.

Text to speech:

- Must: a proxy to a local TTS server (default `http://127.0.0.1:4006`). Never started by the app.
- Must: reading is a queue of short utterances (sentences for prose, lines with letters or digits for code, cell titles then their text for the whole notebook). The next clip is fetched while the current one plays.
- A sentence ends at `.`, `!` or `?` before a space, or at a blank line. Markdown answers are read without markup, tables or fenced code.
- Must: clips are rendered at 1× and sped up in the browser with pitch preserved, so one cached clip serves every speed. Speeds: 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2. The speed is remembered and changes apply mid-clip.
- Must: one voice at a time; starting anything stops what was playing; pressing the same read button again stops it. Escape pauses and resumes.
- Must: the current sentence or code line is highlighted while it is spoken.

Code Explainer:

- Should: "explain" writes the cell's code to a temp file, starts the separate Code Explainer app through its own launcher if it is down, and opens it in a new tab at that file. An empty cell is refused with a message.
- Must: the temp file goes in a folder that only this user can read.

Logo jump:

- Should: Ctrl+click on the brand logo asks the server to tell SlickRun (`localhost:16012`, token from `<config-dir>/slickrun/token`) to focus the project's Claude-in-Browser tile; fall back to the tile host directly. The gesture is swallowed so the click does nothing else. The logo's tooltip says so.

### 5.22 Dock (bottom)

Three panes fixed to the bottom of the window, side by side in equal columns. Each has its own title bar that folds it; the dock is open while any pane is. Which panes are open is remembered.

- REPL: a multi-line box (1 to 6 rows) with a `>>>` prompt that runs against the current notebook's kernel. Enter runs, Shift+Enter adds a line, ↑ and ↓ walk history while the text is one line; ▶ run and clear. Each turn shows `>>>`, the code and its output, with the same errors and rich values as cells. Turns last for the session. Hint text: "Same kernel as the cells: anything they defined is here."
- Inspector: the kernel's variables as a table (name, type, summary), filtered by name or type, with refresh.
- Servers: appears once there are servers or log lines, and opens itself whenever servers go from none to some. The title shows "n/m running". Rows (zebra-striped): a lamp, name, the app object, URL, docs link, restart and stop (or start and forget when stopped), and the error if any. Below, the server log: sequence number, time, server name (only with more than one server) and text. It keeps the last 500 lines, follows the bottom unless scrolled up, and has clear. Polled every 1.5 s.
- Must: after a kernel restart, the log starts from the new kernel's first line.

### 5.23 Settings drawer

Opens from the right. Every setting is per browser:

- Shift+Enter: stay on the cell (default), or advance to the next.
- Wrap lines (on; the default for notebooks that do not set it).
- Console place: under (default), right or left (for notebooks that do not set it).
- Return to my cursor after a run (off).
- File explorer: show sizes in KB (on); number the rows (off).
- A link to the code aids flyout.

### 5.24 Packages drawer

- Must: venv path, Python version and package count at the top.
- Install box: type a package spec, press install; pip's output streams into a log.
- Filter, then the installed list (name and version) with ✕ uninstall on each.
- "freeze → requirements.txt": writes the installed set to `requirements.txt` and shows the body. Should: ask first, since it replaces comments and hand-written lines.
- Footer note: an installed package is importable at once; an upgraded or removed one that is already imported needs a kernel restart.
- Must: package specs are validated (letters, digits, `-_.`, extras, version operators only) before pip sees them.
- Must: installing a package must not reload the page. If the server watches files, leave `.venv`, `projects`, `notebooks` and caches out.

### 5.25 Night mode

- Must: ☾ / ☀ toggles a dark palette (a body class). Remembered per browser. Editors switch to One Dark.

### 5.26 Code aids

Marks that help read the code, all in one flyout: ❖ in the top bar, or the link in Settings. The flyout slides in from the right, 360 px wide, titled "code aids". Each change applies at once to the notebook behind it. ✕, Escape or a click outside closes it; "reset to defaults" restores everything. All of it is one saved object per browser. A colour that is not a 6-digit hex value falls back to its default, and numbers are clamped to their range.

Controls that depend on a switched-off aid are disabled and dimmed. Each colour row has a sample, a day colour and a night colour.

| Section | Aid | Default |
| --- | --- | --- |
| Imports | library icons at the end of import lines; icon size 12–28 px | on, 19 px |
| | describe libraries and built-ins on hover | on |
| | underline imported names where they are used; solid, dotted, dashed or wavy; 1–4 px | on, solid, 2 px |
| | bold imported names where they are used | on |
| | highlight library names with a background; strength 5–50% | on, 18% |
| | bold names in import lines | on |
| | colour imported classes | on |
| Colours | annotations, `self`, built-ins, built-in exceptions, standard-library modules | all on |
| Functions | collapse functions (a fold arrow beside each `def` and `class`) | on |
| | background: off, the def line, the whole function | whole |
| Classes | background: off, the class line, the whole class | whole |
| Notebook map | minimap | on |
| Variable column | off, variables this cell sets, all variables in the kernel; width 120–420 px in steps of 10 | this cell, 220 px |
| Printed output | tag each printed line; name what was printed; line number on every row | all on |
| Output area | a light line under each row; tint the background; console prompt | all on |

Default colours are in 8.3.

Behaviour:

- Must: an import statement ends with one icon per library it names, in order, after the statement's last line. Clicking one opens its docs (5.27). A library that is not installed is greyed. Without an icon, a small coloured square shows the first letter; the colour comes from a hash of the name.
- Must: underline and highlight take the main colour of the library's icon (or the hashed hue). An import in one cell marks uses in every cell.
- Must: imported classes are told by their CapWords name. A name that shadows a built-in keeps the import's look.
- Must: hovering a library name shows a card: icon, name, version, kind (standard library, installed, project file, on the path, not installed), summary, notes (the pip package; for a missing one its PyPI version and install command; a path), and links to open in the side panel, docs, home and source.
- Must: hovering a built-in shows its kind, the first sentence of its docstring, and a docs link.
- Must: fold arrows (▾ open, ▸ folded) collapse a function or class to its first line with a `…` that opens it again. Folds last until the page reloads.
- A method inside a class keeps the function shading.
- Variable column: a strip down the right of each Python cell's editor. Each name the cell sets at module level (assignment, augmented assignment, `for`, `with … as`) shows at the line that last sets it, with its value from the kernel. Names inside functions, classes and lambdas are left out. A name is italic until it has a value. With "all", the kernel's other data fills the free rows, fainter, ending with "+N more".

### 5.27 Library docs panel

- Must: opens at the top of the side column from an import icon or a hover card. 460 px wide by default, 280 px at the least, always leaving 360 px for the notebook. Drag its left edge to resize; double-click resets; the width is remembered.
- Head: icon, name, version, the docs site's host, ↗ open in a new tab, ✕.
- Body: the docs page in a sandboxed frame, when the site allows framing. Otherwise a card with the description and a link: "doesn't allow being shown inside another page". With no known site: "No docs site is listed".

### 5.28 Minimap

- Must: a 120 px wide picture of the whole notebook, 14 px from the right and 40 px from the bottom: a box per cell, a bar per code line (with function and class shading), tinted output, and a frame in the accent colour around the part in view.
- Its height is 12% of the notebook's, between 120 px and 40% of the window.
- Must: clicking or dragging moves the notebook so that point is centred.

---

## 6. Data model, persistence and API

### 6.1 Files on disk

```
notebooks/
  <name>.notebook.json          one per notebook
  <folder>/<name>.notebook.json notebooks may sit in folders
  snippets.json                 the snippet library
  lib/cases.py, fakellm.py, graph_draw.py   helpers importable from cells
  assets/                       fonts and images used by notebooks
projects/<slug>/                project folder, for notebooks with file or shell cells
.cache/lib-icons/               fetched library icons
requirements.txt                written by "freeze"
.venv/                          the kernel's Python
```

- Must: a notebook file name matches `^[\w][\w .-]*\.notebook\.json$`; each folder segment matches `^[\w][\w .-]*$`.
- Must: the notebook id used in URLs and the API is its path under `notebooks/` with forward slashes, URL-encoded as one path segment.
- Must: a new file's slug is the title with runs of characters outside `[\w .-]` turned into `-`, trimmed of leading and trailing `-`, at most 60 characters, "untitled" if empty.
- Must: files are written as pretty JSON (2-space indent) with a trailing newline, so they diff well in git.

### 6.2 Notebook

- `name: string` the title shown in the header.
- `description: string` the overview, Markdown.
- `purpose: string`, `audience: string` Info panel fields.
- `descriptionCollapsed: boolean` Info panel folded.
- `type: "standard" | "testing" | "folder"`.
- `cells: Cell[]`.
- `groups: CellGroup[]`.
- `askThread: ChatTurn[]` the notebook-wide chat.
- `textEditAll: boolean` every text block open for editing.
- `markProperNouns: boolean` the "Aa names" toggle.
- `expandAll: boolean` the expand toggle.
- `functionLinks: boolean`, `functionLinksAll: boolean` code links; draw every wire.
- `printLast: boolean` print-last mode.
- `casePrints: boolean` show prints inside test cases (default true).
- `columns: boolean` column mode (default true).
- `consolePlace: "" | "under" | "right" | "left"` ("" means the browser default).
- `wrap: "" | "on" | "off"`.
- `filesPane: boolean`, `answersPane: boolean` right rails shown.
- `projectDir: string` the project folder, empty until the first file or shell cell; for directory notebooks, the absolute folder.
- `diskHashes?: { path: string }` directory notebooks only: the hash of each file as loaded.
- `folderNote?: string`, `folderError?: string` directory notebooks only, set by the server.

Must: loading normalises missing fields to their defaults, so older files keep working.

### 6.3 Cell

- `id: string` UUID (directory notebooks: derived from the path).
- `kind: "code" | "files"` a files cell is a directory listing.
- `path: string` the folder a files cell lists.
- `filePath: string` the target of a file-mode cell ("" means python mode unless `shell`).
- `shell: boolean` shell mode.
- `name: string` max 40. `title: string` max 90.
- `code: string`.
- `collapsed: boolean` code hidden. `minimized: boolean` whole block folded.
- `textCollapsed: boolean`, `afterCollapsed: boolean` the text toggles.
- `note: string`, `after: string` text above and below.
- `noteVariants: TextVariant[]`, `noteVariant: number`, `afterVariants: TextVariant[]`, `afterVariant: number` (index of the live one).
- `outputs: Output[]`, `execCount: number | null`.
- `runCount: number`, `editCount: number`.
- `exercise?: Exercise | null`.
- `variants: Variant[]`, `variant: number` index of the live one.
- `group?: string | null` group id. `groupSet?: string | null` the set this cell belongs to within its group; null means every set.
- `runAbove: boolean` a test-case cell.
- `wrap: boolean | null` per-cell wrap override.
- `echoAll: boolean` echo mode.
- `chat: ChatTurn[]`, `notes: string`, `stashes: Stash[]`.

Default first cell: code `import sys` and a hello print, named "Cell 1". Later cells start empty.

Output, one of:

- `{ kind: "stream", name: "stdout" | "stderr", text, src?: [{ at, cell: string | null, line }] }`. `src` says which line printed the text from offset `at` on; a null cell means the cell itself.
- `{ kind: "display", data: { "text/plain"?, "text/html"?, "image/png"?, "image/svg+xml"?, "text/markdown"? } }`
- `{ kind: "error", ename, evalue, traceback: string[], missingModule?: string | null }`
- `{ kind: "prompt", code, none?: boolean }` a line typed at the console prompt; its results follow it. `none` when nothing came back.

Must: adjacent stream outputs of the same name are merged. Saved outputs are capped at 512 KB per cell; beyond that they are dropped and replaced with "[N outputs too large to save — re-run the cell to see them]".

Other shapes:

- Exercise: `prompt, starter, solution, explanation: string; hints: string[]`.
- Variant: `id, label, code: string; outputs: Output[]; execCount: number | null`.
- TextVariant: `id, label, text: string`.
- CellGroup: `id, title: string; collapsed: boolean; sets: {id, label}[]; set: number` (index of the chosen set).
- Stash: `id: string; kind: "code" | "notes"; name: string; at: number; text: string`.
- ChatTurn: `id: string; role: "learner" | "coach"; text: string; at: number; error?: string`.
- Snippet: `id, name, description, code: string; tags: string[]`.

Length limits: cell name 40, cell title 90, group title 60, version label 30.

Groups:

- Must: a group is a run of adjacent cells sharing a group id. Operations: group with the cell above, extend the group by the next cell, dissolve, move a cell in or out by reordering.
- Group header: fold, the cell range ("1–3"), title input, "(N cells, M lines)", ▶▶ run group, ▶ read, + extend, ✕ ungroup, and, with two or more sets, a row of tabs to choose the set (shown when folded too).
- Should: a way to add, name and remove sets, and to put a cell in one.

### 6.4 Notebooks API

All under `/api/notebooks`.

```
GET    /api/notebooks
  -> { notebooks: [{ file, name, cellCount, modified, type }],   // newest first
       folders: [string] }                                         // includes empty folders
GET    /api/notebooks/search?q=...
  -> { hits: [{ file, notebook, cellId, cellName, field, line, snippet, code, score }],
       total, notebooks, ms }
GET    /api/notebooks/:file            -> NotebookData   (directory notebooks: code filled from disk, diskHashes included)
PUT    /api/notebooks/:file  NotebookData
  -> { file }                                   // standard
  -> { file, diskHashes, conflicts: [path] }    // directory notebook
DELETE /api/notebooks/:file            -> { ok: true }
POST   /api/notebooks/:file/rename  { file: newId }       -> { file }     409 if taken
POST   /api/notebooks/:file/dir-rename { from, to }       -> { ok }       directory notebooks
POST   /api/notebooks/:file/dir-trash  { path }           -> { ok }       directory notebooks
POST   /api/notebooks/folder  { path }                    -> { path }
DELETE /api/notebooks/folder  { path }                    -> { ok }       409 "That folder is not empty"
POST   /api/notebooks/reveal  { path? }                   -> { ok, dir }  opens the OS file manager; 400 for a path outside the app
```

- Must: a missing file is 404; a bad rename or trash request is 400. Errors are `{ error: string }`.
- Must: the server writes a notebook to a temp file and renames it into place.
- Must: renaming or deleting a notebook stops its kernel.
- Must: the client autosaves 600 ms after the last change and shows "saving…", "saved" or "save failed".

### 6.5 Kernel API

All under `/api/kernel/:file`, where `:file` is the notebook id.

```
GET  /api/kernel/:file
  -> { file, running, ready, busy, startedAt, execCount, python, version, cwd }
  -> { file, running: false, ready: false }     when it never started
POST /api/kernel/:file/execute
  { code, cell, printLast, echoAll, casePrints, files, filePath, projectDir, shell }
  -> nd-json stream (application/x-ndjson, unbuffered) of kernel messages, ending with done
POST /api/kernel/:file/reset          -> nd-json stream; clears the namespace and counts
POST /api/kernel/:file/input  { id, value?, eof? }  -> { ok }    answers input(); 409 when not running
POST /api/kernel/:file/interrupt      -> { ok }
POST /api/kernel/:file/restart        -> status
POST /api/kernel/:file/stop           -> { ok }
GET  /api/kernel/:file/vars           -> { vars: [{ name, type, summary }] }   empty when not running
GET  /api/kernel/:file/servers?since=N
  -> { servers: [{ name, app, host, port, url, docs, state, error, startedAt }],
       log: [{ seq, t, server, level, text }],      // lines after seq N
       running }                                     // empty lists when there is no kernel
POST /api/kernel/:file/servers/:name/:op   op = start | stop | restart | forget
  -> { status: "ok" | "error", error?, servers }
                                            409 when the kernel is not running,
                                            500 when the action fails; gives up after 20 s
```

- Must: no venv gives 503 with "No virtualenv found at .venv — run ./startup-ui.sh…".
- Must: the client polls kernel status every 5 seconds and the kernel pill reads "● kernel: not started", "starting…", "idle · 3.12" or "busy · 3.12". Idle is green, busy amber.
- Must: `files` in the execute body is the notebook's file-mode cells `{path, code}`, so the kernel can write them before running and keep its sync map current. A directory notebook sends none.
- Must: the log can be read from its start again after a kernel restart (for example, a new log id with each kernel).

### 6.6 Kernel protocol (Node to Python)

Newline-delimited JSON on the kernel's stdin and a private copy of its original stdout. User prints go elsewhere, so they can never corrupt the protocol.

In:

```
{ type: "execute", id, code, cell, print_last, echo_all, case_prints, files, file_path, project_dir, shell }
{ type: "reset", id }
{ type: "vars", id }
{ type: "servers", id }
{ type: "input-reply", id, value: string | null, eof }     // skips the queue
{ type: "shutdown" }
{ type: "server-start" | "server-stop" | "server-restart" | "server-forget", id, name }   // skip the queue
```

Out:

```
{ type: "ready", python, version, cwd }
{ type: "stream", name: "stdout" | "stderr", text, src?: { cell, line } | null }   // absent = as before
{ type: "input-request", id, prompt, password }
{ type: "display", data: { mime: value } }
{ type: "error", ename, evalue, traceback: [string], missing_module, cell }
{ type: "done", id, status: "ok" | "error" | "aborted", count, error? }
{ type: "vars", vars: [...] }
{ type: "file", path, content }          // a file cell's disk copy changed
{ type: "servers", servers: [...] }
{ type: "server-log", server, level, text }
```

The Node side adds `{ type: "kernel-exit", code, signal, detail }` to the client's stream when the process ends.

- Must: code from the REPL runs under the cell name "repl", the console prompt under "console".
- Must: `reset` also sets the count back to zero.
- Must: the kernel captures output at the file-descriptor level (so C extensions and subprocesses are caught too), with reader threads forwarding chunks as stream messages.
- Must: spawn as `.venv/bin/python -u kernel.py` from the app root with unbuffered output and no bytecode writing. Started lazily on the first request.
- Must: stop sends shutdown, then kills after 1.5 s if that same process is still running.
- Must: injected names: `display`, `serve`, `stop_server`, `APP_DIR`.

### 6.7 Files API

```
GET /api/files?path=...           -> { path, root, home, entries: [{ name, kind: "file" | "dir", size, mtime }] }
GET /api/files/read?path=...      -> { path, text, truncated, size, binary }     capped at 200 KB
GET /api/files/search?path=...&q= -> { path, results: [{ name, kind, size, mtime, path, rel }], truncated, reason }
```

- Must: paths are relative to the app root; absolute paths and `~` are allowed. Hidden entries are skipped; folders sort first.
- Must: search is breadth-first, matches all words of the query against the relative path, skips `node_modules` and `__pycache__`, stops after 5 s or 200 results (reason says which), and stops when the client disconnects.

### 6.8 Snippets, packages, format

```
GET /api/snippets                 -> { snippets: [Snippet] }
PUT /api/snippets { snippets }    -> { snippets }        atomic write (temp file, then rename)

GET  /api/packages                -> { venv, python, pythonVersion, packages: [{ name, version }] }
                                     { venv: null, error, packages: [] } with no virtualenv
POST /api/packages/install   { name }  -> nd-json: { type: "stream", name, text } ... { type: "done", ok, code | error }
POST /api/packages/uninstall { name }  -> same
POST /api/packages/freeze             -> { ok, file, body }
POST /api/packages/format    { code } -> { code, via: "black" | "ruff" }
                                          501 { error, installable } when neither is installed
                                          422 { error } when the formatter rejects the code
```

- Must: a snippet is refused unless every field has the right type, tags included.
- Must: only a missing snippets file means an empty list. Any other read error is reported, so a corrupt file is never overwritten with an empty one.

### 6.9 Coach, speech, explain, logo jump, OpenAI shim

```
GET  /api/coach                   -> { available, host, port, dir, error? }
POST /api/coach/start             -> { available, ... }
POST /api/coach/ask
  { kind: "hint" | "evaluate" | "explain" | "ask" | "cell" | "notebook" | "general",
    prompt, code, solution?, output?, hintsGiven?, question?,
    history?: [{ role, text }], notebook?, cell?, title?, textAbove?, textBelow?, mode?, blunt? }
  -> nd-json: { type: "status", text } ... { type: "text", text } ... { type: "done", text, isError } | { type: "error", error }
     400 for an unknown kind, 503 when the bridge cannot be started

GET /api/speak/status             -> { available, url }
GET /api/speak?text=...&voice=... -> audio/mpeg   (text max 800 chars, 30 s timeout, cached 1 day)
                                     400 no text, 502 server error, 503 server down

GET  /api/explain                 -> { available, url, dir, error? }
POST /api/explain/start           -> { available, url }
POST /api/explain/open { code, cell, file } -> { url, file }       400 for an empty cell

POST /api/cib/focus               -> { success }         502 when SlickRun does not answer (20 s timeout)

GET  /v1/models                   -> { object: "list", data: [{ id: "claude-socket", object: "model", created: 0, owned_by: "claude-cli" }] }
POST /v1/chat/completions         OpenAI request shape
  -> OpenAI response shape, or a single SSE chunk then a stop chunk then [DONE] when stream is true
```

Prompt rules the coach must follow:

- hint: escalate with the number of hints already given; never reveal the solution or write the code.
- evaluate: open with CORRECT, CLOSE or NOT YET, then why.
- explain: walk through the reference solution, after it is revealed.
- ask, cell, notebook, general: answer the learner's question with the given context.
- cell, notebook and general: open with a one-line "Q: …" rewording of the question. The other kinds do not, nor does "explain it".
- cell and notebook with no question ("explain it"): at most 5 bullets.
- With blunt on, short and frank.
- Clipping, in characters: question 2,000; prompt 4,000; exercise code and solution 6,000 each; cell code 8,000; text above 4,000, below 3,000; output 3,000; notebook 40,000; history 6 turns of 600.
- A `done` frame carries the whole answer in `text`, and `isError` when Claude reported a failure. After a cancel, nothing more is sent.

OpenAI shim rules:

- Must: flatten messages into one prompt: system messages first as "SYSTEM INSTRUCTIONS", earlier assistant turns as "YOUR EARLIER ANSWER", then the user turns.
- Must: sections are separated so they cannot run together; message parts of type text are joined.
- Must: reject `n > 1`, `response_format` and an empty message list with 400. Answer 502 when Claude reports an error. Usage is reported as zeros. Errors use the OpenAI shape: `{ error: { message, type, param: null, code: null } }`.

### 6.10 Library info

Used by the import icons, hover cards and docs panel. GET only.

```
GET /api/libinfo?names=a,b&projectDir=...   -> { name: LibInfo }      at most 50 names
GET /api/libinfo/icon/:name                 -> an image, or 404
GET /api/libinfo/frameable?url=...          -> { frameable, url }
GET /api/libinfo/builtins
  -> { builtins: { name: { kind: "function" | "type" | "exception" | "warning" | "constant", doc } },
       stdlib: [name] }
```

LibInfo: `name: string; kind: "stdlib" | "installed" | "local" | "module" | "missing"; dist?, version?, summary?, homepage?, docs?, source?, path?, pypiVersion?: string`.

- Must: no third-party code is imported to answer. Read package metadata and parse docstrings without running them.
- Must: a file in the project folder shadows an installed package of the same name, as it does in Python.
- Must: names not installed are looked up on PyPI. Answers are cached for 10 minutes, and the cache is cleared by a pip install or uninstall.
- Icon: the library site's own icon (SVG first, then 32 px or larger, then the Apple touch icon, then any other, then `/favicon.ico`), else its GitHub owner's picture. Standard-library modules use Python's own icon.
- Must: icons are cached on disk under `.cache/lib-icons`. A miss is tried again after 24 hours, a network failure after 30 minutes.
- Must: limits of 300 KB per icon, 400 KB of HTML and 5 s per request. The type is decided from the bytes, not from the site's word. Icons are served with a no-sniff header and a policy that stops scripts in an SVG.
- Must: fetch only https addresses on public hosts. Check the host name, every redirect before following it, and the address it resolves to.
- frameable reads the site's frame headers; the answer is cached for 1 hour.

### 6.11 Local-only guard

- Must: every `/api` and `/v1` request is refused with 403 `{ error: "Only available on this machine" }` unless all of these hold:
  - the remote address is loopback;
  - the `Host` header is a loopback name with the app's own port;
  - the `Origin` header is absent, or is exactly the app's own origin (another localhost port is another app);
  - `Sec-Fetch-Site` is not `cross-site`.
- Must: one guard covers every route, and it runs before any of them.

### 6.12 Browser storage

Per-browser preferences in localStorage, all keys prefixed `python-notebook.`:

| Key | Holds |
| --- | --- |
| night | night mode |
| explorer-rail, explorer-width | explorer shown, its width |
| explorer-target | ◎ follow the open notebook |
| contents-rail, snippets-rail, ask-rail | right rails shown |
| docs-width | width of the library docs panel |
| vars.open | variables panel open |
| scroll | scroll position per notebook (last 10) |
| shift-enter, console-beside, return-to-cursor, wrap-lines | settings |
| files-min-kb, files-numbered | file explorer settings |
| code-look | every code aid setting, one object with a format number |
| folded-folders, folder-tree-folded | folded folders; the folder tree panel folded |
| dock | which of the REPL, inspector and servers panes are open |
| flyout-path, flyout-typed-places, flyout-sort, flyout-preview-place | file flyout state |
| chat.autoread (on by default), ask.general, ask.blunt, ask.answer-numbers | chat preferences |
| speech.speed | reading speed |
| columns.layout | column-mode widths and hidden columns |
| yt-speed | YouTube embed speed |

Must: everything still works when storage is disabled; the choices then last until reload.

---

## 7. Live updates

- Must: cell output arrives as an nd-json stream on the execute response, rendered every 60 ms.
- Must: kernel status by polling every 5 s; the servers pane by polling every 1.5 s with `since` so only new log lines travel.
- Must: pip install and uninstall output, coach answers and reset all stream as nd-json.
- Must: the variables panel, inspector and variable column refresh after each run.
- Must: a request for typed input travels on the execute stream; the answer goes back on its own request.
- Must: a kernel exit is pushed to the waiting request, so a running cell ends at once with `KernelExit`.
- There is no file watching of `notebooks/`. The list refreshes on demand (⟳) and after the app's own changes. Directory notebooks re-read disk on open and on rescan; file cells learn of disk edits on their next run.

---

## 8. Visual design conventions

### 8.1 Principles

- Quiet and flat. Square corners on the page's main parts: buttons, cells, rails, panels, drawers. Small exceptions, 3 to 8 px: form fields for modes, paths and names, hover cards, popovers, the name dialog, settings groups and Markdown code.
- Thin 1 px borders. One soft shadow under cells, stronger ones only on things that float.
- The notebook is the subject. Chrome is grey and small; the code, prose and output carry the colour.
- Colours are named by the job they do (surface, border, accent, ok, warn, danger, code) and night mode is a second set of the same names, not a second stylesheet.
- Touching controls: buttons that belong together share one border line (each pulled left by 1 px; the hovered or active one is raised so its border shows whole).
- Yellow marks two things only: the rail toggles and every "add" button.
- Hidden until needed: row actions, text-edit buttons, read-code buttons, empty titles and empty notes appear on hover or focus.
- Lists are zebra-striped and, where it helps, numbered with tabular figures.
- Scrollbars show only the thumb, no track.
- Calm motion (8.5). None of it when the user prefers reduced motion.
- Glyphs are plain text characters (▶ ■ ⟲ ⌫ ✎ ⧉ ⊞ ✕ ▤ ◆ ◉ ❖), not an icon font and never emoji. Anything that must look the same in every font is a small drawn SVG: cell tools (14 px, 1.3 px stroke), + (12 px, 1.6 px stroke), chevrons (11 px, 1.5 px stroke, round caps), play and stop (11 px, filled), file types (16 px, 1 px stroke).
- Every icon button has a tooltip that says what a click does.

### 8.2 Type

- UI and prose: the system sans stack (-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif).
- Code, names, counts and paths: a monospace stack (ui-monospace, SF Mono, Menlo, Consolas).

| Text | Size |
| --- | --- |
| Notebook h1 | 20 px |
| Cell title | 17 px, weight 650, letter spacing −0.01em; 15 px when folded |
| Drawer title 16 px; dialog title 15 px; group title | 14 px, weight 650 |
| Brand | 14 px semibold |
| Prose | 14 px, line height 1.6 |
| Exercise prompt | 14 px, line height 1.55 |
| Buttons, editor, chat, explorer rows, cell name | 13 px (cell name semibold) |
| Contents rows | 12.5 px, line height 1.35 |
| Editor line height | 1.55 |
| Output, tracebacks, diff, REPL, console prompt | 12.5 px, line height 1.5 |
| Toolbar, run button, execution mark, folder rows | 12 px |
| Variable column, server log | 11.5 px |
| Pills, counts, tags, flat cell buttons, snippet code | 11 px |
| Tag chips 10.5 px; "edited" badge and coach tags | 10 px uppercase |

- Section labels (CONTENTS, SNIPPETS, INFO, ask and flyout heads) are 11 px uppercase with 0.06–0.08em letter spacing in the second muted grey. Column heads are 11 px semibold uppercase, 0.04em.
- Markdown: 14 px at 1.6; h1 20 px, h2 16 px with a line under it, h3 14.5 px, h4 13.5 px; code 0.9em; tables 13 px.

### 8.3 Colour

Interface palette:

| Role | Day | Night |
| --- | --- | --- |
| Page background | #f4f5f7 | #14171c |
| Surface | #ffffff | #1b1f26 |
| Surface 2 (headers, output, zebra) | #fafbfc | #21262e |
| Surface 3 (hover, inset code) | #eef0f3 | #2a303a |
| Hairline | #eceef1 | #2c323b |
| Border | #dde0e4 | #333a45 |
| Border strong (buttons, inputs) | #c8ccd2 | #414a58 |
| Text | #1a1d21 | #e6eaf0 |
| Text 2 (prose) | #2a2f36 | #d3d9e2 |
| Text 3 (contents rows) | #3d444d | #bcc4d0 |
| Muted | #5b636d | #9aa4b2 |
| Muted 2 (labels, counts) | #8a919b | #7d8795 |
| Muted 3 (placeholders, line numbers) | #a7aeb8 | #656e7c |
| Accent | #2f6fb5, hover #275e9b | #4b8fe0, hover #5c9ceb |
| Accent text | #1c3d73 | #a9c9f5 |
| Accent border, soft border | #8fb0ec, #cbd9f0 | #3e6ba8, #33507a |
| Accent soft (active controls), soft 2 (active rows) | #eef4ff, #e9f0fb | #1d2a3d, #223247 |
| OK text, fill, border | #1f7a4d, #eefaf2, #b7e0c8 | #6cc79a, #16301f, #2f5f45 |
| Warn text, fill, border | #8a6d1f, #fdf5e7, #e8cfa5 | #e0b566, #33291a, #6b5730 |
| Danger text, fill, border | #b42318, #fde8e8, #e3a0a0 | #f08a7f, #3a1f1c, #7a3b34 |
| Code words: text, strong | #7a3ea3, #5c2b7d | #c39ae4, #d9bdf2 |
| Code words: fill, hover fill | #f6f2fb, #ede2f7 | #2a2233, #362a45 |
| Dark panes (logs, solutions, chat code): fill, text | #1e2228, #d7dde5 | #12151a, #cdd5e0 |
| Warm (exercise): panel, chat, hover | #fffdf8, #fff8ec, #fdefd8 | #201d18, #262119, #322a1d |
| Warm borders | #e8e2d5, #d8bf94 | #3c352a, #4d422e |
| Cell shadow | 0 1px 3px rgba(20,24,30,0.05) | same, black at 40% |
| Proper nouns | the OK green | #7fd3b8 |

Yellow (rail toggles and add buttons): rgba(255,216,77) at 6% when off, 20% when on and for add buttons, 32% on hover; border rgba(217,185,58,0.55). Text is the normal text colour, white at night.

Code aids (each can be changed by the user):

| Aid | Day | Night |
| --- | --- | --- |
| Imported classes | #b5179e | #f78fd6 |
| Annotations | #9a6700 | #d7ba7d |
| `self` (bold italic) | #c2410c | #f4a261 |
| Built-ins | #0e7490 | #67d4e8 |
| Built-in exceptions (bold) | #b91c1c | #f87171 |
| Standard-library modules | #4338ca | #a5b4fc |
| Function shading | #fdf1d4 | #3a3322 |
| Class shading | #e3f0fb | #1f2f3d |
| Output tint | #f6f2fd | #231e30 |

- Function and class shading is full strength on the first line and 55% on the rest.
- The library highlight is the library's colour at the chosen strength, 1.6 times that at night.
- Hashed library colours: underline hsl(h 55% 48%), letter square hsl(h 45% 52%) with white text.

Read-only code (snippets, solutions, answers), day and night: keywords #770088 / #c678dd; strings #aa1111 / #98c379; numbers #116644 / #d19a66; comments #994400 / #7f848e; definitions #0000ff / #61afef; classes and types #008855 / #e5c07b.

Editor line marks:

| Mark | Look |
| --- | --- |
| Error line | rgba(214,69,65,0.16), 3 px #d64541 bar on the left; at night rgba(240,98,94,0.2), #f0625e |
| Focused line after a jump | rgba(122,62,163,0.12), 2 px purple bar; at night rgba(195,154,228,0.16) |
| Spoken line | rgba(247,213,90,0.28), 2 px #e0a92a bar; 20% at night |
| Spoken sentence in prose | the same yellow at 34–40%; 20–25% at night |
| Print shorthand | "print()" in #e67e22 italic at the right edge |
| Exit line | diagonal grey hatching (6 px bands, 8%) with a line under it; everything below at 42% opacity, no colour |

File-type icons: folder #c79a1e, python #3f7fc4, code #8a63c9, data #2f9e6e, doc #5f7f9e, pdf #d05248, image #d0739b, media #d9822b, archive #a0795a, notebook #1f9aa8, other the muted grey.

File flyout places, each a colour at 20% fill, 34% on hover, 55% border: home rgb(74,144,226), Downloads rgb(47,170,110), project rgb(150,105,220), up and copy rgb(128,136,148). Typed places take turns from rgb(32,170,180), rgb(225,130,50), rgb(215,90,150), rgb(190,160,40), rgb(90,100,220), rgb(210,80,70).

Snippet tags: one of the hues 0, 25, 45, 85, 130, 165, 190, 215, 245, 275, 305, 335.

| Tag state | Text | Fill | Border |
| --- | --- | --- | --- |
| Day | hsl(h 65% 26%) | hsl(h 70% 93%) | hsl(h 50% 78%) |
| Day, active | white | hsl(h 60% 36%) | same as fill |
| Night | hsl(h 75% 80%) | hsl(h 35% 20%) | hsl(h 35% 36%) |
| Night, active | hsl(h 60% 10%) | hsl(h 70% 72%) | same as fill |

Server log (on the dark pane): line numbers and times #7d8794, server name #9fc2ee, warnings #e8cf8a, errors and stderr #f19a9a. The play mark on video pills is #dd3333.

### 8.4 Components

Controls:

- Buttons: 13 px, 5 × 10 px padding, 1 px strong border, surface fill. Hover: surface 3. Disabled: 40% opacity.
- Primary: accent fill, surface-coloured text. Toggled on: accent-soft-2 fill, accent border. Danger: red text, fill and border on hover only.
- Flat button (cell tools, small actions): 11 px, muted, no fill or border until hovered.
- Run button: 12 px semibold, accent text on accent soft. Green for "run with tests", red for stop.
- Notebook toolbar buttons: 22 px tall, 0 × 6 px padding, 12 px, sharing borders across and down.
- Title-row and cell-header controls: 26 px tall.
- Top bar icon buttons: 30 px square, no fill or border, 15 px glyph (21 px for ⚙).
- Text fields: 1 px strong border. Focus changes the border to the accent border, with no heavy ring.
- Range sliders: a 4 px square track and a 12 px round accent thumb.
- Pills (kernel, coach): 11 px, 3 × 9 px padding, square; muted when stopped, green when idle or ready, amber when busy or down.

Cells:

- Cell: surface fill, 1 px border, the cell shadow. Title row on the surface, 9 × 12 px padding, hairline below. Header row on surface 2, 8 × 12 px padding. Number: a 26 px tall grey square, monospace semibold.
- A never-run header is hatched: surface 2 and warn fill in 6 px diagonal bands.
- Running: warn border and a 2 px glow of rgba(230,201,138,0.25). Failed: danger border.
- Output: hairline above, 4 px vertical padding, the output tint (or surface 2 when the tint is off), text at 6 × 14 px. Each tagged line has a faint rule under it and a surface-3 hover.
- Line tags: 11 px, accent text, underlined at 35%, flush right; repeats at 55% opacity.
- `›` and `‹` marks: 15 px in an 18 px column; accent for what was typed, muted for what came back.
- Input box: an accent-soft band with a soft accent border above it; prompt in accent text.
- Error text: danger on danger fill, not wrapped. Error tail: the same with a 3 px red bar.
- Install offer: an accent-soft box with a soft accent border.
- Exercise panel: warm fill; its buttons warm 2 with the darker warm border. Solution code sits on the dark pane.
- Versions bar: surface 2; tabs 12 px, the live one accent soft, semibold.
- Diff: removed lines on danger fill, added on OK fill; two 34 px number gutters and a 16 px sign column.
- Group: strong border around its cells on the page background; header a row of its own; cells indented 26 px on the left, 12 px on the right.
- Code-link wire: 2.2 px purple line with square corners; 1.6 px at 42% when all are drawn.
- Column mode: hairlines between columns; the drag handle is an 8 px strip that shows a 2 px accent line.
- Library icons: 5 px apart, 1.5 characters after the code, scaled to 115% on hover; missing ones grey at 45%. They never make the line taller.
- Variable column: a dashed left border over a faint grey wash; name in accent text, value in normal text, 11.5 px, one line each, cut with an ellipsis.

Lists and rails:

- Active row (explorer, contents): accent-soft-2 fill with a 3 px accent bar on the left.
- Explorer rows: 9 × 12 px padding, hairline between, 13 px name over an 11 px meta line. Folder rows: monospace semibold on surface 2. Drop targets: accent-soft-2 with a 1 px accent inset.
- Row actions sit over the row's right end on the row's own background and fade in.
- Rail heads: 46 px tall, surface 2, hairline below, sticky.
- Chat: questions on surface 2, answers on warm 2, butted together under one number in a 32 px accent-soft-2 column. Verdicts recolour the box: OK, warn or danger. The reworded question is semibold above a hairline.
- Q&A answers: a 2 px left border.

Floating parts:

- File flyout and recent flyout: surface, strong border on the open side, shadow 4px 0 18px black at 14%. Code aids: the same, mirrored.
- Drawers: full height, 16 × 18 px padding, over a backdrop of rgba(20,24,30,0.35).
- Name dialog: 420 px, 8 px corners, shadow 0 16px 48px at 22%, the same backdrop.
- Search results: up to 640 px wide and 70vh tall, active hit accent soft, matches on warn fill with a 1 px warn outline.
- Popover: 260 to 560 px, 8 px corners, shadow 0 6px 20px at 14%, centred under its element.
- Hover card: at most 380 px, 8 px corners, the same shadow; the kind as a small rounded label on the right (danger for not installed, accent for project files).
- Context menu: at least 150 px, 4 px vertical padding, items 6 × 12 px, shadow 0 4px 14px at 16%.
- Dock: surface, top border, shadow 0 -4px 16px at 8%. Pane heads 12 px semibold on surface 2.
- Server lamp: 8 px circle; muted when stopped, amber starting, green with a 3 px pale halo running, red on error.
- Minimap: surface 2, 1 px border, 3 px padding, shadow 0 4px 14px at 12%.

### 8.5 Motion

| What | Timing |
| --- | --- |
| Hover colours on buttons and rows | 180 ms ease |
| Row actions fading in | 180 ms |
| Empty titles, notes and edit buttons appearing | 120 ms |
| File flyout sliding and widening | 200 ms ease |
| Recent and code aids flyouts | 160 ms, from 16 px aside |
| Library icon growing | 120 ms |
| Folder caret turning | 150 ms |

### 8.6 Logo and favicon

- Must: an SVG two-snake Python mark on a transparent background, the upper snake blue #2f6fb5 and the lower yellow #e8b007, each with a small round eye. Used as the favicon and the 28 px header mark.

### 8.7 Layout metrics

| Item | Value |
| --- | --- |
| Top bar | 51 px, 20 px side padding, 12 px gaps, 30 px controls |
| Open select, search box | 200 px and 260 px, shrinking to 90 px |
| Explorer | 340 px default, 240 px min |
| Recent flyout | 440 px |
| Contents, Q&A, project files | 240 px |
| Library docs | 460 px default, 280 px min |
| Snippets rail | 280 px |
| Ask rail | 320 px wide, 48% of the column's height |
| Notebook pane padding | 24 px sides and top, 80 px bottom |
| Info panel labels | 84 px column |
| Gap between cells | 44 px; 10 px after a folded cell; 16 px after a folded group |
| Test-case cell indent | 32 px |
| Cell output max height | 70vh (unless expanded) |
| Editor max height | 60vh (unless expanded) |
| Dock | 27 px closed, 288 px open (pane body 260 px) |
| Drawers | packages 560 px, settings 420 px, or the window |
| Code aids flyout | 360 px |
| File flyout | 520 px, 1040 px with a side preview, or the window |
| Minimap | 120 px wide, 14 px from the right, 40 px from the bottom |
| Scrollbar | 18 px vertical, 15 px horizontal, thumb grey at 45% (65% on hover) |
| Breakpoints | 1400 px (snippets), 1180 px (side column), 1150 px (columns stack), 900 px (page stacks) |

Stacking order, low to high: rails, explorer resize edge (18), flyouts (19), top bar and dock (20), search results and minimap (40), drawers (50), context menu (100), modal dialog.

---

## 9. Non-functional requirements

### 9.1 Local only, no auth

- Must: bind to 127.0.0.1 and refuse non-local and cross-site requests (6.11). There are no users, logins or tokens.
- Must: the kernel runs arbitrary code as the user. That is the point; the guard is what keeps other sites, other local apps and other machines out.
- Must: the kernel gets only the environment variables it needs, so secrets in the server's environment do not reach notebook code or saved outputs by accident.
- Must: HTML from outputs and text blocks is sanitised with an allow-list (no scripts, frames, forms, event handlers or script URLs), since it shows in the app's own origin.
- Should: the files API reads only under folders the user has chosen, and refuses hidden files and credential folders. Listing, reading and searching follow one rule.
- Must: temp files with notebook code are readable by this user only.

### 9.2 Launcher

The machine convention is an idempotent `startup-ui.sh` at the project root plus a `startup-ui.notes.md` whose first `PORT: <n>` line gives the port.

- Must: port 17273. The server starts detached (setsid, nohup) and logs to `startup-ui.log`; the pidfile is `.python-notebook3.pid`.
- Must: flags `--status` (exit 0 when up), `--stop`, `--port`, `-f` (force restart), and `NO_OPEN=1` for headless callers. The shared flag handling lives in the machine-wide `startup-ui` library, which the wrapper sources.
- Must: before starting, ensure the environment: create `.venv` if missing, pip install `requirements.txt`, and run `npm install` if `node_modules` is missing. Allow 90 seconds for the server to answer.
- Must: stopping only signals a process whose working directory is this project (never by name or port).

### 9.3 Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| CLAUDE_SOCKET_HOST | 127.0.0.1 | Claude bridge host |
| CLAUDE_SOCKET_PORT | 8787 | Claude bridge port |
| CLAUDE_SOCKET_DIR | the bridge's project folder | where `ensure_server.py` lives |
| TTS_HOST, TTS_PORT | 127.0.0.1, 4006 | text-to-speech server |
| TTS_URL | built from the two above | its full URL |
| EXPLAINER_DIR | the Code Explainer project folder | its launcher |
| EXPLAINER_PORT | 11397 | its port |
| EXPLAINER_URL | http://localhost:11397 | its URL |
| SLICKRUN_PORT | 16012 | SlickRun, for the logo jump |

Inside the kernel: `MPLBACKEND=Agg`, `PYTHONUNBUFFERED=1`, `PYTHONDONTWRITEBYTECODE=1`, `NOTEBOOK_CASE_PRINTS` (0 or 1 per run), and `APP_DIR` in shell cells.

### 9.4 Robustness

- Must: one kernel per notebook, so two open notebooks never share state. A crash in one does not touch the others.
- Must: queued execution; a stuck cell is interrupted after 10 minutes.
- Must: writes of notebooks and snippets never leave a half-written file (temp file, then rename). A corrupt snippets file is reported, not replaced.
- Must: directory notebooks never overwrite a file changed on disk since it was loaded, never delete (trash only), and never rename over an existing file.
- Must: when an optional service is down, its controls show it as unavailable with a short reason, and nothing else breaks.
- Must: outputs saved to disk are capped (512 KB per cell) so a runaway print loop cannot bloat the notebook file.
- Should: a failed autosave shows "save failed" in the save status, and the next change saves again.

### 9.5 Performance

- Must: output appears while a cell is still running (streamed, flushed every 60 ms).
- Must: search answers in well under a second for a few hundred notebooks; it reports its own time.
- Should: the first spoken sound plays within a second of clicking read (only the first utterance has to render; the next is fetched while the current plays).
- Should: resizing columns restyles the grid directly while dragging and commits once on release, so the notebook does not re-render per pixel.

---

## 10. Suggested build order

M1. Shell and storage.
- Top bar, explorer with notebook list, create, rename, delete, open via `?nb=`, autosave.
- Cells with code editor, title, name, note text; add, delete, move.
- Exit: create a notebook, add three cells with text, reload, and everything is still there in a pretty-printed JSON file.

M2. Kernel.
- Python kernel process, nd-json protocol, execute with streaming, typed input, trailing expression display, rich display, matplotlib, errors with clean tracebacks, interrupt, restart, kernel pill, run all.
- Exit: `x = 1` in one cell and `x + 1` in the next shows 2; a plot shows; an infinite loop can be interrupted.

M3. Reading and layout.
- Text blocks above and below, the Info panel, folding, groups with sets, contents rail, variants with diff, console placement, expand, night mode.
- Exit: a 20-cell tutorial notebook reads as an outline and can be navigated from the contents rail.

M4. Practice.
- Exercises (prompt, starter, solution, reveal by line, hints), author mode, test-case cells, `cases.py`, column mode.
- Exit: a practice notebook with three questions and test cases can be solved and checked offline.

M5. Files, shell and servers.
- Project folders, file and shell cells, two-way file sync, `serve()` and the servers pane, REPL and inspector in the dock, file flyout, files cells, project files rail.
- Exit: write a FastAPI app in a file cell, serve it from a python cell, open its docs from the servers pane, edit the file and restart.

M6. Tools around the notebook.
- Search, snippets, packages drawer (install, uninstall, freeze, format), missing-module install button, settings drawer, stashes, directory notebooks with conflict detection.
- Exit: Ctrl+K finds a cell in another notebook; a missing import is fixed with one click; editing a file outside the app and saving in the app reports a conflict.

M7. Claude and speech.
- Claude bridge, coach kinds, cell and notebook chat, Q&A rail, OpenAI shim, TTS reading with highlights, explainer link, logo jump.
- Exit: "check my answer" returns a verdict; a cell's text is read aloud with the sentence highlighted; a LangChain OpenAI client pointed at the app gets an answer.

M8. Code aids.
- Library info API, import icons and underlines, hover cards, docs panel, colours and shading, function folding, variable column, line tags, console prompt, minimap, and the flyout that sets them.
- Exit: an `import pandas as pd` line shows the library's icon, which opens its docs; a printed line's tag jumps to the line that printed it; every aid can be switched off.

---

## 11. Known oddities not to copy

Structure:

- The API exists only as dev-server middleware. A production build serves a UI with no back end. Use a real server process instead.
- The local-only check is written twice (a shared guard plus a second copy inside the notebooks API). Keep one.
- Personal paths are hard-coded: the project folder used by the logo jump, the default Claude bridge folder, the explainer folder and the TTS help text. Make them configuration with no personal default.
- Two names for one thing: the notebook type is stored as `testing` and labelled "practice" and "▤", and `folder` is labelled "directory". Use one word each in storage and UI.
- `exit` lines are handled in the client, `p. ` lines in the kernel. Only cell runs see the first. Do both in the kernel so the REPL and the console prompt behave the same.
- Print tags and their jumps find cells by name, so with two cells of one name they go to the first. Use ids.
- A `toc` field is stored in notebooks but nothing reads it, and the video speed key lacks the app's key prefix.
- The dev server watches the virtualenv, so a pip install can reload the page.

Data safety:

- Opening another notebook within the 600 ms autosave delay drops the last edit. Save before switching.
- Output of a run that ends after the user opened another notebook is lost.
- Notebook files are written in place. Write a temp file and rename it, as the snippets file does. With the notebook open in two tabs, the last write wins; compare a version first.
- File cells win silently when both the cell and the disk changed, or when the kernel is new. REPL and console runs ignore the disk versions the kernel sends back, so the next cell run overwrites them.
- A duplicated notebook shares its project folder and cell ids with the original.
- Freeze replaces `requirements.txt`, comments included, without asking.
- The snippets server validates a snippet's id, name, description and code but not its tags, which the client relies on.

Running:

- `input()` typed in the REPL or the console prompt, or in a test-case cell in column mode, shows no box and blocks the kernel until interrupted.
- If the page closes first and the code calls `input()` later in that run, nothing cancels it. Waiting for input also counts towards the 10-minute limit.
- A project folder or file path that cannot be used ends the kernel instead of failing the cell.
- Stopping a kernel sends a kill to its process id 1.5 s later without checking that the process is still the same one. Cancel the timer when it exits.
- Starting a cell while a batch runs leaves the rest of the batch marked as queued.
- Group sets can be chosen in the UI but only made by editing the notebook file.
- Run all and run group run files cells as empty Python cells.
- Shift+Enter with "advance" counts editors on the page, so it lands on the wrong cell when some are folded or have no editor.
- Output that arrives while no cell is running goes to the server log only when servers exist; otherwise it is dropped. While another cell runs, it lands in that cell. Route stray output somewhere visible in every case.
- After a kernel restart the server log stays blank until the new kernel has logged more lines than the old one, because the client keeps asking from the old sequence number.
- Stopping a chat answer ends it in the browser only; the bridge may carry on with the job, because the server listens for the wrong close event.

Interface:

- "↝ links" does nothing unless "Aa names" is on as well.
- The "pip install" button on an error in the REPL does nothing.
- An error from the console prompt also shows as the cell's own error under its code.
- A formatter that rejects the code answers with the same status as a missing formatter.
- Search does not see the code of directory notebooks, because their stored JSON leaves code out and the index reads the stored files.
- Practice coach threads are session-only while cell chat is saved. Pick one rule and state it in the UI.
- Explain relies on opening a blank tab synchronously and then redirecting it, to dodge popup blocking. An in-app panel would be cleaner.
