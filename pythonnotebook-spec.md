# Python Notebook: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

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
- a snippet library, full-text search across notebooks, a file browser and a package manager.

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
| Note / after | The prose above a cell (`note`) and below it (`after`). Markdown-ish, with extras. |
| Variant ("version") | An alternative copy of a cell's code with its own outputs. One is live. |
| Text variant | An alternative copy of a cell's note or after text. |
| Group | A run of adjacent cells under one title that folds, runs and reads as a unit. |
| Group set | A named alternative within a group: cells tagged with a set are only shown and run when that set is chosen. |
| Exercise | A question attached to a cell: prompt, starter code, reference solution, explanation, hints. |
| Test-case cell | A cell flagged `runAbove`: running it first runs the cell above, then checks it. |
| Column mode | A layout that shows a problem cell and its test-case cell side by side as columns. |
| Stash | A saved copy of a cell's code or notes, set aside so the cell can be reset. |
| Snippet | A reusable named piece of code in a shared library across notebooks. |
| Project folder | A per-notebook working folder (`projects/<slug>` by default). The kernel runs there; file cells write there. |
| Served app | A web app a cell started with `serve(app)`. Runs on a background thread in the kernel. |
| Coach | Claude, reached through a local socket bridge, used for hints, checking, explaining and chat. |
| Print shorthand | A line starting `p. ` that the kernel runs as `print(...)`. |
| Exit line | A line reading `exit` at the left margin: the cell stops there. |

---

## 3. Recommended stack and runtime shape

- Front end: React 18 with TypeScript, built and served by Vite.
- Code editor: CodeMirror 6 with Python language support, language-data for other file types, autocomplete, and the One Dark theme at night.
- Back end: the API is a set of Vite dev-server middleware plugins. The rebuild may instead use a small Node HTTP server, but must keep one process serving both the UI and `/api`.
- Kernel: a Python 3 script, one process per notebook, spawned by the Node side and spoken to over stdin/stdout with newline-delimited JSON.
- Python environment: a `.venv` at the project root. `requirements.txt` lists black, matplotlib, langgraph, langchain-core, langchain-openai, grandalf, markdown, fastapi and uvicorn.
- Storage: plain JSON files on disk. No database.

Runtime shape:

```
browser (React UI)
   |  HTTP + nd-json streams, same origin, local only
Node dev server (Vite + API middleware)
   |-- notebooks/*.notebook.json, notebooks/snippets.json
   |-- one Python kernel process per open notebook (nd-json over stdio)
   |-- pip (packages), black/ruff (format)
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
  - Right: the right rails column. Contents (240 px) and snippets (280 px) side by side on top, the ask Claude rail (320 px) across the foot of both. A hidden rail's column is zero wide.
- Dock: a bar fixed to the bottom of the window (27 px closed, 288 px open) with the REPL, inspector and servers panes.
- Overlays: the file flyout (slides in from the left under the top bar), the settings and packages drawers (slide in from the right, up to 560 px), the search results dropdown, modal name dialogs, popovers.

Responsive rules:

- Must: below 1400 px the snippets rail is hidden.
- Must: below 1180 px the contents rail is hidden; the ask rail then takes the whole right column.
- Must: below 900 px everything stacks in one column. The explorer becomes a block capped at 50vh, the right rails 70vh high, and the page scrolls as a whole.
- Must: above 900 px the body does not scroll; only the notebook pane does.

### 4.2 URL and navigation

- Must: the open notebook is in the query string as `?nb=<id>`. The id is the notebook's path under `notebooks/` without `.notebook.json`, spaces written as `_`, slashes kept.
- Must: opening a notebook pushes a history entry; Back and Forward move between notebooks.
- Must: on load, open the notebook in the URL, else the most recently modified notebook.
- Must: remember the scroll position per notebook (the 10 most recent notebooks) and restore it on open.

### 4.3 Top bar

Left to right:

- Brand: the logo (28 px, the two-snake Python mark in blue #2f6fb5 and yellow #e8b007) and "Python Notebook". Ctrl+click (Cmd+click) on the logo jumps to the project's tile in the user's Claude-in-Browser tool (see 5.21).
- "open" label and a select listing every notebook.
- Search box, placeholder "search cells… Ctrl+K".
- "+ new notebook" and "▤ new practice" buttons.
- Spacer.
- Speed slider ("SPEED", 0.5–2×), shown only when the TTS server is up.
- Rail toggles, one touching strip of buttons tinted yellow, solid yellow while the rail shows: file flyout, ask Claude, notebook list (explorer), contents, snippets (snippets only above 1400 px).
- Night/day toggle (☾ / ☀).
- ⬢ packages.
- ⚙ settings.
- Kernel pill and save status, shown here only when the explorer rail is hidden (otherwise they live at the foot of the explorer).

- Must: every boxed control in the bar is 30 px high. When the bar runs short, the select and the search box shrink first.

### 4.4 Right rails

- Contents (section 5.12).
- Q&A ("Answers", section 5.13) and project files (section 5.17), stacked in the same column as contents with a rule between them.
- Snippets (section 5.14).
- Ask Claude (section 5.11), at the foot of the right column, 48% of its height, or all of it when the top row is empty.

---

## 5. Features and screens

### 5.1 Notebook list and management (explorer rail)

Header row:

- "notebooks/" label. Clicking it opens the notebooks folder in the OS file manager. It is also a drop target (drop a notebook to move it to the top level).
- A "recent" flyout listing recently opened notebooks.
- ◎ follow: scroll the tree to the open notebook.
- ⟳ refresh the list.
- ⊞ new folder notebook (directory), ▤ new practice notebook, + new notebook.

Below it:

- A filter field that narrows the tree by name.
- The tree:
  - Folders, with a count of notebooks inside and hover actions + (new notebook here), ▤ (new practice here), ⊞ (new directory notebook here), ✕ (delete the folder, only when empty). Folders fold; folded state is remembered.
  - Notebook rows: an icon (▢ standard, ▤ practice, a folder icon for directory notebooks), the name (ellipsised), and a meta line "N cells · 3h ago" (practice: "N questions"). Hover actions: ✎ rename, ⧉ duplicate, ✕ delete. The active notebook row has a pale accent background and a 3 px accent bar on its left edge.
  - Must: dragging a notebook row onto a folder moves it there.
- For directory notebooks, the folder tree panel (section 5.18).
- The variables panel (section 5.15), folding, its open state remembered.
- Foot: the kernel pill and the save status.

Rail sizing:

- Must: default width 340 px, minimum 240 px, and it never leaves less than 320 px for the notebook.
- Must: drag its right edge to resize; double-click the edge to reset. The width is remembered.

Actions:

- Create: ask for a name in the name dialog (5.20). New notebooks start with one default cell. New practice notebooks start with one question cell. The new notebook opens at once.
- Rename: the dialog writes the new name into the notebook and moves the file to match the new slug. Must refuse if the target file exists.
- Duplicate: copies to "X copy", then "X copy 2", and so on.
- Delete: asks to confirm, then deletes the file. The kernel for that notebook is stopped.
- Folders: create a folder; delete it only when it is empty ("That folder is not empty").

### 5.2 Notebook header

- h1 with the notebook name (prefixed ▤ for practice). Takes at most 60% of the width; the toolbar wraps instead.
- The file name in small monospace grey, as a link that reveals the file.
- "type" select: standard, testing, directory. For a directory notebook, a button showing the folder path that opens the directory picker.
- Toolbar (buttons wrap and right-align):
  - ▶▶ run all, ■ interrupt (enabled only while busy), ⟲ restart, ⟲▶ restart & run all.
  - ⌫ clear outputs, [ ] reset counts.
  - ✎ edit all text: every note and after becomes an open text box at once.
  - ▤ files: show the project files rail. ❝ Q&A: show the answers rail.
  - ⇕ expand: every cell shown whole, no inner scrollbars, output not height-capped.
  - ⎙ print last: the trailing bare value of a cell is printed with `print()` rather than shown as a repr (see 5.4).
  - Console select: where output sits relative to the code (under, right, left, or the browser default from settings).
  - Wrap select: line wrapping in editors (default from settings, on, off).
  - ▥ columns: column mode, shown only when the notebook has any test-case cells.
  - ▤ prints (testing notebooks): show what a function printed during each test case.
  - ↝ links: show code links from prose to code (5.8). ↝ all: link every mention, not only the first.
  - Aa names: colour proper nouns in the prose.
  - Testing notebooks only: ◎ hide answers (blanks every revealed solution), ↺ reset answers (every question back to its starter), ✎ author (edit questions, see 5.10), and the coach pill showing whether Claude is reachable.

### 5.3 About this notebook

Under the header, a folding panel "About this notebook" with three fields: Purpose, Audience and Overview (the notebook's description).

- Must: each field renders as Markdown, including fenced `html` blocks (sanitised), and switches to a text box on click.
- Must: folded state is saved in the notebook (`descriptionCollapsed`).

### 5.4 Cells: running Python

Running:

- Must: running a cell sends its code to the notebook's kernel and streams results back as they happen. Output batches are flushed to the screen every 60 ms.
- Must: the previous output stays on screen until the new run produces its first output, so the cell does not flash empty.
- Must: cells never run concurrently in one kernel. Requests queue on the server.
- Must: a run that takes longer than 10 minutes is interrupted and reports "Cell exceeded 10 minutes and was interrupted."
- Must: interrupt sends SIGINT. The cell ends with status "aborted" and the message "KeyboardInterrupt: execution was interrupted".
- Must: if the kernel process dies mid-run, the cell gets a `KernelExit` error and the kernel pill shows not started.

What a run shows:

- stdout as plain monospace text, stderr in the danger colour on a pale red background.
- The value of a trailing bare expression, set apart from what was printed. `_` holds the last value.
- A trailing multi-line string counts as a comment and shows nothing.
- Rich values: anything with `_repr_png_`, `_repr_svg_`, `_repr_html_` or `_repr_markdown_`; matplotlib figures (PNG at 110 dpi, tight bounding box); PIL images. Otherwise `repr()`.
- Must: open matplotlib figures are shown as PNGs after every cell and then closed. The kernel forces the Agg backend.
- `display(obj)` is available everywhere and shows one value at that point.
- Echo mode (per cell, the "echo" tool button): every top-level expression statement shows its value, not only the last.
- Print-last mode (per notebook, ⎙): a non-rich trailing value is printed instead of shown as a repr, and a trailing assignment to a plain name shows the assigned value.
- Must: prints and rich output appear in the order they happened, even though they travel on different channels (the kernel puts a barrier between them).

Errors:

- Must: the traceback hides the kernel's own frames. Cell frames are labelled `<cell NAME>` and show the source line.
- Must: an exception type can opt out of showing frames (a "quiet" flag), so a failing test run shows only the summary.
- Must: on `ModuleNotFoundError` the error carries the missing module, and the cell offers a one-click "install X" button. Import names map to pip names for the common mismatches (cv2 → opencv-python, PIL → pillow, sklearn → scikit-learn, yaml → pyyaml, bs4 → beautifulsoup4, dotenv → python-dotenv, and about ten more). Installing runs pip, invalidates import caches and re-runs the cell.
- Must: an error tail under the code shows the last three lines of the traceback and the first cell frame, with the exception name and quoted parts in bold. The failing line is highlighted red in the editor.
- `exit()` and `quit()` stop only the cell, shown as "SystemExit: code" on stderr.
- `input()` raises RuntimeError "input() is not available…", since there is no stdin.

Shorthands:

- Must: a line starting `p. ` followed by a valid expression runs as `print(expression)`. The editor marks such lines with an orange italic "print()" at the right edge.
- Must: a line that is exactly `exit`, `exit.` or `exit()` at the left margin stops the cell there: only the lines above it are sent. The editor shows the exit line hatched, greys everything below it, and puts a "× remove exit" button on the line.
- Should: if the code contains `uvicorn.run(`, print a tip that `serve(app)` is the better choice in a notebook.

Execution marks (left of the cell name):

- "not run" (italic, warn colour, and the header bar is hatched diagonally) for a cell that never ran or was cleared.
- `[*]` running, `[⋯]` queued, `[ ]` cleared, `[n]` done. Running and queued in the warn colour, error in red.

Counters:

- Must: each cell shows "ran N · edited M". An "edited" badge marks a cell whose code changed since its last run.

### 5.5 Cell modes: file and shell

The mode select in the cell header switches between python, file and shell.

File cells:

- Must: a path input appears. Running the cell ("▶ save") writes the code to that path inside the project folder and reports "saved <path> (N lines)". A `.py` file is also compile-checked and syntax errors are reported.
- Must: sync is two-way. If the file on disk changed since the cell last wrote it, the kernel sends the disk version back and the cell's code updates.
- Must: modules imported from the project folder are dropped from `sys.modules` when their file's mtime changes, so the next import picks up the edit.
- Must: without a project folder, report "file cells need a project folder…".
- Should: syntax highlighting follows the file's extension.

Shell cells:

- Must: run the code with `/bin/bash` in the project folder, stdin closed, the venv's bin first on PATH, `APP_DIR` set to the app root, and `VIRTUAL_ENV`/`MPLBACKEND` removed. Output streams. A non-zero exit prints "(exit status N)".

Project folder:

- Must: each notebook has a project folder, by default `projects/<slug of the notebook file>` under the app root, overridable per notebook (`projectDir`). The kernel changes into it before each run and puts it on `sys.path`. The app root is also on `sys.path`, so `notebooks/lib` helpers can be imported.

### 5.6 Served apps

A cell can start a web app that keeps running between cells.

- Must: `serve(app, port=None, host="127.0.0.1", name=None)` runs the ASGI app under uvicorn on a background daemon thread and returns a handle.
  - The name defaults to the variable name the app was assigned to.
  - The socket is bound before returning, so a busy port raises OSError in the cell.
  - With no port: a re-run under the same name keeps its previous port; otherwise a free port is picked.
  - Another served app on the requested port is stopped first.
  - Waits up to 10 seconds for startup. States: starting, running, stopped, error.
  - The handle shows as a small HTML card with the URL and a docs link, and has `stop()`, `start()`, `restart()`, `.url` and `.docs`.
- Must: `stop_server(name)` stops one; `stop_server()` stops all.
- Must: start, stop, restart and forget can be sent from the UI while a cell is running (they skip the cell queue).
- Must: uvicorn's log lines and any output printed while no cell is running go to a per-kernel server log (ring buffer of 500 lines with sequence number, time, server name, level and text).
- Must: restarting or stopping the kernel stops all its servers.

### 5.7 Cell layout and chrome

From top to bottom, a cell is:

1. Title row: number (a small grey square), fold chevron (minimise the whole block), title input ("Add a title…", max 90 characters), when folded the count "(N lines, M of text)", the text-above and text-below toggles (one control in two halves; dashed when off), and ▶ read (reads the title and text aloud).
2. The note above (5.8) and its versions bar.
3. The versions bar for code (5.9), when the cell has variants.
4. Cell header (wraps):
   - execution mark, name input (monospace bold, about 34 characters wide, max 40);
   - mode select, file path input for file cells, a "files" button;
   - ▶ run (primary blue) / ▶ save for file cells / ■ stop while running;
   - "show code" when the code is collapsed;
   - small stroked icon buttons: run with tests, run below, format, wrap, echo, explain, ask (with a count of questions), stash, and "stashed (n)" when there are stashes;
   - "ran N · edited M" and the "edited" badge;
   - right-hand actions: collapse code ▾, ⌫ clear output, ↑ move up, ↓ move down, ⧉ new variant, ⊞ group with the cell above, + add a cell below, ▤ add a files cell, ✕ delete.
5. The exercise panel (5.10), for question cells.
6. Code and output, in one of the layouts below.
7. Error tail under the code when the last run failed.
8. The stash list (5.16), the cell chat (5.11) when open, and the note below.

Layouts for code and output (console place, set per notebook or by default in settings):

- under: output below the code, capped at 70vh with its own scrollbar (uncapped when expand is on).
- right or left: a split, code in one column and output in the other; an empty output column says so.
- column mode for a problem cell followed by its test-case cell: one frame with columns "your code", "answer", "console", "test cases", "results", "notes". Column widths are relative and shared by every row, resized by dragging a handle on a column's right edge (trades width with the next column; minimum a quarter of a default column), evened out with a double-click, and remembered in the browser. Each column can be switched off; the answer column appears only when the answer is revealed.

States:

- Must: a running cell has a warm amber border and glow; a failed cell a red border.
- Must: a test-case cell is indented 32 px, butted against the cell above with a dashed top border, and tints its output green when every case passed, red when any failed.
- Must: after a test-case run, the cell minimises on success and opens on failure (not in column mode). A failure un-hides the results column.
- Must: cells are separated by 44 px.

Editor:

- Must: CodeMirror with line numbers, tab size 4, Python highlighting (or the file type's), no active-line highlight, no fold gutter, max height 60vh unless expanded. One Dark at night.
- Keys: Tab accepts a completion; Mod-Enter runs with tests; Shift-Enter runs (and moves to the next cell if the setting says so); Mod-S runs; Shift-Alt-X or Ctrl-Alt-X runs with tests; Mod-D deletes the line; Mod-Shift-/ toggles a triple-quoted block comment around the selection.
- Line decorations: the error line (red tint, 3 px red bar), the focused line after a jump from prose (purple tint, purple bar), the spoken line while reading code aloud (yellow tint, amber bar), print shorthand lines, exit lines.
- Should: "return to cursor" (a setting) puts the cursor back where it was after a run.
- Must: the most recently focused editor is remembered app-wide, so snippets and file paths can be inserted there.

Run variants:

- Run this cell; run with tests (this cell, then its test-case cell below); run from here (this and every cell below); Ctrl+click on run runs every cell above, then this one; run group; run all; restart & run all.
- Must: multi-cell runs go one at a time and stop at the first failure. Cells still queued go back to idle.
- Must: cells in a hidden group set are neither shown nor run.

Formatting:

- Must: "format" sends the code to the server, which tries black, then ruff. If neither is installed, it answers with a message and an install offer.

### 5.8 Text blocks (note and after)

- Must: click to edit; the text box grows with its content, commits on blur, Escape cancels.
- Must: render a light Markdown: paragraphs, lists, headings, bold, italics, inline code, links, tables, fenced code with highlighting. Line breaks are kept (`pre-wrap`).
- Must: fenced `html` and `svg` blocks render as sanitised HTML.
- Must: a line that is only a YouTube link becomes a pill; clicking plays the video inline in a 16:9 youtube-nocookie embed (max 748 px wide) under the text, with speed buttons from 1× to 2× (default 1.5×, remembered).
- Must: inline code that names something defined in the notebook (a `def` or `class`) shows as a code link: the word in monospace purple on a pale purple ground, followed by the line number. When links are on, a thin purple wire runs from the word down the left margin of the cell to that line of code, ending in an arrowhead and a dot. Clicking the link scrolls to and highlights the line.
- Must: any element with a `data-code="name"` attribute (in HTML blocks or diagrams) opens a popover listing the lines that mention or define the name, each a jump. "not found in the code" when there are none.
- Should: "Aa names" colours capitalised proper nouns green (semibold) and code-looking words purple monospace.
- Should: text versions: a tab row with ⧉ to copy the current text as a new version.
- Must: while the block is read aloud, the sentence being spoken is highlighted without reflowing the text (CSS Custom Highlight API, pale yellow).
- Empty note: a faint dashed placeholder that becomes visible on hover.

### 5.9 Variants (versions)

- Must: ⧉ on a cell creates a copy of the current code as a new version. A "versions" tab row shows each with its run count `[n]`. Each version keeps its own code, outputs and execution count.
- Must: clicking the live tab renames it inline; ▸ moves to the next; ≠ diff shows a line diff (longest common subsequence) between another version and the live one (live on the right) with "N removed, M added" or "The two versions are identical."; + copy; ✕ delete (not the last).

### 5.10 Practice notebooks and exercises

A practice (testing) notebook is made of question cells. Each has an exercise.

Exercise fields: prompt (Markdown), starter code, solution, explanation, hints (one per line).

Learner view:

- Must: the prompt renders above the code and can be read aloud.
- Must: the action bar: ◆ hint (count of hints used), ✓ check my answer, ✎ ask…, ◐ reveal a line, ◉ show / ◎ hide answer, ↺ reset code, ⌫ clear coach, ■ stop.
- Hints: written hints are given first, in order; once they run out, the coach writes the next one. Must never give away the solution.
- Check my answer: the coach evaluates the code (and its last output) against the question and the reference answer. The reply opens with CORRECT, CLOSE or NOT YET, shown as a coloured verdict.
- Reveal a line: the answer box shows the solution with hidden lines masked by ▒ blocks (3 to 32 wide, the indent kept), revealing one more line per click. The header reads "answer — x of y lines".
- Show answer: the whole solution, with "⇥ use as my answer" (copies it into the editor), hide, the explanation, and "▸ walk me through it" (coach walkthrough).
- Must: coach messages carry a tag (hint, check, walkthrough, coach) and verdict colours. Threads and reveal state last only for the session.
- Must: when Claude is not reachable, an offline note explains it and only the written hints work.

Author view (✎ author in the header):

- Must: fields to edit the question, starter code, reference answer, explanation, and hints one per line.

New question cells are named "Question N" with starter "# your answer here".

Test cases:

- A test-case cell (`runAbove`) usually calls `check(fn, cases)` from `notebooks/lib/cases.py`. That helper, shipped with the app:
  - takes cases as `(args, expected)` pairs; prints each input, the result and ✔ or ✘;
  - copies inputs before the call so in-place edits do not change the printed input;
  - supports `linked([...])` and `tree([...])` (LeetCode level order) for linked lists and trees, and `Raises(ExceptionType)` as an expected value;
  - catches what the function printed during each case and shows it indented under the case ("printed:" then "│ line"), unless the notebook's prints toggle is off (the kernel sets `NOTEBOOK_CASE_PRINTS=0`) or `prints=False` is passed;
  - ends with "N/M passed" and raises a quiet `CasesFailed` when any case failed.
- Should: also ship `fakellm.py` (a scripted stand-in LLM client for offline agent exercises) and `graph_draw.py` (draws a compiled LangGraph graph as a dark-styled SVG).

### 5.11 Ask Claude (chat)

Two places: a chat panel per cell (opened from the ask tool button) and the ask rail for the whole notebook.

- Head: "ask Claude about this cell", "ask Claude about this notebook", or "ask Claude anything" when the rail's general toggle is on.
- Buttons: notebook/general toggle (rail only), blunt (shorter, franker answers), # answer numbers, "explain it" (a one-click walkthrough of the cell or notebook), "read answers aloud" checkbox, trash (clear the thread, with confirm).
- Thread: numbered questions and "claude" answers. Claude is told to open with a reworded "Q: …" line; that line shows with copy and "+ snippets" (save the answer's code as a snippet). Answers render as Markdown. ▲ ▼ jump between answers. The thread follows the bottom while an answer streams.
- Input: Enter sends, Shift+Enter is a newline. ask / ■ stop.
- Must: the per-cell thread is saved in the cell (`chat`); the rail thread is saved in the notebook (`askThread`).
- Must: the blunt, auto-read and general settings are per browser.
- Must: each question carries context: for a cell, its title, the text above and below, the code, the mode and the last output; for the notebook, all cells clipped to 40,000 characters; plus the last 6 turns, each clipped to 600 characters.
- Should: with auto-read on, each answer is read aloud when it completes (prose only, code blocks skipped).

### 5.12 Contents rail

- Header "CONTENTS" with ▶ read the whole notebook aloud.
- Numbered rows, one per cell title (or name). A folded group shows as one bold row with its member count.
- Must: the active row is the cell that has crossed 25% of the viewport height; it has the accent background and a left bar.
- Must: click a row to scroll to its cell. Drag the grip to reorder cells. Click the number to type a new position. Double-click to rename.
- Each row shows an execution badge ("not run" when it never ran) and a ▶ that runs the cell.

### 5.13 Answers rail (Q&A)

- Must: lists every question asked in the notebook's cell chats, grouped by cell, with the answers, so a notebook's Q&A reads as one page. Clicking a cell's heading scrolls to it.

### 5.14 Snippets

A shared library of code pieces, stored in one file for all notebooks.

- Must: a sticky header with the title and every tag as a filter chip. Tags get one of 12 hues from a hash of the name.
- Must: each snippet shows its name, description, tags and a 4-line syntax-highlighted preview. List rows are zebra-striped.
- Actions: insert (at the cursor of the last-focused editor, else as a new cell at the end), copy, edit, delete (button turns into "really delete?").
- Form: code editor, name, description, tags, save, format, cancel. A new snippet starts from the editor's current selection.
- Must: a change in one place (for example "+ snippets" in a chat) refreshes the rail (a page-wide "snippets changed" event).

### 5.15 Variables panel

- Must: lists the kernel's user names: name, type and a short summary (repr capped at 140 characters, or the `__name__` of modules, functions and types). Hides dunders, the injected helpers and `_`. Sorted case-insensitively.
- Must: refreshes after each run while open.

### 5.16 Stashes

- Must: "stash" asks for a name (name dialog), saves the cell's current code (or notes) as a stash with a timestamp, then resets the code to the exercise starter (or empty) and clears the notes.
- Must: "stashed (n)" opens a zebra-striped list of stashes with restore and delete. Restoring asks before overwriting work that is not itself stashed.

### 5.17 Files: flyout, files cells, project files

File flyout (toggle in the top bar):

- Must: slides in from the left edge under the top bar, 520 px wide (or the window width), above the dock. Escape or a click outside closes it.
- Top: back, forward and up buttons; place buttons home, Downloads and project folder, plus up to 8 typed places (folders the user typed) in tints.
- Path input with copy. A search box that searches below the current folder (200 ms debounce).
- Sort by name A–Z, size or date.
- Rows: tree caret for folders, a file-type icon coloured by kind (folder, python, code, data, doc, pdf, image, media, archive, notebook, other), name, size, and age ("3h ago"). Zebra-striped.
- Clicking a file previews it under, left of or right of the list, with "copy path" and "insert path" (a JSON-quoted path inserted at the last editor's cursor).
- Keys: Ctrl+Left / Ctrl+Right for back and forward.
- Settings affect it: show sizes in KB, number the rows.

Files cell (a cell kind that is a file listing, added with ▤):

- Up, a path input, refresh, a count, the resolved path, a table of name, size and time. A preview pane renders `.md` files as Markdown with a source toggle.

Project files rail (▤ files in the header):

- The notebook's project folder as a tree, the folder path in an input (to change it), open in the OS file manager, copy path.

### 5.18 Directory notebooks

A directory notebook turns a folder on disk into a notebook: every text file is a cell in file mode.

- Must: the folder is an absolute path (`~` expands to home). Refuse the filesystem root, the home folder itself and anything inside `node_modules`.
- Must: walk the folder, skipping `node_modules`, `__pycache__`, `venv`, `dist`, `build`, `target`, `coverage` and hidden entries, lockfiles and `*.notebook.json`.
- Limits: 200 KB per file, 150 cells, 4 MB total, 5000 files walked. When files are left out, the notebook shows "N more not loaded: click one below to open it".
- With more than 12 files, cells start with their code collapsed.
- Must: cell ids are stable per relative path (a short hash of the path), so prose and state attached to a cell survive a rescan.
- Must: the stored notebook JSON keeps everything except the code; code always comes from disk.
- Must: on save, a file is written only if its content on disk still matches what the client last loaded (compare hashes). Otherwise the file is reported as a conflict and not overwritten; the UI says which files conflicted.
- Must: the folder tree panel in the explorer shows the folder; rename a file (never overwrites) or move it to the trash (`gio trash`; never delete outright). Enter a subfolder, leave it, rescan.

### 5.19 Search

- Must: the search box (Ctrl+K focuses it) searches every notebook's cells as you type.
- Index: in memory, rebuilt per file when its mtime or size changes. Fields and weights: cell name 8, title 8, exercise prompt 2, note 2, code 3, after 1.
- Query: words and "quoted phrases". A cell matches only if it contains every term. Score is the sum over fields of occurrences times weight, plus 1 when the notebook name matches.
- Results (max 80): a dropdown, each hit showing the notebook, the cell name, the field, and the best-matching line as a snippet (max 200 characters) with the terms marked. Header: "N hits in M notebooks · X ms".
- Must: choosing a hit opens the notebook and scrolls to the cell.
- Must: a new query cancels the one in flight.

### 5.20 Name dialog

- Must: a modal dialog used for new notebook, rename, new folder and stash names. It validates as you type (empty, characters not allowed, name already taken) and shows the resulting path, "saved as notebooks/…".

### 5.21 Integrations with local tools

All optional. The app must work without any of them.

Claude bridge (coach, ask, OpenAI shim):

- The app talks to a local "Claude in browser socket" service over WebSocket, `ws://127.0.0.1:8787` by default.
- Must: check it with a quick TCP probe (700 ms). The coach pill and offline notes depend on it.
- Should: a "start" action launches it via its own `ensure_server.py` script (only when the host is local).
- A question is sent as `{prompt, sessionId, resume: false}`. Frames back: queued ("waiting, N job(s) ahead"), accepted ("thinking…"), assistant text, tool use ("using X…"), result (the final text), error. Statuses show in the chat while it works.
- Timeouts: 3 minutes for coach and ask; 5 minutes for the OpenAI shim.

OpenAI-compatible shim:

- Must: `/v1/models` and `/v1/chat/completions`, so notebook code using an OpenAI client (for example `langchain-openai` with `base_url` set to the app) is answered by Claude through the bridge. The model is "claude-socket". See 6.9.

Text to speech:

- Must: a proxy to a local TTS server (default `http://127.0.0.1:4006`). Never started by the app.
- Must: reading is a queue of short utterances (sentences for prose, non-blank lines with letters or digits for code, cell titles then their text for the whole notebook). The next clip is fetched while the current one plays.
- Must: clips are rendered at 1× and sped up in the browser with pitch preserved, so one cached clip serves every speed. Speeds: 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2. The speed is remembered and changes apply mid-clip.
- Must: one voice at a time; starting anything stops what was playing; pressing the same read button again stops it. Escape pauses and resumes.
- Must: the current sentence or code line is highlighted while it is spoken.

Code Explainer:

- Should: "explain" writes the cell's code to a temp file (`/tmp/python-notebook-snippets/<notebook>--<cell>.py`), starts the separate Code Explainer app through its own launcher if it is down, and opens it in a new tab at that file. The tab is opened synchronously on click (to avoid popup blocking) and then pointed at the URL.

Logo jump:

- Should: Ctrl+click on the brand logo asks the server to tell SlickRun (`localhost:16012`, token from `<config-dir>/slickrun/token`) to focus the project's Claude-in-Browser tile; fall back to the tile host directly. The gesture is swallowed so the click does nothing else. The logo's tooltip says so.

### 5.22 Dock (bottom)

A bar fixed to the bottom of the window. Its open state is remembered. When open, it shows its panes side by side, each an equal column.

- REPL: a one-line input with a `>>>` prompt that runs against the current notebook's kernel. Enter runs; ↑ and ↓ walk history. Each turn shows the input and its output.
- Inspector: the kernel's variables as a filterable table (name, type, summary).
- Servers: appears once a cell has served an app, and opens the dock by itself the first time. Rows (zebra-striped): a lamp (grey stopped, amber starting, green with a halo running, red error), name, the app object, URL, docs link, restart and stop (or start and forget when stopped), and the error if any. Below, the server log: sequence number, time, server name and text. Polled every 1.5 s.

### 5.23 Settings drawer

Opens from the right. Every setting is per browser:

- Shift+Enter: stay on the cell, or advance to the next.
- Wrap lines (the default for notebooks that do not set it).
- Console place: under, right or left (default for notebooks that do not set it).
- Return to cursor after a run.
- File explorer: show sizes in KB; number the rows.

### 5.24 Packages drawer

- Must: venv path and Python version at the top.
- Install box: type a package spec, press install; pip's output streams into a log.
- Filter, then the installed list (name and version) with ✕ uninstall on each.
- "freeze → requirements.txt": writes the installed set to `requirements.txt` and shows the body.
- Footer note: an installed package is importable at once; an upgraded one needs a kernel restart.
- Must: package specs are validated (letters, digits, `-_.`, extras, version operators only) before pip sees them.

### 5.25 Night mode

- Must: ☾ / ☀ toggles a dark palette (a body class). Remembered per browser. Editors switch to One Dark.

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
projects/<slug>/                default project folder per notebook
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
- `purpose: string`, `audience: string` About panel fields.
- `descriptionCollapsed: boolean` About panel folded.
- `type: "standard" | "testing" | "folder"`.
- `cells: Cell[]`.
- `groups: CellGroup[]`.
- `askThread: ChatTurn[]` the notebook-wide chat.
- `textEditAll: boolean` every text block open for editing.
- `toc: boolean` contents rail shown.
- `markProperNouns: boolean` the "Aa names" toggle.
- `expandAll: boolean` the expand toggle.
- `functionLinks: boolean`, `functionLinksAll: boolean` code links.
- `printLast: boolean` print-last mode.
- `casePrints: boolean` show prints inside test cases (default true).
- `columns: boolean` column mode (default true).
- `consolePlace: "" | "under" | "right" | "left"` ("" means the browser default).
- `wrap: "" | "on" | "off"`.
- `filesPane: boolean`, `answersPane: boolean` right rails shown.
- `projectDir: string` project folder override; for directory notebooks, the absolute folder.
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
- `noteVariants: TextVariant[]`, `noteVariant: string`, `afterVariants: TextVariant[]`, `afterVariant: string`.
- `outputs: Output[]`, `execCount: number | null`.
- `runCount: number`, `editCount: number`.
- `exercise?: Exercise`.
- `variants: Variant[]`, `variant: string` id of the live one.
- `group?: string` group id. `groupSet?: string` the set this cell belongs to within its group.
- `runAbove: boolean` a test-case cell.
- `wrap: boolean | null` per-cell wrap override.
- `echoAll: boolean` echo mode.
- `chat: ChatTurn[]`, `notes: string`, `stashes: Stash[]`.

Default new cell: code `import sys` and a hello print, named "Cell N".

Output, one of:

- `{ kind: "stream", name: "stdout" | "stderr", text }`
- `{ kind: "display", data: { "text/plain"?, "text/html"?, "image/png"?, "image/svg+xml"?, "text/markdown"? } }`
- `{ kind: "error", ename, evalue, traceback: string[], missingModule?: string }`

Must: adjacent stream outputs of the same name are merged. Saved outputs are capped at 512 KB per cell; beyond that they are dropped and replaced with "[N outputs too large to save — re-run the cell to see them]".

Other shapes:

- Exercise: `prompt, starter, solution, explanation: string; hints: string[]`.
- Variant: `id, label, code: string; outputs: Output[]; execCount: number | null`.
- TextVariant: `id, label, text: string`.
- CellGroup: `id, title: string; collapsed: boolean; sets: {id, label}[]; set: string` (the chosen set).
- Stash: `id: string; kind: "code" | "notes"; name: string; at: number; text: string`.
- ChatTurn: `id: string; role: "learner" | "coach"; text: string; at: number; error?: boolean`.
- Snippet: `id, name, description, code: string; tags: string[]`.

Groups:

- Must: a group is a run of adjacent cells sharing a group id. Operations: group with the cell above, extend the group by the next cell, dissolve, move a cell in or out by reordering.
- Group header: fold, the cell range ("1–3"), title input, "(N cells, M lines)", ▶▶ run group, ▶ read, + extend, ✕ ungroup, and the sets row (tabs for each set, add a set, choose a set).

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
POST   /api/notebooks/reveal  { path? }                   -> { ok, dir }  opens the OS file manager
```

- Must: a missing file is 404. Errors are `{ error: string }`.
- Must: renaming or deleting a notebook stops its kernel.
- Must: the client autosaves 600 ms after the last change and shows "saving…", "saved" ("all changes saved") or "error".

### 6.5 Kernel API

All under `/api/kernel/:file`, where `:file` is the notebook id.

```
GET  /api/kernel/:file
  -> { file, running, ready, busy, startedAt, execCount, python, version, cwd }
POST /api/kernel/:file/execute
  { code, cell, printLast, echoAll, casePrints, files, filePath, projectDir, shell }
  -> nd-json stream (application/x-ndjson, unbuffered) of kernel messages, ending with done
POST /api/kernel/:file/reset          -> nd-json stream; clears the namespace and counts
POST /api/kernel/:file/interrupt      -> { ok }
POST /api/kernel/:file/restart        -> status
POST /api/kernel/:file/stop           -> { ok }
GET  /api/kernel/:file/vars           -> { vars: [{ name, type, summary }] }
GET  /api/kernel/:file/servers?since=N
  -> { servers: [{ name, app, host, port, url, docs, state, error, startedAt }],
       log: [{ seq, t, server, level, text }],      // lines after seq N
       running }
POST /api/kernel/:file/servers/:name/:op   op = start | stop | restart | forget
                                            409 when the kernel is not running
```

- Must: no venv gives 503 with "No virtualenv found at .venv — run ./startup-ui.sh…".
- Must: the client polls kernel status every 5 seconds and the kernel pill reads "● kernel: not started", "starting…", "idle · 3.12" or "busy · 3.12". Idle is green, busy amber.
- Must: `files` in the execute body is the notebook's file-mode cells `{path, code}`, so the kernel can write them before running and keep its sync map current.

### 6.6 Kernel protocol (Node to Python)

Newline-delimited JSON on the kernel's stdin and a private copy of its original stdout. User prints go elsewhere, so they can never corrupt the protocol.

In:

```
{ type: "execute", id, code, cell, print_last, echo_all, case_prints, files, file_path, project_dir, shell }
{ type: "reset" }
{ type: "vars" }
{ type: "shutdown" }
{ type: "server-start" | "server-stop" | "server-restart" | "server-forget", name }
```

Out:

```
{ type: "ready", python, version, cwd }
{ type: "stream", name: "stdout" | "stderr", text }
{ type: "display", data: { mime: value } }
{ type: "error", ename, evalue, traceback: [string], missing_module, cell }
{ type: "done", id, status: "ok" | "error" | "aborted", count }
{ type: "vars", vars: [...] }
{ type: "file", path, content }          // a file cell's disk copy changed
{ type: "servers", servers: [...] }
{ type: "server-log", server, level, text }
```

- Must: the kernel captures output at the file-descriptor level (so C extensions and subprocesses are caught too), with reader threads forwarding chunks as stream messages.
- Must: spawn as `.venv/bin/python -u kernel.py` from the app root with unbuffered output and no bytecode writing. Started lazily on the first request.
- Must: stop sends shutdown, then kills after 1.5 s.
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
POST /api/packages/install   { name }  -> nd-json: { type: "stream", name, text } ... { type: "done", ok, code | error }
POST /api/packages/uninstall { name }  -> same
POST /api/packages/freeze             -> { ok, file, body }
POST /api/packages/format    { code } -> { code, via: "black" | "ruff" }
                                          501 { error, installable } when neither is installed
```

- Must: only a missing snippets file means an empty list. Any other read error is reported, so a corrupt file is never overwritten with an empty one.

### 6.9 Coach, speech, explain, logo jump, OpenAI shim

```
GET  /api/coach                   -> { available, host, port, dir }
POST /api/coach/start             -> { available, ... }
POST /api/coach/ask
  { kind: "hint" | "evaluate" | "explain" | "ask" | "cell" | "notebook" | "general",
    prompt, code, solution?, output?, hintsGiven?, question?,
    history?: [{ role, text }], notebook?, cell?, title?, textAbove?, textBelow?, mode?, blunt? }
  -> nd-json: { type: "status", text } ... { type: "text", text } ... { type: "done", text, isError } | { type: "error", error }

GET /api/speak/status             -> { available, url }
GET /api/speak?text=...&voice=... -> audio/mpeg   (text max 800 chars, 30 s timeout, cached 1 day)

GET  /api/explain                 -> { available, url }
POST /api/explain/start           -> { available, url }
POST /api/explain/open { code, cell, file } -> { url, file }

POST /api/cib/focus               -> { success }

GET  /v1/models                   -> { object: "list", data: [{ id: "claude-socket", ... }] }
POST /v1/chat/completions         OpenAI request shape
  -> OpenAI response shape, or a single SSE chunk then a stop chunk then [DONE] when stream is true
```

Prompt rules the coach must follow:

- hint: escalate with the number of hints already given; never reveal the solution or write the code.
- evaluate: open with CORRECT, CLOSE or NOT YET, then why.
- explain: walk through the reference solution, after it is revealed.
- ask, cell, notebook, general: answer the learner's question with the given context.
- Every kind: open with a one-line "Q: …" rewording of the question. With blunt on, short and frank.
- Clipping: prompt 4,000 characters, code 6,000–8,000, output 3,000, notebook 40,000, history 6 turns of 600.

OpenAI shim rules:

- Must: flatten messages into one prompt: system messages first as "SYSTEM INSTRUCTIONS", earlier assistant turns as "YOUR EARLIER ANSWER", then the user turns.
- Must: reject `n > 1` and `response_format` with 400. Usage is reported as zeros. Errors use the OpenAI error shape.

### 6.10 Local-only guard

- Must: every `/api` and `/v1` request is refused with 403 `{ error: "Only available on this machine" }` unless the remote address is loopback, the `Origin` header is absent or a localhost origin, and `Sec-Fetch-Site` is not `cross-site`.

### 6.11 Browser storage

Per-browser preferences in localStorage, all keys prefixed `python-notebook.`:

| Key | Holds |
| --- | --- |
| night | night mode |
| explorer-rail, explorer-width | explorer shown, its width |
| contents-rail, snippets-rail, ask-rail | right rails shown |
| vars.open | variables panel open |
| scroll | scroll position per notebook (last 10) |
| shift-enter, console-beside, return-to-cursor, wrap-lines | settings |
| files-min-kb, files-numbered | file explorer settings |
| folded-folders, folder-tree-folded | folded folders |
| explorer-target | the folder new notebooks go to |
| dock | dock open |
| flyout-* | flyout places, sort, preview side |
| chat.autoread, ask.general, ask.blunt, ask.answer-numbers | chat preferences |
| speech.speed | reading speed |
| columns.layout | column-mode widths and hidden columns |
| yt-speed | YouTube embed speed |

---

## 7. Live updates

- Must: cell output arrives as an nd-json stream on the execute response, rendered every 60 ms.
- Must: kernel status by polling every 5 s; the servers pane by polling every 1.5 s with `since` so only new log lines travel.
- Must: pip install and uninstall output, coach answers and reset all stream as nd-json.
- Must: the variables panel and inspector refresh after each run.
- Must: a kernel exit is pushed to the waiting request, so a running cell ends at once with `KernelExit`.
- There is no file watching of `notebooks/`. The list refreshes on demand (⟳) and after the app's own changes. Directory notebooks re-read disk on open and on rescan; file cells learn of disk edits on their next run.

---

## 8. Visual design conventions

### 8.1 Principles

- Quiet and flat. Square corners everywhere (border radius 0), thin 1 px borders, one soft shadow on cells. No rounded pills.
- The notebook is the subject. Chrome is grey and small; the code, prose and output carry the colour.
- Colours are named by the job they do (surface, border, accent, ok, warn, danger, code) and night mode is a second set of the same names, not a second stylesheet.
- Hover changes fade in over 0.18 s; none when the user prefers reduced motion.
- Lists are zebra-striped and, where it helps, numbered. Scrollbars show only the thumb, no track.
- Decorative glyphs are plain text characters (▶ ■ ⟲ ⌫ ✎ ⧉ ⊞ ✕ ▤ ◆ ◉), not an icon font. The cell tool row uses small hand-drawn 14 px stroked SVG icons (1.3 px stroke) so they match in every font.

### 8.2 Type

- UI and prose: the system sans stack (-apple-system, Segoe UI, Roboto, sans-serif).
- Code, names, counts and paths: a monospace stack (ui-monospace, SF Mono, Menlo, Consolas).
- Sizes: buttons 13 px; prose 14 px with line height 1.6; output 12.5 px with line height 1.5; editor line height 1.55; cell index 12 px; kernel pill and small labels 11 px; notebook h1 20 px; brand 14 px semibold.
- Small section labels (CONTENTS, SPEED, flyout heads) are 11 px uppercase with 0.08em letter spacing in a muted grey.

### 8.3 Colour

| Role | Day | Night |
| --- | --- | --- |
| Page background | #f4f5f7 | #14171c |
| Surface | #ffffff | #1b1f26 |
| Surface 2 (headers, output) | #fafbfc | #21262e |
| Surface 3 (hover) | #eef0f3 | #2a303a |
| Hairline | #eceef1 | #2c323b |
| Border | #dde0e4 | #333a45 |
| Border strong (buttons) | #c8ccd2 | #414a58 |
| Text | #1a1d21 | #e6eaf0 |
| Muted text | #5b636d | #9aa4b2 |
| Accent (primary buttons, links, active bar) | #2f6fb5 | #4b8fe0 |
| Accent soft (active rows) | #e9f0fb | #223247 |
| OK (idle kernel, passed tests, proper nouns) | #1f7a4d on #eefaf2 | #6cc79a on #16301f |
| Warn (busy, running, not run) | #8a6d1f on #fdf5e7 | #e0b566 on #33291a |
| Danger (errors, stderr) | #b42318 on #fde8e8 | #f08a7f on #3a1f1c |
| Code words and links | #7a3ea3 on #f6f2fb | #c39ae4 on #2a2233 |
| Rail toggles | yellow rgba(255,216,77) at 6% off, 20% on, border #d9b93a at 55% | same |
| Spoken highlight | rgba(247,213,90) at 30–40% with an amber #e0a92a edge | 20–25% |

Editor line tints: error rgba(214,69,65,0.16) with a 3 px #d64541 bar; focus rgba(122,62,163,0.12) with a purple bar; spoken yellow with an amber bar; print shorthand label #e67e22.

### 8.4 Components

- Buttons: 13 px, 5 px × 10 px padding, 1 px strong border, white. Hover surface 3. Primary: accent fill, white text. Active (toggled on): accent-soft fill and accent border. Danger: turns red on hover. Disabled: 40% opacity.
- Touching button groups share borders (each next button pulled left by 1 px), so several buttons read as one control.
- Kernel pill: 11 px, small padding, border, muted when stopped, green when idle, amber when busy.
- Cell: white, 1 px border, shadow 0 1px 3px at 5%. Title row white; header row surface 2 with a hairline under it.
- Output area: surface 2, hairline above, 4 px vertical padding.
- Active list row (explorer, contents): accent-soft background with a 3 px accent bar on the left.
- Group: a strong border around its cells on the page background, the header a row of its own.
- Popovers and flyouts: surface, strong border, a soft shadow (flyout 4px 0 18px at 14%).
- Dock: white, top border and an upward shadow.

### 8.5 Layout metrics

| Item | Value |
| --- | --- |
| Top bar | 51 px, 20 px side padding, 12 px gaps, 30 px controls |
| Explorer | 340 px default, 240 px min |
| Contents rail | 240 px |
| Snippets rail | 280 px |
| Ask rail | 320 px |
| Notebook pane padding | 24 px sides and top, 80 px bottom |
| Gap between cells | 44 px |
| Test-case cell indent | 32 px |
| Cell output max height | 70vh (unless expanded) |
| Editor max height | 60vh (unless expanded) |
| Dock | 27 px closed, 288 px open |
| Drawers | min(560 px, window) |
| File flyout | min(520 px, window) |
| Scrollbar | 18 px vertical, 15 px horizontal, thumb grey at 45% (65% on hover) |
| Breakpoints | 1400 px (snippets), 1180 px (contents), 900 px (stacked) |

### 8.6 Logo and favicon

- Must: an SVG two-snake Python mark, the upper snake blue #2f6fb5 and the lower yellow #e8b007, used as the favicon and the 28 px header mark. The page title is "Python Notebook".

---

## 9. Non-functional requirements

### 9.1 Local only, no auth

- Must: bind to 127.0.0.1 and refuse non-local and cross-site requests (6.10). There are no users, logins or tokens.
- Must: the kernel runs arbitrary code as the user. That is the point; the guard is what keeps other sites and machines out.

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
| TTS_URL | http://127.0.0.1:4006 | text-to-speech server |
| EXPLAINER_DIR | the Code Explainer project folder | its launcher |
| EXPLAINER_PORT | 11397 | its port |
| EXPLAINER_URL | http://localhost:11397 | its URL |
| SLICKRUN_PORT | 16012 | SlickRun, for the logo jump |

Inside the kernel: `MPLBACKEND=Agg`, `PYTHONUNBUFFERED=1`, `PYTHONDONTWRITEBYTECODE=1`, `NOTEBOOK_CASE_PRINTS` (0 or 1 per run), and `APP_DIR` in shell cells.

### 9.4 Robustness

- Must: one kernel per notebook, so two open notebooks never share state. A crash in one does not touch the others.
- Must: queued execution; a stuck cell is interrupted after 10 minutes.
- Must: writes of notebooks and snippets never leave a half-written file (snippets: temp file then rename). A corrupt snippets file is reported, not replaced.
- Must: directory notebooks never overwrite a file changed on disk since it was loaded, never delete (trash only), and never rename over an existing file.
- Must: when an optional service is down, its controls show it as unavailable with a short reason, and nothing else breaks.
- Must: outputs saved to disk are capped (512 KB per cell) so a runaway print loop cannot bloat the notebook file.
- Should: a failed autosave shows "error" in the save status, and the next change saves again.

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
- Python kernel process, nd-json protocol, execute with streaming, trailing expression display, rich display, matplotlib, errors with clean tracebacks, interrupt, restart, kernel pill, run all.
- Exit: `x = 1` in one cell and `x + 1` in the next shows 2; a plot shows; an infinite loop can be interrupted.

M3. Reading and layout.
- Markdown notes above and below, folding, groups with sets, contents rail, variants with diff, console placement, expand, night mode.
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

---

## 11. Known oddities not to copy

- The API exists only as dev-server middleware. A production build serves a UI with no back end. Use a real server process instead.
- The local-only check is written twice (a shared guard plus a second copy inside the notebooks API). Keep one.
- Personal paths are hard-coded: the project folder used by the logo jump, the default Claude bridge folder, and the explainer folder. Make them configuration with no personal default.
- Search does not see the code of directory notebooks, because their stored JSON leaves code out and the index reads the stored files. Index from disk for those, or say that search skips them.
- The snippets server validates a snippet's id, name, description and code but not its tags, which the client relies on. Validate tags too.
- Practice coach threads and reveal state are session-only while cell chat is saved. Pick one rule and state it in the UI.
- Two names for one thing: the notebook type is stored as `testing` and labelled "practice" and "▤", and `folder` is labelled "directory". Use one word each in storage and UI.
- Output that arrives while no cell is running goes to the server log only when servers exist; otherwise it has no obvious home. Route stray output somewhere visible in every case.
- Explain relies on opening a blank tab synchronously and then redirecting it, to dodge popup blocking. It works, but an in-app panel would be cleaner.
- `exit` lines are handled in the client, `p. ` lines in the kernel. Do both in one place (the kernel) so the REPL and other callers behave the same.
