# MyGpt: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

MyGpt is a local, single-user, ChatGPT-style chat page. It sends each question to Claude through a local socket service that drives the `claude` command-line tool, so it runs on the machine's existing Claude login and needs no API key. Its replies are deliberately short and structured, and every reply can be read aloud sentence by sentence.

Around the chat it adds:
- **Length modes**: every answer is held to 1, 3 or 6 sentences of prose, chosen in the header.
- **A neutral rewrite** of each question, shown above what was actually typed.
- **Read-aloud** through a local speech server, with the sentence being spoken highlighted, click-to-play from any sentence, voice and speed controls.
- **Sessions**: folders that chats are filed into.
- **Notes** beside every message, saved as you type.
- **Pictures** beside the lines of an answer, from a local image-search service.
- **A search rail** on the right: web results from a configurable provider, plus DuckDuckGo instant answers.
- **A right-click menu** on any word in the transcript: search it, open it on DuckDuckGo, picture a line with it, send it to the composer, add it to notes, copy.
- **Clean copying** of answers, question-and-answer pairs, lists and code.

### 1.2 Users

- **The owner**, on their own machine, asking quick general-knowledge questions and wanting short, listenable answers. There are no accounts, no auth and no multi-user features.
- **Other local tools.** A launcher action ("ask MyGpt <question>") opens the page with the question in the URL; the page starts a new chat and asks it (section 4.6).

### 1.3 Goals

1. An answer of a predictable size, every time, in a format that reads well aloud.
2. Each chat is multi-turn on Claude's side: Claude remembers the earlier turns of the same chat.
3. Answers stream in as they are written.
4. Nothing is lost: chats, notes and attached pictures come back exactly when a chat is reopened.
5. Failures are recoverable: a crashed turn retries itself once, then offers a Retry button that re-asks the same question without duplicating it.

### 1.4 Non-goals

- Coding sessions, file access or tools. The prompt tells Claude to ignore its working directory.
- Hosting, sharing, sync between machines.
- Markdown rendering beyond numbered lists and fenced code.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Session** | A folder of chats. Session 1, "Unsorted", always exists and cannot be deleted. Deleting another session moves its chats to Unsorted. |
| **Chat** | One conversation. It has a title, a session, a Claude session id and a turn count. |
| **Claude session id** | A UUID pinned to a chat. The first turn creates a Claude session with that id; later turns resume it, so Claude sees the earlier turns. |
| **Turn** | One question plus its answer. `turns` counts finished answers in a chat; 0 means the next run must create the Claude session rather than resume it. |
| **Length mode** | `brief` (exactly one sentence), `short` (at most 3) or `long` (at most 6, labelled "Longer"). Applies to prose; numbered list items and code lines do not count. |
| **Model** | `default` (no model flag; the CLI picks) or a CLI model alias: Opus, Sonnet, Haiku, Fable. Each alias always means the newest model in that family. |
| **Prompt frame** | The fixed instruction wrapped around every question (section 6.2). The user's text is never altered, only framed. |
| **Extra prompt** | Free text from the Settings dialog, inserted into the frame of every message. |
| **Rewrite** | Claude's one-sentence neutral restatement of the user's question, returned with the answer and shown as the question's main text. |
| **Sentence span** | One sentence (or one list item) of a rendered message. The unit of read-aloud, highlighting, click-to-play, the magnifier, and pictures. |
| **Notes** | Free text the user keeps beside a message. |
| **Picture block** | An image beside one line of an answer, with paging through search results. Stored on the message as `{i, q, n}`. |
| **Search rail** | The right-hand panel for web lookups. |
| **Provider** | The web-search service the rail uses: Brave, Serper, Google Programmable Search, Tavily or a self-hosted SearXNG. |
| **Claude socket service** | A separate local WebSocket service (default port 8787) that runs one `claude` job per connection and streams its output. Not part of this app. |
| **Speech server** | A separate local text-to-speech HTTP service (default port 4006) with a voice list and a render cache. Not part of this app. |
| **Image search service** | A separate local service (default port 19106) that runs DuckDuckGo image search in a real browser window and serves the pictures. Not part of this app. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node 22.5 or later (the original targets 24), Express 5, CommonJS. One process on one port. Express is the only dependency.
- **Database:** SQLite through Node's built-in `node:sqlite` (no native module to rebuild), WAL journal mode. The experimental-feature warning is silenced at start.
- **Claude access:** Node's built-in global `WebSocket` client to the Claude socket service.
- **Client:** plain HTML, one stylesheet and four plain scripts (no framework, no build step), served statically: the app, the speech queue, the search rail, the Claude-in-Browser jump.
- **Streaming:** server-sent events, both for a chat turn (a POST whose response is an event stream) and for live reload (a long-lived `GET`).
- **Fonts:** the system UI stack; the system monospace stack for code. No web fonts.

Module layout (suggested):
- `server.js`: routes, the prompt frame and reply splitting, live reload.
- `lib/db`: schema, migrations, queries.
- `lib/claude-socket`: the socket client with auto-start.
- `lib/tts`: the speech proxy.
- `lib/images`: the image-search proxy with its permanent store.
- `lib/websearch`: providers, config, cache.
- `lib/ddg`: DuckDuckGo instant answers and suggestions.
- `public/`: `index.html`, `css/app.css`, `js/app.js`, `js/speech.js`, `js/rail.js`, `js/cib.js`, `logo.svg`, `favicon.svg`.

---

## 4. Information architecture

### 4.1 Overall layout

One full-height flex row; the page itself never scrolls. Left to right:

1. **Sidebar**, 270px by default, resizable 160px to 60% of the window by a 5px drag handle on its right edge. The width is remembered.
2. **Main column**, flexible: header, transcript (scrolls), composer.
3. **Rail resize handle** (5px), shown only while the rail is open.
4. **Search rail**, hidden by default, 340px by default, resizable 220px to 60% of the window. Width and open state are remembered.

Below 720px wide, the sidebar and the rail are hidden. Below 1100px, each message's notes column wraps under the message.

Overlays: the context menu, the Settings dialog, a toast.

### 4.2 Sidebar

Top to bottom:
- **Top row:**
  - **+ New chat** (primary). Creates a chat in Unsorted and opens it.
  - **+ Session**. Asks for a name and creates a session.
  - **Logo** (30px). A plain click goes to `/`. Ctrl+click (Cmd+click on Mac) jumps to this project's tile in the user's Claude-in-Browser tool (section 11.4).
- **Search box**, placeholder "Search previous chats…". Typing searches message text (debounced 200 ms) and shows a results panel under the box (max 40% of the window high):
  - numbered, zebra rows;
  - each row: the chat title (bold) and "You: …" or "AI: …" with the first 160 characters of the matching message, on one ellipsised line;
  - "No matches" when empty;
  - clicking a row opens that chat, clears the box and hides the panel;
  - an empty box hides the panel.
- **Sessions list** (scrolls). Unsorted first, then the others by name, case-insensitive. Each session:
  - a head row: caret (▾ open, ▸ collapsed), "NAME (n)" in small uppercase muted text, and hover-revealed tools: **+** (new chat in this session), **✎** (rename), **×** (delete; not on Unsorted; confirms "Delete session "<name>"? Its chats move to Unsorted.");
  - clicking the head collapses or expands the session; collapsed sessions are remembered per browser;
  - the session is a drop target: dropping a dragged chat on it moves the chat there (dashed accent outline while dragging over);
  - its chats, most recently updated first, as numbered zebra rows, one line, title ellipsised. The open chat is highlighted. Rows are draggable.
  - Hover tools overlay the end of the title on a fade-in gradient so the title keeps the full width: a **move** select listing every session, **✎** rename, **×** delete (confirms "Delete "<title>"?"; turns red on hover).
- **Status pills** at the bottom: **● claude**, **● speech**, **● images**. Green when the service's port answers, red when not. Polled every 15 s.

### 4.3 Header

One row, wrapping when narrow, left to right:
- **Length toggle**: a segmented radio group, "Brief 1", "Short 3", "Longer 6" (the number small and dimmed). The active one is filled with the accent. Remembered per browser; default Short.
- **Model select**: "Default model", Opus, Sonnet, Haiku, Fable. Remembered per browser. Applies to the next message.
- Pushed to the right, the speech and tool controls:
  - **Auto-read** icon toggle (speaker icon): read each new answer aloud when it finishes. Default on.
  - **Per-line** icon toggle (three lines icon): show each sentence on its own line.
  - **Voice** select, grouped by engine. Disabled and reading "loading voices…" until the speech server answers, "no speech server" if it does not.
  - **Speed** slider 0.5× to 2.5× in steps of 0.1, with its value ("1.2×") beside it.
  - **■** stop reading.
  - **Search** button: opens or closes the rail (Ctrl+/ does too). Filled with the accent while the rail is open.
  - **⚙** opens Settings.

### 4.4 Transcript

A centred column, scrolled to the bottom on open and while streaming.

**Empty state** (no chat, or a chat with no messages): "MyGpt" heading and the line "Ask anything. Replies are kept to the length you pick above and can be read back to you sentence by sentence."

**Message row** (both roles):
- A narrow side column: a 30px square avatar ("You", or "AI" on an accent fill) and under it a **▶** read-aloud button that fades in on hover (section 7).
- The body: the rendered text (section 5), then a meta row.
- The notes column on the right (section 8).

**User message:**
- The body sits on a slightly lighter panel.
- The main text is the **rewrite** if there is one; under it, small, muted and italic, "you wrote: <original text>". Without a rewrite, the original text is the main text.
- Meta row, right-aligned: **Edit**, **Notes**.

**Assistant message:**
- Meta row: the length used ("1 sentence", "3 sentences", "6 sentences"), the model key if not default, then tool buttons:
  - **Image**: one picture for the opening sentences (section 9);
  - **Images** / **No images**: a picture beside every line, or take them all off;
  - **3×**: three pictures beside every line (hidden while pictures are shown);
  - copy icon: copy this answer;
  - copy icon + "Q&A": copy the question and this answer;
  - **Notes**.
- Meta tools have a thin border and sit at 55% opacity until the message is hovered.

### 4.5 Composer

- A textarea, placeholder "Message… (Enter to send, Shift+Enter for a new line)", growing with its content up to 200px, accent border on focus.
- **Send** (primary). Disabled while a turn is running.
- Enter sends; Shift+Enter is a new line. An empty message is ignored.
- Returning to the window (focus) puts the caret back in the composer, unless focus is already in another input, textarea, select or editable element.

### 4.6 Opening behaviour

On load:
1. Load sessions and chats.
2. If the URL has `?q=<text>`: remove the parameter from the URL first (so a live reload cannot ask it twice), create a new chat in Unsorted, put the text in the composer and send it. This is how external launchers ask a question.
3. Otherwise reopen the chat last opened in this browser, if it still exists.
4. Focus the composer.

Opening another chat while a reply is streaming is refused with the toast "Wait for the current reply to finish".

---

## 5. Rendering a message

### 5.1 Lines, lists and code (Must)

The message text is processed line by line:
- A line that is only a fence (three backticks, optionally followed by a language name) opens or closes a **code block**. Lines inside are kept verbatim.
- A line starting with `- `, `* `, `• `, `1. ` or `1) ` (any number) is a **list item**. Consecutive items form one numbered list (always numbered 1, 2, 3 in display, whatever the source numbering). Each item is one sentence span, however many sentences it holds.
- Any other line is split into **sentences**, each its own span. A sentence ends after `.`, `!`, `?` or `…`, optionally followed by a closing quote, bracket or parenthesis, then whitespace. The same splitter is used for speech, so spans and spoken units always agree.

Each span gets a running index `i` across the message (used by read-aloud and pictures).

### 5.2 Sentence spans

- Text keeps its line breaks (pre-wrap).
- In per-line mode, each prose sentence is its own row.
- **Proper nouns** are marked (light blue, semi-bold, dotted underline). Heuristic: a capitalised word that is not the first word of the sentence, or is first but is followed by another capitalised word. A fixed stop list of about 250 capitalised function words, pronouns, common verbs, numbers and contractions is excluded. Only presentation changes; the text and the spoken text are untouched.
- **Click a span** to read aloud from it (or, if this message is already being read, jump to it). Clicks with Alt, Ctrl, Cmd or Shift held, or with text selected, do nothing: those are selection gestures.
- **Magnifier** after every span, faded in on hover: opens a DuckDuckGo search for that sentence in a new tab. No key is needed.

### 5.3 Code blocks

- Monospace 13px, no wrapping, horizontal scroll, tab size 4, on the sidebar colour with a 2px accent left border.
- Light syntax colouring by a small tokenizer: comments (`#` and `//`, triple-quoted strings), strings, decorators, numbers, the name after `def`/`class`/`function`, keywords for Python, JavaScript/TypeScript and shell (by the fence's language, defaulting to Python), and Python builtins.
- The language name and a copy button sit top-right, shown on hover. Copy puts the raw code on the clipboard ("Code copied").
- Code is not split into sentences, so read-aloud skips it.

### 5.4 Streaming display

While the answer streams:
- The assistant body shows the text so far, with everything up to and including "ANSWER:" stripped once that marker has arrived, and a blinking accent block cursor after it.
- "Queued (n ahead)…" while the socket service has the job queued.
- "Claude crashed — trying once more…" when the server retries.

On finish, the text is re-rendered as spans (5.1), the user message switches to its rewrite, and auto-read starts if it is on.

---

## 6. Asking: turns, prompt and recovery

### 6.1 Turn flow (Must)

1. The client sends `{text, length, model, editOf?}` to the chat (creating a chat in Unsorted first if none is open). It shows the user message and an empty assistant message immediately, stops any reading, and disables Send.
2. The server validates: missing chat 404, empty text 400. An unknown length becomes `short`, an unknown model `default`.
3. If `editOf` is given (section 6.4), the server checks that it is a user message of this chat (else 404) and rewinds the chat to it.
4. The server opens an event stream, stores the user message (with its length), and emits `{type: "user", message}` straight away, so the page knows the id even if the run dies.
5. If the chat had no messages, its title becomes the first 60 characters of the text.
6. The server frames the text (6.2) and sends one job to the Claude socket service: `{prompt, sessionId: chat's Claude session id, resume: turns > 0, model?: alias}`. The model field is left out for `default`.
7. Progress frames are relayed: `queued` → `{type: "queued", position}`; each assistant text chunk → `{type: "text", text}`.
8. On the final result, the reply is split into rewrite and answer (6.3). The rewrite is saved on the user message; the answer is stored as an assistant message with its length and model key; the chat's turn count goes up by one and its `updated_at` is set.
9. The server emits `{type: "done", message, rewrite, chat}` (the full chat, with ids) and ends the stream.
10. On failure it emits `{type: "error", error, code, retryOf: <user message id>}`.

Only one turn per browser tab runs at a time.

### 6.2 Prompt frame

Every question is sent inside a fixed frame. Its purpose and content, not its wording:
- **Inputs:** the length instruction ("exactly one sentence" or "at most N sentences"), the optional extra prompt from Settings (inserted under a heading saying it comes from the user, or nothing), and the user's message at the end.
- **Required output:** exactly two labelled parts, a `REWRITE:` line (the user's message restated in one neutral, objective sentence with the same meaning) and an `ANSWER:` part (the answer within the sentence limit).
- **Formatting rules:** more than two items, options, steps or examples go in a numbered list, one short item per line, not counted toward the limit; code only in fenced blocks with a language, never inline, not counted; otherwise no markdown, headings, bold, inline backticks, preamble or closing offer.
- **Style rule:** no pronouns as subjects; name the thing each time so every sentence stands alone (this makes sentences readable and searchable one at a time).
- **Scope rule:** answer directly; ignore the working directory and its files; this is a general-knowledge chat.

The frame is shown read-only in Settings, with placeholders for the length, the extra prompt and the message.

### 6.3 Splitting the reply

- If the reply has a `REWRITE:` part followed by an `ANSWER:` part (case-insensitive, each at the start of a line), both are taken and trimmed.
- Otherwise there is no rewrite and the answer is the whole reply, with a leading `ANSWER:` removed if present.

### 6.4 Editing a question

- **Edit** under a user message replaces its text with a textarea holding the original typed text, with **Save & ask again** (primary) and **Cancel**. Enter saves, Shift+Enter is a new line, Escape cancels.
- Refused with a toast while a reply is streaming.
- Saving removes that message and everything after it from the page and sends the new text with `editOf` = the message id.
- On the server, rewinding deletes that message and every later message in the chat, lowers the turn count by the number of assistant messages deleted (not below 0), and, if the count is now 0, gives the chat a new Claude session id. Otherwise the same Claude session is resumed, so Claude still has the context from before (including, in practice, the dropped turns; see section 16).

### 6.5 Crash recovery (Must)

The socket service reports a crash when the `claude` child exits without a result.
- **Automatic retry:** if the run fails with a job-failed error and no text has streamed yet, the server retries once. If the chat's turn count is 0, it first gives the chat a new Claude session id, because creating a session with an id that a crashed run already used is refused. It emits `{type: "retry", error}` before retrying.
- **Retry button:** if the turn still fails, the assistant message turns red ("Error: <message>") and gets a red-bordered **Retry** button. Retry removes both boxes and re-sends the same text with `editOf` = the user message id, so the question is re-asked rather than duplicated.
- **Reopened dead turns:** when a chat is opened and its last message is a user message (no answer under it), that message gets the same Retry button ("That answer never arrived — ask this question again").

### 6.6 Claude socket client

- Before each job, check the port (500 ms TCP probe). If closed, start the service with its idempotent ensure script (`python3 <socket-dir>/ensure_server.py --port <port> --quiet`), detached so it outlives this app; wait for it to exit (at most 20 s) and probe again (1 s).
- If it is still down: error code `socket-down`, with a message saying how to start it.
- One job per WebSocket connection. Frames from the service:
  - `accepted` (ignored), `queued {position}`;
  - `assistant {message: {content: [blocks]}}`: text blocks are joined and streamed;
  - `result {is_error, result}`: terminal. An error result → `claude-error`; otherwise the result text (or, if empty, everything streamed) is the reply.
  - `error {reason}`: terminal, `job-failed`. Reason `watchdog` reads "The Claude socket server timed out waiting for Claude."; others "The job failed (<reason>)."
- A connection error is `socket-down`; a close before any terminal frame is `job-failed`.
- A job running longer than 5 minutes (configurable) fails with `timeout`.
- Non-JSON frames are ignored.

---

## 7. Read-aloud

### 7.1 The queue (Must)

- Reading a message queues its sentence spans (list items included, code excluded) and plays them one after another.
- Each sentence is fetched from `/api/speak` with the chosen voice. It is always rendered at normal speed and sped up in the browser with pitch preserved, so one cached clip serves every speed.
- While one sentence plays, the next is preloaded.
- The sentence being spoken is highlighted (amber fill, dark text, a 3px amber ring) and scrolled into view smoothly if needed. Sentences already spoken turn muted until the message finishes.
- Starting any new reading stops the current one. Sending a turn, opening a chat and the ■ button stop reading.

### 7.2 Controls

- **▶** beside a message: start. While that message is reading it shows ⏸ and pauses; while paused it shows ▶ and resumes from the same spot. The button is amber while reading.
- **Click a sentence**: read from there, or jump there if that message is already reading.
- **Escape**: pause (anywhere on the page).
- **Speed** changes apply after 150 ms of no movement; a sentence that is playing restarts from its beginning at the new speed.
- **Voice**: the list from the speech server, grouped by engine. The initial choice is the remembered voice, else the speech server's own default.
- **Auto-read**: turning it off also stops any reading.

### 7.3 Failures

- An audio error shows once per page: "No speech server — is <speech server> running on :<port>?" (as a red toast) and stops.
- A browser autoplay refusal shows once: "Click the page once to allow sound, then press ▶".
- When the speech pill turns green and the voice list is still disabled, the list is loaded.

---

## 8. Notes

- Every message (question or answer) has a notes column, 250px wide, to the right of the 760px message body. The column keeps its width whether or not a note is open, so text never reflows.
- **Closed** (no note): the column is an invisible click target the height of the message. On hover it tints faintly, shows a left border and the hint "+ note". Pressing anywhere in it opens the note and focuses it.
- **Open:** a "NOTES" label, a textarea (at least 92px, resizable vertically, 2px amber left border, placeholder "Notes on this answer…"), and a status line.
- Typing shows "…" and saves 700 ms after typing stops; blur saves at once. "Saved" shows for 1.5 s. A failure shows "Not saved: <error>". A message without an id yet shows "saved once the answer finishes".
- Leaving an empty note folds the column back to closed.
- The **Notes** meta button and the context menu's "Add to notes" (which appends the word on a new line) open it.
- Notes are trimmed and capped at 8,000 characters; an empty note is stored as none.

---

## 9. Pictures beside lines

### 9.1 Behaviour (Should)

- **Images**: one picture block beside every line (sentence or list item) of the answer. The button then reads **No images**, which takes them all off.
- **3×**: three picture blocks per line, showing results 1, 2 and 3 of the same search.
- **Image**: one picture for the opening part of the answer (the sentences before the first list, or all of them if there is none), placed beside the first sentence. Pressing it again removes it. The query is the opening's proper nouns (up to 4), else the first sentence's query. Toast "This answer has no sentences before its list" when there are none.
- Context menu **Picture this line with it**: one picture beside the clicked line, searched with the clicked word or selection.
- All of these wait for the answer to finish ("Wait for the answer to finish").

**Query for a line:**
1. If the line starts with a short label followed by a colon ("Label: …", label 3–60 characters), the label.
2. Else its proper nouns (up to 4, deduplicated).
3. Else its first 5 content words, lowercased, skipping words of 2 letters or fewer and a stop list of about 100 common English words.

### 9.2 Picture block

- 180px wide (150px each when a line has several), image at most 180px high, contained, on the panel colour.
- Under it, a caption (the query, ellipsised; the result's title as a tooltip) and a hover bar: **‹**, "n/total", **›**, **edit** (prompt for a new query for this line), **open** (the original full-size image in a new tab), **×** (take this picture off; right-aligned).
- Clicking the image shows the next result. Paging wraps around.
- While loading: image at 35% opacity, caption "searching "<query>"…". On failure: the image is hidden, the caption turns red with the error, and the bar stays visible.
- When any picture is on an answer, its prose sentences become rows with the pictures at the end.

### 9.3 Loading rules (Must)

- At most **two** pictures load at a time across the whole page. The browser opens only about six connections per server, and a reopened chat with dozens of pictures would otherwise block Send and everything else behind them.
- A block that is re-searched, paged or removed while it waits gives its slot back without fetching.
- For each load: fetch the candidate list for the query; if empty, fail with "no pictures found"; then fetch picture `n mod total` at width 480. The server may move on to a later result if that one will not download; the block records the index actually used.
- After each load (and on remove), the message's picture list is saved, debounced 400 ms: `[{i, q, n}]` per block. A failure shows a red toast "Pictures not saved: <error>".
- Reopening a chat restores every saved block and loads it.

---

## 10. Search rail and context menu

### 10.1 Rail layout

- Head: "Search" and **✕** (hide).
- Search form: a box ("Search the web…", no spellcheck) with DuckDuckGo autocomplete suggestions (at least 2 characters, debounced 180 ms, up to 10, via a native datalist), and **Go**.
- Provider line: "Web results: <provider label>" or, in amber, "Web results: not set up", with a **Set up** / **Change** button that toggles the provider form.
- Results area (scrolls).
- **Recent searches** (at most 30% of the window high): a "RECENT SEARCHES" head with **Clear**, then a numbered zebra list of up to 20 queries, newest first, case-insensitively deduplicated, stored per browser. Clicking one searches it again.

Ctrl+/ toggles the rail and focuses the box when opening. Searching from anywhere opens the rail.

### 10.2 Searching

A search fetches web results and DuckDuckGo instant answers in parallel. A newer search that starts meanwhile wins; the older result is dropped. The area shows "Searching "<query>"…" first, then, top to bottom:

From the web provider:
- the provider's short **answer**, if any (panel box with an accent left border);
- an **infobox** (title, text, "More" link);
- the **results**, headed "<provider label>" plus " · cached" when served from cache: numbered zebra rows with the title as a link, the snippet muted, and "source · age" small and muted;
- **Top stories** (up to 4), same rows;
- no results: "<provider> returned no results.";
- no provider configured: "No web-search provider is set up yet, so only DuckDuckGo instant answers are shown." with a **Set one up** button that opens the form;
- other failures: "Web search failed: <message>" in red.

From DuckDuckGo:
- an instant **answer**, headed by its answer type (underscores as spaces) or "Instant answer";
- an **abstract or definition** block headed "DUCKDUCKGO": heading, text, an image if any, and a "Source: <name>" link;
- **Related** topics (up to 25) as numbered rows with title link, snippet and group name.

Footer: a link "Open "<query>" on duckduckgo.com" and **Search again**, which skips the cache.

All links open in a new tab. Lists in the rail carry the same copy-list button as the transcript.

### 10.3 Provider setup form

- A select: "— choose a provider —" and each provider, with " ✓" after those configured.
- For the chosen provider: its note (free-tier limits and the like), then its fields:
  - **API key** (password field). If a key is saved, the placeholder says "a key is saved — type a new one to replace it"; the key itself is never shown.
  - **Search engine id (cx)** (Google only), pre-filled if set.
  - **Instance URL** (SearXNG only), placeholder a localhost URL, pre-filled if set.
  - a link "Get a <provider> key" to its signup page.
- **Save**: sends the provider and any non-empty fields; clears the key field; status "Saved — using <provider>." or "Saved, but this provider still needs its key."; or "Not saved: <error>".
- **Test**: runs a fresh three-result search and reports "<provider> answered with n results." or "Test failed: <message>".

Providers and what they need:

| Id | Label | Needs | Env fallback |
|---|---|---|---|
| brave | Brave Search | key | BRAVE_API_KEY, BRAVE_SEARCH_API_KEY |
| serper | Serper (Google) | key | SERPER_API_KEY |
| google | Google Programmable Search | key, cx | GOOGLE_API_KEY; GOOGLE_CX, GOOGLE_CSE_ID |
| tavily | Tavily | key | TAVILY_API_KEY |
| searxng | SearXNG (self-hosted) | url | SEARXNG_URL |

The **active** provider is the chosen one if it is fully configured, else none; if none is chosen, the first configured one in the table order. Nothing is sent to any provider until one is configured.

### 10.4 Context menu

Right-clicking in the transcript (not in a textarea or input) opens a menu for a **target**: the selection, if the click landed inside it and it is at most 300 characters, else the word under the pointer (letters, digits, apostrophes, underscores, hyphens; trimmed of edge punctuation). No target, no menu. **Shift+right-click** gives the browser's own menu.

Menu: the target as a muted header, then:
1. **Search "<target>" here** (in the rail).
2. **Open in DuckDuckGo** (new tab).
3. **Picture this line with it** (only on a sentence of an answer).
4. **Ask MyGpt about it**: append the target to the composer and focus it.
5. **Add to notes** (only on an answer): open its notes and append the target on a new line.
6. **Copy**.

The menu is kept inside the window, at least 210px and at most 320px wide, and closes on an outside click, Escape, any scroll, or window blur.

---

## 11. Other features

### 11.1 Copying (Should)

All rich copies write both HTML and plain text, falling back to plain text, then to the toast "Could not copy".
- **Copy answer**: built from the stored text, not the page: paragraphs, real `<ol>` lists and `<pre><code>` blocks for rich editors; the raw text for plain ones. Toast "Answer copied".
- **Copy Q&A**: "Q: <question>" then "A: " and the answer (the question as displayed, so its rewrite if there is one). Toast "Question and answer copied".
- **Copy list** button: in the first row of every numbered list (transcript and rail), shown while the list is hovered. Produces a clean `<ol>` (links kept, bare URLs linked) and "1. item" lines. Toast "List copied".
- **Ctrl+C over a selection that touches a list** produces the same clean content, numbered from where the selection starts. A selection inside one row copies just its text. Buttons, notes, pictures and layout whitespace never enter the clipboard.

### 11.2 Settings dialog

- Opened by ⚙; a modal over a 55% black backdrop, at most 760px wide and 90% of the window high.
- "Additional prompt (sent with every message)": a 5-row textarea (example placeholder: a dialect preference or an assumed skill level). **Save** stores it (capped at 4,000 characters) and says "Saved — applies to the next message."
- "Default prompt frame (read-only)": the frame with its placeholders, in a pre-formatted block.
- Closes with ✕, a backdrop click or Escape.

### 11.3 Live reload

- Every open page holds an event stream to `/api/events`. On each connect the server sends `{type: "hello", boot: <server start time>}`. If a page sees a different boot value than before, the server restarted, and the page reloads itself.
- `POST /api/reload` sends `{type: "reload"}` to every page.
- A comment ping is sent every 25 s to keep the stream open.
- The health endpoint reports the number of connected pages, which the launcher uses to avoid opening a second window (section 14.2).

### 11.4 Claude-in-Browser jump

- Ctrl+click (Cmd+click on Mac, and Ctrl+click arriving as a context-menu event on macOS) on the logo jumps to this project's tile in the user's Claude-in-Browser tool. The whole gesture is cancelled in the capture phase (pointer and mouse down and up, click, auxclick, context menu), so the link and browser defaults never see it. One jump per 500 ms. Plain clicks are untouched. The logo's tooltip gains "Ctrl+click: edit this app in Claude in Browser".
- The page calls `POST /api/cib/focus`. The server reads a launcher token from `<config-dir>/slickrun/token` and posts the project's folder to the local launcher service's "go to Claude-in-Browser tile" endpoint (port from `SLICKRUN_PORT`, default 16012, 20 s timeout). The token never reaches the page.
- If that fails, the page falls back to a fire-and-forget request straight to the Claude-in-Browser host.

### 11.5 Toast

Fixed, bottom centre, panel colour with a border (red border for errors), 13px. Hides after 3.5 s; a new toast replaces the old one.

---

## 12. Data model, persistence and API

### 12.1 Files on disk

| Path (app root) | Contents |
|---|---|
| `data/mygpt.db` | SQLite database (plus its WAL and shared-memory files). |
| `data/images/results/<sha1>.json` | One image-search candidate list per query (12.4). |
| `data/images/<sha1>.<ext>` and `<sha1>.json` | One stored picture and its metadata (12.4). |
| `startup-ui.log` | Server output when started by the launcher. |
| `.mygpt.pid` | The launcher's pidfile. |

The `data/` folder is created on start. Treat it as private: it holds every conversation, every note and the web-search keys.

### 12.2 Database

```
sessions (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT NOT NULL,
  created_at  INTEGER NOT NULL)            -- epoch ms
chats (
  id                 INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id         INTEGER NOT NULL REFERENCES sessions(id),
  title              TEXT NOT NULL,         -- "New chat" until the first message
  claude_session_id  TEXT NOT NULL,         -- UUID
  turns              INTEGER NOT NULL DEFAULT 0,
  created_at         INTEGER NOT NULL,
  updated_at         INTEGER NOT NULL)      -- set on every message
messages (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  chat_id     INTEGER NOT NULL REFERENCES chats(id),
  role        TEXT NOT NULL,                -- user | assistant
  content     TEXT NOT NULL,                -- typed text, or the answer part of a reply
  length      TEXT,                         -- brief | short | long at send time
  created_at  INTEGER NOT NULL,
  rewrite     TEXT,                         -- user messages: the neutral rewrite
  model       TEXT,                         -- assistant messages: model key, e.g. "opus"
  note        TEXT,                         -- the notes column; null = none
  images      TEXT)                         -- JSON [{i, q, n}]; null = none
  index messages_chat on (chat_id, id)
settings (key TEXT PRIMARY KEY, value TEXT NOT NULL)
```

- Session 1 "Unsorted" is inserted if missing on every start.
- `rewrite`, `model`, `note` and `images` were added later; on start each is added if missing, so older databases upgrade in place.
- Settings keys: `extraPrompt`; `search.provider`; `search.<provider>.key`, `search.<provider>.cx`, `search.<provider>.url`.
- Deleting a chat deletes its messages, then the chat.
- Messages are ordered by id.

A message as returned by the API: `id: number`, `chat_id?: number`, `role`, `content: string`, `length: string | null`, `model: string | null`, `rewrite: string | null`, `note: string | null`, `images: [{i: number, q: string, n: number}] | null` (parsed; unparseable JSON reads as null), `created_at: number`.

A chat as returned: the chat row plus `messages: Message[]`. Chat list rows omit `claude_session_id`.

### 12.3 Picture list rules

On save, each entry must have an integer `i` and a non-empty string `q`; `q` is trimmed and cut to 200 characters; `n` becomes a non-negative number (default 0); at most 200 entries. An empty list clears the column.

### 12.4 Image store

Kept for good so a reopened chat never re-runs searches (the image service forgets searches after a day):
- **Candidate list:** file name is the SHA-1 of the lowercased query. Contents: `query: string`, `total: number`, `results: [{image: url, thumbnail: url, title, source: url, width, height}]`. Written only when `total > 0`.
- **Picture:** file name is the SHA-1 of "lowercased query, newline, index, newline, width". The image bytes are stored with an extension from its content type (jpg, png, webp, gif; default jpg), with a sidecar JSON `{contentType, index, total, source, ext}`. When the service moved on to a later index, the picture is stored under both the index asked for and the index used.
- Identical searches in flight at the same time share one upstream request.

### 12.5 HTTP API

All JSON unless noted. Errors are `{error, code}`. Status: 400 for bad requests, 404 for missing items, 503 for an unavailable outside service (codes `socket-down`, `tts-down`, `ddg-down`, `search-down`, `search-auth`, `search-quota`, `no-provider`, `images-down`, `images-failed`), else 500. Request bodies up to 1 MB.

**Health and config:**
- `GET /api/health` → `{ok, pages, socket: {up, url}, tts: {up, url}, images: {up, url}, lengths, models}`. Each `up` is a TCP probe (400–500 ms).
- `GET /api/config` → `{defaultPrompt, extraPrompt, lengths: {brief: {sentences, label}, …}, models: {default: {alias: null, label}, opus: {alias, label}, …}}`.
- `PUT /api/config {extraPrompt}` → `{extraPrompt}`.

**Sessions:**
- `GET /api/sessions` → `[{id, name, created_at, chat_count}]`.
- `POST /api/sessions {name}` → session. 400 'Missing "name"'.
- `PATCH /api/sessions/:id {name}` → session.
- `DELETE /api/sessions/:id` → `{ok}`. 400 for session 1.

**Chats:**
- `GET /api/chats` → `[{id, session_id, title, turns, created_at, updated_at}]`, newest update first.
- `GET /api/chats/search?q=` → `[{chat_id, title, role, snippet, created_at}]`: substring match on message content, newest first, at most 50, snippet the first 160 characters. Empty `q` → `[]`.
- `POST /api/chats {session_id?}` → chat (default session 1, title "New chat", a fresh Claude session id).
- `GET /api/chats/:id` → chat with messages. 404 "No such chat".
- `PATCH /api/chats/:id {title?, session_id?}` → chat. A title is trimmed and cut to 120 characters; blank titles are ignored.
- `DELETE /api/chats/:id` → `{ok}`.

**Messages:**
- `POST /api/chats/:id/messages {text, length?, model?, editOf?}` → an event stream (`text/event-stream`), one JSON object per `data:` line:
  ```
  {type: "user", message}
  {type: "queued", position}
  {type: "text", text}                    -- a chunk, append it
  {type: "retry", error}
  {type: "done", message, rewrite, chat}
  {type: "error", error, code, retryOf}
  ```
  Validation errors (404 chat, 400 text, 404 `editOf`) are plain JSON before the stream starts.
- `PATCH /api/messages/:id {note?, images?}` → the message. 404 "No such message"; 400 if neither field is present.

**Speech:**
- `GET /api/speak?text=&voice=&speed=` → audio, `Cache-Control: public, max-age=86400`, `X-TTS-Cache` passed through. Text trimmed and cut at 800 characters; speed clamped 0.5–2.5 (the page never sends it). Proxies the speech server's render endpoint with format mp3; 30 s timeout.
- `GET /api/voices` → `{defaultVoice, voices: [{id, engine}]}`. The list is cached 5 minutes; the default comes from the speech server's config (null if unavailable).

**Web search:**
- `GET /api/web?q=&count=&fresh=1` → `{provider, providerLabel, query, cached, results: [{title, url, snippet, source, age}], answer, infobox: {title, text, url} | null, news: [...]}`. `q` cut to 300 characters; count at most 20 (Google at most 10). Results are cached in memory for 5 minutes per provider and query (up to 120 entries, oldest dropped); `fresh=1` skips the cache. Provider failures: 401/403 → `search-auth`, 429 → `search-quota`, others and timeouts (12 s) → `search-down`. HTML tags are stripped from titles and snippets; `source` is the host without "www.".
- `GET /api/search/config` → `{provider, active, providers: [{id, label, needs, signup, note, configured, has: {key: boolean, cx?: string, url?: string}}]}`. Keys never leave the server.
- `PUT /api/search/config {provider?, key?, cx?, url?}` → the same shape. An unknown provider is 400. For each field: absent or empty leaves the stored value; `null` clears it.
- `GET /api/ddg?q=` → `{query, webUrl, heading, answer, answerType, abstract, abstractUrl, source, definition, definitionUrl, definitionSource, image, results: [{title, url, icon}], related: [{title, snippet, url, icon, group}]}` from the DuckDuckGo Instant Answer API (8 s timeout, a generic browser-like user agent; nested topic groups are flattened with their group name; relative icon paths made absolute; at most 25 related).
- `GET /api/ddg/suggest?q=` → `[string]`, at most 10; `[]` on any failure. Accepts both shapes the autocomplete endpoint returns.

**Images:**
- `GET /api/images/results?q=&refresh=1` → `{query, total, results, cached, stored?}` (12.4). `q` cut to 200 characters.
- `GET /api/image?q=&i=&w=` → image bytes, `Cache-Control: public, max-age=86400`, `X-Image-Index` (the index used), `X-Image-Total`. Width clamped 80–1600, default 480.
- `POST /api/images/start` → `{ok}`: start the image service ahead of time.

**Other:**
- `GET /api/events` (11.3), `POST /api/reload` → `{reloaded: n}`.
- `POST /api/cib/focus` → `{success: true, …}` or 502 `{success: false, error}` (11.4).
- Static files from `public/`.

### 12.6 Outside services the server calls

| Service | How | Started by this app? |
|---|---|---|
| Claude socket service | WebSocket, one job per connection (6.6) | Yes, via its ensure script, detached; it outlives this app. |
| Speech server | HTTP: render (text, format, speed, voice), voice list, config | No. Errors say how to start it. |
| Image search service | HTTP: result list (query, refresh), one picture (query, index, max width, format jpg; it reports the index used, total and source in headers) | Yes: its own launcher, run detached with `NO_OPEN=1` and **without this app's `PORT` in the environment** (otherwise its launcher checks this app's port, finds it up, and starts nothing). Wait up to 30 s. Search timeout 90 s. Its output is appended to a log in its own folder. |
| Web-search provider | HTTPS with the stored key | n/a |
| DuckDuckGo | Instant Answer API and autocomplete | n/a |
| Local launcher service | HTTP with a token header (11.4) | No |

---

## 13. Visual design conventions

### 13.1 Principles

- **Dark, flat, ChatGPT-like:** charcoal page, darker sidebar and rail, one green accent (the ChatGPT green). No light theme.
- **Square corners everywhere**: buttons, inputs, pills, avatars, menus, code blocks. The only rounding is the scrollbar thumb and the magnifier lens.
- **Numbered, zebra lists everywhere:** chats in each session, chat search results, list items in answers, rail results, related topics, recent searches. Numbers are tabular, right-aligned in a 2-character column at 60% opacity; odd rows get a grey tint at 10%.
- **Thumb-only scrollbars:** transparent track, grey thumb at 45% opacity, 13px, 6px radius with a 2px transparent border. Firefox gets thin scrollbars with the same colours.
- **Hidden until hover**, fading in over 180 ms: session and chat tools, the ▶ button, magnifiers, copy-list buttons, code copy and language, picture bars, the notes hint.
- Line icons are drawn in CSS or small inline SVG (speaker, lines, magnifier lens, two-page copy icon). A few text glyphs remain (▶ ⏸ ■ ✎ × ✕ ⚙ ‹ › ▾ ▸ ●).
- Tooltips on every icon and tool button, saying what a click does.

### 13.2 Type

- System UI stack, 15px, line height 1.5, for everything.
- 14px chat rows; 13px rail, search results, menus, notes, settings labels, toasts, code; 12px meta rows, pills, section labels; 11px picture captions and notes status.
- Section labels (session heads, "NOTES", rail sub-heads, "RECENT SEARCHES") are uppercase with 0.04em letter spacing, muted.
- Code: system monospace, 13px, line height 1.5.

### 13.3 Colour

| Role | Value |
|---|---|
| page, transcript | `#212121` |
| sidebar, rail, settings dialog, code background | `#171717` |
| panel (inputs, buttons, user message, pills, menus) | `#2f2f2f` |
| panel hover, active chat, assistant toast | `#3a3a3a` |
| border | `#3d3d3d` |
| text | `#ececec` |
| muted | `#9a9a9a` |
| accent (primary buttons, active toggles, AI avatar, focus borders, resize handles) | `#10a37f`, hover `#0e8c6d`, text on it white |
| highlight (speaking sentence, reading ▶, notes border, provider warning) | `#f5c542`, text on it `#111` |
| danger (errors, red pill, delete hover, Retry) | `#e5533d` |
| pill up | `#4ade80` |
| proper nouns, rail links | `#7cc4ff`; inside the speaking highlight `#0b3d6b` |
| zebra tint | grey at 10%; closed-notes hover grey at 8% |
| backdrop | black at 55% |
| context-menu shadow | 0 6px 20px black at 45% |
| code tokens | keywords `#c678dd`, strings `#98c379`, comments `#7f848e` italic, numbers `#d19a66`, defined names `#61afef`, decorators `#e5c07b`, builtins `#56b6c2` |

### 13.4 Components

- **Button:** panel fill, 1px border, 6×12px padding; small 4×8px; primary is accent fill and border with white text; disabled at 50%.
- **Length toggle:** a panel strip with 3px padding and 2px gaps; options 4×12px, muted, active accent fill with white text.
- **Icon toggles:** 30×28px, panel fill and border, 17px icon; checked is accent fill with white icon; focus-visible ring 2px accent.
- **Selects:** panel fill and border; voice select at most 180px; speed slider 110px with accent colour; speed value at least 34px, tabular.
- **Pills:** 12px, 2×8px, panel fill; text muted, green when up, red when down.
- **Avatar:** 30px square, 12px bold.
- **▶ button:** 30×22px, transparent with a border, 11px glyph.
- **User message body:** panel fill, 10×14px padding.
- **Meta tools:** 12px, 1px border, 1×7px padding.
- **Magnifier and copy buttons:** 20px square, transparent, muted, text colour on hover.
- **Composer input:** panel fill, border, 10×14px padding, accent border on focus.
- **Edit box textarea:** page colour, accent border, at least 64px.
- **Notes textarea:** see section 8.
- **Context menu:** panel fill, border, 4px vertical padding; items 6×12px, hover lighter panel.
- **Rail answer box:** panel fill, 2px accent left border, 8×10px padding. Rail blocks are separated by a 1px border and 10px spacing.
- **Provider form:** panel box with 10px padding; inputs on the page colour.
- **Blinking cursor:** a "▍" in accent, 1 s steps.
- **App mark:** a speech bubble with a tail at the lower left in accent green, holding a white "play" triangle (64-unit grid). Used as favicon and the 30px sidebar logo.

### 13.5 Layout metrics

- Sidebar 270px default (160px to 60% of the window), 12px padding, 10px gaps. Rail 340px default (220px to 60%), same padding.
- Resize handles 5px, accent on hover or drag; the page disables text selection while dragging.
- Header padding 10×18px, 16px gaps, 1px bottom border.
- Transcript padding 24px top and bottom. Message: 760px body plus a 250px notes column plus 30px, centred, 18px side padding, 12px gap, 18px between messages. The composer matches that width, padded 12×18×18px.
- Empty state 640px wide, 15% of the window from the top.
- Pictures 180px (150px when several), at most 180px high.
- Chat search results at most 40% of the window high; recent searches at most 30%.
- Settings dialog at most 760px wide (92% of the window), 90% high, 18px padding.

---

## 14. Non-functional requirements

### 14.1 Local only, no auth

- The server must bind to `127.0.0.1` on one port (the original uses 17160; pick an unused port and record it). No login; single user.
- Claude access goes through the local `claude` CLI via the socket service, on the machine's existing login. There is no Anthropic API key.
- Web-search keys are stored in the local database (or read from the environment) and never sent to the page.
- The launcher token for the Claude-in-Browser jump is read at request time from the user's config folder and never sent to the page.
- Processes this app may start, all detached: the Claude socket service's ensure script and the image search service's launcher. The app never stops or kills any process.

### 14.2 Launcher convention

The app root has:
- **`startup-ui.sh`**, an idempotent launcher that sources the machine's shared startup-ui helper library (overridable with `STARTUP_UI_LIB`) rather than re-implementing it:
  - no argument: start the server if it is not up, then open the browser;
  - `-f`: force a restart;
  - `--stop`;
  - `--status`: exit 0 if up;
  - `--port`: print the port;
  - `PORT=<n>`: another port;
  - `NO_OPEN=1`: headless.
  Its health path is `/api/health`; the start command runs the server with Node's experimental warnings silenced, detached, logging to `startup-ui.log`.
  **Extra step before sourcing the library:** unless `NO_OPEN` is already set, it asks `/api/health` (1 s timeout) how many pages are connected. If any are, it sets `NO_OPEN=1` and prints that the open tabs will reload themselves, so restarting never opens a second window.
- **`startup-ui.notes.md`**: its first `PORT: <n>` line is machine-read by tooling. It also gives the URL, how to start, stop and check status, the log file, where the data lives, the three outside services (ports, whether this app starts them, how to start them), the web-search key variables, and the live-reload behaviour.

### 14.3 Configuration (environment)

| Variable | Purpose | Default |
|---|---|---|
| PORT | Server port | 17160 |
| CLAUDE_SOCKET_HOST, CLAUDE_SOCKET_PORT, CLAUDE_SOCKET_URL | The Claude socket service | 127.0.0.1, 8787, `ws://host:port` |
| CLAUDE_SOCKET_DIR | Folder holding its ensure script | the first of a few candidate folders that has it (see 16) |
| CLAUDE_SOCKET_TIMEOUT_MS | Per-turn limit | 300000 (5 min) |
| TTS_HOST, TTS_PORT, TTS_URL | The speech server | 127.0.0.1, 4006 |
| TTS_TIMEOUT_MS | Per-sentence render limit | 30000 |
| IMAGES_HOST, IMAGES_PORT, IMAGES_URL | The image search service | 127.0.0.1, 19106 |
| IMAGES_DIR | Its project folder (for its launcher) | a machine-specific path (see 16) |
| IMAGES_TIMEOUT_MS | Image search limit | 90000 |
| IMAGES_STORE | The permanent image store | `data/images` |
| SLICKRUN_PORT | The local launcher service for the jump | 16012 |
| BRAVE_API_KEY, BRAVE_SEARCH_API_KEY, SERPER_API_KEY, GOOGLE_API_KEY, GOOGLE_CX, GOOGLE_CSE_ID, TAVILY_API_KEY, SEARXNG_URL | Provider credentials, used when none is stored | none |
| STARTUP_UI_LIB | The shared launcher library | the machine default |

### 14.4 Robustness

- Old databases gain new columns on start; Unsorted is re-created if missing.
- The socket service is started on demand; a wedged starter never blocks a request for more than 20 s.
- A crashed first turn rotates the Claude session id and retries once; anything else gets a Retry button that never duplicates the question; a reopened chat ending on an unanswered question offers Retry.
- The image service is started on demand; concurrent starts share one attempt.
- Health checks tolerate every outside service being down; pills show which.
- Picture loads are throttled page-wide so they never starve the rest of the page.
- Browser storage reads are wrapped (bad JSON falls back to defaults).
- Live reload survives server restarts without a new window.

### 14.5 Performance

- Answers stream as written; the length frame keeps them short.
- Speech is rendered once per sentence and voice (cached by the speech server and for a day by the browser); the next sentence is preloaded; speed changes need no re-render.
- Web results are cached 5 minutes in memory; images and their result lists are kept on disk for good, so reopened chats never touch the image service.
- A first image search for a query takes a few seconds (a real browser page load); identical concurrent searches are coalesced.

### 14.6 Browser storage keys

| Key | Meaning |
|---|---|
| `length` | Length mode. |
| `model` | Model key. |
| `collapsed` | JSON list of collapsed session ids. |
| `chatId` | The chat last opened. |
| `perLine` | One sentence per line ("1"/"0"). |
| `sideW`, `railW` | Sidebar and rail widths. |
| `railOpen` | Rail shown. |
| `ddgRecent` | JSON list of recent rail searches. |
| `tts.auto`, `tts.voice`, `tts.speed` | Auto-read, voice, speed. |

---

## 15. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton and launcher.** Express on 127.0.0.1 serving static files; `/api/health`; `startup-ui.sh` and its notes file; the database with sessions, chats, messages and settings.

**M2. Chat.** The socket client with auto-start; the prompt frame and reply split; the streaming turn endpoint and client; rendering into sentences, lists and code; length toggle and model select; titles from the first message.

Exit: a multi-turn chat with short, streamed answers and rewrites.

**M3. Sidebar.** Sessions with Unsorted, collapse, rename, delete; chats with move (select and drag), rename, delete; search previous chats; reopening the last chat; `?q=`.

**M4. Read-aloud.** The speech proxy and voice list; the sentence queue with preload; highlighting, click-to-play, pause and resume, speed and voice, auto-read, per-line mode; status pills.

**M5. Recovery and editing.** Edit and rewind with session rotation; automatic retry; Retry buttons for live and reopened dead turns.

**M6. Notes and copying.** The notes column; copy answer, Q&A, list, code and Ctrl+C list clean-up; proper-noun marking; magnifiers.

**M7. Search rail.** DuckDuckGo instant answers and suggestions; the provider layer, config form and cache; recent searches; resize; the context menu.

**M8. Pictures.** The image proxy with auto-start, coalescing and the permanent store; picture blocks, paging, edit, remove; Images, 3× and Image; the two-lane throttle; save and restore.

**M9. Polish.** Settings dialog with the extra prompt; live reload; the Claude-in-Browser jump; focus return to the composer.

---

## 16. Known oddities not to copy

- **The server listens on every interface.** It is started without a host, so it is reachable from the network, and nothing checks the `Host` or `Origin` header. It exposes every conversation and can spend web-search quota. Bind to `127.0.0.1` and check both headers.
- **3× pictures collapse on reopen.** The page saves a slot number `k` with each picture, but the server keeps only `i`, `q` and `n`, so on reopen all three slots of a line restore into the same block and only the last survives. Store `k` too.
- **Turns are not serialised per chat.** "One turn at a time" is enforced only inside one tab. Two tabs, or a tab plus an external `?q=` call, can run turns on the same Claude session at once, which can crash or interleave. Hold a per-chat lock on the server.
- **Rewind keeps Claude's memory of dropped turns.** After editing a question in the middle of a chat, the same Claude session is resumed, so Claude still remembers the answers that were deleted from the page. Either rotate the session and replay the kept turns, or say so in the UI.
- **The rewrite line flashes while streaming.** Until "ANSWER:" arrives, the streaming text shows the raw "REWRITE: …" line. Hide everything before the answer marker until it appears.
- **Hard-coded machine paths:** the project folder for the Claude-in-Browser jump (server and client), the first candidate for the Claude socket folder, the speech server's start command in an error message, and the image service's folder. Read them from configuration.
- **Native dialogs.** New session, rename, delete confirmations and the picture "edit" query use the browser's `prompt` and `confirm`. Use in-app dialogs.
- **Moving a chat to a session that does not exist** is accepted without a check; the chat then vanishes from the sidebar (it is only listed under existing sessions). Validate `session_id`, and list orphans under Unsorted.
- **The image store grows forever.** Nothing is ever removed, not even when a chat is deleted. Prune entries no message refers to, or cap the store.
- **Chat search does not escape `%` and `_`**, so they act as wildcards. Escape them, or use full-text search.
- **Model and length lists are duplicated.** The server defines them and serves them from `/api/config` and `/api/health`, but the page hard-codes its own options and labels. Build the controls from the server's list.
- **Unused surface.** The speak endpoint's `speed` parameter, the results `refresh` flag and `POST /api/images/start` are never used by the page. Drop them or use them.
- **Web-search keys are stored in plain text** in the database next to the conversations. Acceptable locally, but say so, and prefer the environment or the OS keychain.
- **No foreign-key enforcement or cascades**; deletes are done by hand in two statements without a transaction. Turn on foreign keys with cascading deletes, or wrap the two statements in a transaction.
- **Overlapping CSS.** `:root` and `.msg` are each defined twice, the later block overriding the first (the message width changed when notes arrived). Keep one rule per component, built from tokens.
- **Two separate Escape handlers** (Settings and speech) plus the menu's own; one Escape both closes Settings and pauses reading. Route Escape to the topmost thing only.
