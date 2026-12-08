# Claude in Browser: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

Claude in Browser (short name **CIB2**, the "2" because it is the second version) is a local, single-user web dashboard for running many **Claude Code** sessions at once. Each session is a real `claude` command-line process running in a pseudo-terminal on the machine, shown in the browser as a live terminal **tile**. Tiles sit side by side in a horizontally scrolling strip, one tile per working directory (usually one per project).

Around the terminals, the dashboard is also a control panel for every local project:
- each tile shows the project's own **UI lamp**: whether the project's web UI is up on its declared port, with start, stop, restart, "jump to the browser tab already showing it" and "screenshot it";
- sessions **survive** a restart of the web server (the terminals live in a separate holder process) and can be **resumed** after the process ends, with the same Claude conversation;
- a **sessions sidebar** lists every session the server knows, live or ended;
- an **apps panel** lists every project folder, newest Claude activity first;
- per-project **notes** hold ideas for future prompts, which can be typed into that project's Claude with one click;
- files dropped on a tile land in that project's `insp/` (inspiration) folder;
- a **read-aloud** button speaks Claude's last answer through a local speech service;
- a **New project** dialog turns a prompt into a new folder and a Claude tile already working on it.

Companion pages served by the same server:
- **Daily apps:** the project UIs you start every day, as one group, with "start all" and an optional keep-running loop;
- **Last used:** every project, grouped by the day a Claude session last ran in it;
- **Projects:** a hand-written directory of projects with facts (port, size, last touched) refreshed from disk;
- **Compliance review:** a table of which projects follow the machine's conventions (logo, launcher, logo jump, speech);
- **Settings:** how dropped files are moved or copied, and thumbnail pre-rendering.

Other local apps can ask CIB2 to **jump to their tile** (`/goto`), which is how "Ctrl+click an app's logo to go back to where it is edited" works.

### 1.2 Users

- **The developer** is the only user: one person on their own workstation who keeps a dozen or more Claude Code sessions going across many projects and wants to see them all, switch between them fast, and get from a session to the app it is building (and back) in one click.
- **Other local apps** are a second, automated client: they call `/goto` to bring their tile forward.

There are no accounts, no auth and no multi-user features.

### 1.3 Goals

1. Full terminal fidelity for Claude Code in a browser: colours, cursor, resize, scrollback, copy and paste, links.
2. Many sessions at once, at a glance: which are working, which have finished and wait for you, which dropped.
3. Sessions are never lost by accident: a closed tab, a frozen background tab, a laptop suspend or a restart of the web server must not end a running session; an ended session can be resumed into the same conversation.
4. One click between a Claude session and the app it builds: lamp, start, stop, tab jump, screenshot.
5. Cheap when idle: tiles you are not using drop their terminal view (the session keeps running) and polling stops while the page is hidden.
6. Everything is a project folder. The app reads the machine's existing conventions (launcher script, notes file, override file, transcripts) instead of keeping its own project database.

### 1.4 Non-goals

- Remote access, hosting, auth, sharing.
- Replacing the Claude Code terminal UI. The app transports it and reads its screen; it does not re-render conversations.
- Being a process manager for arbitrary services. It only starts and stops project UIs through each project's own launcher script.
- Editing code or files (other than the few small files it writes, listed in 11.1).

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Host** | The web server (HTTP plus WebSocket). Serves the pages, keeps the session bookkeeping, talks to the pty holder. Can be restarted freely. |
| **Pty holder** | A small separate process that owns the pseudo-terminals. It survives host restarts, so sessions keep running. Restarting it ends every session. |
| **Session** | One pseudo-terminal running `claude` (or an AFK loop) in a working directory. Identified by a **sid** (a random short string). Has a mode, start time, "touched" time, "responded" time and, once known, a **Claude session id** (the conversation's transcript id). |
| **Live / stale session** | Live: its process is running. Stale (archived): its process ended (exit, kill, or the holder died); it is kept in an **archive** so it can be resumed. |
| **Tile** | One session shown in the tiles page: a header plus an embedded terminal view. A tile can be connected, **lazy** (a placeholder, not connected yet), **suspended** (placeholder after dropping its view), **minimized**, **shaded** or **dead** (its view is not attached to a running session). |
| **Terminal view** | The single-session page loaded inside each tile's frame. It runs the terminal emulator and the WebSocket. |
| **Park** | Telling the host a session's view is going away on purpose, so its process must be kept indefinitely (no grace timer). |
| **Grace period** | How long a session whose view disconnected (without parking) is kept before it is killed. One hour. |
| **Resume / revive** | Re-attach a view to a live session, or restart an archived one with `claude --resume <conversation id>` under the same sid. |
| **Alias (tile alias)** | A display name for a tile, stored per sid in the browser. Shown as a small green label above the folder name. |
| **Alias folder** | A scratch sub-folder `alias`, `alias2` … inside a project, created to run a second parallel session "on the same project". It carries an override file pointing back at the project. |
| **startup-ui convention** | Every project with a web UI has `startup-ui.sh` (an idempotent launcher with `--status`, `--stop`, `--port`, `-f`, `NO_OPEN=1`) and `startup-ui.notes.md` whose first `PORT: <n>` line declares the UI's port. |
| **Override file** | `startup-ui.override.md` in a folder that has no launcher of its own. Its `PARENT:` line names the project whose launcher and port to borrow. Optional `TAB:`, `PORT:`, `URL:` lines. |
| **UI pill / lamp** | The small rounded control in a tile header: a coloured dot (red down, green up, pulsing amber while an action runs) and `:port`. |
| **Tab-focus helper** | An external local service plus browser extension (not part of this app) that can raise an existing browser tab by URL port or title substring. The host proxies to it with a shared secret read from a file. Optional: without it, jumps fall back to opening a new tab. |
| **insp/** | A project's inspiration folder: screenshots, mockups, reference files dropped onto its tile or row. |
| **Project notes** | Short "ideas for future prompts", a list per project folder, stored by the host. |
| **Daily apps** | A user-chosen list of project folders whose UIs should be up every day. |
| **Parked daily app** | A daily app that was stopped on purpose; the keep-running loop leaves it alone until started again. |
| **Apps list / last used** | Every project folder under the projects root, ordered by the newest Claude transcript written for that folder or any folder under it. |
| **Mini root** | An optional secondary projects root (an older projects folder). Its apps are listed too, tagged "mini". |
| **AFK mode** | A session that runs an unattended loop of headless Claude runs over the project's `issues/` files in a sandbox (section 10.2). Present but hidden in the UI. |
| **Chord** | Four letters typed fast (`fdfd`, `fnfn`) that trigger a page action instead of being typed. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node (ES modules) with Express 5 and the `ws` WebSocket library. One process, one port (the original uses 3131).
- **Pseudo-terminals:** `node-pty`, used only in the pty holder.
- **Client:** plain HTML, CSS and JavaScript pages served statically. No build step, no framework.
- **Terminal emulator:** xterm.js 5 with the fit add-on.
- **Persistence:** small JSON files in the app root (section 11.1). No database.
- **External tools (optional, used when present):** ImageMagick and ffmpeg (thumbnails), `xdotool` and ImageMagick `import` (window screenshots on X11), `xdg-open` (open folders and URLs), VS Code's `code` command, `systemd-run` (process isolation), `bwrap` and `jq` (AFK sandbox), `ps`.

Runtime shape, three processes:

1. **Pty holder.** Owns every pseudo-terminal. Listens on a Unix socket in the app root, owner-only permissions. Speaks newline-delimited JSON. Must be tiny and boring, because changing it means restarting it, which ends every session. Launched on demand by the host, in its **own service unit** (on Linux, a transient systemd user unit with "continue on out-of-memory"), so stopping the host's unit does not kill it. Falls back to a plain detached process when no service manager is available (then sessions do not survive a stop of the host's unit).
2. **Host.** Express plus WebSocket server. On start it takes over from a previous instance of itself, loads the session archive, connects to the holder and **adopts** every running pseudo-terminal, then listens. It also runs in its own service unit, started by the launcher, so an out-of-memory kill in the terminal's process group cannot take it down.
3. **Browser.** The tiles page, which embeds one terminal view per tile in an iframe. Each terminal view opens its own WebSocket to the host.

Worker threads in the host do the two slow disk walks (project scan, compliance scan), so terminal streams never stall.

Suggested module layout:
- `cib-host` (server): routes, session bookkeeping, archive, startup-ui integration, daily loop, notes, config, insp, thumbnails, memory.
- `cib-ptyd` (holder) and a small `ptyd-client` that gives the host proxy objects shaped like a normal pty (pid, write, resize, kill, onData, onExit).
- `scan-projects` (worker): the project walk and the notes-file port reader, shared with the host.
- `compliance/`: checks list, worker, routes, page.
- `public/`: the pages and two shared scripts (`insp.js` for drops and the gallery, `cib-logo-jump.js` for the app's own logo jump), the favicon, and `shots/` (hand-placed project screenshots used by the Projects page).
- `ralph/`: the AFK loop scripts and prompt.

---

## 4. Information architecture

### 4.1 Pages and URLs

| URL | Page |
|---|---|
| `/scroll-tiles.html` | **The main page**: the tile strip. The launcher opens this. |
| `/tiles.html` | Older grid layout of the same page (section 9.6). |
| `/?dir=…&sid=…` | The **terminal view** for one session. Normally only loaded inside a tile. Must not be the launcher's landing page: opening it creates a session. |
| `/daily` | Daily apps. |
| `/last-used` | Last used. |
| `/project-info` | Projects directory. |
| `/compliance` | App compliance review. |
| `/config` | Settings for drops and thumbnails. |
| `/ui-wait.html?dir=…` | "Starting the UI…" page that starts a project and redirects to it once its port answers. |

The Daily, Projects and Compliance pages also run **embedded** (`?embed=1`) inside a slide-in panel on the tiles page (section 6.24). Embedded, they hide their page-navigation links, show a close (✕) button, close on Escape, and talk to the tiles page by window messages instead of calling `/goto`.

### 4.2 Tiles page layout

A full-height column. The page itself never scrolls; each area scrolls on its own.

1. **Header bar** (about 46px, wraps if narrow).
2. **Main row**, left to right:
   - **Side rail**, 30px: two vertical toggle buttons, **Apps** and **Sessions**, with vertical text.
   - **Apps panel**, 220px (section 6.17). Hideable.
   - **Sessions sidebar**, 240px (section 6.16). Hideable.
   - **Grid column**, flexible:
     - the **minimap** strip of chips (above the tiles by default, or below by setting);
     - the **minimized bar** (only when something is minimized);
     - the **tile strip**.

Which panels are shown is remembered per browser.

### 4.3 URL state of the tiles page

- The hash lists the visible tiles by name, joined by `+`, for example `#ProjectA+ProjectB`. Names are the alias or folder basename. It is decorative and readable; it is rewritten (replace, not push) whenever tiles change.
- The real layout is kept in the **tab's session storage**, so a reload restores it and a second browser tab opens empty instead of cloning this one (section 6.20).
- `#goto=<dir>` (optionally `&new=1`) is consumed on load: after restoring the layout, the page goes to that folder's tile. The host uses this when it has to open a fresh page for a `/goto`.

### 4.4 Header bar (tiles page)

Left to right:

- **Logo** (28px, the app's favicon). Ctrl+click jumps to this app's own tile (section 9.7).
- **Working dir** input, underline-only, about 240px, placeholder "working dir". Focus or typing opens the history dropdown as an autocomplete. Tab completes (section 6.21).
- **History** button (clock icon), butted against the dir box. Toggles the history dropdown.
- **Prompt** input, underline-only, about 140px, autofocused, placeholder "prompt". Enter launches.
- **Launch** button (play icon), butted against the prompt box.
- **New project** button (plus icon) (section 6.22).
- **Across** segmented buttons: `1`, `2`, `4`, `All`. How many tiles fit across the screen. Default 4. Remembered.
- **Count**: "N sessions · C connected (K →) (H hidden)", with a tooltip spelling each part out.
- **Suspend all** (pause icon), **Close all** (×, danger), **Stop all Claude** (square, danger): butted together.
- A flexible gap.
- Links: **Grid mode** icon (to `/tiles.html`), **Projects**, **Last used**, **CR** (compliance review), **Daily** with an "up/total" count, **Recent**.
- **Sync** button (circular arrows) and a small "3.2h ago" note, both hidden unless enabled in settings (section 6.26).
- **Memory** (chip icon), **Sessions** (list-with-× icon), **Settings** (gear), **Help** (question mark). These four are bare icons, 19px, grey, white on hover.

Every header control has a tooltip that says what it does.

---

## 5. The terminal view (one session)

The page inside each tile's frame. It can also be opened alone, but its main job is to be embedded.

### 5.1 Layout

- A 32px **bar**: the heading on the left, the connection status on the right.
  - The heading shows the full working directory, truncated from the left (so the end of the path stays visible). Double-click asks the tiles page to edit the tile alias.
  - The status reads: connecting… / connected / reconnected / reconnecting in Ns… / disconnected / claude exited (code N) / replaced by another tab or frame / "requested dir not found: X — using Y". Green for good, red for bad, grey otherwise.
- The **terminal** fills the rest, with a small left padding.
- Two 14px **project icons** float level with Claude's input row: one at the left edge (sitting over the caret column, acting as a prompt marker) and one at the right edge. They follow the lowest visible row that starts with Claude's prompt caret. Hidden when there is no such row or the project has no icon.

### 5.2 Query parameters

`dir`, `sid`, `mode` (`afk` or empty), `iters` (AFK iterations), `resume` (`1`), `prompt` (initial prompt), `predown` (`1`, for brand-new folders), `session` (the tile number, for the page title).

### 5.3 Session identity

- If `sid` is given, attach to that server session.
- Otherwise reuse a sid stored in the tab's session storage under a key built from the directory; create and store a new random sid if there is none.
- `resume=1` is only honoured together with an explicit sid.

### 5.4 Connection

- Open a WebSocket to the host's root path with the query `dir, mode, iters, resume, sid`. Use `wss` when the page is on https.
- On open: show connected (or reconnected), report state to the tiles page, send the current terminal size.
- Messages from the host (JSON):
  - `{type:"out", data}`: terminal output, written to the emulator;
  - `{type:"title", data}`: the folder name;
  - `{type:"cwd", data, requested, fellBack}`: the real working directory; if it fell back, show the red "requested dir not found" status;
  - `{type:"session", sid, resumed}`: the session is attached; `resumed` means an existing process was re-attached (its recent output was replayed);
  - `{type:"exit", code}`: the process ended.
- Messages to the host: `{type:"in", data}` (keystrokes, pasted text) and `{type:"resize", cols, rows}`.
- Reconnect on unexpected close with exponential back-off: 1, 2, 4, 8 s, capped at 8 s.
- Close code **4000** means another view took over the session. Do not reconnect; show "replaced" and report it.
- On `exit`: stop reconnecting, show the exit code in red, write a yellow "[claude exited with code N]" line, and forget the stored sid and prompt flag.

### 5.5 Initial prompt

When `prompt` is given and the session is new (not resumed), and the prompt has not been sent before for this sid (remembered in session storage):
1. Wait 1.5 s for Claude's interface to be ready.
2. If `predown=1` and Claude is showing its "trust this folder?" dialog (detected in the last 8 KB of output), press Down, wait 0.4 s, press Enter, wait 2 s for the dialog to go.
3. Type the prompt, wait 250 ms, press Enter. (Text and Enter are sent separately so the terminal UI registers both.)

### 5.6 Typing text on request

The tiles page can ask the view to type text (a project note, or the tile's launch prompt again):
- newlines and surrounding spaces collapse to single spaces (a bare newline would submit early);
- the text is typed unsent by default; with "submit" it is followed 250 ms later by Enter;
- if the socket is not open yet (a placeholder being woken), the text waits and is typed 1.5 s after the session attaches.

### 5.7 Busy and done detection

Nothing in the byte stream says "Claude is working", so the view reads its own rendered screen:
- Every 600 ms, if output arrived since the last check, scan the bottom 14 rows of the rendered buffer.
- **Busy** if any of these appear: a spinner glyph followed by a word ending in an ellipsis; a token counter of the form "↓ 3.1k tokens"; the text "esc to interrupt".
- No output since the last check means idle.
- **Done**: when not busy, look for Claude's finish line (contains "for", "done" and ends in a clock time with AM/PM, for example "Worked for 18s · done 12:27 PM"). Report "done" once per distinct finish line.
- Report busy changes and done events to the tiles page.

### 5.8 Reading the last answer

On request the view extracts the text of the last finished turn from the rendered buffer:
1. Find the last finish line (as in 5.7). None means nothing to read.
2. Find the last prompt row above it (a row starting with Claude's prompt caret followed by text).
3. Between them, collect paragraphs that start with Claude's reply bullet, plus their indented continuation lines.
4. Skip bullets that are tool calls (a capitalised word directly followed by an opening parenthesis), tool-result lines, blank lines and "(ctrl+x to expand)" lines.
5. Join paragraphs with newlines and collapse spaces.

### 5.9 Mouse

- Selection works normally (the terminal's own mouse-tracking modes are refused, so Claude cannot capture the mouse and selection always works).
- **Ctrl+click on a link** in the output (http, https or file URL, even when soft-wrapped across rows) opens it in a new tab.
- **Ctrl+click elsewhere**: ask the tiles page to jump to this project's UI tab.
- **Shift+click**: ask it to open the folder in the file manager.
- **Alt+click**: ask it to shade the tile.
- Mouse wheel in the alternate screen buffer sends Page Up / Page Down (one per 40 pixels of wheel).
- A left click with no selection puts the caret back in the terminal.
- OSC 52 clipboard writes from the process are honoured (copied to the clipboard).

### 5.10 Keys

- **Ctrl+Shift+C** with a selection copies it.
- **Ctrl+Shift+F**: not sent to the process; asks the tiles page to open session search.
- **Ctrl+Shift+L**: open this project's UI in a new tab. If it is up, open its URL; if it is down, open the "starting" page (section 7.6). The tab is opened inside the keypress, so popup blockers allow it. No UI: flash "no startup-ui.sh for this folder" in the status for 2 s.
- **Alt+E**: ask the tiles page to jump to the project's UI tab (same no-UI message).
- **Chords** `fdfd` (session search) and `fnfn` (focus the working-dir box): four letters, each within 900 ms of the previous. Detected inside the terminal's key handler. When one fires, the fourth key is suppressed and three Backspaces are sent to remove the first three letters already typed.
- Each burst of typing (at most one report per 400 ms) is reported to the tiles page as "typing".

### 5.11 Messages to and from the tiles page

All by window messages:

| Direction | Type | Meaning |
|---|---|---|
| view → page | `claudeTitle {title}` | folder name |
| view → page | `claudeCwd {cwd, requested, fellBack}` | real directory |
| view → page | `claudeSession {sid, resumed}` | attached |
| view → page | `claudeState {state, detail}` | connected, reconnecting, disconnected, exited, replaced |
| view → page | `claudeBusy {busy}` | busy changed |
| view → page | `claudeDone` | a run finished |
| view → page | `claudeTyping` | user typed |
| view → page | `claudeLastText {req, text}` | reply to a read request |
| view → page | `claudeSearchKey`, `claudeChord {chord}` | open search, run a chord |
| view → page | `claudeFocusUiTab`, `claudeOpenDir`, `claudeShadeToggle`, `claudeAliasEdit` | click and key actions |
| page → view | `claudeFocus` | put the caret in the terminal |
| page → view | `claudeUiUrl {url, up, waitUrl}` | the project's UI address, pushed on every status refresh |
| page → view | `claudeReadLast {req}` | send me the last answer |
| page → view | `claudeType {text, submit}` | type this |

### 5.12 Terminal look

- Background near-black (#0b0b0b), foreground light grey, 13px system monospace, blinking cursor, 5000 lines of scrollback.
- Thumb-only scrollbar (section 13.1).

---

## 6. The tiles page

### 6.1 The tile strip

- Tiles sit in **one horizontal row** that scrolls sideways. Each tile is a fixed share of the strip's width: with "across" = N and at least N tiles, each is (width − gaps) / N wide; with fewer tiles than N, the tiles share the full width; "All" squeezes every tile on screen with no scrolling. Tiles are full height.
- Gap and padding 4px. Scroll snapping to tile starts ("proximity"). Overscroll stays inside the strip.
- **Order:** oldest tile on the left, each new tile appended on the right, so the strip never reshuffles under the pointer.
- **Never move a tile element in the document.** Re-inserting an iframe reloads it and drops its live terminal. Order is changed only with the CSS `order` property, and tiles are only removed on close.
- With no tiles, a centred grey message: "No sessions yet. Type a prompt and press Enter." With every tile minimized: "All sessions minimized."
- The strip's horizontal position is saved per tab (150 ms after scrolling stops) and restored on reload.

### 6.2 Scrolling to a tile

The page animates its own scroll rather than relying on the browser's smooth scroll:
- duration 260 ms for a one-tile hop, plus 55 ms per extra tile, capped at 700 ms; a jump of more than 5 tiles runs twice as fast;
- ease-in-out cubic;
- scroll snapping and smooth-scroll are switched off for the duration and restored after;
- any wheel, touch or pointer-down on the strip cancels the animation;
- prefers-reduced-motion jumps instantly.

"Bring into view" uses **nearest**: a tile already fully on screen does not move at all. A tile marked **Always leftmost** (section 6.5) is instead scrolled to the first column when it is navigated to from elsewhere (not when you click inside it).

### 6.3 Launching a tile

A tile is created by: Launch (dir + prompt boxes), a Recent entry, a sidebar session, an apps-panel row, a note with no tile yet, New project, New alias, `/goto`, or layout restore.

Launch options: `prompt`, `dir`, `mode`, `iters`, `sid`, `resume`, `lazy`, `preDown`, `launchPrompt`.

On launch:
- assign the next **tile number** (a per-page counter starting at 1);
- build the header (6.4) and the frame, with the terminal view URL carrying the options;
- if lazy, show a placeholder cover instead of loading the frame (6.11);
- record the directory in history (6.21) and fetch its UI status;
- append the tile, relayout, scroll it into view (unless restoring), save the layout.

The title is first set from the typed directory and refined when the view reports the real one.

### 6.4 Tile header

One 30px row, 12px text, left to right:

1. **Tile number** in bold green (with " AFK" for AFK tiles).
2. **Project icon**, 13px (section 8.16). Projects without an icon keep the space so names line up.
3. **Name stack**: the alias as a small bold green 10px label above, then the folder basename (truncated from the left). Tooltip: the full path; double-click the name opens the folder.
4. **Folder** button (opens the folder in the file manager).
5. **Copy path** button (turns into a green check for 1.2 s).
6. **insp** button (picture icon). Shown only when the project's `insp/` has files; tooltip "N files in …/insp — click to view"; click opens the gallery (section 10.1).
7. **Notes** button (page icon) with a count; yellowish when the project has notes (section 6.13).
8. **UI widget** (section 6.12), shown only when the folder has a launcher (directly or through an override).
9. **⟳ revive** (amber), shown only when the tile is dead (6.10).
10. **AFK** button (green). Present but hidden by default (section 10.2).
11. **↻ prompt**, only when the tile was started with a prompt: types the starting prompt in again, unsent; Shift+click submits it. Tooltip shows the first 400 characters.
12. **–** minimize and **×** close, 22px square buttons.

The icons after the name are pushed to the right edge.

Header gestures:
- **Ctrl+click** the title area: jump to the project's UI tab.
- **Shift+click**: open the folder.
- **Alt+click** anywhere on the header: shade the tile.
- **Right-click**: edit the alias.

Below the header, the terminal frame fills the tile. Floating over the terminal's bottom-right corner:
- **Read** button, 26px round, play or stop icon, 55% opacity until hovered (section 6.14);
- **Speed** pill to its left ("1×", "1.25×" …);
- **Big project mark**: the project icon at 55px and 20% opacity, click-through, just above those buttons. Can be turned off in settings.

### 6.5 Minimap

One **chip** per tile, in the same left-to-right order as the tiles, in a strip above the tiles (or below, by setting). It is the only place that shows every session once the strip runs off screen. Hidden when there are no tiles. Scrolls sideways with no visible scrollbar, or wraps onto extra rows (setting; then each chip is 150px).

Each chip (max 150px): the tile number (single digits padded with an invisible leading zero so columns align), the project icon, the name (alias plus the folder name in italic grey after it when they differ), and a status **dot** at the right.

Chip states:
- **active** (the focused tile): green border, dark green fill;
- **minimized**: 45% opacity;
- **dead**: dark red border and fill; dot red with a glow;
- **busy** (header amber): amber 30% fill; dot amber, fading in and out over 1.4 s;
- **done** (header green): green 20% fill;
- idle: dot dark green;
- **pinned** (Always leftmost): a tiny green left-pointing triangle in the bottom-left corner.

Chips are created once per tile and updated in place, so icons do not re-request and flicker.

Chip gestures:
- click: restore if minimized, focus the tile and scroll to it;
- Ctrl+click: jump to the UI tab;
- Shift+click or Ctrl+Shift+click: open the folder;
- **drag** onto another chip: reorder; a green bar on the left or right edge of the target says which side it lands on;
- **right-click**: the chip menu.

**Chip menu** (each item with a small line icon; impossible items are greyed):
- Move to first / Move left / Move right / Move to end. Holding Shift relabels them "… (follow)", and then the view scrolls along with the moved tile.
- Always leftmost / Stop keeping leftmost (stored by folder, so it survives reloads).
- Scroll to (brings the tile to the first column without moving the caret into it).
- Read last response / Stop reading.
- Set alias… / Change alias….
- New alias (section 6.9).
- Copy path; Open directory.
- Open UI or Start UI; Stop UI; Restart UI (shared with the header pill).
- Close tile.

The menu opens at the pointer and is nudged back on screen if it would spill. It closes on outside click, Escape or window blur.

### 6.6 Minimize

- Minimize (–) hides the tile but keeps it in the document, so its terminal stays attached.
- Minimized tiles appear in the **minimized bar**: a strip labelled "MINIMIZED" with one chip each (number, name, ×). Click restores and focuses; × closes; right-click opens the chip menu.
- The URL hash leaves minimized tiles out; the saved layout keeps them.

### 6.7 Closing

- **×** closes the tile in this view only. The session keeps running on the server and can be reopened from the sidebar.
- **Close all** asks for confirmation ("Closes all N tiles in this view. The sessions keep running…") and removes every tile.
- **Stop all Claude** first refreshes the session list, then shows a confirmation that **lists the live sessions** by name with an AFK tag: "This kills N running Claude processes on the server. Anything mid-task stops where it is. Each conversation is kept and can be resumed afterwards from the sidebar." Confirm kills each one.

### 6.8 Header tint: what the session is doing

- **Amber** header while Claude works (busy).
- **Green** once the run has finished, meaning "waiting for you". Only a run that was actually seen busy can turn green; otherwise every restored tile would go green at startup.
- Going quiet alone only clears the amber; green waits for the real finish line.
- **Typing** into the tile clears the green (acknowledges it), but never clears amber.
- **Dead** tiles show a dark red header and their state tint is cleared.
- Tints fade over 0.5 s.

### 6.9 Aliases and alias folders

**Tile alias.**
- Set from the header right-click, the chip menu, or double-clicking the heading inside the terminal.
- A small dialog: title "Tile alias", the path below in grey, one input (bold green), buttons Clear, Cancel, Save. Enter saves, Escape cancels, saving empty clears.
- Stored in browser storage keyed by sid; a tile without a sid yet is keyed by folder, and the alias moves to the sid key when the sid arrives.
- The alias is used wherever the tile is named: header, chips, minimized bar, sidebar, page title, URL hash, memory and sessions overlays. Sidebar filtering matches it too.

**New alias** (chip menu): a second, parallel Claude session on the same project.
1. The page sends the project folder and the folders of every open tile to the host.
2. If the tile is itself in an alias folder, the real project is used instead (an alias of an alias is an alias of the project).
3. The host picks the first of `alias`, `alias2` … `alias99` inside the project that no open tile and no live session is using, reusing an existing folder before making a new one. All busy: error "alias … alias99 are all open".
4. It creates the folder and, if missing, writes:
   - `startup-ui.override.md` with a short explanation and `PARENT: <project, or the folder whose launcher the project itself borrows>`, so the new tile gets the project's lamp and controls;
   - a `CLAUDE.md` saying this is a scratch folder for a second parallel session, the code lives in the parent folder, edit files under `..`, and re-read files before editing because another session may be working at the same time.
5. It adds `/alias*/` to the project's git exclude file (not `.gitignore`) if the project is a git repository and the line is missing.
6. The page launches a tile in the alias folder, names it "~N <project>" (the original counts as 1, so `alias` is ~2), places it right after the source tile and after any aliases of the same project already beside it, and focuses it.

### 6.10 Tile health and revive

The terminal view reports its state. Anything other than "connected" marks the tile **dead**: red header, revive button shown, minimap chip red, busy cleared.

Revive tooltips by state:
- exited: "claude exited (code) — Click to resume this conversation";
- replaced: "Another tab or tile took over this session — Click to attach this view back to it";
- disconnected: "This view is not attached to a session — Click to bring it back";
- reconnecting: "Lost the connection — It retries on its own; click to revive it now".

**Revive** picks the cheapest thing that works, and only changes the frame's URL (never moves the tile):
- no sid yet: reload the frame;
- the server lists the sid as live: re-attach;
- archived, or unknown to the server: reload with `resume=1` (the server restarts it under the same sid; if it has forgotten the sid entirely, a fresh Claude starts in the same folder).

After any revive or resume, refresh the session list 1.5 s later.

### 6.11 Lazy tiles, suspend and the idle timer

**Lazy tile** (placeholder): keeps its place in the strip but has no frame loaded. Its cover is centred grey text: a bold label ("Not connected" or "Suspended"), "click to connect", and the path. A lazy tile connects only when asked for by name: a click on its cover, a focus from anywhere (minimap, search, `/goto`, notes), or being the tile that had focus before a reload. **Scrolling past never connects it.**

**Suspend** (one tile or "Suspend all"):
1. Tell the host to **park** the session (so it waits indefinitely, not one hour).
2. Point the frame at a blank page, show the "Suspended" cover, clear busy and tint, mark it connected (not dead).
3. When woken, reattach to the live session, or resume it if the server lost it meanwhile.
4. Dropping a frame can steal the caret from the tile you were typing in. Note which tile had the caret and give it back after the blank page loads, and again at 0 and 250 ms, but only if the caret is "loose" (on the page body or a placeholder), never if it has since landed somewhere deliberate.

"Suspend all" asks first ("Drops the terminal view of N connected tiles. Each session keeps running on the server and reconnects when you click its tile").

**Idle timer** (setting "Suspend idle tiles after N minutes", default 30, 0 = never): every 30 s, suspend each connected, non-minimized tile that is not busy, not focused, and whose last activity (focus, typing, busy report) is older than the limit. The caret's tile is held across the whole sweep.

### 6.12 The UI widget (startup-ui pill)

Shown in the header of tiles whose folder has a launcher (directly or through an override, section 7.1).

Parts:
- **Pill**: lamp plus label. Label is `:port`, or "UI" when there is no port, or "starting… / stopping… / restarting…" during an action.
  - Lamp red with a glow when down, green when up (pill text and border turn green), amber pulsing (1 s) during an action.
  - Tooltip: "UI is up on <url>. Click to jump to its tab (opens one if none)", or "UI is down on port N. Click to start it", or "startup-ui.sh is here, but startup-ui.notes.md has no PORT line".
  - Click: up → find and raise its tab, or open the URL if no tab has it; down → start.
- **Play**, **Stop**, **Restart** small icon buttons. The one that would do nothing is dimmed to 30%, not hidden, so nothing moves under the pointer.
- **Jump** (⧉) button: present but hidden; Ctrl+click on the chip, header or terminal does the same.
- **Screenshot** (camera) button (section 7.7). Turns green or red for 1.2 s after, and pulses while working.

**Status polling:** every 6 s for every tile while the page is visible, and when the page becomes visible again. Repaint only when the status changed. Always push the URL down to the terminal view (a reloaded view needs it again).

**Actions** (start, stop, restart):
- Not allowed without a port (alert "No PORT line in startup-ui.notes.md for <dir>").
- Start while up: just open the URL. Stop while down: nothing.
- Otherwise call the host, then poll the status every 1.5 s until it reaches the wanted state: stop waits up to 30 s for down; restart of an up UI waits up to 25 s for down and then up to 120 s for up; start waits up to 120 s for up. A timeout is not an error.
- A failure shows an alert "startup-ui.sh <action> failed: <reason>".

**Jump to the UI tab** (Ctrl+click, Alt+E, chip menu):
- No port and no TAB line: warning toast "No UI port for X — add a PORT line to its startup-ui.notes.md".
- Down: open the starting page (7.6) in a new tab, inside the click, and toast "X was down — starting it, tab loads when :port answers".
- Up: ask the host to focus the tab (by the override's TAB text if there is one, else by port). Success: toast "jumped to the :port tab". "No such tab" or "helper cannot see the browser": open the URL in a new tab instead (toast says so; if the popup is blocked, say "open <url> yourself"). Anything else: red flash and a warning.

### 6.13 Project notes

Ideas for future prompts, one list per project folder, kept by the host so they are the same in every tab and outlive every session.

- The header **notes button** shows the count (fetched for all projects in one call; refreshed on load and when the page becomes visible).
- **Panel:** 420px, dark, rounded. Opens **beside the tile's column**, top-aligned with it and no taller: to the right if there is room, otherwise to the left. A second click on the button moves it to the other side; a third closes it. For a minimized tile it hangs under the button instead.
  - Head: "Notes" and the folder path, truncated from the left.
  - An input: "an idea for a future prompt — Enter adds it".
  - The numbered list, newest first, zebra rows. Each row: number, text (wraps, keeps line breaks), ✓ (mark used: it stays, struck through and grey; ↺ undoes) and × (delete).
  - Foot hint: "Click a note to type it into this project's Claude · Shift-click sends it · double-click the text to edit".
- **Click a note:** close the panel and type the text into that project's tile, unsent. If there is no tile, launch one with the note as its prompt (toast "New session in X — the note is its prompt"). If the tile is minimized or lazy, restore or connect it first and type once it loads.
- **Shift+click:** same, but submit.
- **Double-click:** inline edit in a textarea. Enter saves, Shift+Enter new line, Escape cancels, blur saves.
- Every change answers with the whole list, and the panel repaints from it.
- The panel closes on outside click, Escape, window resize or strip scroll.
- Limits: 4000 characters per note, 500 notes per folder.

### 6.14 Read aloud

One reader for the whole page.
- **Read** on a tile asks its terminal view for the last answer (5.8). Pressing it again, or on another tile, stops the current one.
- The text is split into sentences (after `. ! ? …` optionally followed by a closing quote or bracket). Each sentence is one audio clip from the host's speech proxy; the next clip preloads while the current one plays.
- Clips render at 1× and are sped up in the browser with pitch preserved, so one cached clip serves every speed. Speed presets: 0.8, 1, 1.25, 1.5, 1.75, 2, 2.5. Click the speed pill to step to the next preset; the wheel over it (or over the read button) nudges by 0.1, clamped 0.5–3. Remembered per browser and shared by all tiles.
- Button states: playing (amber), loading (pulsing), idle.
- Errors: if a clip fails, ask the host whether the speech service is up and alert either "The speech server refused this text" or "No speech server on <url>. Start it with: <hint>". If autoplay is blocked: "Click the page once to allow sound, then press ▶ again."
- Nothing to read: the button's tooltip says "No finished response to read yet" for 2 s.

### 6.15 Shade

Alt+click a tile (header or terminal) lays a 96% opaque lid over the terminal (below the header) with faint text "shaded · click to reveal". Any click on it lifts it. Purely visual; the session carries on.

### 6.16 Sessions sidebar

Head: "SERVER SESSIONS" with " · N stale", and a **sort** select:
- Recently touched (default): by last open or keystroke;
- Recent response: by last output;
- A → Z;
- Launch order: the server's own order (live in spawn order, then stale newest-ended first).

Live sessions always sit above stale ones. The sort is remembered.

**Filter** box (magnifier icon, underline-only): every word must appear in the alias, folder name or path. Escape clears and blurs.

**Rows**, 12px, zebra-free with bottom borders, left border green when the session is open as a tile in this page:
- status dot: green "a view is attached", grey "running, no view", hollow grey for stale;
- project icon; folder button;
- name (alias or folder name) with an "AFK" badge for AFK sessions;
- stale rows: dimmer, with a green **⟳ resume** button;
- on hover, for projects that have a launcher: **▶** (start, or open if up) and **■** (stop), overlaid at the right so no width is reserved; the no-op one dimmed. The UI status is fetched only on hover (cached 8 s);
- **×** on hover: kill (live; confirm "Kill session in <dir>? The Claude process will be terminated.") or forget (stale; removes the row only; the conversation itself stays in Claude's own history).

Row tooltip: the path; for stale rows "Ended 4m ago (reason)"; the last ~400 characters of output as a preview; and the click hints.

Row clicks:
- click: open as a tile (focus an existing one; resume a stale one) and focus it;
- Ctrl+click: jump to the project's UI tab, with a small toast at the pointer ("jumping to UI tab…" then the result);
- Shift+click: open the folder (pointer toast shows the name).

The list polls every 3 s while the page is visible and is only rebuilt when something visible changed (sid, live, attached, name, mode, end time, reason, open-as-tile), so hover and scroll survive.

### 6.17 Apps panel

Every project under the projects root (and the mini root), newest Claude activity first (section 8.15).

- Head: a ◂ button that hides the panel, "APPS · LAST USED", and "used/total".
- Filter box: every word must appear in name, category, path, or "mini".
- Day headings in green small caps: "Today", "Yesterday", "Mon, Mar 3 · 5d ago", and grey "Never used" last.
- Rows (numbered, zebra): number, icon, name, category in small grey italic after it, and the time of day of last use. Mini apps have an amber left stripe and an amber serif italic "M" before the name. Never-used names are grey.
- Click: go to the folder's tile (6.19).
- Refreshed every 5 minutes, and on window focus if older than a minute. Scroll position remembered across reloads (only when unfiltered).
- If the endpoint is missing (old server): "Restart the tile server to load this list."

### 6.18 Row hover bar and row menu

Both apply to apps-panel and sessions-sidebar rows; each can be turned off in settings.

- **Hover bar:** after resting 350 ms on a row (60 ms when moving between rows), a small floating bar appears just right of the row with **Code** (open in VS Code), **App** (jump to its UI tab, starting it if down; dimmed if it has no UI) and **Copy dir**. It hides 250 ms after the pointer leaves, and on any scroll.
- **Right-click menu** (same style as the chip menu): Go to its Claude tile; New Claude tile here; Open in VS Code; Jump to the app; Copy dir; Open folder.

### 6.19 Going to a folder's tile

Used by the apps panel, the row menus, `/goto` and embedded panels:
- **new** requested: launch a fresh tile there and focus it.
- An open tile for that folder: restore, connect, focus, scroll to it, and flash a 2px green outline for 0.8 s.
- Otherwise a server session for that folder (live preferred, else the newest stale): open it as a tile (resuming if stale).
- Otherwise launch a fresh Claude there.

### 6.20 Layout memory and restore

**Saved per tab** (session storage, so a second tab opens empty): a list of `{sid, cwd, mode, minimized, launchPrompt}` in visual order, plus the scroll position, the focused tile's sid or folder, and a per-folder session id cache used by the terminal views.

**On load:**
1. Consume a `#goto=` hash (section 4.3).
2. With a saved layout: fetch the server's sessions, then relaunch the tiles oldest-first.
   - A saved sid the server no longer knows is **dropped**, not silently reopened as a new conversation.
   - An archived sid comes back with `resume=1`.
   - Unless "reconnect all" is on, every tile comes back **lazy**, except the one that had focus, which reconnects.
   - Minimized tiles come back minimized.
   - Restore the scroll position twice (next frame, then after 250 ms when widths have settled), then focus the focused tile in place.
3. With no saved layout but a hash of names: resolve each name against the server sessions (live preferred) and then the directory history; launch matches lazily; log misses.
4. Finally, run the pending goto after 300 ms.

### 6.21 Directory history and Recent

- History: up to 30 folders, most recent first, stored per browser, trailing slashes trimmed, de-duplicated. A folder is recorded whenever a tile reports its real folder.
- **History dropdown** (under the dir box, 520px wide, scrolls at 360px): rows "**name** — path" (name green; path truncated from the left) with an × to remove. Click fills the dir box and moves to the prompt box. Typing filters it. Escape or outside click closes.
- **Tab completion** in the dir box: if the text does not start with `/` or `~` and is a fragment, Tab with one matching history entry completes it and moves to the prompt; with several, it shows them and changes nothing; with none, Tab moves focus normally. Enter with exactly one match completes and then launches (a fragment is not a path, and would otherwise fall back to the home folder).
- **Recent** (header link): a panel at the right listing the 20 newest history entries, numbered, with icon, name, path and "open" if a tile already has it. Click launches a new session there; Shift+click opens the folder.

### 6.22 New project dialog

Opened by the header +. A 900px dialog: "New project", hint "Esc to close · Ctrl-Enter to create".

Left column (form):
- "What do you want to build?": a textarea for the prompt.
- "Project name — optional, what the tile and sidebar call it": becomes the tile alias.
- "Folder name — optional": prefilled live from the project name (made into one safe path segment: letters, digits, dot, underscore, space and hyphen kept, spaces to hyphens, no leading dots or hyphens, at most 60 characters), or, without a name, from the prompt as a **slug** (lowercase words, drop stop words such as articles, pronouns and filler like "make, build, app, tool, simple", keep the first four, join with hyphens, at most 40 characters, "project" if nothing is left). Typing in it stops the auto-fill.
- The parent path as a **breadcrumb** (`<projects-root> / Group /`), each segment clickable to go back up.
- "Already in here": pills for each sub-folder of the current parent; click steps into it. A pill matching the folder name being typed turns red (the server would otherwise quietly create `name-2`).
- A hint: "Creates <projects-root>/…/name, then opens a Claude tile in it with this prompt already sent."

Right column (290px): "All folders in <projects-root>", a filter, and a two-level tree: the root, each top-level folder (bold, collapsible, with a sub-folder count) and its sub-folders. Click a row to choose it as the parent; the current one is highlighted with a green left bar; a name collision is red.

Create (button, Ctrl+Enter, or Enter in the name fields):
1. Post prompt, name and parent to the host. The host creates a new folder (never reuses one: `name`, then `name-2` … `name-99`).
2. Close the dialog, toast "Created <dir>".
3. Launch a tile there with the prompt and `preDown` (to accept the "trust this folder?" dialog), set the alias if given, focus it.

### 6.23 Session search

Ctrl+Shift+F, the `fdfd` chord, or a request from a terminal opens a 560px search box near the top: "Search server sessions…". It filters the server's sessions by folder name, path or mode. Rows look like sidebar rows (stale ones with ⟳). Up and Down move the selection (wrapping), the pointer moves it too, Enter or click opens the session as a tile and focuses it, Escape or outside click closes. Footer hint: "↑↓ select · Enter open · Esc close".

### 6.24 Side panels

The **Daily**, **Projects** and **CR** links open their page as a panel sliding in from the right (0.18 s) over the tiles, in an iframe with `?embed=1`. Widths: Daily 640px; Projects up to 1100px or 80% of the window; CR up to 980px or 80%. The link turns green while its panel is open. Clicking the link again, Escape, or a click outside closes it. Ctrl, Shift or middle click opens the full page instead.

Embedded pages send `panel-close` (close) or `panel-goto {dir, new}` (close and go to that folder's tile) to the tiles page.

The **Daily** link shows "up/total" (for example "5/7"), with a red border when any daily app is down; the tooltip names the down ones. Polled every 20 s (60 s while hidden).

### 6.25 Overlays

All overlays: dark translucent backdrop, a dark box near the top of the screen, a title with a grey "Esc or click outside to close", closed by Escape or a click on the backdrop.

- **Memory** (720px), refreshed every 3 s while open:
  - Machine: "X GB used of Y GB" and a thin bar (red above 85%).
  - This host: its own memory and pid.
  - Claude tiles: one row per live session with the memory of its **whole process tree** (Claude plus everything it started), process count and pid; "pty gone" in red if its process is missing. Click a row to close and focus that tile.
  - Other claude processes not launched by this host.
  - Node.js processes and Python processes: count, total, top 40.
  - Figures in MB or GB; amber above 768 MB, red above 2 GB.
- **Sessions** (780px), refreshed every 3 s: every live session numbered, with attached dot, name (alias) and path, "started 2h ago · replied 3m ago", memory, and an **End** button (confirm, then kill and close its tile). Title button **End all N** runs Stop all. Click a name to focus its tile (or open one).
- **Help** (640px): the keyboard and mouse reference, grouped: typed in a terminal; anywhere on the page; what the colours mean; mouse. Rows are key caps on the left, meaning on the right.
- **Confirm** (460px): title, body (which may contain a list), Cancel and a red action button with a specific label ("Stop 3", "Close 5"). Focus starts on the action button. Opening a new confirm settles the old one as cancelled.

### 6.26 Settings (gear overlay)

Stored per browser. Each option is a checkbox or field with a bold label and a grey explanation.

| Option | Default | Effect |
|---|---|---|
| Reconnect to all open tiles on reload | off | Off: only the tile you were working in reconnects; the rest are placeholders until clicked. |
| Show the sync icon in the header | off | Shows the sync button. |
| Show hours since the last sync | off | "3.2h ago" beside it ("just now", "never"). |
| Sync script | a path | A `.sh` file under the home folder. |
| Run it every N minutes | 180 | 0 = only when clicked. |
| Suspend idle tiles after N minutes | 30 | 0 = never (6.11). |
| List the open tiles in the window title | off | Off: the tab title is just "CIB2". On: "CIB2 - a_b - c_d", each name with an underscore inserted before its last letter so title-based tab matching never lands on this tab instead of the project's own UI. |
| Big project icon in each tile's corner | on | 6.4. |
| Square corners | on | Removes rounded corners everywhere except status dots and lamps. |
| Wrap the mini tiles | off | Minimap wraps instead of scrolling. |
| Hover actions on Apps and Sessions rows | on | 6.18. |
| Own right-click menu on Apps and Sessions rows | on | 6.18. |
| Mini tiles at the bottom | off | Minimap below the strip. |

**Sync script:** the host runs the script (only a `.sh` under the home folder), waits for it (10-minute limit), and returns exit code, duration and output (capped at 200 KB). The page shows a bottom toast "script run" or "script failed (exit N)" with **Show log**, which opens the output in a panel for 5 s. The button spins while running; only one run at a time. The last success time is remembered.

### 6.27 Toasts

- **Warning/info toast** at bottom centre, 5 s. Warnings flash dark red and fade to the normal background; info is green-bordered.
- **Pointer toast**: a tiny label beside the pointer for 1.6 s, click-through, used for sidebar Ctrl/Shift clicks.
- **Drop toast** (section 10.1), 12 s, with an Undo button.
- **Sync toast**, 5 s, with Show log.

### 6.28 Page-level keys

- Escape closes, in this order of priority: history and recent panels, notes, memory, sessions, help, settings, confirm, side panel, chip menu.
- Ctrl+Shift+F: session search.
- Alt+E: jump to the UI tab of the focused tile, else the last focused, else the first visible tile.
- Chords `fdfd` and `fnfn` also work on the page, including inside the header text boxes (the first three letters are removed from the box when the chord fires). Not inside rich-text editing areas.
- Ctrl+Z: undo the last file drop while its toast is up.
- Dialog and panel inputs swallow their keys so page shortcuts never fire while typing there.

### 6.29 Count and title

- The count (4.4) counts tiles; "connected" counts tiles that are neither lazy nor dead; "→" counts visible tiles beyond the "across" number; "hidden" counts minimized ones.
- The page title is "CIB2" unless the setting in 6.26 is on.

---

## 7. Project UI integration (the startup-ui convention)

The app does not know how any project starts. It reads the machine's convention and calls each project's own launcher, so the project decides what start, stop and restart mean.

### 7.1 Which launcher and port a folder uses

For a folder:
1. Read `startup-ui.override.md` in the folder, if present. Each key's **first** line wins, case-insensitive. A line may start with spaces, `>`, `*`, `_` or `-`, the key may be wrapped in `**bold**`, and the separator is `:` or `=`. Keys:
   - `PARENT`: a path (a leading `~` means home) to the project whose launcher and port to use;
   - `TAB`: a title or URL fragment used to find the browser tab, instead of the port;
   - `PORT`: a port (1–65535) that beats the parent's notes;
   - `URL`: a URL that beats the derived one.
2. The **script folder** is the folder itself if it contains `startup-ui.sh`, otherwise the override's parent if that contains one, otherwise none ("no UI").
3. The **port** is the override's PORT if set, else the first `PORT: <n>` line (same leniency as above, 2–5 digits) of the script folder's `startup-ui.notes.md`, else the first `localhost:<n>` in that file.
4. The **scheme** is https if the notes file spells out an `https://localhost:<port>` or `https://127.0.0.1:<port>` URL for that port, else http. (Some local apps must serve https for camera access.)
5. The **URL** is the override's URL, else `<scheme>://localhost:<port>/`.

### 7.2 Is it up

A TCP connect to the port, **not** an HTTP request: a dev server answering 401, 307 or 500 is still up, and probing a real route could trigger something. Try 127.0.0.1 first, then ::1 (a server bound to "localhost" may listen only on IPv6). 600 ms timeout each.

### 7.3 Status

`GET /ui-status?dir=` → `{hasScript, port, up, url, tab, scriptDir}`, or `{hasScript:false}` when the folder does not exist or has no launcher.

### 7.4 Running an action

`POST /ui-run?dir=&action=start|stop|restart` runs the script folder's `startup-ui.sh` with no flag (start; idempotent), `--stop`, or `-f` (forced restart).

Must:
- Run it **detached**, with output appended to a per-project log file in the temp folder (named after the script folder), working directory = the script folder.
- Set `NO_OPEN=1` (the caller is already in a browser and opens the URL itself).
- **Remove `PORT` from the child's environment.** The host was started with its own `PORT`; a child script that inherits it would probe the host's port, see something listening, and report "already up" without starting anything.
- Start it **outside the host's own process group or service scope** (on Linux, in its own transient scope via `systemd-run --user --scope`), so restarting the host does not kill every project it started. If that tool is missing or refuses (fails within 1.5 s), fall back to a plain detached child. A later non-zero exit is the project's own failure and must not trigger a second start.
- Fire and forget. Return `{ok, action, log}` at once; the caller polls the status.
- Track starts in progress (by script folder) for 3 minutes or until the port answers, so the daily page can show "starting" and the keep-running loop does not pile a second start on a slow one.
- Tell the daily list about the action (8.14: stop parks a daily app, start or restart unparks it).

Errors: 400 unknown action; 404 "no startup-ui.sh in <dir>".

### 7.5 Jumping to a browser tab

`POST /focus-tab?q=<text>` or `?port=<n>` asks the **tab-focus helper** (an optional local service with a browser extension, outside this app) to raise the tab whose title or URL contains the text, or whose URL port is exactly the port. The host reads the helper's shared secret from a file in the user's config folder and sends it as a header; the secret must never reach the browser (this is also why the page cannot call the helper directly).

Responses pass straight through: 200 with `{matched: {title, url, browser}, matchCount}`, 404 no tab, 503 no browser connected. The helper being unreachable gives 502; a missing secret file gives 503.

### 7.6 The "starting" page

`/ui-wait.html?dir=` is a small centred page (pulsing amber lamp, "Starting…", the folder in green, a grey note). It exists so a tab can be opened **inside** a click or keypress (avoiding the popup blocker) while the slow start happens in that tab.

Flow:
1. Ask the status. No launcher: fail "No startup-ui.sh in this folder." No port: "No PORT line in startup-ui.notes.md." Already up: redirect to the URL.
2. Otherwise start it; show the log path.
3. Poll every 1.5 s, showing the seconds elapsed; redirect as soon as it is up.
4. After 3 minutes: red lamp, "Still not answering on :port after 3 minutes", and "check that log".

### 7.7 Screenshot of a project's UI

`POST /screenshot?dir=` (X11 only; needs a display in the host's environment):
1. Resolve the port and TAB (7.1). Neither: 404.
2. Ask the tab-focus helper to raise the tab. No tab or no browser: stop with that error (capturing whatever is in front would just be a picture of this page).
3. Wait 0.9 s for it to paint.
4. Capture the active window to `<project>/screenshot-YYYY-MM-DD_HH-MM-SS.png`.
5. Raise the tiles page's tab again, whatever happened.
6. Return `{ok, file, size, window}`; the page toasts "Saved <file>".

### 7.8 Jumping to this app (`/goto`)

Other apps, a launcher, or the app's own pages ask for a project's tile:
- `GET` or `POST /goto?dir=<abs path>` or `?name=<project>`; `&new=1` forces a fresh tile; `&noopen=1` for callers that are themselves a browser tab. Parameters may also come in a JSON body. Cross-origin allowed (any origin, with a preflight answer).
- **Name resolution:** trailing slashes dropped; case-insensitive; match the folder name (or the path relative to the projects root) of a live session, then of an archived one (newest first), then `<projects root>/<name>` (accepts "parent/child"), then a top-level folder of that name, then any second-level folder of that name. No match: 404.
- Not a folder: 404.
- If any tiles page is listening on the events socket (`/ui-events`), send each `{type:"goto", dir, new}`, then ask the tab-focus helper to raise the tiles page (match "scroll-tiles" in the URL first, then this app's port as a fallback). Answer `{ok, dir, resolvedVia, new, via:"ws", focused}`.
- No page listening and `noopen`: answer `{via:"none", url}` where url is the tiles page with `#goto=…`; the caller navigates itself there.
- No page listening otherwise: open that URL in the desktop browser and answer `{via:"open", url}`.

The tiles page keeps the events socket open and reconnects 3 s after it closes.

---

## 8. Sessions on the server

### 8.1 Session record

In memory, per live session:
- `sid: string`
- `cwd: string`: resolved working directory
- `requested: string`, `fellBack: bool`: what was asked for, and whether it fell back to the default folder
- `dirName: string`: folder basename
- `mode: "" | "afk"`, `iters: int` (default 5)
- `startedAt`, `touchedAt` (last open or keystroke), `respondedAt` (last output): epoch ms
- `claudeSessionId: string | null`: the conversation's transcript id
- `parked: bool`
- `tail`: the last 4 KB of output with escape codes stripped (for previews and logs)
- `replay`: the last 128 KB of raw output (to repaint a re-attached view)
- the attached WebSocket (at most one) and a grace timer

### 8.2 Resolving the directory

Empty → the default folder (the `CLAUDE_DIR` environment variable, else home). A leading `~` means home. A relative path resolves against the default folder. If the result is not an existing directory, use the default folder and mark `fellBack` (the view shows a red warning).

### 8.3 Spawning

On a WebSocket connection to the root path:
1. Register message handlers **before** any waiting, and queue input and resize messages that arrive while the process is being spawned.
2. If the sid is live: re-attach (8.5).
3. If a spawn for that sid is already in flight, wait for it (two views must not spawn twice).
4. Otherwise spawn:
   - **Revive** when `resume=1` and the sid is in the archive: same sid, same folder, same mode and iterations.
   - **Command:** AFK mode runs the AFK script with the iterations and folder; otherwise `claude` with "skip permissions" (the original runs every session with permission prompts bypassed). When reviving: `--resume <conversation id>` if one was captured, else `--continue` only if the folder has any Claude transcript at all, else a fresh session. (Without that last rule, a folder Claude never ran in fails "no conversation found", gets archived again, and becomes a tile that can never start.)
   - **Environment:** the host's environment with `TERM=xterm-256color`, minus `PORT` and `CLAUDE_DIR` (they belong to the host, not the project), and minus every variable that marks a parent Claude session (child-session markers, session id, messaging socket and token, entry point, effort). A Claude that inherits those treats itself as nested and writes no transcript, which breaks resume.
   - Size 120×30 until the view sends its own.
   - Snapshot the folder's transcript list first (8.6).
   - Add it to the live map, **remove the sid from the archive, and save the archive immediately**, so even a hard kill seconds later leaves a resumable row.
   - Push its metadata to the holder (8.8).
5. Spawn failure: send a red "[could not start the session: …]" line and close.

### 8.4 Wiring output

For each chunk of output: update `respondedAt`, append to the tail and replay buffers (trimming the oldest), and forward `{type:"out"}` to the attached view if any.

On exit: log the exit code and the tail, send `{type:"exit", code}` and close the view, clear the grace timer, remove from the live map, and archive it with reason "exit N" (unless the host is shutting down).

### 8.5 Attaching and detaching views

- **Attach:** clear the grace timer, clear `parked`, close any previously attached view with code **4000 "replaced"**, set `touchedAt`. Send `title`, `cwd`, `session {sid, resumed}`, and, when re-attaching, the whole replay buffer as one `out` message. Then apply queued messages.
- **Input** sets `touchedAt` and writes to the process. **Resize** resizes it. A write to a process that already exited is caught and logged, never fatal.
- **Detach** (socket closed): if parked, keep the process with no timer. Otherwise start a **one-hour grace timer** that kills it. (Five minutes was too short for the ways a browser drops a socket without the user leaving: a frozen background tab, a discarded tab, a laptop suspend.)
- **Heartbeat:** ping every client every 30 s; terminate one that did not answer the previous ping.
- The HTTP server's request and header timeouts must be **disabled**: some runtimes apply them to upgraded connections and silently cut healthy terminal sockets after five minutes.

### 8.6 Capturing the conversation id

Claude Code writes each conversation to a transcript file in a per-folder directory under the user's Claude config (`<claude-config-dir>/projects/<folder path with every non-alphanumeric character replaced by "-">/<uuid>.jsonl`). After spawning, check once a second for up to 60 s for a transcript file that was not there before the spawn; the newest new one is this session's conversation id. This lets a later resume target exactly this conversation instead of "whatever ran last in this folder".

### 8.7 Archive of ended sessions

- Archive entry: `{sid, cwd, dirName, mode, iters, startedAt, endedAt, touchedAt, respondedAt, reason, claudeSessionId, preview}` where preview is the last 400 characters of the tail with whitespace collapsed.
- Kept for **14 days**, at most **60** entries, newest first.
- Saved to `.sessions.json` in the app root: debounced 500 ms after changes, plus a full snapshot every 30 s.
- The snapshot also contains **every live session** (reason "server stopped", endedAt = now), so a hard kill or machine crash still leaves resumable rows. Real archive entries win over snapshot rows.
- Loaded at startup, after the previous instance has finished writing it (8.11).

### 8.8 The pty holder

Owns the processes; the host owns all the logic.

Protocol: newline-delimited JSON over a Unix socket in the app root (owner-only).

| From host | Reply |
|---|---|
| `{id, op:"list"}` | `{id, ok, sessions:[{sid, pid, meta, startedAt, lastDataAt, replay}], exited:[{sid, code, signal, meta, replay}]}` |
| `{id, op:"spawn", sid, cmd, args, opts, meta}` | `{id, ok, pid}` or `{id, ok:false, error}` (duplicate sid is an error) |
| `{op:"write", sid, data}`, `{op:"resize", sid, cols, rows}`, `{op:"kill", sid, signal?}`, `{op:"meta", sid, meta}` | none |
| `{id, op:"ping"}` | `{id, ok, pid, ptys}` |

Events from the holder: `{ev:"data", sid, data}`, `{ev:"exit", sid, code, signal}`, `{ev:"replaced"}`.

Rules:
- The connection that last sent `list` is **the host**; output goes to it only. A newer host replaces the old one, which is first told `replaced` so it does not mistake the hang-up for every process dying.
- Each process keeps its own 128 KB replay buffer and last-data time.
- Exits that happen while no host is connected are kept (with the last 8 KB of output) and handed over on the next `list`.
- `meta` is opaque to the holder: the host stores what it needs to rebuild a session (cwd, requested, fellBack, dirName, mode, iters, times, conversation id, parked). The host pushes it after every change.
- Single instance: if something already answers on the socket, exit.
- On SIGTERM: kill every process, remove the socket, exit. SIGHUP is ignored.
- Errors on one process (writing to a dead one) are caught and never take the holder down.

The host side gives the session code a proxy per process with the normal pty shape. Output or an exit that arrives before handlers are attached is queued. If the holder connection is lost (and the host was not replaced), every proxy reports exit with signal "ptyd-lost". Connecting: try the socket; if nothing answers, launch the holder and retry every 150 ms for up to 10 s; then always send `list` first.

### 8.9 Adopting sessions after a host restart

At startup the host asks the holder for everything:
- each **exited-meanwhile** entry is archived with reason "exit N (while the server was down)";
- each **live** process becomes a session again from its metadata (replay and tail rebuilt from the holder's replay buffer, `respondedAt` = the later of the stored value and the holder's last-data time), is wired (8.4), and is detached with no view, which starts the grace timer unless it was parked.

### 8.10 Kill, park, forget

- `POST /sessions/:sid/kill`: kill the process; the exit path does the rest. 404 if not live.
- `POST /sessions/:sid/park`: mark parked, clear any grace timer, push metadata. 404 if not live.
- `POST /sessions/:sid/forget`: remove an archived entry. 409 if still running; 404 if unknown.

### 8.11 Single instance and shutdown

- The host writes its pid to a pidfile named after its own file (so renames keep working) **only after it has the port**.
- On start, if the pidfile names a running process **that is provably this server** (its command line contains this file's path, or its working directory is the app folder and its command line names this file), send SIGTERM, wait up to 5 s, then SIGKILL. Never touch anything else.
- Name the server file so it does not contain the substring "server.js": other projects' cleanup commands match that pattern across the whole machine.
- If the port is still busy, retry every 500 ms. WebSocket server errors are logged, never fatal.
- On SIGTERM or SIGINT: leave every process running in the holder, push metadata, flush the archive, remove the pidfile if it is ours, close, and exit within 1.5 s.
- A debug signal (SIGUSR1) destroys every client socket to simulate abnormal disconnects.

### 8.12 Memory

`GET /memory` runs one process listing and returns:
- `host {pid, rssKb}`, `system {totalKb, freeKb}`;
- `tiles`: per live session `{sid, dirName, cwd, mode, pid, alive, procs, rssKb}` where the figures cover the process **and all its descendants**, sorted by memory;
- `otherClaude`: `claude` processes not in any session tree;
- `node` and `python`: `{count, rssKb, procs (top 40)}`, classified by the process name or the executable in its first argument (some runtimes rename their main thread).

### 8.13 Speech proxy

- `GET /api/tts-status` → `{up, url, start}` where `start` is a hint for how to start the speech service.
- `GET /api/speak?text=&voice=` → audio. Text trimmed to 800 characters. Calls the local speech service (default 127.0.0.1:4006, `/api/tts` with mp3 at speed 1), 30 s timeout. Errors: 400 missing text; 503 service down (code `tts-down`, with the start hint) or timeout (`timeout`); 502 refused (`tts-failed`). Success is cached by the browser for a day.

### 8.14 Daily apps and keep-running

- The list lives in `.cib-daily.json`: `{apps: [dir], keepRunning: bool, parked: [dir]}`.
- Status of each: everything from 7.3 plus `name`, `exists`, `starting` (a start is in flight and under 3 minutes old), `parked`.
- **Keep running:** every 45 s (and 5 s after start, and right after it is switched on), if on, start every daily app that has a launcher and is not up, not starting and not parked. One sweep at a time. Runs on the host, so it works with no page open.
- **Parking:** stopping a daily app (from anywhere) parks it; starting or restarting unparks it. So keep-running never fights a deliberate stop.
- **Start all** starts every app that is down and not starting, **including parked ones** (a deliberate click), and returns `{started, failed}`.

### 8.15 The apps list ("last used")

- Walk the projects root and the optional mini root. Skip hidden folders, `node_modules`, `trash` and `.git`.
- A **top-level** folder is one app if it looks like an app (has a known launcher script, a start or dev script in `package.json`, or any of `package.json`, `.git`, `CLAUDE.md`, `pyproject.toml`, `requirements.txt`, `index.html`) or has no sub-folders. Otherwise it is a **category** and each sub-folder is an app.
- Below the top level, a pure grouping folder (only folders inside, at least one of which looks like an app) is a sub-category, walked up to depth 4; categories are joined with "/".
- Mini-root apps are tagged `mini`.
- **Last used:** for each Claude transcript directory, find the app whose encoded path equals it or is a prefix followed by "-" (longest encoded path first, so a transcript lands on the deepest app). Count its transcript files and take the newest modification time.
- Sort newest first, then by name.
- `GET /api/last-used` → `{at, root, roots, apps:[{dir, name, category, mini, lastUsed, sessions}]}`.

### 8.16 Project icons

`GET /project-icon?dir=` returns the project's own icon:
1. Try a fixed list of common places in order (public, app-router, src, src/assets, static, assets and root `favicon`, `icon`, `apple-touch-icon` and `logo` files in svg, ico and png).
2. Otherwise walk up to 3 levels (skipping dependency, build, cache and upload folders) for files named favicon, icon, logo or apple-touch-icon (with optional size suffixes). Pick the shallowest, then favicon over icon over touch icon over logo, then svg over png over ico over webp over jpg.
3. Non-empty files up to 512 KB only.

The answer, including "none", is cached in memory for 5 minutes (at most 200 folders, oldest evicted) and sent with a 5-minute browser cache and an ETag (size plus mtime). Missing → 404, also cached. The pages additionally remember per folder whether an icon exists, so lists that rebuild do not re-request or twitch.

### 8.17 Small helpers

- `POST /open-code?dir=`: open the folder in VS Code (detached).
- `POST /open-dir?dir=`: open the folder in the file manager.
- `GET /dirs?dir=<relative to projects root>` → `{dir, rel, root, subs}`: sub-folder names, hidden and skip-list folders excluded. Any path outside the projects root is refused (resolved first, then checked).
- `POST /new-project {prompt?, name?, parent?}` → `{ok, dir, name}` (6.22).
- `POST /run-script?path=` (6.26). Only a `.sh` under home.
- Notes: `GET /notes` (no dir) → `{counts: {dir: n}}`; `GET /notes?dir=` → `{dir, notes}`; `POST /notes?dir= {text}`; `PUT /notes?dir= {id, text?, doneAt?}`; `DELETE /notes?dir=&id=`. Every write returns `{ok, dir, note|removed, notes}`. The folder must exist. Notes are keyed by the resolved folder, not by session, so they outlive every conversation and work for any folder.

---

## 9. Companion pages

All companion pages share one look: a sticky header (logo, a green uppercase title, a grey summary, controls, and outlined page links pushed right), dark background, monospace type.

### 9.1 Daily apps (`/daily`)

Header: title "DAILY APPS", summary "5 / 7 running" (amber when any is down), a **list / chips** view toggle (remembered; list is default), **Start all** (disabled when nothing can start), **Keep running: on/off** (tooltip explains the 45 s loop and parking), links Projects and ← tiles, and a ✕ when embedded.

Body:
- One entry per daily app, in list order. Each shows: number, lamp, icon, name, `:port` (or "no port"), and a state word: **up**, **starting**, **stopped** (parked), **down**, **no script**, **missing**.
- Colours: up green; down dark red; starting amber with a pulsing lamp; parked grey with a **dashed** border.
- Chips view: a wrapping row of chips like the minimap chips. List view: one row each.
- **Click or right-click** an entry opens its menu (head: "name · :port · state"):
  - Go to the app (raise its tab; if down, open the starting page; on success toast which tab was raised and, if several tabs match the port, say so);
  - Open the UI (no tab hunting: open the URL, or the starting page if down);
  - Start, Restart, Stop (danger), each greyed when pointless;
  - Its Claude tile (embedded: ask the tiles page; otherwise `/goto` with `noopen`, and if nothing was listening, turn this tab into the tiles page);
  - Open folder;
  - Remove from daily (danger).
- **Drag** to reorder (before/after marker by vertical half in list view, horizontal half in chips view). Saved at once.
- An **add** row: an input with suggestions (every scanned project, those with a port first, labelled "name :port") and an Add button. Enter adds.
- Hint text under the list explains the menu and dragging.
- Polls every 3 s (15 s while hidden). Entries are kept and updated, not rebuilt, so hover and drag survive.
- Page title (not embedded): "5/7 Daily apps — CIB2".

### 9.2 Last used (`/last-used`)

Header: "LAST USED", summary "N apps · U used · M never", a filter box, links.

Body: day headings ("Today", "Yesterday — Mon, Mar 3", "Mon, Mar 3 — 5 days ago", with the year when not this year; "Never used" last) each followed by a numbered list: number, icon, name (with a "mini" tag and the category in grey), "N sessions", and the time of day. Click goes to the tile (`/goto` with `noopen`, as above). A footer hint explains that "used" means the newest Claude Code session in that folder or any folder under it, wherever it was started, and that renamed folders lose their older history.

### 9.3 Projects (`/project-info`)

A **hand-written directory** of projects. Prose, blurbs and screenshots are authored in the page itself; facts are refreshed from disk.

**Card** (one per top-level project folder): header with icon, name (a "you are here" tag on this app), a type **tag** (app, container, spec, assets, mini), and a `:port` link pill; a screenshot (from `public/shots/`); a blurb; technology chips; for container folders a nested list of sub-projects (icon, bold name, mini port link, one-line description); a footer with the path, "N source files · size", the launcher name and "touched YYYY-MM-DD".

Header controls:
- filter (matches a per-card search text that includes the blurb and sub-project text);
- **list / cards** toggle (list is the default; remembered);
- **Shots** (list view only): adds a screenshot column; **Size: S/M/L** (128×72, 240×150, 400×250);
- **Stale: off / 7d / 30d / 90d** (click cycles): hides projects not touched within the window;
- **Missing (N)**: hides or shows (struck through) projects whose folder no longer exists; greyed when there are none;
- **↻ refresh**: scan and save (below);
- links to Daily, Settings, tiles; ✕ when embedded.

**Cards view:** CSS columns about 430px wide, so cards of very different heights pack without holes; reading order runs down each column.

**List view:** one grid row per project and per sub-project (sub-rows indented with an arrow, dimmer): number, icon, row actions (folder, copy path, expand `insp/` with a file count), name, tag, port, blurb on one line (or wrapped to 4 lines when shots are on). Rows are renumbered over what is visible. Hovering a screenshot drawn smaller than it really is floats a 640px preview beside the pointer.

**Port pill / icon / screenshot click:** raise the tab on that port, or open the URL. Modified clicks behave like normal links.

**Expand insp/:** an inline panel with thumbnails (120×90) for pictures and name-and-size lines for other files.

**Right-click** a card or row: Its Claude tile; A new Claude tile here; Open the app on :port; Open the folder; Copy the path; Show / Hide the insp/ files. Greyed for missing projects.

**Drops:** files dragged onto a card go to its `insp/` (section 10.1). During a drag every other card fades to 12% and the target is outlined green. The last drop target is remembered (across reloads) and shown as a **quick target** pill at the bottom of the window during later drags, so a second batch needs no aiming; its × dismisses it.

**Refresh and the saved list:**
- `GET /projects/scan` walks the roots (top-level folders plus one level of sub-projects that have a launcher, a `package.json` or an `insp/` folder) and returns per project `{dir, name, parent, parentDir, mini, port, scheme, runner, files, bytes, touched, capped, insp, hasInsp}`: source-file count (by extension), total bytes, newest modification time, a 20,000-file cap per project, depth 6, skip lists for dependency and build folders. It runs in a worker thread; concurrent callers share one run.
- The page lays the scan over the cards: patch facts on existing cards (a port the page already knows is kept even if the scan finds none), add a row for any new folder (sub-projects under their parent, matched by directory), and **strike** cards whose folder is gone. Changed cards flash; new rows show "new".
- Then it saves the whole list (`POST /api/projects`), and on every load re-applies the saved list (`GET /api/projects`) without walking the disk. The saved file is a cache, not a source: delete it and the next refresh writes it again.
- Mini-root projects are listed after a heading "MINI" with an amber left stripe.

### 9.4 Settings (`/config`)

A narrow page with two sections:
- **Dropped files:** an explanation that browsers usually strip the path from a file-manager drag, so the only way to *move* (not copy) such a file is to find the original by name, size and modification time; a checkbox "Find the original in the search folder and move it" (off means "move only": a drop is honoured only when the drag carries a real path, and nothing is ever copied); the search folder (default the Downloads folder; disabled when the checkbox is off); "Searched five levels deep, 2.5 s at most, hidden folders skipped."
- **Thumbnails:** an explanation of on-demand thumbnails and their cache; **Scan now** pre-renders every missing thumbnail under the projects root and reports "N insp folders · N images seen · N rendered · N already cached · N failed · stopped at the limit · 12.3s".
- **Save** shows "Saved." or "Saved — but <folder> does not exist".

### 9.5 App compliance review (`/compliance`)

Part of the app (mounted by the host, opened from the CR link, usually as a side panel). A table of every app from the apps list (8.15) against a list of convention checks.

Checks (each is one column; adding a check means adding one entry to the checks list):

| Id | Column | Passes when |
|---|---|---|
| logo | Logo | the project has its own icon (same lookup as 8.16); detail = the file |
| tts | TTS | any source file uses the browser speech API or the shared speech service |
| logoJump | Logo→edit | any source file contains the logo-jump wiring (section 9.7) |
| cib | CIB | the folder has an override file, or has `startup-ui.sh` and a PORT line in its notes; detail says which or what is missing |

A check is one of: decided by the host (needs host helpers), a cheap file-existence test, or a text pattern tested against source files (js, jsx, ts, tsx, mjs, cjs, html, vue, svelte, py; up to depth 5, 4000 files, 512 KB each; skipping dependency, build, `insp`, `trash` and alias folders, and the compliance folder itself, whose own source spells out every pattern). The first matching file is the detail.

The scan runs in a worker thread, shares one in-flight run, and saves its result to a file. `GET /api/compliance` returns the last scan (or `{at:0}`), `POST /api/compliance/scan` scans now.

Page:
- Header: "scanned 3 min ago · 4.5s", **Scan**, a filter, a segmented **All / <projects-root> / Mini** source switch (default <projects-root>), **Failing only**.
- Table: #, icon, App (with a mini tag and the category), one ✓ / ✗ column per check (tooltip: label, yes/no, detail), Score "3/4" (highlighted when full).
- Column headers show a tally ("12/40") and sort on click (again reverses). Default sort by score. View choices remembered.
- Click a row: go to the app's Claude tile.

### 9.6 Grid mode (`/tiles.html`)

The older layout of the tiles page, kept as an alternative: tiles in a wrapping near-square **grid**, and the across buttons are a **maximum number of visible tiles** (extra tiles are minimized automatically instead of scrolled off). Same header, sidebar, minimap, UI pill, search, chords, drops and help, minus the newer features (apps panel, notes, read aloud, suspend, settings overlay, new project). A rebuild Should implement one tiles page with two layout modes rather than two copies.

### 9.7 The app's own logo jump

Every page includes a small script: **Ctrl+click** (Cmd on Mac) on the top-left logo focuses this app's own tile in the tiles page (it posts `/goto` with this app's folder, same origin). On a match the whole gesture (pointer down and up, mouse down and up, click, aux-click, context menu) is cancelled in the capture phase so nothing else sees it, and the jump fires once per gesture. Inside an embedded panel it first asks the tiles page to close the panel. The logo's tooltip gains "Ctrl+click: edit this app in Claude in Browser". Plain clicks are untouched.

This is the same convention the machine asks every project UI to follow, which is what the compliance column "Logo→edit" checks.

---

## 10. Files, AFK runs and companions

### 10.1 Dropping files into insp/

Files dropped onto a tile, a sessions-sidebar row, a Projects card or the quick-target pill go into that project's `insp/` folder. Only allowed for folders under the projects root.

**Three tiers**, tried in order per drop:
1. **Real paths.** If the drag carries file paths or `file://` URLs (a file-manager drag usually does), ask the host to **move** them: `POST /insp/move {dir, paths}`. Sources must be absolute and under home, a removable-media or mount folder, or the temp folder; directories keep their structure. A rename across file systems falls back to copy and delete.
2. **Adopt.** Browsers often strip the path. Send each file's name, size and modification time (`POST /insp/adopt`); the host looks in the configured search folder (default Downloads; five levels, 2.5 s budget, hidden folders skipped, 2 s mtime tolerance) and moves the original **only when exactly one file matches**. Answer per file: moved, ambiguous, or not found.
3. **Copy.** Anything still unplaced is uploaded byte for byte (`POST /insp/add?dir=&name=`, raw body, up to 512 MB). The name may contain a relative path (max 8 segments, no `..`).

If adopting is switched off in settings, tiers 2 and 3 are refused (409 `{disabled:true}`) and only real-path drops work; the toast explains how to turn it on.

Rules:
- **Never overwrite.** A taken name becomes "name (2).ext", "name (3).ext" and so on.
- Snapshot the drop's data **synchronously** in the drop handler (the browser empties it after the first await), then walk dropped folders (depth 6) for tier 3.
- During a drag over a valid target, outline it in green and show "drop → insp/".

**Toast** (12 s): a one-line summary, for example "Moved 3 into ProjectA/insp · copied 1 · 2 not moved (several matches)", plus **Undo**. Ctrl+Z does the same while it is up. Undo (`POST /insp/undo {dir, names, moves}`) moves moved files back (never over an existing file), deletes copied files and removes folders left empty.

After a drop the tile's insp button appears or updates its count.

**Gallery** (tile insp button): a full-window overlay with title "insp/ · N files", picture cards 172px wide with 128px frames (lazy thumbnails, falling back to the original if the thumbnail fails), the name and size under each; other files listed by name and size below. Click a picture for a full-screen view; click or Escape to go back. Escape closes.

**Thumbnails** (`GET /insp/thumb?dir=&name=&px=`):
- images via ImageMagick (first page or frame only, shrink only, flattened on a dark background), videos via ffmpeg (a frame at 1 s), default 320px, max 1024;
- cached on disk in a user cache folder, keyed by a hash of path, size, mtime and size requested, so an edit invalidates it;
- at most 3 conversions at once, each killed after 20 s;
- 415 when not a picture or video, 422 when conversion fails; success is served as immutable for a year.
- `POST /insp/scan` pre-renders every missing thumbnail in all `insp/` folders up to two levels below the projects root, capped at 4000 files and 120 s, and reports counts.

Other routes: `GET /insp/list?dir=` → `{dir, exists, files:[{name, size, mtime}]}` (depth 4, newest first); `GET /insp/file?dir=&name=` serves one file.

### 10.2 AFK mode (unattended runs)

A session mode that runs an **unattended loop** instead of an interactive Claude. It is wired end to end but its button is hidden; the rebuild Should keep it behind a setting.

- Tile button **AFK** asks "How many iterations?" (default 5) and launches an AFK tile in the same folder.
- The host runs the bundled AFK script with the iteration count and folder.
- Each iteration:
  - builds a prompt from the last 5 git commits, every `issues/*.md` file, and the project's own `ralph/prompt.md` (or the bundled one);
  - runs headless Claude (print mode, streaming JSON output, permissions skipped, optional model argument) inside a **sandbox** (bubblewrap): system folders read-only, an empty in-memory home with only the Claude config and the project bound in, separate process, host-name and IPC namespaces, killed with its parent, environment cleared to a short allow-list;
  - prints a compact stream: assistant text, "-> tool" for each tool call and "<- result" for results;
  - stops early when the output contains the completion marker `<promise>NO MORE TASKS</promise>`.
- The bundled prompt tells the agent: work only on AFK issues (not human-in-the-loop ones); pick by priority (bug fixes, infrastructure, tracer bullets, polish, refactors); test first; run tests and type checks; commit with a message stating the task, decisions and blockers; move a finished issue to `issues/done/`; do **one** task only; emit the marker when nothing is left.

### 10.3 Single-socket Claude (companion utility)

A separate command-line tool in the same repository, not used by the host: it runs **one** Claude in a pseudo-terminal and exposes it on a Unix socket (path from an environment variable, default in the temp folder) with three operations: **send** (type text plus Enter), **stream** (follow output), and **send-and-stream** (send, then stream until output has been idle for a while). Small client scripts call each operation. A rebuild may drop it or keep it as a separate tool.

---

## 11. Data model, persistence and API

### 11.1 Files

All in the app root unless noted. JSON files are written atomically (write a temporary file, then rename) where a torn write would lose user data.

| File | Shape | Notes |
|---|---|---|
| `.sessions.json` | `[archive entry]` (8.7) | Archive plus a snapshot of live sessions. |
| `.cib-daily.json` | `{apps:[dir], keepRunning, parked:[dir]}` | Daily list. |
| `.cib-notes.json` | `{<resolved dir>: [{id, text, at, doneAt}]}` | Notes, newest first. |
| `.cib-config.json` | `{adoptFromDownloads: bool, adoptRoot: path}` | Drop settings (defaults: true, the Downloads folder). |
| `.cib-projects.json` | `{at, root, projects:[scan row]}` | The Projects page's saved scan. |
| `compliance/.last.json` | `{at, ms, checks:[{id,label,title}], apps:[{dir,name,category,mini,results:{id:{ok,detail}}}]}` | Last compliance scan. |
| `.cib-host.pid` | pid | Single-instance guard. |
| `.cib-ptyd.sock` | Unix socket | Holder; owner-only. |
| `<project>/insp/…` | files | Dropped files. |
| `<project>/alias*/` | folder with override and CLAUDE.md | Alias folders. |
| `<project>/screenshot-*.png` | image | UI screenshots. |
| user cache folder | thumbnails | Disposable. |
| temp folder | per-project start logs, the host's log | Disposable. |

The app also **reads**, never writes: each project's `startup-ui.sh`, `startup-ui.notes.md` and `startup-ui.override.md`; Claude Code's transcript folders; the tab-focus helper's secret file.

**Browser storage:**

| Where | Key (meaning) |
|---|---|
| tab session storage | tile layout; scroll position; focused tile; per-folder sid; "prompt already sent" flags |
| local storage | settings object; directory history; aliases (`sid:` / `cwd:` keys); pinned-leftmost folders; across; panel visibility; sidebar sort; apps-panel scroll; read speed; sync last-run time; daily view; projects view, shots, size, stale and missing toggles; quick drop target; compliance view; icon-exists cache |

### 11.2 HTTP API summary

All JSON unless stated. Folder arguments are absolute paths unless stated; `~` is accepted where noted in the sections above.

```
GET  /sessions                    -> [ {sid, cwd, dirName, mode, startedAt, touchedAt, respondedAt,
                                        connected, live:true}...,
                                       {sid, cwd, dirName, mode, startedAt, endedAt, reason, preview, live:false}... ]
POST /sessions/:sid/kill | park | forget
GET  /memory                      -> 8.12
GET  /ui-status?dir               -> {hasScript, port, up, url, tab, scriptDir}
POST /ui-run?dir&action           -> {ok, action, log}
POST /focus-tab?q|port            -> helper's answer, status passed through
POST /screenshot?dir              -> {ok, file, size, window}
GET|POST /goto?dir|name&new&noopen -> {ok, dir, resolvedVia, new, via, focused?, url?}
POST /alias-dir?dir  {open:[dir]} -> {ok, dir, name, project, created, parent, port}
GET  /project-icon?dir            -> image
POST /open-code?dir, /open-dir?dir -> {ok}
GET  /dirs?dir                    -> {dir, rel, root, subs}
POST /new-project {prompt, name, parent} -> {ok, dir, name}
POST /run-script?path             -> {ok, code, ms, log}
GET|POST|PUT|DELETE /notes        -> 8.17
GET  /api/tts-status, /api/speak  -> 8.13
GET  /api/daily                   -> {keepRunning, apps:[{dir, name, exists, hasScript, port, up, url,
                                       tab, scriptDir, starting, parked}]}
POST /api/daily {apps?, keepRunning?}; POST /api/daily/start-all -> {started, failed}
GET  /api/last-used               -> 8.15
GET  /projects/scan               -> {at, ms, root, roots, projects}
GET|POST /api/projects            -> saved scan
GET|POST /api/config              -> {adoptFromDownloads, adoptRoot, defaults}  (POST may add warning)
GET  /api/compliance; POST /api/compliance/scan
POST /insp/add | move | adopt | undo | scan;  GET /insp/list | thumb | file
GET  /daily, /last-used, /project-info, /config, /compliance   (pages)
```

Error bodies are `{error, code?}` with 400 for bad input, 404 for missing things, 409 for conflicts, 502/503 for unreachable helpers.

### 11.3 WebSocket endpoints

- `/` with `?dir&sid&mode&iters&resume`: a terminal (5.4, 8.5).
- `/ui-events`: no terminal; the host pushes `{type:"goto", dir, new}`. Takes part in the heartbeat.

---

## 12. Live updates

| What | How | Cadence |
|---|---|---|
| Terminal output and input | WebSocket per tile | live |
| Busy / done | the view scans its own screen | 600 ms |
| `/goto` requests | `/ui-events` socket | live; reconnect after 3 s |
| Sessions sidebar | poll `/sessions` | 3 s while visible |
| UI lamps | poll `/ui-status` per tile | 6 s while visible, and on becoming visible |
| Daily link count | poll `/api/daily` | 20 s (60 s hidden) |
| Daily page | poll `/api/daily` | 3 s (15 s hidden) |
| Memory and sessions overlays | poll | 3 s while open |
| Apps panel | fetch `/api/last-used` | 5 min, and on focus if older than 1 min |
| Notes counts | fetch | on load and on becoming visible |
| Idle suspend sweep | timer | 30 s |
| Sync script | timer | per setting |
| Host keep-running loop | timer | 45 s |
| Host archive snapshot | timer | 30 s |

All browser polling stops or slows while the page is hidden. Lists rebuild only when their visible content changed.

---

## 13. Visual design conventions

### 13.1 Principles

- Dark, dense, terminal-first. The terminals are the content; chrome stays thin and grey until something needs attention.
- Colour is state: green = up, attached, finished, yours; amber = working, starting, mini; red = down, dead, danger.
- Nothing moves under the pointer: unavailable buttons are dimmed, not removed; hover controls overlay instead of taking width; lists update in place.
- Line icons, not emoji or icon fonts: simple strokes on a 16-unit grid, 1.4–1.5 stroke width, round caps, `currentColor`.
- Every list is numbered and zebra-striped. Scrollbars show a thumb only, never a track.
- Every control has a tooltip saying what it does, including modifier-click variants.
- Square corners by default (a setting restores small radii).

### 13.2 Type

- One family: the system monospace stack.
- 13px terminal and body text; 12px headers, rows and buttons; 10–11px badges, hints and tile labels; page titles 14px bold uppercase green with letter spacing.

### 13.3 Colour

| Use | Value |
|---|---|
| Page background, terminal background | #0b0b0b |
| Bars, panels, inputs | #141414–#161616 |
| Borders | #222 (quiet), #333 (normal) |
| Body text / dim text / hints | #eaeaea / #888–#999 / #555–#666 |
| Accent green (up, active, numbers, titles) | #6cf06c |
| Pale green (names, alias text in rows) | #cdf0cd |
| Dark green fills (active chip, done tint) | #1f3a1f, #2f5a2f |
| Amber (busy, starting, mini) | #d8a33a (mini stripe also #b98a3a) |
| Red (down, dead, danger) | #b8362b family; dead header a dark red fill |
| Zebra stripe | a few points lighter than the background |
| Scrollbar thumb | #3a3a3a on nothing, 15px |

### 13.4 Components

- **Text inputs**: underline only, no box; focus turns the underline green.
- **Buttons**: dark fill, 1px border, grey text; hover lighter; danger buttons have a red border and text. Groups of related buttons are butted together.
- **Icon buttons**: no border, grey, white on hover.
- **Pills and chips**: 1px border, small text; state changes border and fill.
- **Lamps and dots**: 8px circles; a glow for down or dead; a pulse for in-progress.
- **Menus**: dark box, 1px border, item rows with a 14px line icon and label, separators, greyed impossible items, danger items red.
- **Overlays**: translucent black backdrop, centred box near the top, title row plus a grey close hint.
- **Side panels**: slide in from the right with a left border and shadow.
- **Toasts**: bottom centre; warn flashes red and fades; info has a green border.

### 13.5 Layout metrics

- Header 46px; tile header 30px; terminal-view bar 32px.
- Side rail 30px; apps panel 220px; sessions sidebar 240px.
- Tile gap 4px; minimap chip max 150px; tile icon 13px; terminal row icon 14px; corner mark 55px at 20%.
- Notes panel 420px; search 560px; memory 720px; sessions 780px; help 640px; confirm 460px; new project 900px; history dropdown 520px.
- Daily panel 640px; projects and CR panels up to 1100 / 980px or 80% of the window.

### 13.6 Logo

A rounded near-black square with two fanned cards: a darker green one tilted back, a bright green one in front carrying a small dark terminal prompt ("›_"). Used as favicon and header logo on every page.

---

## 14. Non-functional requirements

### 14.1 Local only

- Must listen on the local machine only in normal use and has no authentication. It runs Claude with permission prompts skipped and can start scripts and move files: it must never be exposed on a network.
- `/goto` allows cross-origin calls by design (other local apps call it); every other route is same-origin.
- Path arguments that write (insp, new project, dirs, run-script) are validated against their allowed roots **after** resolving the path.
- The tab-focus helper's secret is read on each request and never sent to the browser.

### 14.2 Launcher convention

The app follows the machine's own startup-ui convention:
- `startup-ui.sh` at the root: idempotent start-and-open, `--status`, `--stop`, `--port`, `-f`, `NO_OPEN=1`. It sources the shared launcher library and only declares the app's specifics.
- It starts the host in its own service unit with the PATH and HOME it needs (Claude may live in a version-manager folder not on the service manager's default PATH), and with "continue on out-of-memory".
- It opens `/scroll-tiles.html`, **not** `/` (the root page is the terminal view and would create a stray session).
- `--stop` stops the host's unit, or kills the port's owner only after checking that its working directory is this app. Stopping the host must not end sessions (they live in the holder).
- `startup-ui.notes.md`: `PORT: 3131` on its own line, where the log goes, and the gotchas.

Starting and stopping:

```
./startup-ui.sh            # start if needed and open the tiles page
./startup-ui.sh --status   # "up http://localhost:3131/" or "down :3131"
./startup-ui.sh -f         # restart the host; sessions keep running
curl -s -X POST 'localhost:3131/goto?name=ProjectA'
```

### 14.3 Configuration

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | 3131 | Host port. |
| `CLAUDE_DIR` | home | Default working folder for sessions. |
| `CIB_DEV_ROOT` (suggested) | `<projects-root>` | Projects root (apps list, insp, new project, scans). Hard-coded in the original. |
| `CIB_MINI_ROOT` (suggested) | none | Secondary projects root. Hard-coded in the original. |
| `TTS_HOST`, `TTS_PORT`, `TTS_URL` | 127.0.0.1, 4006 | Speech service. |
| `TTS_START` (suggested) | none | Hint shown when the speech service is down. |
| `DISPLAY` | from the session | Needed for screenshots. |
| tab-focus helper port and secret path (suggested settings) | a local port; a file in the user's config folder | Optional helper. |

### 14.4 Robustness

- A host restart must not end sessions; a holder restart does (warn about it in the notes).
- No single session's error may take down the host or the holder: write-after-exit, a closed socket, a failed spawn are logged and contained.
- The archive is saved immediately on spawn and every 30 s, so a hard kill loses at most 30 s of metadata and no session becomes unresumable.
- Re-attaching must replay recent output so the screen is right at once.
- The host must not be killed by the out-of-memory killer when a Claude session's tree is.
- Slow disk walks run in worker threads and are shared between concurrent callers.
- Children the host starts (project launchers) must not inherit the host's `PORT` and must not live in the host's process group.

### 14.5 Performance

- Twenty or more tiles in one page must stay responsive: only focused tiles hold a live terminal after a reload; idle tiles suspend after 30 minutes.
- Status polling is one cheap TCP connect per tile and pauses while hidden.
- Icon lookups are cached in memory and in the browser.
- The memory endpoint uses one process listing per call.

---

## 15. Suggested build order

**M1 Single terminal.** Host with one WebSocket terminal running `claude` in a folder; terminal view with resize, copy, links, reconnect. Exit: a Claude session runs in a browser tab with full colour and resize.

**M2 Sessions that survive.** Sids, attach and replace, grace timer, replay buffer, `/sessions`, kill. Exit: reloading the tab re-attaches to the same running session with the screen restored.

**M3 Pty holder and archive.** Holder process and client proxies, adoption at startup, archive file, resume with the captured conversation id, single-instance takeover. Exit: restarting the host leaves every session running; a killed session resumes into the same conversation.

**M4 Tiles page.** Strip, tile header, minimap, sidebar, launch box with history, layout memory with lazy restore, minimize, close, stop all, search. Exit: a dozen sessions are visible and navigable, and a reload restores them without reconnecting all of them.

**M5 Session state.** Busy and done detection, header tints, chip dots, dead tiles and revive, suspend and the idle timer. Exit: you can tell at a glance which tiles are working, which are waiting and which dropped.

**M6 Project UIs.** Override and notes parsing, status, run actions, the UI pill, starting page, tab-focus proxy, screenshots, `/goto` with the events socket, the logo jump. Exit: from a tile you can start, stop and jump to its app, and the app's logo jumps back.

**M7 Projects.** Apps panel and last used, project icons, new project dialog, alias folders, daily apps with keep-running and parking. Exit: a new project can be created from a prompt, and daily apps stay up.

**M8 Notes, read aloud, drops.** Notes panel, speech proxy and reader, insp drops with undo, gallery, thumbnails, settings page. Exit: an idea typed into notes ends up as a prompt in one click; dropped files land in insp/.

**M9 Directory and review.** Projects page with scan and saved list, compliance review, side panels, memory and sessions overlays, settings overlay, sync script. Exit: every companion page works both standalone and as a panel.

**M10 Optional.** AFK mode behind a setting, grid layout mode.

---

## 16. Known oddities not to copy

- **Two tiles pages.** The grid page is an older copy of the strip page with fewer features. Build one page with two layouts.
- **The root URL is the terminal view.** Opening `/` creates a session; the launcher has to avoid it. Serve the tiles page at `/` and the terminal view at its own path.
- **Hard-coded roots and paths.** The projects root, the secondary root, the app's own folder (in the logo-jump script), the Node version-manager path in the AFK sandbox and the speech service's start hint are literals. Make them configuration.
- **Settings split three ways.** Some in browser storage, drop settings in a server file, daily settings in another. A rebuild Should keep user preferences on the server so all tabs and browsers agree.
- **Stale documents.** The original requirements document in the repo describes an earlier version (a different default port, no persistence); the notes file still warns that stop and restart kill sessions, which stopped being true when the holder arrived.
- **Legacy launcher and samples.** An old launcher script that picked a free port and opened a browser, plus three one-line sample scripts that call it, and two personal one-line shell scripts, remain in the root. Not part of the app.
- **Three AFK scripts.** One sandboxed loop is used; two container-based variants and an interactive single-run variant duplicate it.
- **Hidden but wired features.** The AFK button and the jump (⧉) button are present and hidden by CSS. Either expose them behind a setting or remove them.
- **Duplicate element ids.** Two header links share one id.
- **Title mangling.** Inserting an underscore into tile names in the page title only exists to stop title-based tab matching from finding this page. Prefer matching by URL.
- **Hand-written project data inside the page.** The Projects page embeds its blurbs and project list in its HTML. Keep that content in a data file separate from the page.
- **One-time settings migrations** live in the page as flags (sync interval and script defaults). Use a settings version number.
- **A personal default** for the sync script path ships in the page. Ship no default.
- **Logs in the temp folder.** Start logs and the host log vanish on reboot; put them in a log folder under the app or the user's state folder.
- **The companion socket tool** shares the repository but nothing else; keep it separate.
