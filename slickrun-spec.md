# SlickRun: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

SlickRun is a local, single-user command launcher for a Linux desktop (X11, built and used under KDE Plasma). It is a Linux take on the Windows "SlickRun" idea of **magic words**: you press a hotkey, a small window appears next to the mouse pointer, you type a short name, press Enter, and something happens:
- a folder opens in the file manager;
- a web page opens in the browser;
- a shell command runs, and its output is shown in the window, streamed line by line if it is long;
- a desktop window (an IDE, a terminal, another app) is brought to the front, on whatever virtual desktop it lives;
- a browser **tab** anywhere in any window of any connected browser is brought to the front;
- a group of tabs opens as one window, or the existing window for that group is shown;
- a project is opened in an IDE, or its IDE window is focused if already open;
- a short piece of text (a phone number, a note) is shown.

The magic words live in one plain-text file, `actions.txt`, one per line. Editing the file reloads the launcher on its own.

SlickRun is also the machine's **always-up local automation service**. Its server listens on a fixed port (16012 in the original) and other local programs call it over HTTP to:
- find and focus a browser tab by text or by port number (`/api/tab/<query>`);
- focus a tab or open a URL if none matches (`/api/tab-or-open`);
- open or re-show a named window of tabs, starting the local apps those tabs point at first (`/api/tablist`);
- run any named action (`/api/run/<name>`);
- jump to a project's tile in the "Claude in Browser" tool (`/api/cib/goto`), which is how every other app on the machine implements "Ctrl+click the logo to jump to where this app is edited".

Three pieces make it up:
1. **The server**: a Node process that parses `actions.txt`, runs actions, drives the window manager through command-line X11 tools, and exposes the HTTP API.
2. **The launcher page**: a tiny 400×400 web page shown in a chromeless browser "app" window that the server itself opens and manages.
3. **The Tab Bridge**: a small Chromium-family browser extension that keeps a WebSocket open to the server, so the server can list every open tab and activate one. Without it, tab features degrade to a keystroke-driven fallback or are unavailable.

### 1.2 Users

- **The owner** is the only user: a developer who runs a dozen local web apps, many browser windows across several virtual desktops, and several IDE projects. They want to reach any of these in two or three keystrokes, without hunting through the taskbar or tab strips.
- **Other local programs and scripts** are the second kind of user. They have no UI of their own to report errors in, so SlickRun answers them in JSON and also raises a desktop notification on failure.

There are no accounts and no multi-user features. Everything runs on localhost.

### 1.3 Goals

1. Summon, type, Enter, gone. The launcher appears at the cursor on the current virtual desktop, focused and ready to type; Escape or a finished action gets it out of the way.
2. One editable text file is the whole configuration of the magic words. No UI is needed to add or change an action.
3. Reach any browser tab by a word in its title or URL, or by its port number, across every browser window and virtual desktop.
4. Be a dependable local service for other programs: simple GET URLs, JSON answers, desktop notifications on failure.
5. Never wedge. A launcher that silently ignores Enter is the worst failure; every request times out, every error is shown, and the page recovers by itself when the server restarts.

### 1.4 Non-goals

- Cross-platform support. It targets Linux with X11 (wmctrl, xdotool, xprop, xrandr). Wayland and other OSes are out of scope.
- A graphical editor for actions. The text file is the editor.
- Being a general browser automation tool. The extension only lists tabs, activates one, and opens a window of URLs. It never reads page contents.
- Remote access. It is reachable only from the local machine.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Action** (magic word) | One line of `actions.txt`: a **name**, an optional **type**, and a **value**. Typing the name and pressing Enter runs it. |
| **Action type** | What running the action does: directory, url, web, str, alias, run-cli, bash, spawn, findbrave (tab), focuswindow, webstormproject (IDE project), tab-or-open, open-urls. Section 6. |
| **Auto-detected type** | When a line has only `name; value`, the type is guessed from the value: a path is a directory, an http(s) URL is a url, `focuswindow X` focuses a window, `tab X` jumps to a tab, anything else is a spawned command. |
| **Query** (`${q}`) | Text typed after the action name ("gs cats" runs action `gs` with query "cats"). An action whose value contains `${q}` **requires a query**. |
| **Alias** | An action that points at another action by name. Aliases are followed up to 10 deep. |
| **Group reference** (`@name`) | Inside a URL list, `@name` pulls in the URLs of another action (an open-urls group, a tab-or-open fallback list, or a plain url/web action). Nests up to 5 deep. |
| **Launcher window** | The 400×400 chromeless browser app window showing the launcher page. Its window title is exactly "SlickRun", which is how the server finds it. |
| **Launcher profile** | A dedicated browser profile directory (under `<config-dir>/`) used only for the launcher window, so it is a standalone app window, not a tab in the user's browser. |
| **Tab Bridge** | The browser extension. One copy per connected browser (Brave, Chrome, Chromium, Vivaldi, Edge can be connected at once). |
| **Client** | One connected browser instance on the bridge's WebSocket. Has a numeric id and a **label** ("brave", "chrome", …). |
| **Tab mode** | Typing `tab <text>` (or `tabs …`) in the launcher: the result list shows matching browser tabs instead of actions. |
| **Integrated tab search** | A setting: matching tabs are appended under the action matches as you type, with no `tab ` prefix. |
| **cib mode** | Typing `cib <text>`: the result list shows projects in the "Claude in Browser" tool (cib2), to jump to their tile. |
| **Claude in Browser (cib2) / cib-host** | A separate local app on the machine that hosts Claude Code terminal "tiles" per project directory. SlickRun calls its HTTP API. Its port is read from its own notes file (default 3131). |
| **Port query** | A query that is just 2–5 digits. It matches the port in tab URLs exactly (`:3131` but not `:31310`), because a number almost always means a local dev server. |
| **Cycling** | Repeating the same tab query while still on the tab it focused moves to the next match instead of re-focusing the best one. |
| **Tab list** | A block of text posted to `/api/tablist`: one or more **named groups** of URLs, each shown as one browser window. |
| **Marker tab** | The first tab of a named tab-list window: a page served by SlickRun at `/faketab.html?name=<name>`. Its URL is how the window is found again. |
| **`uidirtab` / `dir` line** | Tab-list lines naming a local project directory instead of a URL. SlickRun reads the project's port from its notes file, starts it if it is down, and (for `uidirtab`) opens a tab on that port. |
| **startup-ui convention** | Every UI project on the machine has `startup-ui.sh` (idempotent launcher) and `startup-ui.notes.md` (first `PORT: <n>` line is machine-read). SlickRun relies on it to start other apps. |
| **API token** | A random shared secret, created on first run in the user's config folder, that every `/api/*` call must present. |
| **Prefill** | Text a hotkey script asks to be placed in the search box when the launcher appears (for example `tab `). |
| **Usage log** | An append-only JSON-lines file recording each action run, tab switch and cib jump, for usage counts. |
| **Boot id** | A per-process id the server sends to the page on every event-stream connect; a change means the server restarted and the page reloads itself. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node (v20+; the original runs v24) with Express 5 for HTTP, and the `ws` package for the extension's WebSocket, attached to the same HTTP server on the path `/slickrun-ext`. One process, one port.
- **Client:** a single static HTML page with one plain JavaScript file and one CSS file, no framework and no build step. Served with `Cache-Control: no-cache` so a long-lived launcher window always picks up new code.
- **Browser extension:** Manifest V3, a background service worker only (no content scripts), permissions `tabs` and `alarms`, host permissions for `http://127.0.0.1/*` and `http://localhost/*`.
- **Desktop integration:** command-line X11 tools called from the server:
  - `wmctrl` (list windows with geometry and class, activate a window, move it to a desktop, set skip-taskbar);
  - `xdotool` (search windows by name, minimize, move, read window geometry and mouse location, send keystrokes);
  - `xprop` (read the active window);
  - `xrandr --listmonitors` (monitor rectangles);
  - `xdg-open` (open a folder in the file manager);
  - `notify-send` (desktop notifications);
  - a tiny compiled C helper (section 9.2) to set the window-decoration hint correctly for KWin.
- **Browsers:** the launcher window uses Chromium in `--app=` mode (fallback Google Chrome, then Firefox). URLs from actions open in Brave (`brave-browser`) in the original; make the browser command configurable.
- **Storage:** plain files in the app folder (`actions.txt`, `ui-settings.json`, `usage.jsonl`) plus the token file in the user's config folder, and the browser's localStorage and sessionStorage for page-only preferences. No database.

Module layout (suggested):
- `server.js`: HTTP routes, action parsing and running, tab lists, window management, the cib integration, the event stream.
- `brave-tabs.js` (better named `tab-bridge.js`): the WebSocket bridge, tab ranking, X11 window matching, cycling, the `/api/tab` and `/api/brave/*` routes, desktop notifications.
- `token.js`: token creation, constant-time comparison, the `/api` auth middleware.
- `public/`: `index.html`, `app.js`, `style.css`, `faketab.html` (marker page), `logo.svg`, `logo-mark.svg`.
- `brave-extension/`: `manifest.json`, `background.js`, a README with install steps.
- `tools/`: the window-decoration helper source (built on first use).
- Root shell scripts: hotkey targets, `run.sh`, `open-tab.sh`, and small action helpers (section 11).
- `test-brave-tabs.js`, `test-actions.js`: plain Node test scripts (section 15.6).

---

## 4. Information architecture

### 4.1 The launcher window

A single page sized for a 400×400 window. The body is capped at 400×400 and never scrolls. Top to bottom, with 12px padding:

1. **Search box**, full width. Placeholder: "Search actions, or 'tab <text>'...". Autofocused, autocomplete off.
2. **Result dropdown**, absolutely positioned directly under the search box, full width, overlapping the output area. Hidden when empty.
3. **Output panel**, filling the remaining height, scrolling on its own. Hidden until something is shown.
4. **Bottom bar**, pinned 12px from the bottom:
   - bottom-left: the **logo** (wordmark "SlickRun", 32px tall), a link to `/`. Ctrl+click jumps to SlickRun's own Claude in Browser tile (section 5.15).
   - bottom-right, right to left, each a 32px square icon button 8px apart: **Reload actions** (circular arrows), **Copy a tab's link** (chain link), **Show shortcuts** (bulleted list), **Config** (gear), **Usage stats** (bar chart).

There is no header, no navigation and no routing. Everything else is a modal dialog in the page, a popup window, or the separate marker page.

### 4.2 Dialogs and other surfaces

| Surface | Opened by | Section |
|---|---|---|
| Config dialog (modal) | gear button | 5.11 |
| Copy-a-link dialog (modal) | link button | 5.10 |
| Shortcuts window (separate 680×700 popup window) | list button | 5.12 |
| Marker page (`/faketab.html?name=…`) | opened by a tab list as the first tab of its window | 8.6 |

### 4.3 The window's life cycle (summary)

- The server opens the launcher window itself when it starts (section 9.1).
- A hotkey script calls the server, which moves the existing window to the current desktop, next to the pointer, and focuses it; or launches it if missing (section 9.3).
- Escape **minimizes** the window (it is not closed), so the next summon is instant.
- With "Hide from taskbar" on, the minimized window simply disappears.

---

## 5. The launcher: behaviour

### 5.1 Input modes

The trimmed input decides the mode, checked in this order on every keystroke:

1. **cib mode**: the input is `cib` or starts with `cib ` (case-insensitive). The rest is the project query (section 5.5).
2. **Tab mode**: the input is `tab` or `tabs`, or starts with `tab ` / `tabs `. The rest is the tab query (section 5.4).
3. **Main mode**: everything else. Action matches, plus tab matches when integrated tab search is on (section 5.2).

A fourth, transient mode is **history** (section 5.7), entered with the arrow keys on an empty box.

Leaving a mode clears its list. Any keystroke in the box hides the output panel.

### 5.2 Main mode: matching actions

Matching Must work like this:
- An empty input shows nothing.
- Matching is case-insensitive **substring** matching against action names, in file order (no fuzzy scoring).
- Once the input contains a space ("gs cats"), the first word is compared **exactly** against names first. If an action has exactly that name, only it is listed (so the rest of the line becomes its query). If none does, fall back to substring matching on the whole input.
- The first item is selected by default.

Each action row shows:
- the name, with the matched substring in bold;
- a small grey type badge on the right (the parsed type, for example `url`, `run-cli`, `findbrave`).

**Integrated tab search** (on by default, a per-browser setting): after the action rows are drawn, the page fetches the tab list and appends up to 15 matching tabs below them, ranked as in tab mode. The selection stays on the same item it was on. If the bridge is down, nothing is appended and no error is shown. A request token discards stale answers when the user has typed on.

Activating an item (Enter, Tab or click):
- an action row runs the action with the query (section 5.8);
- a tab row focuses that tab (section 5.4).

**Path shortcut:** if the input starts with `/` or `~`, Enter opens that path as a folder in the file manager (via `/api/open-path`) instead of running the selected item. Errors ("Path not found: …", "Not a directory: …") show in the output.

**Query extraction:** the query is the text after the first occurrence of the action name in the input, trimmed ("gs cats and dogs" gives "cats and dogs").

**Required query:** if the chosen action needs a query (its value, or the value of the action an alias chain ends at, contains `${q}`) and none was typed, do not run it. Instead append a space to the input if needed and show "Enter a query" in the output.

### 5.3 Keyboard

| Key | Main mode | Tab / cib mode | History |
|---|---|---|---|
| Down / Up | move selection, wrapping; on an empty box, open history | move selection, wrapping | move selection, wrapping |
| Enter | path shortcut, else activate selected | activate selected | run the entry as-is |
| Tab | activate selected | activate selected | copy the entry into the box to edit (no run) |
| Escape | clear everything and minimize the window | same | same |

The selected row is scrolled into view. A click outside the search area closes the dropdown.

### 5.4 Tab mode

- `tab` alone lists every tab; `tab <text>` filters.
- Tabs come from `GET /api/brave/tabs`, cached in the page for 4 seconds.
- Up to 50 results.
- Ranking (Must match the server's ranking, section 7.4):
  - a 2–5 digit query matches the URL port exactly; port matches are listed with front tabs first; if none match by port, fall back to text matching;
  - otherwise every whitespace-separated word must appear somewhere in "title + url" (any order, case-insensitive);
  - order by score: title equals query 100, title starts with query 80, title contains query 60, URL contains query 40, words scattered 20; plus 1 if the tab is the active tab of its window.
- Each row is two lines:
  - the title (ellipsised), with a badge on the right: the browser label when more than one browser is connected, otherwise "front" for a tab that is the active tab in its window, otherwise no badge;
  - the URL in small muted type, with `http(s)://` and `www.` removed.
- No matches: a centred "No matching tabs" row.
- Bridge unavailable: hide the list and show the error in the output, followed by the install hint ("Load brave-extension/ in Brave: brave://extensions → Developer mode → Load unpacked").
- **Focusing a tab** posts `{tabId, clientId, title, url}` to `/api/brave/focus-tab`. On success: "Focused: <title>" in green, then after 400 ms the input resets and refocuses. On failure the error stays on screen. The input text is saved to history either way.

### 5.5 cib mode (Claude in Browser projects)

- `cib` alone lists every choice; `cib <text>` filters.
- Choices come from `GET /api/cib/projects`, cached in the page for 60 seconds. While the first load is pending, show a single "Loading Claude in Browser projects…" row.
- Each choice has `name`, `dir`, `kind` (`open`, `stale`, `project`) and optional `mode`.
- Filtering: every word must appear in the name or the directory (case-insensitive).
- Order: kind first (open tiles, then archived sessions, then plain projects), then name equals query, then name starts with query, then name contains query, then original order. Up to 40 results.
- Each row: the name (with a small "AFK" tag when the session mode is afk), a badge (`open`, `resume` or `new`), and the directory below with the home folder shown as `~`.
- Activating a row posts `{dir}` to `/api/cib/goto`. Shows "Opening <name> in Claude in Browser…", then "Focused: <name>" (or "Opened: <name>" for a new project), resets after 400 ms, and invalidates the page cache (a new tile may exist now). Errors stay on screen.

### 5.6 What gets saved to history

History is the last 10 distinct commands, newest first, stored in the browser's localStorage. A re-used command moves to the top. Saved:
- for an action: "name" or "name query";
- for the path shortcut: the path;
- for tab and cib jumps, and integrated tab rows: whatever was in the input ("tab foo", "cib bar", or a bare query).

### 5.7 History

- Down or Up on an empty box opens the history list. Each row shows the command and a "history" badge. The first entry is selected.
- Enter or a click **re-runs** the entry exactly as if it had been typed and Enter pressed, resolving it the same way the live path does:
  1. a path opens the folder;
  2. `cib <q>` jumps to the best-ranked cib choice for q (error if none);
  3. `tab <q>` focuses the best-ranked tab for q (error if none);
  4. otherwise the first action whose name matches runs with the extracted query;
  5. otherwise, with integrated tab search on, the best-ranked tab for the whole text is focused;
  6. otherwise "No action matches "<cmd>"".
- After a re-run that succeeded and left nothing worth reading on screen, the window minimizes itself (600 ms later). Failures and output stay visible.
- Tab copies the entry into the box for editing and switches to the matching mode, without running.

### 5.8 Running an action and showing the result

1. Save to history; close the dropdown; show "Running <command>" (info style).
2. `POST /api/execute {name, query}`.
3. Handle the response by type:

| Response | Shown |
|---|---|
| `success: false` with `error` | the error (error style); the input stays |
| `str` | the text (info style); the input stays so it can be read |
| `run-cli` with output | the output (success style); the input clears, output stays |
| `run-cli` with only stderr | the stderr (error style) |
| `run-cli` with no output | "Command completed (no output)" (success); input clears |
| `bash` (`streaming: true`) | "$ <command>" header, then lines as they arrive over the event stream (section 13), then "✓ done" or "✗ exited with <code>"; success style and input clears on exit 0, error style otherwise |
| directory, url, web, IDE project, findbrave, focuswindow, tab-or-open, open-urls, spawn | the server's message (success style); after 500 ms clear the input, hide the dropdown and output, refocus |

The streamed bash output keeps at most the last 400 lines and auto-scrolls to the bottom.

Every API call from the page carries the token header and **times out after 45 seconds**. A timeout or network error shows "Execution failed: <message>". Uncaught page errors and unhandled promise rejections are also written to the output as "JS error: <message>", so a broken keypress is never silent.

### 5.9 Focus behaviour

The search box must have focus whenever the window is shown:
- on load, on window `focus`, when the page becomes visible, and once more 100 ms after load;
- normally the existing text is **selected** so typing replaces it;
- but within 2 seconds of a prefill, the caret goes to the end instead (so the first keystroke does not wipe "tab ");
- if the copy-a-link dialog is open, focus its search box instead.

Escape resets the input, all mode state and lists, hides output, and calls `GET /api/hide`, which minimizes the window (a page cannot minimize its own window, so the server does it).

### 5.10 Copy a tab's link dialog

A modal dialog, 360px wide, for grabbing a tab's URL without switching to it.
- A search field ("Find a tab..."), a results list (same ranking, rows and badges as tab mode, up to 50), a URL box, and a footer with a status line, **Copy link** (primary) and **Close**.
- Opening it clears everything, shows "Loading tabs…", focuses the field and loads tabs.
- Typing re-filters and hides the URL box and status.
- Up/Down move the selection; a click selects; **Enter**, **Copy link** or a double-click copies the selected tab's URL.
- On copy, the full URL appears in the URL box (monospace, selectable as a whole, green left rule) and the status reads "✓ Copied" in green.
- Copy uses the async clipboard API, with a fallback through a hidden textarea placed **inside the dialog** (everything outside a modal dialog is inert). If both fail, the box gets an amber rule and the status reads "Copy blocked — select it above".
- No selection: status "Pick a tab first".
- Bridge down: a "Tab bridge unavailable" row and the error in the status.
- Escape (native) or Close closes it and returns focus to the launcher's search box.

### 5.11 Config dialog

A modal dialog, 340px wide, titled "Config", with four checkboxes, each with a one-line explanation, and a **Close** button:

| Setting | Stored | Default | Effect |
|---|---|---|---|
| Integrated tab search | page localStorage | on | tab matches appear under action matches without the `tab ` prefix |
| Hide from taskbar | server `ui-settings.json` | on | the launcher window gets the skip-taskbar state |
| Hide window chrome | server `ui-settings.json` | off | no titlebar or border on the launcher window |
| Open at cursor | server `ui-settings.json` | on | the window appears next to the mouse pointer when summoned |

- On open, the page reads the server settings with `GET /api/settings`.
- Each change is saved immediately: page settings to localStorage, server settings with `POST /api/settings {key: value}`. The server re-applies window settings at once.
- Closing returns focus to the search box.

### 5.12 Shortcuts window

A separate popup window (named, so it is reused; about 680×700) listing every action. It is opened synchronously on the click (popup blockers need the user gesture) and filled once usage statistics arrive. If the popup is blocked, show "Popup blocked - allow popups for this site".

Contents:
- a filter field at the top (autofocused);
- a summary line: "<total> launches logged · <n> in the last 7 days" plus "· <n> tab switches" when there are any; while filtering it is prefixed with "<shown> / <total> shortcuts · ";
- a table with a sticky header: **#** (file order, muted, right-aligned), **Name** (bold), **Type** (small, muted), **Uses** (count, accent colour), **Last** (relative: "5m ago", "3h ago", "2d ago"), **Command** (the value, small monospace, wrapping anywhere);
- filtering matches the text against "name type value";
- clicking the **Uses** header sorts by use count descending; clicking **#** restores file order.

Usage counts come from `GET /api/usage`.

### 5.13 Usage button

Runs an action named `usage` (as if typed). In the original, `usage` is a `run-cli` line in `actions.txt` that fetches `/api/usage` and prints a ranked count per action. A rebuild Should instead show the stats directly in the output panel and not depend on a user-defined action (section 17).

### 5.14 Reload button

Calls `GET /api/reload`, reloads the action list into the page, and shows either the parse warnings (section 6.6) or the server's message ("Reloaded N actions") for 1.5 seconds.

On page load the page also fetches `GET /api/errors` and shows any parse warnings.

### 5.15 Logo: jump to this app's Claude in Browser tile (machine convention)

Ctrl+click (Cmd+click; also the macOS Ctrl+click context menu) on the logo cancels the whole gesture in the capture phase (pointer down/up, mouse down/up, click, auxclick, contextmenu), so neither the link nor the browser's own new-tab or context-menu behaviour runs. Then:
1. `POST /api/cib/focus`, which jumps to the tile for SlickRun's own directory (section 10).
2. If that fails, post directly to the cib host's `/goto?dir=<this app's dir>` in no-cors mode.

At most one jump per 500 ms. The logo's tooltip gains "Ctrl+click: edit this app in Claude in Browser". Plain clicks are untouched. This is optional machine integration.

---
## 6. actions.txt: format and action types

### 6.1 Location and reloading

- `actions.txt` lives in the app root. One action per line.
- If the file does not exist at startup, the server writes a short **sample file** (a header comment explaining the format, then a few folders, two websites, a `str`, an `alias-to` and two `run-cli` lines) and parses it.
- The server watches the file (polling about once a second, which survives editors that replace the file) and on any change re-parses it and broadcasts `reload` to every open launcher page (section 13).
- `GET /api/reload` and the Reload button re-parse on demand.

### 6.2 Line syntax

```
name; value
name; type; value
```

Parsing rules (Must):
1. Blank lines, and lines whose first non-space character is `#`, are skipped.
2. **Inline comments:** the first `#` that follows whitespace starts a comment, and the rest of the line is dropped. A `#` that is not preceded by whitespace is kept, so a URL's `#fragment` survives.
3. The rest is split on `;` and each part is trimmed. Whitespace around separators is free, so names and types can be column-aligned with spaces.
4. The first part is the **name**. Names are case-sensitive for lookup but matched case-insensitively while typing.
5. **Two parts** (`name; value`): the type is auto-detected from the value (6.3).
6. **Three or more parts** (`name; type; value`): the second part (lower-cased) is the type, and the value is every remaining part re-joined with `;` (so a shell command may contain semicolons).
7. **One part** (a name with no `;`): becomes a spawn action with an empty value (in practice a no-op; see section 17).
8. An **unknown type** produces a parse warning ("Unknown type "x" - treating as spawn command"), and the line becomes a spawn action whose command is everything after the name, type word included.
9. If two lines share a name, the first one wins when running. Both are listed.

### 6.3 Auto-detection (two-part lines)

Checked in this order:

| Value | Type |
|---|---|
| starts with `~` or `/` | `directory` (a leading `~` is expanded to the home folder) |
| starts with `http://` or `https://` (any case) | `url` |
| starts with `focuswindow ` | `focuswindow`, value is the rest |
| `tab <text>` or `tabs <text>` | `findbrave` (tab jump), value is the text |
| anything else | `spawn` (a shell command, fire and forget) |

### 6.4 Explicit types

| Type word(s) | Parsed type | Value | Running it does |
|---|---|---|---|
| (auto) | directory | a folder path | checks it exists, then opens it in the file manager (`xdg-open`, detached). Error "Path not found: <path>" otherwise. |
| (auto) | url | a URL | opens it in the configured browser (detached, URL passed as an argument, never through a shell). |
| `web` | web | a URL, usually with `${q}` | replaces `${q}` with the URL-encoded query and opens it in the browser. Used for search engines. |
| `str` | str | any text | returns the text; the page shows it. |
| `alias-to` | alias | another action's name | runs the target (followed up to 10 deep). Error "Alias target 'x' not found" if missing. |
| `run-cli` | run-cli | a shell command | runs it through a shell with a 30 s timeout and returns stdout and stderr in the HTTP response. The page shows the output. |
| `bash` | bash | a shell command or script | runs `bash -c <value>`, answers at once with `streaming: true`, and relays each stdout line (and each stderr line prefixed `! `) over the event stream, then the exit code. For long scripts. |
| (auto, or no recognised type) | spawn | a shell command | starts it through a shell, detached, output ignored; answers "Started: <cmd>" at once. For GUI apps. |
| `findbrave`, `tab`, `tabs` | findbrave | tab query text | focuses the best-matching browser tab through the bridge (section 7). If the bridge is down, falls back to a script that focuses a browser window, presses the browser's tab-search shortcut (Ctrl+Shift+A), types the text and presses Enter. |
| `focuswindow` | focuswindow | a window-title substring | `wmctrl -a "<text>"` (activates the first window whose title contains it, switching desktops). Error "Window "x" not found". |
| `webstormproject` | IDE project | `windowTitle; projectDir` (two sub-parts) | if a window whose title contains windowTitle exists, focus it ("Focused: …"); otherwise launch the IDE on projectDir, detached ("Launched WebStorm: …"). Missing sub-parts give a parse warning. |
| `tab-or-open` | tab-or-open | `<tab query> \| <url>[, <url> or @group …]` | focus a tab matching the query; if none (or the bridge is down), open the URLs (section 8.1). Missing query or URLs give a parse warning. |
| `open-urls` | open-urls | `<url>, <url>, @group …` | open all the URLs, as tabs of one browser window (section 8.2). No URLs gives a parse warning. |

Notes:
- `tab-or-open` splits on the **first** `|` only, so a URL may contain `|`. URL lists split on every `,`, so a URL containing a comma cannot be used.
- The IDE executable path for `webstormproject` is configuration (section 15.3), not part of the line.

### 6.5 Queries (`${q}`)

- An action **requires a query** if its value contains `${q}`. For an alias, look through the alias chain to the final target. The action list endpoint reports this as `requiresQuery` so the page can prompt for one.
- `web`: `${q}` is replaced with the URL-encoded query.
- `run-cli` and `bash`: every `${q}` is replaced with the query as **one single-quoted shell word**, with embedded single quotes escaped, so a query can never inject shell syntax. An empty query becomes `''`.
- Other types ignore the query (see section 17 for spawn).

### 6.6 Parse warnings

Each warning records `{line, name, message, raw}`. They are:
- logged by the server;
- returned by `GET /api/errors` and `GET /api/reload`;
- shown in the launcher's output (error style) on load and after Reload, as "⚠ N warning(s):" followed by "Line <n>: <message>" and "→ <raw line>" per warning.

Warnings never stop the other lines from loading.

### 6.7 What the original's actions.txt holds (for orientation)

The original file has about 170 actions. The categories, with generic examples:

| Category | Typical lines |
|---|---|
| Folders | `downloads; <downloads-dir>`, `projects; <projects-root>` |
| Websites and local apps | `github; https://github.com`, `books; http://localhost:<port>/library/` |
| Search engines with a query | `search; web; https://duckduckgo.com/?q=${q}`, plus a library search, a book-site search and an image-board search |
| Info snippets | `phone; str; 123-456-7890` |
| Short aliases | `gs; alias-to; search`, `mail; alias-to; gmail` |
| System info | `diskspace; run-cli; df -h`, `memory; run-cli; free -h`, `uptime; run-cli; uptime`, a top-RAM-processes script |
| Window focus by title | `focus-myapp; focuswindow MyApp` (a dozen, mostly IDE project windows) |
| IDE projects | `wb-myapp; webstormproject; MyApp; <projects-root>/MyApp` (over twenty) |
| Helper scripts (streamed) | `sync; bash; <scripts-dir>/sync.sh`, file-moving and copying scripts, starting a local server, toggling playback in a reading app, colour temperature on/off |
| Tab jumps | `fd-pitch; tab Pitch`, `notes-tab; findbrave; mynotes` |
| Focus a tab or open it | webmail accounts, a calendar, a pomodoro site, local apps by port (`ram; tab-or-open; ManageRAM \| http://localhost:<port>/`) |
| URL groups | `morning; open-urls; https://mail.example.com, https://calendar.example.com` and `morningx; tab-or-open; calendar.example.com \| @morning` |
| Controlling other local apps | `x-start; run-cli; NO_OPEN=1 <projects-root>/x/startup-ui.sh`, plus `-restart`, `-stop`, `-status`. A browser extension's "Start server" button calls these through `/api/run/<name>`, because SlickRun is the always-up process that can restart that app's backend. |
| Speech and AI helpers | a speech-to-text trigger (section 11.4), a desktop speech-notes app launcher, `gpt; bash; <script> ${q}` to ask a local AI chat app a question, `tw; run-cli; <script> ${q}` to save a quick note in a local notes app |
| Browser internal pages | `brave-extensions; run-cli; open-browser-url.sh brave-browser brave://extensions` (section 11.3) |
| Usage | `usage; run-cli; <fetch /api/usage and print counts>` (backs the Usage button) |

The rebuild ships only the short sample file (6.1); the owner's file is personal data.

---

## 7. The Tab Bridge (browser extension) and tab focusing

### 7.1 Why it exists

The window manager cannot see tabs. `wmctrl -l` shows one line per browser **window**, titled with that window's active tab only, so 25 windows holding 300 tabs look like 25 titles. Only code inside the browser can list tabs, hence the extension.

### 7.2 The extension

- Manifest V3, named "SlickRun Tab Bridge", version 1.1.0, description "Lets the local SlickRun launcher list every open tab and jump to one."
- Permissions: `tabs` (read titles and URLs, activate a tab), `alarms` (wake up to reconnect). Host permissions: `http://127.0.0.1/*`, `http://localhost/*`. No content script; it never touches page contents and sends nothing anywhere but the local server.
- Installed unpacked (Developer mode → Load unpacked) in each browser that should be searchable. The README covers install and how to check it is live (`GET /api/brave/status` → `connected: true`).

**Connection (Must):**
- The service worker opens a WebSocket to `ws://127.0.0.1:<port>/slickrun-ext`.
- On open it sends `{type: "hello", brave: bool, ua: string}`. `brave` is true when the `navigator.brave` object exists (Brave reports Chrome's user agent verbatim, so this is the only reliable hint).
- On close it reconnects with exponential backoff (1 s doubling to 30 s, reset on success).
- Wake-up paths: install, browser startup, and an alarm every 30 seconds that reconnects if needed. The server's ping every 20 seconds keeps the MV3 service worker alive.
- It answers `{type: "ping"}` with `{type: "pong"}`.

**Commands** arrive as `{type: "rpc", id, cmd, args}` and are answered with `{type: "rpc-result", id, ok: true, result}` or `{…, ok: false, error}`:

| cmd | args | result |
|---|---|---|
| `listTabs` | none | `{tabs: Tab[]}`, sorted by window order then tab index |
| `focusTab` | `{tabId}` | `{wasActive, tabId, windowId, title, url, state, geometry {left, top, width, height}}`. It activates the tab, focuses its window, then re-reads the tab and window so the title is what is showing now. |
| `openWindow` | `{urls}` | `{windowId, tabCount}`. Creates one new focused window holding all the URLs in order. Added in 1.1.0. |
| anything else | | error "unknown command: <cmd>" |

Tab fields: `id: number`, `windowId: number`, `windowOrder: number` (the window's position in the browser's window list; 999 if unknown), `index: number` (position in its window), `title: string`, `url: string` (or the pending URL), `favIconUrl: string`, `active: bool` (front tab of its window), `pinned: bool`, `audible: bool`, `discarded: bool`, `lastAccessed: number`.

### 7.3 Server side of the bridge

- The WebSocket server accepts a connection only when the `Origin` header is missing (local tools, tests) or starts with `chrome-extension://`. This stops web pages from joining and feeding a fake tab list. The socket needs no token.
- Each connection is a **client** `{id, ws, label, wmClass}`. Several can be connected at once; tab lists are merged and each tab is tagged with `browser` (the label) and `clientId`.
- **Labelling:** from the hello: `brave` if the flag is set; else from the user agent `Edg/` → edge, `Vivaldi` → vivaldi, `Chrome/` → chrome; else "browser <id>". Once a focus has matched an X11 window, the client's window class is remembered and the label is re-derived from it (`brave-browser.Brave-browser` → brave, `google-chrome.…` → chrome), so a browser is named the same however it was identified.
- **RPC:** each call gets an increasing id and a 5-second timeout ("<label> did not answer "<cmd>" in time"). Listing asks every client in parallel; a client that fails or times out contributes no tabs rather than failing the listing.
- `openWindow` goes to the given client, else the client labelled brave, else the first client.
- Ping every 20 seconds to every open client.

### 7.4 Finding tabs (ranking)

The same rules are used by the server (`findTabs`) and the page (section 5.4); keep them in sync, ideally from one shared module:
1. Empty query: no results (the page treats an empty query as "list all").
2. A query of 2–5 digits is a **port query**: tabs whose URL contains `:<digits>` not followed by another digit. If any match, return them with front tabs first. If none, fall through to text matching.
3. Text matching: every whitespace-separated word must occur in "title url" (lower-cased). Score as in 5.4, plus 1 for active tabs; sort by score descending.

### 7.5 Focusing a tab on another virtual desktop

Activating a tab is only half the job. The browser makes the tab active and asks for its window to be focused, but under KDE a window on another virtual desktop usually just gets "demands attention". So the server also works out which X11 window holds the tab and activates it with `wmctrl -i -a <id>`, which does switch desktops.

Procedure (Must):
1. Before: list browser windows (`wmctrl -lGx`: id, desktop, x, y, width, height, window class, host, title) and read the active window id (`xprop -root _NET_ACTIVE_WINDOW`).
   - Browser windows are those whose class matches brave, chrom, vivaldi or edge, **excluding** a window titled exactly "SlickRun" (the launcher is itself a Chromium window).
   - The title is taken verbatim from the end of the line (it may contain runs of spaces).
2. Send `focusTab` to the tab's client.
3. Poll up to 6 times (150 ms, then 120 ms apart): list windows and the active window again, and score each window:

| Signal | Points |
|---|---|
| window title equals the tab title, or starts with "<tab title> - " (Chromium titles windows "<tab title> - <browser name>") | 3 |
| otherwise, window title starts with the tab title | 2 |
| the window's title **changed** since step 1 (it is the window that switched tabs) | 2 |
| the active window **changed**, and it is now this window (an unchanged active window does not vote, since KDE may refuse focus to another desktop) | 3 |
| x and y within 60px of the geometry the extension reported | 1 |
| width and height within 60px | 1 |
| the client's window class is known and differs from this window's | score forced to 0 |

   Keep the best; stop early at 5 points or more.
4. Accept the best window if it scored at least 3. Remember the client's window class, run `wmctrl -i -a <id>`, and return `{success: true, focused, browser, window {id, desktop, title}, confidence}`.
5. Otherwise return `success: false` with "Activated the tab, but could not identify its window for wmctrl".

### 7.6 Repeat-to-cycle

Repeating the same query walks through its matches (useful when a hotkey is bound to "focus my notes tab" and there are three of them).
- The server remembers, in memory only, the last focus by query: `{query (lower-cased), tabId, clientId}`.
- On a query with two or more matches, if the last focus was for the same query, **and** that tab is still among the matches, **and** it is still the front tab of its window (the user stayed put), focus the **next** match in a stable walk order: by client id, then window order, then window id, then tab index, wrapping around.
- Otherwise focus the best-ranked match and start over. (Walking in rank order would bounce between the first two, because rank favours the active tab.)
- A tab id in a different browser is a different tab.
- Results report `position` (1-based in the walk order), `matchCount` and `cycled`.
- Applies to every query-focus path: findbrave actions, `/api/tab`, `/api/tab-or-open` without URLs, and server-side query focusing. (The launcher's own tab rows focus by id, so they do not cycle.)
- A failed focus, or no match, clears the memory.

### 7.7 Desktop notifications

Requests that arrive from other programs have nowhere to show a failure, and a silent no-op looks the same as SlickRun being dead. So failures on those paths raise a desktop notification (`notify-send`, app name "SlickRun", a browser icon) with a short title ("SlickRun: tab not found", "SlickRun: tab bridge down", "SlickRun: <project> not started", …) and the error as the body. Best effort; a failure to notify is ignored.

---

## 8. Tab-or-open, URL groups and named tab lists

### 8.1 Focus a tab, or open URLs

Shared by the `tab-or-open` action type and the `/api/tab-or-open` endpoint:
1. Resolve the URL list (8.3). If it yields no URLs, fail with the first error (or "No urls to open") and notify.
2. If there is a query and the bridge is connected, focus by query (with cycling). On success return `{success: true, focused: true, matched, matchCount, message: "Focused tab: <title>"}`. A bridge error falls through to opening rather than losing the request.
3. Otherwise open all the URLs and return `{success: true, focused: false, opened, errors, message}`, where the message explains why: "No tab matched "<q>" - opened 2 urls" or "Tab bridge not connected - opened 1 url".

The endpoint also has a **focus-only** form: with a query and no URLs, it focuses and returns 200, or 404 "No tab matched "<q>"", or 400 "Tab bridge not connected". Its success message shows the cycle position when there are several matches ("Focused tab 2/3: <title>").

`focused` is the field callers branch on.

### 8.2 Opening URLs

- Only `http://` and `https://` URLs are accepted; anything else is reported in `errors` and skipped.
- URLs open with the browser command, passed as an argument list, never through a shell, so one call opens them as tabs of one window.
- Every GUI launch is started detached with output ignored. (Waiting for output from a GUI launcher can hang forever: on KDE a long-lived helper inherits the output pipe and never closes it.)

### 8.3 URL lists and `@group` references

- Items come comma-separated (and, on the HTTP routes, also as repeated `url` parameters).
- An item starting with `@` names another action:
  - `open-urls` or `tab-or-open`: its URL list is expanded recursively;
  - `url` or `web`: its value is used;
  - anything else: error "Action "x" is a <type>, not a url or group";
  - missing: error "No action named "x"".
- Nesting stops at depth 5 ("@group nesting too deep at @x"), which also breaks reference loops.

### 8.4 Named tab lists (`/api/tablist`)

A caller posts a block of plain text. Each `tabname - <name>` line starts a **group**; each group is one browser window, shown if it is already open, opened if not.

**Text format (Must):**
- `tabname - <name>`, `tabname: <name>` or `tabname <name>` (case-insensitive) starts a group. A ` #` comment at the end is dropped. An empty name is an error for that line.
- A URL line: the URL is the first whitespace-separated token; everything after it is the **note** (a leading `-`, en dash or `#` and spaces are stripped). Because a URL cannot contain a space, a `#fragment` attached to the URL stays in it, and a note may contain more dashes.
- `uidirtab <path> [note]`: a tab for a local project, by directory instead of URL (8.5). It keeps its place among the group's tabs.
- `dir <path> [note]`: a local project that must be running, with no tab.
- Whole-line `#` comments and blank lines are ignored.
- A line that is none of the above and not an http(s) URL is skipped and listed in `errors` as `{line, message: "Not an http(s) url", raw}`.
- URLs before the first `tabname` line form an **unnamed group**: opened in a window with no marker tab, so it cannot be found again.
- Groups with no tabs and no dirs are dropped.

**Input forms:** a `text/plain` body (up to 256 KB), or `?list=` / `?text=` (URL-encoded) for GET-only callers, or a JSON body with `list` or `text`.

**Dry run:** `?dry=1` (or `dry` in the body) parses and returns `{success: true, dry: true, groups, errors}` without touching any window or script.

**Processing:** groups are processed **one at a time** (two windows opening at once race for focus). For each group:
1. Make sure its `dir` projects are running, and resolve its `uidirtab` lines to URLs (8.5). All directories in the group are handled in parallel.
2. If no URLs are left: return "Checked N directories, no tabs to open".
3. Unnamed group: open the URLs in a new window.
4. Named group, bridge connected: list tabs and look for the marker tab of this name, preferring one at index 0 of its window, otherwise anywhere (it may have been dragged). If found: record the list (8.6), focus the marker tab, and return `found: true` with "Showed existing window "<name>"" (or "Found "<name>" but could not focus it: <error>").
5. Otherwise: record the list, and open a new window whose first tab is the marker URL `http://localhost:<port>/faketab.html?name=<name>`, followed by the URLs. Return `found: false`, `opened` and "Opened "<name>" with N tabs".

**Opening a new window:** through the extension's `openWindow` when connected (reported as `window: {via: "extension", windowId, tabCount, browser, clientId}`). If the extension is missing or too old ("unknown command"), fall back to `<browser> --new-window <urls…>` (`window: {via: "brave-browser"}`), which works but reports nothing back.

**Response:** `{success, groups: GroupResult[], errors}`. 400 with a notification if nothing parsed into a group; 500 with a notification if processing threw.

GroupResult: `name: string|null`, `found: bool`, `focused?: bool`, `browser?: string`, `opened?: string[]`, `window?: {via, windowId?}`, `dirs: DirResult[]`, `message: string`, `error?: string`.

### 8.5 Starting local projects (`dir` and `uidirtab`)

A tab that loads before its server is up shows a connection error and stays that way, so every directory in a group is settled before any tab opens. For each directory (in parallel), with `~` expanded:
1. Not a directory → `error` "Not a directory".
2. No `startup-ui.sh` in it → `error` "No startup-ui.sh in that directory". Nothing is guessed (no `npm run dev`).
3. Find the port: the first `PORT: <2–5 digits>` line of `startup-ui.notes.md` (case-insensitive, leading spaces allowed); if missing, run `./startup-ui.sh --port` (5 s timeout) and take the first line of output.
4. If something is listening on that port → `already-up`. "Listening" means a TCP connect succeeds within 400 ms on **either** `127.0.0.1` or `::1` (dev servers often bind IPv6-only).
5. Otherwise run `./startup-ui.sh` in that directory with `NO_OPEN=1` in the environment (so it does not open its own tab outside the window being built), with a 60 s timeout. Then poll the port every 300 ms for up to 20 s → `started`, or `error` "Started it, but nothing is listening on <port>" (or the script's own error output).
6. With no port at all, trust the script's exit code.

DirResult: `dir: string`, `note?: string`, `port?: number`, `status: "already-up"|"started"|"error"`, `error?: string`, `url?: string` (for uidirtab).

Every `error` raises a notification ("SlickRun: <folder> not started") but does not stop the group. A `uidirtab` whose project failed, or has no port ("No port found - add a "PORT:" line to startup-ui.notes.md"), **drops its tab** rather than opening a dead one. A successful `uidirtab` becomes `http://localhost:<port>/` in its original position.

The same "ensure running" routine is used to start the Claude in Browser host (section 10).

### 8.6 The marker page

`GET /faketab.html?name=<name>` (no token: a browser opening a tab cannot send one). It is the first tab of a named window, and its only job is to be findable by URL.

The server keeps, in memory, the last list each name was opened or shown with (`{name, tabs [{url, label}], dirs [{path, note}], at}`), and injects `{tabs, dirs}` into the page.

The page shows, centred in a 620px column on the dark background:
- a small uppercase kicker "SlickRun tab group";
- the name as a 32px heading (it also sets the document title to the name);
- a hint: "First tab of this window. SlickRun looks for it to find this window again — leave it open, and ask for the same name to come back here.";
- a list of the group's tabs as clickable rows (label, with the URL in small monospace below; opens in a new tab), or "No tab list recorded for this name." after a server restart;
- if any, an "Apps started with this group" section listing each `dir` path with its note.

All text is HTML-escaped. Its favicon is an inline speeding-car mark in the accent blue.

**Leave the marker tab open:** closing it means the next request opens a second window instead of finding the first.

---
## 9. The launcher window and the desktop

### 9.1 Launching the window

On startup the server verifies itself (an HTTP request to its own action list, retried every second up to 10 times, then it carries on anyway), closes any existing window titled exactly "SlickRun" (`xdotool windowclose`, then a 300 ms pause), and launches the launcher window.

Launching (Must):
1. **Close previous launcher pages.** Every launch uses the same dedicated browser profile directory. A launcher page from a previous run can stay alive inside that profile's browser process even after its window is gone, still holding an event-stream connection (section 13.3). So, before launching, find the browser process of that profile: processes whose command line contains `--user-data-dir=<profile>` but **not** `--type=` (renderers and helpers carry `--type=` and die with their parent; killing them alone just shows a crashed-tab page). Verify each by reading its command line; send it SIGTERM; wait 700 ms.
2. Start `chromium --app=http://localhost:<port> --window-size=400,400 --user-data-dir=<profile>`, detached. Fallbacks if it cannot be started: Google Chrome with the same flags, then Firefox with a new window.
3. Apply window settings (9.2), retrying every second for 8 seconds (the window takes a moment to map, and the first pass may only see old windows closing). Idempotent.
4. If "Open at cursor" is on, poll every 500 ms (10 tries) for the new window and place it at the cursor once (9.3). Not repeated: re-placing a window the user has since dragged would be rude.

`GET /api/launch` runs the same launch on demand.

### 9.2 Window settings

Stored server-side in `ui-settings.json` in the app root, because the server is what acts on the window:

| Field | Type | Default | Applied as |
|---|---|---|---|
| hideFromTaskbar | bool | true | `wmctrl -i -r <id> -b add,skip_taskbar` (or `remove`) on every "SlickRun" window |
| hideWindowChrome | bool | false | the `_MOTIF_WM_HINTS` decorations flag: 0 = no titlebar or border, 1 = normal |
| openAtCursor | bool | true | used when summoning and launching (9.3) |

`POST /api/settings` merges the body into the settings, writes the file (pretty JSON), re-applies at once, and returns `{success, settings}`. `GET /api/settings` returns them.

**Window-chrome helper (KWin quirk):** KWin only honours `_MOTIF_WM_HINTS` when the property is **typed** `_MOTIF_WM_HINTS`; `xprop` can only write it typed CARDINAL, which KWin silently ignores. So the app carries a ~20-line C program in `tools/` that sets the property with the right type: `motif-hints <window-id> <0|1>` writes five 32-bit values `{flags 2 (decorations), 0, <0|1>, 0, 0}`. The server compiles it on first use with `gcc -O2 … -lX11` if the binary is missing or older than the source, and falls back to `xprop` if compiling fails (logging that hiding the titlebar will not work under KWin; it retries the build next time).

### 9.3 Summoning, placing and hiding

**Summon (`GET /api/focus`):**
1. Find the launcher window (`xdotool search --name "^SlickRun$"`, first id). If there is none, launch (9.1) and answer `{success: true, launched: true}`.
2. Move it to the current virtual desktop (the `wmctrl -d` line marked `*`).
3. If "Open at cursor" is on, place it at the cursor.
4. Activate it (`wmctrl -i -a`, which also un-minimizes it). Answer `{success: true, launched: false}`.

**Place at cursor (multi-monitor aware):**
- Read the pointer position (`xdotool getmouselocation --shell`) and the window size (`xdotool getwindowgeometry --shell`; default 400×400).
- Find the monitor containing the pointer from `xrandr --listmonitors` (each line gives width/height/x/y); default to the first monitor.
- Put the window's top-left 24px up and left of the pointer, so the pointer lands inside it, then clamp so the whole window stays on that monitor. (A plain X screen size would happily park it on the far side of a multi-monitor desktop.)
- `xdotool windowmove`.

**Hide (`GET /api/hide`):** minimize every "SlickRun" window (`xdotool windowminimize`) and answer `{success, minimized: n}`. Not closed: the browser stays up so the next summon is instant.

### 9.4 Hotkeys

The app does not grab keys itself. The desktop's own custom-shortcut settings bind keys to scripts in the app root:

| Key | Script | Does |
|---|---|---|
| Alt+Q | `focus-slickrun.sh` | summon the launcher |
| Alt+Shift+Q | `focus-slickrun-tabs.sh` | queue the prefill `tab `, then summon, so the launcher opens straight into tab search |

Each script:
1. reads the token from the user's config folder;
2. (tabs variant) `POST /api/prefill {"text": "tab "}` with a 2 s timeout;
3. `GET /api/focus` with a 3 s timeout, and exits on success;
4. if the server does not answer, falls back to plain `wmctrl`: find a window titled " SlickRun", move it to the current desktop and activate it; if there is none, ask `/api/launch`.

**Prefill (Must):**
- `POST /api/prefill {text}` strips line breaks. If any launcher page has a live event stream, the text is pushed as `prefill:<text>` at once (`delivered: true`). Otherwise it is held as the single pending prefill with a timestamp.
- `GET /api/prefill` returns and clears the pending text, but only if it is younger than 15 seconds (so a window opened much later does not inherit an old prefix); otherwise `{text: null}`.
- The page collects the pending prefill on load (after its actions are loaded) and applies any pushed prefill: set the box, focus it, put the caret at the end, and trigger input handling so the mode switches.

The original also contains an unused in-process key listener (reading raw key events from `xinput test-xi2 --root` and matching Alt+Q) that is disabled because the X server refuses it on this desktop. A rebuild Should not include it; desktop shortcuts are the supported way.

---

## 10. Claude in Browser integration (`cib`)

"Claude in Browser" (cib2) is a separate local app (its host is called cib-host) that shows one Claude Code terminal tile per project directory. SlickRun is the machine's way to jump to a tile, from the launcher, from scripts, and from every other app's logo.

Configuration: the cib app's directory (a configured path) and its port, read from that directory's `startup-ui.notes.md` (default 3131).

### 10.1 Project list (`GET /api/cib/projects`)

1. Ensure the cib host is running with the same routine as tab-list directories (8.5); on error answer `{success: false, error: "Claude in Browser: <error>"}`.
2. In parallel, fetch the host's `/sessions` (tiles and archived sessions, live first, newest first within each) and the project list (10.2).
3. Build one row per directory (trailing slashes removed; first occurrence wins):
   - from sessions: `{name: session dirName or folder name, dir, kind: live ? "open" : "stale", mode}`;
   - then from projects not already listed: `{name, dir, kind: "project", parent}`.
4. Answer `{success: true, items, started: bool}` (started = the host had to be started).

### 10.2 The project snapshot

The host's live scan (`/projects/scan`) walks every file of every project under the projects root to size and date them. That takes seconds warm and much longer cold, and it blocks the host meanwhile; none of that is needed to jump to a tile. So:
- read the host's saved snapshot (`GET /api/projects`, about 10 ms);
- if the snapshot has no timestamp or is older than 24 hours, **refresh it in the background after answering**: run the scan, then `POST` the projects back to `/api/projects`. Only one refresh at a time;
- if there is no snapshot at all, do one live scan, save it (without waiting), and use it;
- if everything fails, use an empty list.

### 10.3 Jump (`GET|POST /api/cib/goto`)

- Parameters (query or JSON body): `dir` or `name` (one is required; 400 "dir or name required"), and optional `new` (`1`, `true` or `yes`) to always open a fresh tile there.
- Ensure the host is running (as above), then `POST` the host's `/goto?dir=…` (or `name=…`, plus `new=1`).
- The host focuses that tile (reconnecting it if suspended), puts the caret in its terminal, opens a fresh tile if the project has none, and asks SlickRun (through its tab API) to bring the cib browser tab to the front.
- Log `{kind: "cib", name: "cib", query: dir or name}` to the usage log.
- Answer `{success: true, …host response}`, or `{success: false, error}` with a notification "SlickRun: cib failed".

### 10.4 Self-jump (`POST /api/cib/focus`)

Every app on the machine answers `POST /api/cib/focus` for its Ctrl+click logo jump. In SlickRun it is simply the goto above with SlickRun's own directory. It is behind the normal token check (the page already carries the token).

Other apps call SlickRun's `/api/cib/goto` with their own directory and the token read from the user's config folder; that is the dependency other specs in this series refer to as "the local launcher service (default port 16012)".

---

## 11. Helper scripts

Small shell scripts in the app root. They are part of the product because actions and other apps call them. Paths to other apps are configuration, not hard-coded (section 17).

### 11.1 Calling SlickRun from a shell

- **`run.sh <action> [query…]`**: runs a named action through `GET /api/run/<name>?q=<words>` (30 s timeout). Prints, in order of preference, the `run-cli` output, the `str` value, or the message, plus stderr if any. Prints "run.sh: <error>" on failure and exits 1 on failure or when the server is not answering.
- **`open-tab.sh <url> [query]`**: if the first argument is an http(s) URL, focus a tab matching the query (default: the URL itself) or open the URL. **`open-tab.sh <query…>`**: focus only (404 if no match). Wraps `/api/tab-or-open`, prints the JSON.

### 11.2 Hotkey targets

`focus-slickrun.sh` and `focus-slickrun-tabs.sh` (section 9.4). The original also has `focus-slickrun-tab.sh`, an identical copy under the singular name, plus two legacy scripts (`focus-window.sh`, `launch-window.sh`) that target an old port and are dead. A rebuild needs only the two live scripts.

### 11.3 Opening browser-internal pages

**`open-browser-url.sh <browser> <url>`**: browsers ignore their own `chrome://` and `brave://` URLs on the command line, but accept them typed into the address bar. So:
1. Find that browser's windows (`wmctrl -lx`, instance name equals the browser command).
2. If none, start the browser and wait up to 10 s for a window, then 0.5 s more.
3. Pick the target window: the focused window if it is that browser, else one on the current desktop, else any. Activate it and wait (up to 1 s) until it is really active.
4. Ctrl+T, then Ctrl+L, type the URL with a small per-key delay, press Enter. Print what it did.

### 11.4 Speech-to-text trigger

**`start-stt.sh`**: starts recording in a speech-to-text browser extension whose hotkey only works while a browser window has focus.
- Configurable key (default Alt+L) and window class (default Google Chrome) through environment variables.
- Picks the focused window if it is that browser, else one on the current desktop, else any (error if none). Activates it, waits for focus to land (sending the key early would hit the old window), then sends the key with modifiers cleared.
- Prints "start-stt: sent <key> to <window title>".

A second action launches a desktop speech-notes application (a Flatpak) detached.

### 11.5 Small integrations with other local apps

These follow one pattern: make sure the other app is up through its `startup-ui.sh` with `NO_OPEN=1`, then call it.
- **Quick note** (`tw <text>`): POST `{text, tags: []}` to a local notes app's entries API (port read from its notes file). If there is no answer, start the app and retry once. Prints "Saved … entry #<id>: <text>" or the failure, exit 1.
- **Ask an AI chat app** (`gpt <question>`): start the chat app (clearing an inherited `PORT` variable first, since SlickRun's own `PORT` would make the other launcher probe the wrong port), then open `http://localhost:<port>/?q=<url-encoded question>` in the browser, detached.

### 11.6 Fallback tab search without the extension

**`focus_brave.sh <text>`**: focus the first window whose title ends in "Brave", press Ctrl+Shift+A (the browser's tab search), wait 0.5 s, type the text and press Enter. A companion bash-completion file completes from open browser window titles. Used only when the bridge is not connected.

### 11.7 Autostart at login

A desktop entry ("SlickRun — Quick launcher with autocomplete", terminal icon) in the user's autostart runs a start script at login. The original's script frees the port forcibly and runs the server in the foreground; a rebuild Should make the desktop entry call `startup-ui.sh` with `NO_OPEN=1` instead (section 17).

---
## 12. Data model, persistence and API

### 12.1 Files on disk

| File | Where | What |
|---|---|---|
| `actions.txt` | app root | the magic words (section 6). Hand-edited; watched for changes. Personal data: keep it out of any public repository, or ship only the sample. |
| `ui-settings.json` | app root | window settings (9.2), pretty-printed JSON. |
| `usage.jsonl` | app root | append-only usage log, one JSON object per line (12.2). Personal data. |
| `token` | `<config-dir>/slickrun/` | the API token (12.4): 24 random bytes as 48 hex characters and a newline. Folder mode 700, file mode 600. Created on first run if missing; never printed. |
| launcher profile | `<config-dir>/slickrun-chrome-profile/` | the browser profile used only by the launcher window. |
| `tools/motif-hints` | app root | the compiled window-decoration helper (built on demand). |
| `startup-ui.log` | app root | server output when started by the launcher script. |

Server memory only (lost on restart, by design): connected bridge clients, pending RPCs, the last tab focused per query (cycling), the pending prefill, the open event streams, and the last list per tab-list name (marker pages).

### 12.2 Usage log

Each record: `ts: ISO time`, `kind: "action"|"tab"|"cib"`, plus:
- action: `name: string` (as typed), `resolved?: string` (the alias target, when different), `type: string`, `query?: string`;
- tab (a successful focus from the launcher's tab rows): `title`, `url`, `query`;
- cib: `name: "cib"`, `query: dir or name`.

Appends are fire-and-forget, so logging can never slow down or break a launch.

`GET /api/usage` reads the whole file and returns `{total, recent7, byName: {<name>: {count, last}}}`, where `recent7` counts records from the last 7 days, tab records are grouped under the key "(tab switch)", and `last` is the newest timestamp. A missing file gives zeros. Unparseable lines are skipped.

### 12.3 Browser storage (launcher page)

| Key | Storage | Value |
|---|---|---|
| `slickrun_settings` | localStorage | `{integratedTabSearch: bool}` |
| `slickrun_history` | localStorage | array of up to 10 command strings, newest first |
| `slickrun_pending_input` | sessionStorage | the search-box text, stashed across a reload the server asked for |

All storage access is wrapped so blocked storage only loses preferences.

### 12.4 Authentication

- Every `/api/*` route requires the token, presented as the `X-SlickRun-Token` header, or `?token=` (for callers that cannot set headers, such as EventSource and one-line probes), or a `token` field in a JSON body.
- Comparison is constant-time.
- Failure: 401 `{success: false, error: "Missing or invalid x-slickrun-token header. The token lives in <token path>"}`.
- **Why a custom header:** the API can run commands and read open tabs, on a port any local process (including any web page) can reach. A custom header forces a CORS preflight that the server never approves, so a hostile page cannot reach the API even to guess.
- **Not behind the token:**
  - the launcher page itself (`/`, `/index.html`): the server injects the token into the HTML (as a global set by a small script before `</head>`). This is safe because same-origin policy lets other sites send requests to this server but never read this page;
  - static files (`/app.js`, `/style.css`, logos);
  - the marker page `/faketab.html`;
  - the extension's WebSocket, which is restricted by origin instead (7.3).

### 12.5 HTTP API

All JSON unless noted. All `/api` routes need the token. Wherever both GET and POST are listed, parameters may come from the query string or a JSON body.

**Actions:**
- `GET /api/actions` → `[{name, type, value (the value, or the URL list joined by ", "), requiresQuery}]` in file order.
- `GET /api/errors` → `[{line, name, message, raw}]`.
- `GET /api/reload` → re-parse and broadcast `reload`; `{success, message: "Reloaded N actions", errors}`.
- `POST /api/execute {name, query?}` → the run result (below).
- `GET /api/run/:name`, `GET /api/run?name=`, `POST /api/run {name}`; query from `q` or `query` → the run result. Unknown action: 404 `{error: "Action not found"}`.
- `POST /api/open-path {path}` → `{success: true, type: "directory", message: "Opened <path>"}`; `{success: false, error}` if missing or not a folder; 400 with no path.

Run result by type:

| type | Fields |
|---|---|
| directory, url, web, spawn, focuswindow, findbrave, webstormproject | `{success, type, message}` or `{success: false, error}` |
| str | `{success: true, type: "str", value}` |
| run-cli | `{success: !error, type: "run-cli", output, error}` |
| bash | `{success: true, type: "bash", streaming: true, message: "Running: <cmd>"}`; lines follow on the event stream |
| tab-or-open | the 8.1 result plus `type` |
| open-urls | `{success, type, opened, errors, message: "Opened N urls"}` |

**Tabs:**
- `GET /api/brave/status` → `{connected, browsers: [{id, label}]}`.
- `GET /api/brave/tabs?q=` → `{success, tabs (ranked when q is given), total}`; 503 with `tabs: []` when no browser is connected.
- `POST /api/brave/focus-tab {tabId, clientId} | {query}` (plus optional `title`, `url` for the log) → the 7.5 focus result; 503 when disconnected.
- `GET /api/tab/:query`, `GET /api/tab?q=`, `POST /api/tab {q}` → focus by query (with cycling), for other programs:
  `{success, query, matched: {title, url, browser}, matchCount, error}`.
  Statuses: 200 focused; 404 no match (notification); 503 no browser connected (notification); 400 empty query; 500 failure (notification).
- `GET|POST /api/tab-or-open`, `GET /api/tab-or-open/:query` → section 8.1. Parameters: `q` (or the path), repeated `url`, comma-separated `urls`, `@group` allowed. Statuses: 200; 400 for no query, no usable URLs, an unknown group or a non-http URL; 404 for focus-only with no match; 500 on failure.
  Response: `{query, success, focused, matched?, matchCount?, position?, cycled?, opened?, errors?, message}`.
- `GET|POST /api/open-urls` → `{success, opened, count, errors}`; 400 when nothing is usable (with a notification).
- `GET|POST /api/tablist` → section 8.4.

**Window and page:**
- `GET /api/launch` → `{success, message: "Window launched"}`.
- `GET /api/focus` → `{success, launched}`.
- `GET /api/hide` → `{success, minimized}`.
- `GET /api/settings`; `POST /api/settings {partial}` → `{success, settings}`.
- `POST /api/prefill {text}` → `{success, text, delivered}`; `GET /api/prefill` → `{text | null}`.
- `GET /api/usage` → section 12.2.
- `GET /api/events` → the event stream (section 13).

**Claude in Browser:**
- `GET /api/cib/projects` → `{success, items: [{name, dir, kind, mode?, parent?}], started}`.
- `GET|POST /api/cib/goto {dir | name, new?}` → `{success, …host response}`.
- `POST /api/cib/focus` → the same, for SlickRun's own directory.

**Without the token:** `GET /` and `/index.html` (page with token injected), static files, `GET /faketab.html?name=`, WebSocket `/slickrun-ext` (extension origins only).

Body limits: JSON default; `text/*` bodies up to 256 KB (tab lists).

---

## 13. Live updates (event stream)

### 13.1 Messages

`GET /api/events?token=…` is a Server-Sent Events stream of plain `data:` messages, each a string with a prefix:

| Message | Meaning | Page reaction |
|---|---|---|
| `hello:<bootId>` | sent first on every connect; bootId is the server's pid and start time | remember it; if a different one was seen before, the server restarted, so reload |
| `reload` | actions.txt changed, or a reload was requested | reload, keeping the input |
| `prefill:<text>` | a hotkey asked for text in the box | apply the prefill (9.4) |
| `bash:<JSON string>` | one output line of a running bash action (stderr lines start with `! `) | append to the output |
| `bash-done:<JSON number or string>` | exit code, or a start error message | "✓ done" or "✗ exited with <code>", success or error style |

A comment line (`: ping`) is written every 20 seconds so a dead connection is noticed.

### 13.2 Reloading without losing input

Before any reload the page stashes the search-box text in sessionStorage; after loading (and after actions load) it restores it if the box is empty. A newer prefill then wins over the restored text.

### 13.3 Not wedging the browser (Must)

A browser gives a page six connections per origin, and an event stream holds one for as long as it lives. Streams the server never noticed had died once piled up (a few orphaned launcher pages in the app profile were enough); with all six gone, every fetch from the page queued forever, with no error, and the launcher simply ignored Enter. The rebuild Must keep all of these defences:
1. The server drops a stream on request `close`, and on response `close` or `error`, and when a heartbeat write fails.
2. The server keeps **at most four** streams, ending the oldest beyond that.
3. The page closes its own stream on `pagehide`.
4. The page reloads when the stream **comes back with a new boot id**, never on a stream error. (Reloading on errors turned an unreachable server into a reload storm that used up the connection budget; reloading on every reconnect made eviction of old streams a reload loop across pages.)
5. Every API call from the page times out after 45 s.
6. Launching the window first closes the profile's previous browser process (9.1), taking any orphaned launcher pages with it.

Diagnosis hint for the notes file: `ss -tn | grep :<port>` shows a pile-up; relaunching (Alt+Q, or `/api/launch`) clears it.

---
## 14. Visual design conventions

### 14.1 Principles

- **Small, dark and fast.** One dark navy theme (no light mode, no toggle). The window is a 400×400 tool, not a page: no header, no chrome, everything within reach of the keyboard.
- **Keyboard first.** Every flow works without the mouse; the selected row is always visible and highlighted.
- **Square corners** on the search box, dropdown, output panel, dialogs and buttons. The only rounded shapes are the 6px icon buttons, the logo mark and the marker page's link rows.
- **Simple line icons** (24-unit grid, 2px stroke, round caps and joins) at 16px in the icon buttons: bar chart, gear, bulleted list, chain link, circular arrows.
- **Calm motion:** 0.2 s colour and opacity transitions. The reload icon turns 180° while pressed; the link icon shrinks to 90% while pressed.
- Should (machine conventions the original does not yet follow, section 17): numbered rows with zebra striping in lists, thumb-only scrollbars, and no emoji-style glyphs in messages.

### 14.2 Type

- System UI sans-serif stack (-apple-system, Segoe UI, Roboto, …).
- Search box 16px; dropdown names at weight 500; badges, URLs and secondary lines 11px; dialog text 13px; dialog titles 14px semibold.
- Output panel, copied URL and shortcut commands: monospace (Monaco, Consolas) at 11–12px, wrapping with `pre-wrap` and breaking long words.

### 14.3 Colour

| Token | Value | Use |
|---|---|---|
| background | #1a1a2e (deep navy) | page, dialogs |
| panel | #16213e | search box, dropdown, output panel, link results |
| line | #3a3a5c | 2px borders of inputs, dropdown and dialogs; icon-button fill; scrollbar thumb |
| divider | #2a2a4a | 1px row separators; badge fill |
| selection | #0f4c75 (steel blue) | focused input border, selected and hovered rows, icon-button hover, primary button, checkbox accent |
| selection hover | #1565a0 | primary button hover |
| accent | #5aa9ff (light blue) | logo, dialog titles, shortcut-table headings and use counts |
| ink | #eee; #fff in inputs and on selection | text |
| muted | #888 | badges, icons at rest, status lines |
| URL grey | #7a8ba8; #cfe0f5 on a selected row | secondary lines |
| placeholder | #666 | input placeholder |
| ok | #4caf50 | success rule, "Copied" |
| warn / error | #a8752a (amber) | error rule and text |
| info | #2196f3 | info rule |

Modal backdrops are black at 55% opacity.

### 14.4 Components

- **Search box:** full width, 12×16px padding, 2px line border that turns selection-blue on focus, panel fill, no outline.
- **Dropdown:** directly under the search box with the same 2px border (no top border), max 200px tall, 300px when it shows tab or project rows; scrolls.
  - Action rows: 10×16px padding, name left, type badge right.
  - Two-line rows (tabs, projects): 8×16px padding; the title line (ellipsised) with the badge, then the URL or directory line (ellipsised).
  - Empty-state rows: centred, muted, not clickable, no hover.
- **Badges:** 11px muted text on the divider colour, 2×6px padding, square.
- **Output panel:** fills the remaining height below a 12px gap, panel fill, 12px padding, scrolls; a 3px left rule shows the state (green success, amber error, blue info).
- **Icon buttons:** 32px squares, 6px radius, line fill, muted icon; on hover selection-blue fill with a white icon.
- **Buttons (dialogs):** 6×12px padding, 13px, square, line fill with light text (hover a little lighter); primary is selection blue with white text.
- **Dialogs:** square, 2px line border, background fill, 12px padding, a vertical flex column with 8–12px gaps.
- **Scrollbars:** 6px wide; thumb in the line colour (the original also colours the track; section 17).

### 14.5 Layout metrics

- Window 400×400; body capped at 400×400 with no page scroll; 12px padding.
- Bottom bar 12px from the bottom edge; icon buttons right-aligned at 12, 52, 92, 132 and 172px from the right; logo bottom-left, 32px tall.
- Config dialog 340px wide; link dialog 360px wide (both capped at the window width minus 24px); link results 60–200px tall; copied-URL box up to 60px tall.
- Shortcuts popup about 680×700, 12px padding, a 15px filter input, a 13px table with 6×8px cells and a sticky header.
- Marker page: a 620px centred column with 48px top padding.

### 14.6 App mark

- **Mark** (favicon, 32×32): a rounded square (radius 7) in the accent blue #5aa9ff, holding a dark (#1a1a2e) right-pointing chevron, with three short dark horizontal "speed lines" to its left at 60% opacity.
- **Wordmark** (118×32, the bottom-left logo): the mark, then "Slick" in light ink and "Run" in the accent blue, bold, 17px, letter-spacing -0.3. Shown at 85% opacity, full on hover.
- The marker page uses a different favicon: a small accent-blue car with speed lines.

---

## 15. Non-functional requirements

### 15.1 Local only

- The server listens on one port (16012 in the original; pick an unused high port and record it). It is meant for localhost; every `/api` route needs the token (12.4), the WebSocket accepts only extension origins, and the marker page shows nothing a caller did not already send. Consider binding to the loopback interface only.
- No secrets in the repository: the token is generated at runtime into the user's config folder, and the personal files (`actions.txt`, `usage.jsonl`) stay out of version control.
- External programs the server runs: the launcher browser, the URL browser, the file manager opener, wmctrl, xdotool, xprop, xrandr, notify-send, gcc (once), other projects' `startup-ui.sh`, the IDE, and whatever commands the user's actions name.
- Commands that come from callers (URLs, queries, paths) Must be passed as argument lists or safely quoted, never spliced into a shell string. Commands that come from the user's own `actions.txt` run through a shell on purpose.
- The app must never kill processes it did not start. The only process it signals is the launcher profile's own browser process, identified by its profile flag in a verified command line, never by name or by port.

### 15.2 Launcher convention

The app root has two files:
- **`startup-ui.sh`**, an idempotent launcher that sources the machine's shared startup-ui helper library rather than re-implementing it:
  - no argument: start the server if it is not up, then open it;
  - `--status`: exit 0 if up, 1 if down;
  - `--stop`;
  - `--port`: print the port;
  - `-f`: force a restart;
  - `NO_OPEN=1`: headless.

  Two SlickRun specifics:
  - **Ownership check.** The server is sometimes started from a foreign working directory (by another automation tool), so "is this process ours?" accepts either a working directory equal to the app root or a command line naming this app's `server.js`.
  - **Absolute Node path.** Detached callers (the autostart entry, other apps' launchers) do not have the user's Node version manager on their PATH, so the start command names the Node binary by absolute path (make it configurable).
- **`startup-ui.notes.md`**:
  - its first `PORT: <n>` line is machine-read;
  - it also covers the URL, start, stop and status commands, that output goes to `startup-ui.log`, that `PORT` overrides the default, the autostart entry, and the gotchas below.

The server is started **detached** and logs to `startup-ui.log` in the app root. Startup failures land there.

Gotchas the notes Must state:
- The server opens its own launcher window at startup, so a fresh `./startup-ui.sh` can produce both that window and a browser tab; scripted callers pass `NO_OPEN=1` and let the server's window be the UI.
- `/api/*` needs the token; the health probe uses `/`, which does not.

### 15.3 Configuration

| Variable or setting | Purpose | Default |
|---|---|---|
| PORT | the app port | 16012 |
| browser command | where url, web, open-urls and fallback windows open | `brave-browser` |
| launcher browser | the app-window browser, with fallbacks | chromium, then google-chrome, then firefox |
| launcher profile dir | dedicated profile for the launcher window | `<config-dir>/slickrun-chrome-profile` |
| token file | API token location | `<config-dir>/slickrun/token` |
| IDE executable | for webstormproject actions | (none; must be set) |
| cib app dir | the Claude in Browser project folder, whose notes give its port | (none; must be set) |
| STT_KEY, STT_WM_CLASS | speech-to-text script: key and target window class | alt+l, google-chrome |
| STARTUP_UI_LIB | path to the shared launcher library | the machine default |

In the original only `PORT`, `STT_*` and `STARTUP_UI_LIB` are real variables; the rest are hard-coded and Should become settings.

### 15.4 Robustness

- Uncaught exceptions and unhandled rejections are logged, not fatal.
- A broken or missing `actions.txt` never stops the server: a missing file is replaced by the sample; bad lines become warnings.
- Bridge calls time out (5 s per browser) and a failing browser only removes its own tabs from a listing.
- A bridge failure in tab-or-open falls through to opening the URLs.
- Tab lists keep going when one directory fails; failures are reported per directory and by notification.
- The page never hangs (45 s timeouts), never swallows an error (global error handlers), and recovers from server restarts on its own.
- GUI launches are detached and never awaited (8.2).
- The extension and the server can be restarted in any order; the extension reconnects.
- The window-settings pass is idempotent and retried while a new window maps.

### 15.5 Performance

- Summon to typing: the window is minimized, not closed, so `/api/focus` is a few X11 calls (well under 200 ms).
- Action matching is synchronous over a list of a few hundred names.
- Tab listing is one parallel RPC per browser; the page caches the result for 4 s, so typing does not re-query on every key.
- The cib list reads a saved snapshot (about 10 ms) and caches it for 60 s in the page.
- A directory that is already up costs one port probe (about a millisecond).
- The usage endpoint reads the whole log per request; fine for tens of thousands of lines.

### 15.6 Tests

Plain Node scripts with a tiny test helper (print "ok"/"FAIL", set the exit code), no framework:
- **Tab bridge logic** (Must): parsing `wmctrl -lGx` lines (geometry, class, titles with spaces and dashes kept intact); window scoring (duplicate titles resolved by which window's title changed, or by geometry when none changed; a unique title is enough; an implausible window scores below the threshold; a newly active window breaks a tie; an unchanged active window does not vote; a tab never matches another browser's window; a "- Google Chrome" suffix scores like "- Brave"; the launcher's own window is never a candidate); tab ranking (title above URL, case-insensitive, words in any order across title and URL); port queries (exact port, fallback to text search, non-numeric unaffected); cycling (first call takes the best match, a repeat while on the last tab moves to the next in window order, stops once the user moved away, starts over for a closed tab or a single match, the same tab id in another browser is a different tab).
- **actions.txt parsing:** the original's script only prints a description of every parsed line. A rebuild Should test the real parser with assertions over a fixture file covering every rule in section 6.
- **Tab list parsing:** Should cover notes after URLs (dash, en dash and `#`), fragments kept, `tabname` variants, unnamed groups, `dir` and `uidirtab`, and errors for non-http lines.

---

## 16. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Server, token, actions.**
- Express server on one port; token creation and middleware; the page served with the token injected.
- `actions.txt` parsing with auto-detection, explicit types, comments, warnings, the sample file, and file watching.
- Types: directory, url, web, str, alias, run-cli, spawn, focuswindow.
- `/api/actions`, `/api/execute`, `/api/run`, `/api/errors`, `/api/reload`, `/api/open-path`.
- `startup-ui.sh` and the notes file.

Exit: from a normal browser tab, typing a name and pressing Enter runs it; `run.sh <name>` works from a shell.

**M2. The launcher page.**
- Search box, dropdown, matching (substring, exact first word with a query), required queries, keyboard handling, path shortcut, output panel with its three states, history, focus rules, the 45 s timeouts and global error display.

**M3. The launcher window.**
- Launch in a dedicated app-mode profile, closing the previous profile browser process; window settings (skip-taskbar, the decoration helper); summon at the cursor on the current desktop; hide on Escape.
- Hotkey scripts and prefill.
- Config dialog.

Exit: Alt+Q brings the window to the pointer on any desktop; Escape makes it vanish; Alt+Shift+Q opens it with "tab " ready.

**M4. Event stream.**
- SSE with boot ids, heartbeat, the four-stream cap, cleanup, `pagehide` close, reload-keeping-input.
- `bash` actions streamed line by line.

Exit: editing actions.txt or restarting the server refreshes the open launcher without losing the typed text; a long script shows progress.

**M5. Tab Bridge.**
- The MV3 extension (hello, reconnect, alarm, listTabs, focusTab, openWindow) and the server's WebSocket with origin check, clients, labels and RPC.
- Ranking and port queries; X11 window scoring and `wmctrl` activation; cycling; notifications.
- Tab mode, integrated tab search, the copy-a-link dialog, findbrave actions with the keystroke fallback.
- `/api/brave/*`, `/api/tab`.
- The tab-bridge tests.

Exit: `tab <word>` jumps to a tab on another virtual desktop; `curl …/api/tab/<port>` focuses the app on that port.

**M6. URL groups and tab lists.**
- tab-or-open and open-urls actions and endpoints, `@group` expansion, `open-tab.sh`.
- `/api/tablist` with the text format, dry runs, marker tabs and the marker page, `dir`/`uidirtab` with project start-up.

Exit: posting a tab list twice opens one window, then shows the same window.

**M7. Claude in Browser.**
- `/api/cib/projects` with the snapshot strategy, `/api/cib/goto`, `/api/cib/focus`; cib mode in the launcher; the logo's Ctrl+click jump.

**M8. Usage and extras.**
- The usage log and `/api/usage`; the shortcuts window; the Usage button showing stats directly.
- Helper scripts (browser-internal pages, speech trigger, quick note, AI-app question).
- The autostart desktop entry.

---

## 17. Known oddities not to copy

- **It kills whatever holds its port at startup.** The server calls a "close port" helper on its own port before listening, and the autostart script runs `fuser -k <port>/tcp`. Both can kill an unrelated process. Fail with a clear message when the port is taken, and let `startup-ui.sh` handle restarts with its ownership check.
- **A dependency loaded from another project by absolute path.** The server first `require`s a "project globals" module from a sibling project's folder (with a second hard-coded path for a deploy copy), and the port-closing package it then uses is not in `package.json`. Declare every dependency in the app's own manifest.
- **The launch fallback fires on exit, not on failure.** The launcher browser is started with a call whose callback runs when the browser process **exits**; any non-zero exit (including the SIGTERM sent by the next launch's clean-up) starts the Google Chrome fallback, and a failure there starts Firefox. Only fall back when the program cannot be started (for example "not found").
- **It opens its own window even when started headless.** The server always launches the launcher window at startup, so `NO_OPEN=1 ./startup-ui.sh` still produces a window, and a plain `./startup-ui.sh` can produce two. Make the server's self-launch obey `NO_OPEN` (or a flag) and let the launcher script decide.
- **Shell strings built by interpolation.** The findbrave fallback, `focuswindow` and the IDE-window focus build shell commands by splicing the value inside double quotes, so a quote or `$` in a title breaks them. Pass argument arrays.
- **Uneven `${q}` support.** `run-cli` and `bash` replace every `${q}` safely; `web` replaces only the first occurrence; `spawn` ignores it (although the page still demands a query for it). Substitute consistently by type.
- **Silent no-op lines.** A line with no `;` becomes a spawn with an empty command; a value split across two lines leaves two broken actions; a trailing `alias-to;` with no target loads fine and fails only when run; duplicate names are not reported (the first silently wins). Report all of these as warnings.
- **The usage button runs a user-defined action named `usage`.** Without that line in `actions.txt` the button errors. Show the stats from `/api/usage` directly.
- **Unescaped HTML in the dropdown.** History rows and highlighted action names are inserted as HTML without escaping (tab and project rows are escaped). Escape everything.
- **Streamed bash output goes to every open launcher page.** Tag each run with an id and show it only in the page that started it.
- **Settings are split and unchecked.** Integrated tab search lives in page storage while the window settings live on the server, and `POST /api/settings` merges any keys it is sent. Keep one settings store and accept only known keys with the right types.
- **Inconsistent status codes.** "Bridge not connected" is 503 on `/api/tab` but 400 on focus-only `/api/tab-or-open`. Use 503 for both.
- **Browser-specific names for a multi-browser feature.** The routes are `/api/brave/*`, the module is `brave-tabs`, the action type is `findbrave`, and URLs always open in Brave. Use neutral names (keep the old ones as aliases) and make the browser a setting.
- **Hard-coded machine paths:** the IDE binary (one version in one download folder), the Claude in Browser folder, other apps' folders and ports inside helper scripts, the absolute Node path in `startup-ui.sh`, the extension's port, and the page's own folder for the logo-jump fallback. Read them from configuration (and let the server tell the page its folder).
- **Leftovers:** an unused raw-input hotkey module; two dead scripts aimed at an old port; `focus-slickrun-tab.sh`, an identical copy of `focus-slickrun-tabs.sh`; a stray pidfile and `server.log` from an older launcher; a scratch `action-tests/` folder, a one-line test script and a personal Claude start script; an IDE project folder. Leave them out.
- **The marker page forgets its list on restart.** The window is still found, but the page shows "No tab list recorded". Persist the last list per name in a small JSON file.
- **A single pending-prefill slot.** Two quick hotkey presses before the page loads keep only the last. Fine in practice; a rebuild may keep it, but should document it.
- **Machine visual conventions not followed:** emoji-style glyphs in messages ("⚠", "✓", "✗") and a "🔗" in the docs; a coloured scrollbar track; unnumbered result lists without zebra rows; and a logo at the bottom-left rather than as a top-left header mark. Use line icons or words, thumb-only scrollbars, numbered zebra rows, and keep the logo wherever the 400×400 layout allows, still Ctrl+click-able.
- **README versus code:** the in-file sample header lists only a few types, and the parser test describes `url` actions as opening the "default browser" while they open Brave. Keep one source of truth for the type list (the parser) and generate the help from it.
