# Book Tutor: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

The original lives in a folder called `TTSLiteLearnBook` and its package is named `ttslite-tutor`. The name shown to the user, in the page title and the header, is **Book Tutor**.

---

## 1. Purpose and users

### 1.1 What it is

Book Tutor is a local, single-user web app that turns a book into a spoken, one-to-one lesson. You pick a book and a chapter from your own library. The app then runs a tutoring session out loud:
- a **tutor voice** introduces the chapter and asks what you want to learn from it;
- it checks whether the chapter actually covers that, and points you at the sections that do;
- you tick the sections you already know, and those are skipped;
- a different **book voice** reads the remaining text aloud, paragraph by paragraph, with the current paragraph highlighted on screen;
- at regular stops the tutor gives a short spoken recap and asks one review question, which it scores out of ten and corrects;
- optionally, in **forced notes mode**, it stops every few paragraphs and asks you to summarise what you just heard in one or two sentences, and scores that too;
- at the end it gives a spoken chapter summary and offers a five-question multiple-choice pop quiz.

You answer by typing, or by speaking into the browser's speech recognition where available.

Tagline shown in the header: "If books could talk and teach you what they say".

The app owns no books and no audio engine. It depends on three local companion services:
- a **library service** that holds processed books and serves chapter HTML;
- a **TTS service** that turns text into speech with named voices;
- a **Claude socket service** that runs prompts through the local Claude Code login (no API key).

It also ships an **eval harness**: scripted learners run whole sessions without audio, and the transcript is checked against expected behaviour (section 12).

### 1.2 Users

- **The learner** is the only user: someone who wants to learn from a non-fiction book (the sample data is a fraud-prevention textbook) by listening rather than reading, while being kept honest by questions.
- **The developer** of the app uses the eval harness to check that the tutoring flow still behaves after changes to prompts or flow.

There are no accounts, no auth and no multi-user features. Everything runs on localhost.

### 1.3 Goals

1. Go from "pick a chapter" to a spoken lesson in one click, with no preparation by the user.
2. Teach only what the learner wants and does not already know: goal matching plus skipping known sections.
3. Keep the learner active: frequent recaps, scored review questions, optional forced summaries, a closing quiz.
4. Two clearly different voices, so it is always obvious whether the tutor or the book is speaking.
5. Feel responsive: tutor responses that can be predicted (the chapter scan, the next recap, the wrap-up) are fetched ahead of time and cached, and the next paragraph's audio is preloaded.
6. Make the tutoring flow testable end to end without audio or a human, with recorded model replies so reruns are fast and free.

### 1.4 Non-goals

- Importing, converting or storing books. The library service does that.
- Synthesising speech. The TTS service does that.
- Persisting sessions, progress or history. A session lives only in the open browser tab; reloading the page loses it.
- Spaced repetition, flashcards, or progress across chapters.
- Multiple users, sharing, hosting.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Library service** | A separate local app (called "pojo" in the original's comments, part of TTSLite) that lists processed books and returns each chapter as HTML whose sentences are wrapped in elements carrying a `data-sentence` index. Default URL `http://localhost:4005`. |
| **TTS service** | A separate local app (TTSServer) that returns speech audio for a text and voice, and lists its voices. Default URL `http://localhost:4006`. |
| **Claude socket service** | A separate local WebSocket service (ClaudeInBrowserSocket) that runs one prompt at a time through the `claude` CLI and streams the result back. Default `ws://127.0.0.1:8787`. |
| **Book** | A library entry: id, title, author, slug, and a list of chapters. |
| **Chapter** | One chapter of a book, fetched as HTML and turned into **blocks** and **sections**. Chapters are identified by their index (0-based) in the book. |
| **Block** | One readable unit of a chapter: a heading (`h`) or a paragraph-like item (`p`). Paragraph-like items include list items, preformatted code, definition terms and descriptions. Blocks are numbered 0…n−1 in document order. |
| **Label block** | A heading that is really a caption (Figure, Table, Example, Listing) or the title of a note, tip, warning or sidebar box. It is treated as a paragraph, styled as a small bold label, and not counted as a paragraph for notes cadence. |
| **Code block** | A block from preformatted text. It is shown on screen but never read aloud. |
| **Section** | A contiguous run of blocks, starting at a sub-heading. Sections are the unit the learner can skip, and every section ends in a checkpoint. Sections are numbered 0…n−1 internally and shown 1-based. |
| **Scan** | The tutor's one-off overview of a chapter: a spoken overview, a one-line summary and key concepts per section, and the chapter's key concepts. Cached on disk. |
| **Goal** | Free text the learner types in answer to "What do you want to learn from this chapter?" |
| **Relevant sections** | The sections the tutor says directly teach the goal, most relevant first. |
| **Known sections** | The sections the learner ticks as already known. Their blocks are skipped. |
| **Segment** | A stretch of reading inside one kept section that ends in a checkpoint. A section longer than the recap interval is split into roughly equal segments. |
| **Checkpoint** | The stop at the end of each segment: a spoken recap plus one scored review question (or just a Continue button when review questions are off). |
| **Notes stop** | In forced notes mode, a stop inside a segment every N paragraphs where the learner writes a one-or-two sentence summary, which is scored. |
| **Wrap-up** | The end of the session: chapter summary, pop quiz offer, quiz, closing line. |
| **Ask** | A moment where the session waits for the learner. Each ask has a **purpose** (goal, known, notes, review, continue, quiz-offer, quiz) and a **kind** (text, sections, choice, continue). |
| **Trace** | The ordered event record of a session (says, reads, asks, answers, results, end). The UI does not show it; the eval harness reads it. |
| **Reader voice / Tutor voice** | The two TTS voices. Defaults: `af_heart` for the book, `bm_george` for the tutor. |
| **Template (eval)** | A JSON file describing one scripted session: book, chapter, settings, how the learner behaves, and the checks to apply. |
| **Cassette** | The eval harness's on-disk recording of every HTTP and model reply, replayed on later runs. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node (24 or later, for the built-in global `fetch` and `WebSocket`) with Express 5, plain CommonJS JavaScript. One process on one port.
- **HTML parsing:** `node-html-parser` on the server, to split chapter HTML into blocks.
- **Client:** React 18 and TypeScript, built by Vite into `client/dist`. The server serves the built files and falls back to `index.html` for any other path. There is no router.
- **Client dev mode (optional):** Vite's own dev server on the next port up, proxying `/api` and `/tts` to the Express server.
- **No database.** The only server-side persistence is a JSON cache file per scanned chapter (section 13.1). Settings live in browser local storage.
- **Model access:** the Claude socket service, over a WebSocket, one connection per prompt. No Anthropic SDK and no API key.
- **Speech out:** HTML audio elements playing MP3s fetched through the server's `/tts` proxy.
- **Speech in:** the browser's Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`), only where the browser has it.
- **Evals:** TypeScript run with `tsx`, importing the client's session module directly so the eval drives the exact same flow code as the browser.
- **Fonts:** system fonts only (no web fonts). Book text in Georgia.

Module layout (suggested):
- `server/index`: routes, the `/tts` proxy, static files, eval report hosting.
- `server/book`: library access, HTML → blocks, blocks → sections, the chapter cache, passage text.
- `server/tutor`: the six tutor prompts, the persona, JSON extraction, memoisation, the scan disk cache.
- `server/llm-socket`: the Claude socket client and its auto-start.
- `client/src/api`: typed fetch helpers and the shared data types.
- `client/src/speaker`: audio playback with prefetch, pause, skip, stop.
- `client/src/session`: the tutoring script as one async function, with observable state and a trace.
- `client/src/App`: the Setup screen, the Session screen, the ask box, the section picker.
- `evals/`: runner, scripted learner, checks, renderer, cassette, templates.

Key design choice (Must): the whole tutoring flow is **one linear async script** in the client. It speaks, reads, and awaits the learner's answers as promises. The UI only observes the session's state and resolves its current ask. The script depends on a small speaker interface (speak, prefetch, pause, resume, skip, stop, rate), so the eval harness can swap in a silent speaker and run the identical flow.

---

## 4. Information architecture

### 4.1 Overall layout

A full-height column, 100% of the viewport. The page itself does not scroll; panes scroll on their own.

1. **Header bar**, full width.
2. **Main area**, which shows exactly one of two screens:
   - the **Setup screen** when no session is running;
   - the **Session screen** while a session exists (running, finished or failed).

### 4.2 Navigation model

- There are no URLs or hash routes beyond `/`. The screen is held in memory.
- Starting a session (clicking a chapter) switches to the Session screen.
- **End session** (header) or **Pick another chapter** (after a session finishes) stops the session and returns to Setup.
- Returning to Setup reloads the book list and forgets the selected book.
- Reloading the browser tab always lands on Setup. Nothing about a session survives.

### 4.3 Header bar

- Left: the app name **Book Tutor** in bold, slightly larger than body text (1.1em), then the tagline "If books could talk and teach you what they say" in muted italic, 12px to its right.
- Right: an **End session** button (ghost style), shown only while a session exists.
- Padding 10×20px, a bottom border, panel background.
- Should: an app logo at the top left and a favicon (the original has neither; see section 18).

---

## 5. Setup screen

Three panels side by side, in a grid of 1.2fr / 1fr / 1fr, with 16px gaps and 16px padding. Each panel scrolls on its own. Below 900px wide the panels stack in one column, each capped at 60% of the viewport height, and the whole screen scrolls.

### 5.1 Panel 1: "1. Pick a book"

- Heading "1. Pick a book".
- A search field, placeholder "Search your library…".
- An error line in red if the library cannot be reached: "Library: <message>".
- A numbered list of books (decimal numbers, zebra rows). Each row shows:
  - the title, on its own line;
  - the author in muted small text, if there is one.
- Filtering: case-insensitive substring match on "title author". Only the first 200 matches are shown.
- Order: as the server returns them, which is most recently opened first (section 13.4).
- Clicking a row selects it (2px accent outline), clears the previous book's chapters, and fetches the book's details. Hovering a row shows a 1px accent outline.
- Books with no processed sentences are left out by the server.

### 5.2 Panel 2: "2. Pick a chapter"

- Heading "2. Pick a chapter".
- With no book chosen: muted text "Choose a book first."
- With a book chosen: a numbered list of its chapters, numbered starting from 0. Only chapters with more than 5 sentences are listed (this hides title pages, dedications and similar stubs).
- Each row shows the chapter title and, muted below it, "N words" (number formatted with thousands separators) or, if the word count is missing, "N sentences".
- **Clicking a chapter starts a session immediately** with the current settings. There is no confirm step and no separate Start button.
- If fetching the book fails, the error appears in panel 1's error line.

### 5.3 Panel 3: "Tutor settings"

All settings save to browser local storage on every change and are restored on load (merged over the defaults, so new settings get their default). Settings changed while a session runs do not affect that session; there is no way to change them mid-session.

| Control | Setting | Range / default | Notes |
|---|---|---|---|
| **Book voice** select | readerVoice | default `af_heart` | |
| **Tutor voice** select | tutorVoice | default `bm_george` | |
| **Speed** slider, with "1.00×" readout | rate | 0.7–1.6 in steps of 0.05; default 1 | Readout uses tabular figures, two decimals. |
| "**Recap every** [n] paragraphs (and at each section end)" | checkpointEvery | 3–40; default 10 | An empty or zero value becomes 10. |
| Checkbox "**Ask a scored review question at each recap**" | reviewQuestions | default on | Off: checkpoints become plain Continue stops. |
| Checkbox "**Forced notes mode: summarise in 1–2 sentences every** [n] **paragraphs**" | forcedNotes, notesEvery | off; 2–10, default 3 | The number field sits inline in the label. An empty or zero value becomes 3. |

Voice selects:
- Options come from the TTS service's voice list, keeping only voices whose language is English (`en`) or unspecified.
- Each option reads "<voice id>" or "<voice id> (<gender>)".
- If the saved voice is not in the list (for example the TTS service is down), it is still shown as the first option, so the select never loses its value.
- A failure to load voices is silent.

Layout: each control is a row (label, control, trailing text) that wraps; selects fill the remaining width; number fields are 4.5em wide; panel 3 has 12px gaps between controls.

---

## 6. Session screen

Two columns: the **book pane** (flexible) and the **tutor pane** (420px). Below 900px they stack, each taking half the height, with the tutor pane below the book.

### 6.1 Book pane

Shows the whole chapter, including skipped parts, so the learner sees where they are.

**Before the chapter loads:** muted "Loading…".

**Head row** (system font, 0.85rem, space-between):
- left: the book title, muted;
- right: a link **Open in reader**, in accent colour, opening the library service's own reader at this chapter in a new tab. The URL is `<library URL>/reader/<book slug or id>?chapter=<index>`.

**Blocks**, in order:
- Before the first block of each section, a **section marker**: "SECTION N" (1-based), plus " · matches your goal" if the section is relevant, plus " · skipped" if it was skipped. It is uppercase, 0.72rem, letter-spaced 0.06em, muted, with a 1px top rule and 1.6em above it. When the section is relevant, the marker turns accent colour and semi-bold.
- **Paragraphs:** serif (Georgia, falling back to Iowan Old Style, then serif), 1.08rem, line height 1.75, 0.9em below, padding 2×8px, rounded 6px.
- **Headings:** system sans-serif, weight 650, 1.2em above and 0.5em below. Level 1 is 1.5em, level 2 is 1.25em, levels 3–6 are 1.05em.
- **Label blocks:** system sans-serif, weight 600, 0.9em.
- **Code blocks:** monospace, 0.85em, whitespace preserved with wrapping, zebra background.

**Reading states** (fade over 0.2s):
- already read: 70% opacity;
- skipped (in a known section): 30% opacity;
- current block (being read): pale yellow highlight background, full opacity.

**Auto-scroll:** whenever the current block changes, scroll it smoothly to the vertical centre of the pane. The pane has a large bottom padding (40% of the viewport height) so the last paragraphs can also reach the centre. Side padding is 48px (16px on narrow screens, with 20% bottom padding).

The blocks are not clickable. There is no click-to-jump.

### 6.2 Tutor pane

A column with a left border and panel background, in three parts.

**Tutor head** (padding 12×14px, bottom border):
- Left: the chapter title in semi-bold (or "Tutor" before it loads). Below it, in muted small text, the status:
  - "Tutor speaking" while the tutor voice plays;
  - "Reading" while the book voice plays;
  - otherwise the raw phase name (loading, intro, reading, checkpoint, notes, wrap, quiz, done, error);
  - followed by " · review avg X.X/10" once any review or notes score exists (the mean of all review and notes scores, one decimal).
- Right: two buttons:
  - **Pause**, disabled when nothing is speaking; when paused it becomes **Resume**;
  - **Skip**, disabled when nothing is speaking. It ends the current utterance early, and that counts as finished (a skipped paragraph is marked read).

**Log** (scrolls; 14px padding; 10px gap between messages). A chat transcript of the session:
- **Tutor messages:** left-aligned bubbles in the tutor tint, max 92% wide, rounded 10px, padding 9×12px, line height 1.5. A message may have a **tag line** above the text: small uppercase muted (Recap, Review, Notes, Quiz, Chapter summary), followed by a **score** "S/10" (or "S/N" for the quiz total) in bold, coloured by band. Bands use the score scaled to ten: 8 or more is good (green), 5 to 7.9 is ok (amber), below 5 is low (red).
- **User messages:** right-aligned bubbles in the user tint.
- **Notes:** centred, muted, 0.88em, no bubble. Used for "Skipping N section(s)." and "Model summary: <text>".
- **Busy line:** while the session waits on the server, an italic muted line with the busy label (for example "Scanning the chapter…") that pulses (opacity to 40% and back over 1.4s).
- **Error line:** in red, "Something went wrong: <message>", when the session fails.
- The log scrolls smoothly to the bottom whenever a message is added, the ask changes, or the busy label changes.

What gets logged (Must):
- every tutor utterance, with its tag and score where it has one;
- the learner's typed goals, notes summaries, review answers, and the text of each chosen quiz answer;
- not logged: the section-picker answer, Continue clicks, the quiz offer choice.

**Ask area** (top border, padding 12×14px, 8px gap). Hidden entirely when empty. It shows the current ask (section 6.3). When the session is done it shows a primary button **Pick another chapter**, which ends the session and returns to Setup.

### 6.3 Ask box

The ask box renders the session's current ask by kind. Its text field is cleared whenever a new ask appears.

**Text ask** (goal, notes, review):
- The prompt in semi-bold.
- A 3-row textarea (vertically resizable, full width), auto-focused, with the ask's placeholder.
- **Enter** sends; **Shift+Enter** inserts a new line.
- Buttons, in a wrapping row with 8px gaps:
  - **Send** (primary), disabled while the trimmed text is empty. Sends the trimmed text.
  - **Speak**, shown only if the browser supports speech recognition. Clicking starts listening; the button reads **Stop listening** with a red border and text until recognition ends. Recognition is US English, single utterance, with interim results. The transcript is appended to whatever text was already in the field (with a space) and updates live. Clicking while listening stops it. The learner still presses Send.
  - The skip button (ghost style), labelled by the ask: "Just read the whole chapter" (goal), "Skip this one" (notes), "Skip question" (review).

**Choice ask** (quiz offer, quiz questions):
- The prompt in semi-bold.
- A numbered list of full-width, left-aligned buttons, one per choice, 6px apart. Clicking answers with the choice's index.

**Continue ask:** a single primary button with the ask's label ("Continue reading"), auto-focused, so Enter or Space continues.

**Sections ask** (known sections): the ask area shows only the prompt; the real control is the section picker overlay (section 6.4).

### 6.4 Section picker overlay

A modal shown while the "known sections" ask is open.

- A full-screen backdrop of 35% black, the dialog centred, with 16px of space around it.
- The dialog: panel background, rounded 14px, padding 18×20px, up to 720px wide and 88% of the viewport high, with its list scrolling.
- Heading: the prompt, "Do you already know any of these? Tick them and I will skip those sections."
- A numbered list of every section in the chapter (1-based numbering, zebra rows). Each row has:
  - a checkbox;
  - the section title;
  - a small pill "matches your goal" (accent text and border, fully rounded) if the section is relevant;
  - the scan's one-sentence summary of the section, muted, on its own line.
- Clicking anywhere on a row toggles it. Ticked rows show the title struck through and muted.
- Nothing is ticked at first.
- Buttons:
  - primary: "Skip N and start reading" when N > 0 are ticked, otherwise "I know none of these — start reading". This answers with the ticked section ids.
  - "Only the sections that match my goal", shown only when there are relevant sections. It ticks every section that is not relevant (and unticks the relevant ones). It does not submit; the learner still presses the primary button.
- The overlay cannot be dismissed any other way (no close button, no Escape, no backdrop click), except by ending the session from the header.

---

## 7. The tutoring session

### 7.1 Shape

A session is created with a book id, a chapter index, a copy of the settings, and a speaker. Calling **run** executes the script below from start to finish. The session exposes:

- **state** (observable; the UI subscribes and re-renders on every change):
  - `phase: 'loading' | 'intro' | 'reading' | 'checkpoint' | 'notes' | 'wrap' | 'quiz' | 'done' | 'error'`
  - `chapter: Chapter` (once loaded)
  - `scan: Scan` (once loaded)
  - `log: LogEntry[]`: tutor, user and note entries (section 6.2)
  - `ask: Ask | none`: what the session is waiting for
  - `busy: string | none`: the label shown while waiting on the server
  - `speaking: 'tutor' | 'reader' | none`
  - `current: number | none`: the block being read
  - `skipped: set of block indexes`
  - `read: set of block indexes`
  - `relevant: section ids`
  - `paused: boolean`
  - `scores: {kind: 'review' | 'notes' | 'quiz', score, max}[]`
  - `error: string | none`
- **trace**: the ordered event list (section 7.7).
- **controls**:
  - `respond(value)`: resolves the current ask with a value and clears it. A special SKIP value means the skip button was pressed.
  - `pause()`, `resume()`, `skipUtterance()`: passed to the speaker.
  - `stop()`: aborts the session. The speaker stops, the pending ask is rejected, and any further step throws an "aborted" error, which ends the script silently (no error phase).

Script primitives (Must):
- **say(text, {tag?, score?, max?})**: log a tutor message, set speaking = tutor, speak it in the tutor voice, wait until it finishes (or is skipped), then clear speaking.
- **ask(ask)**: set the ask and wait for the learner's response.
- **busy(label, request)**: show the busy label while a server request runs.
- **readBlock(i, next)**: set current = i and speaking = reader; preload the audio of the next block to be read; speak block i in the reader voice (code blocks are silent); then add i to the read set and clear speaking.

Any error other than an abort sets phase = error with its message, clears busy, and ends the script. There is no retry; the learner ends the session and starts again.

### 7.2 Step 1: open and introduce

1. busy "Opening chapter…": fetch the chapter (blocks and sections).
2. busy "Scanning the chapter…": fetch the scan. Set phase = intro.
3. say: `Let's look at "<chapter title>". <scan overview>`

### 7.3 Step 2: find the learner's goal

Loop:
1. ask (text, purpose goal): prompt "What do you want to learn from this chapter?" (on later rounds "Try something else — what would you like to learn?"), placeholder "e.g. a concept, a question, a skill…", skip label "Just read the whole chapter".
2. If skipped: leave the loop with no relevant sections.
3. Log the goal as a user message.
4. busy "Checking the chapter…": ask the server to match the goal (section 11.4).
5. say the match's spoken reply.
6. If the chapter covers it: relevant = the match's relevant sections; leave the loop.
7. Otherwise loop again with the "Try something else" prompt.

There is no limit on the number of rounds. The learner can always break out with "Just read the whole chapter".

Then set the relevant sections in state, so the book pane marks them.

### 7.4 Step 3: skip what they know

1. ask (sections, purpose known), with the relevant section ids. The UI shows the section picker (section 6.4). The answer is the list of known section ids.
2. Mark every block of every known section as skipped.
3. Kept sections = all sections not known.
4. **If nothing is kept:** say "You already know everything in this chapter, so there is nothing left for me to teach here. Pick another chapter when you are ready." and finish the session (phase done). No reading, no wrap-up, no quiz.
5. If some sections were known, log a note "Skipping N section." / "Skipping N sections."

### 7.5 Step 4: read with stops

1. Build the reading plan from the kept sections (section 8.1).
2. say "Great, let's start reading." if every section is kept, otherwise "Great, I'll read the N section(s) you don't know yet."
3. Set phase = reading.
4. For each segment:
   - **Warm the cache** without waiting: if review questions are on, request this segment's checkpoint; if this is the last segment, request the wrap-up for the kept sections. Failures are ignored.
   - Read each block of the segment in turn (readBlock), passing the next block in the overall reading order for audio preloading.
   - **Forced notes** (if on): after each block, count it if it is a paragraph and not a label. When the count reaches the notes interval and this is not the segment's last block, run a **notes stop** for the blocks read since the last notes stop (or the segment start), then reset the count and set phase = reading. The count resets at the start of every segment.
   - At the end of the segment, run a **checkpoint** for the whole segment (section 8.2), passing whether it is the last segment. Then set phase = reading.
5. Clear current.

### 7.6 Step 5: wrap up

1. Set phase = wrap.
2. busy "Summarising the chapter…": fetch the wrap-up for the kept sections (usually already cached by the warm-up).
3. say "That's the end of the chapter. <summary>" with tag "Chapter summary".
4. ask (choice, purpose quiz-offer): prompt "Want a quick pop quiz?", choices "Pop quiz" and "No thanks, finish".
5. If "Pop quiz" was chosen and the wrap-up has quiz items, run the quiz (section 8.4).
6. say the closing line:
   - with no review or notes scores: "Nice work finishing the chapter. See you next time."
   - otherwise: "Nice work. Your review answers averaged X.X out of ten. See you next time." (the mean of review and notes scores, one decimal; quiz scores are excluded).
7. Phase = done.

### 7.7 Trace

Every session records an ordered trace. The UI does not show it, but it is the contract the eval harness checks (section 12), so it Must be kept exactly.

| Event | Fields | When |
|---|---|---|
| say | `text, voice, tag?, score?, max?` | Each tutor utterance, before it is spoken. |
| read | `i (block), voice, section (id, or −1)` | Each block, before it is spoken. |
| ask | `purpose, kind, prompt (or the label for continue), choices?, meta?` | Each ask. |
| answer | `purpose, value` (SKIP recorded as the string "SKIP") | Each response. |
| result | `name: goal / known / plan / grade / notes / wrap`, `data` | After each server decision: the goal match plus the goal text; the known ids; the plan's segments; each grade plus its range and answer; each notes grade plus its range and summary; the wrap-up. |
| end | `phase: done / error, error?` | When the script ends (not on abort). |

Ask meta: `{from?, to?, question?, answerKey?, correct?}`. Notes asks carry from/to. Review asks carry from/to, the question and the answer key. Quiz asks carry the correct choice index.

---

## 8. Reading plan, checkpoints, notes and quiz

### 8.1 Reading plan

Kept sections are split into **segments** so the learner is never read more than about `checkpointEvery` paragraphs without a stop, and no segment is a tiny tail.

For each kept section, in chapter order:
1. Count its paragraph blocks (kind p, which here includes labels and code), call it total.
2. Number of chunks = ceiling(total ÷ checkpointEvery), at least 1. Chunk size = ceiling(total ÷ chunks).
3. Walk the section's blocks, counting paragraphs. Close a segment at the section's last block, or when the count reaches the chunk size and at least one more paragraph remains in the section. Headings never close a segment by themselves.
4. Each segment records `from` and `to` block indexes and the section title.

Every section therefore ends in a checkpoint, and long sections get evenly spaced ones. Example: 23 paragraphs with an interval of 10 → 3 chunks of up to 8.

The reading order is the concatenation of all segments' blocks. Skipped sections' blocks never appear in it.

### 8.2 Checkpoint

Run at the end of each segment. Phase = checkpoint.

**Review questions off:**
- If this is not the last segment, ask (continue) "Continue reading". Otherwise do nothing.

**Review questions on:**
1. busy "Preparing a quick review…": fetch the checkpoint for the segment's block range (usually already cached).
2. say "Quick recap of <section title>. <recap>" with tag "Recap".
3. ask (text, purpose review): the prompt is the review question; placeholder "Your answer…"; skip label "Skip question".
4. If answered:
   - log the answer;
   - busy "Scoring your answer…": grade it (section 11.6);
   - record a review score out of 10;
   - say the grade's spoken reply with tag "Review" and the score.
5. If this is not the last segment, ask (continue) "Continue reading".

The recap is always spoken before the question.

### 8.3 Notes stop (forced notes mode)

Phase = notes.
1. ask (text, purpose notes): prompt "Notes time: in one or two sentences, what did you just hear?", placeholder "Your summary…", skip label "Skip this one".
2. If skipped, return to reading.
3. Log the summary.
4. busy "Checking your summary…": grade it against the blocks since the last stop (section 11.7).
5. Record a notes score out of 10.
6. say the spoken reply with tag "Notes" and the score.
7. If the summary was judged inaccurate and a model summary was given, log a note "Model summary: <text>".

Notes stops never land on a segment's last block; the checkpoint takes that place.

### 8.4 Pop quiz

Phase = quiz. For each quiz item (normally five), numbered from 1:
1. say "Question n. <question>" with tag "Quiz".
2. ask (choice, purpose quiz) with the question as prompt and its four choices.
3. Log the chosen choice's text.
4. If correct, say "Correct. <why>". Otherwise say "Not quite. The answer is: <correct choice>. <why>".

Then record a quiz score (right out of total) and say "You got R out of N." with tag "Quiz" and score R/N.

---

## 9. Speech

### 9.1 Speech out (speaker)

All audio goes through one speaker object per session, playing one utterance at a time on a single audio element.

**Loading an utterance:**
- Request `GET /tts/api/tts?text=<text>&voice=<voice>&format=mp3&useCache=true` (proxied to the TTS service).
- A non-OK reply is an error "TTS failed (<status>)".
- The audio is kept as an in-memory blob URL, cached by voice plus text.
- The cache holds at most 24 entries; the oldest is evicted and its URL released.
- A failed load is removed from the cache so it can be retried.

**Prefetch:** start loading an utterance and ignore failures. The session prefetches the next block to be read while the current one plays. Tutor lines are not prefetched.

**speak(text, voice):**
1. Fail with "aborted" if the speaker is stopped.
2. Wait for the audio to load. A load failure propagates, and the session then fails (so a TTS outage ends the session with an error).
3. While paused, wait.
4. Play at the session's playback rate (the browser speeds up the clip; the TTS service always renders at normal speed).
5. Resolve when the clip ends, errors, cannot start playing, or is skipped. A broken clip must never wedge the session.

**pause():** pause the audio, set paused, notify the session (which updates its paused state). **resume():** clear paused, resume the current clip if one is mid-play, release anything waiting to start, notify. Pausing between utterances holds the next one until resume.

**skip():** pause the audio and resolve the current utterance as finished.

**stop():** mark stopped, pause, reject the current utterance with "aborted", release waiters, release every cached blob URL and clear the cache.

### 9.2 Voices

- `GET /tts/api/voices` returns a list of voices: `{id: string, gender?: string, language?: string, engine?: string}`.
- The tutor and book voices should differ. Nothing enforces this, but the eval check `voices` expects it.

### 9.3 Speech in

- Only in text asks, only where the browser provides speech recognition (Chrome and Edge in practice).
- US English, interim results on, not continuous: one utterance per click.
- The recognised text is appended to the existing field text and shown live. It is never sent automatically.

---

## 10. Chapter ingestion: blocks and sections

The server turns the library's chapter HTML into blocks and sections. This logic decides what is read, where checkpoints fall, and what the learner can skip, so it Must be reproduced closely.

### 10.1 HTML to blocks

1. Parse the chapter HTML, keeping preformatted text as raw text and ignoring script and style.
2. Select, in document order, every `h1`–`h6`, `p`, `li`, `pre`, `dd` and `dt`.
3. Skip any selected element that contains another selected element. The innermost wins, so a list item wrapping paragraphs is not read twice.
4. Text = the element's text with all whitespace collapsed to single spaces and trimmed. Skip it if it contains no letter or digit (in any script).
5. **Label headings:** a heading is a label, not a structural heading, if its text starts with "Figure", "Table", "Example" or "Listing" followed by a space and a digit or capital letter, or if it sits inside an `aside` or an element whose `data-type` is note, tip, warning, caution, sidebar or important.
6. Each block records:
   - `i: number`: position, 0-based;
   - `kind: 'h' | 'p'`: structural headings are h; everything else, including label headings, is p;
   - `level: number`: 1–6 for structural headings, 0 otherwise;
   - `label: boolean?`: true for label headings;
   - `code: boolean`: true for `pre`;
   - `text: string`;
   - `sentence: number | null`: the `data-sentence` attribute of the first descendant that has one (the library's sentence index), or null. Not used by the UI today.

### 10.2 Blocks to sections

1. Top level = the smallest heading level among structural headings (0 if there are none).
2. A heading **starts a new section** if it is not the first block and either its level is deeper than the top level, or there is more than one heading at the top level.
3. The first section starts at block 0 and is titled with the chapter title (or "Introduction" if the chapter has no title). Each later section is titled with its heading's text and starts at that heading.
4. Each section ends just before the next one starts; the last ends at the last block.
5. **No usable headings:** if this yields one section or fewer, and the chapter has more than 22 blocks (1.5 × 15), split it instead into "Part 1", "Part 2", … of 15 blocks each.
6. **Merge short sections:** a section with fewer than 2 paragraph blocks is folded into the previous section.
7. **Leading stub:** if, after merging, the first section still has fewer than 2 paragraphs and there is another section, the second section is extended back to block 0 and the first is dropped (so the chapter title heading belongs to whatever follows).
8. Number the resulting sections 0…n−1.

Each section: `{id: number, title: string, start: number, end: number}` (inclusive block indexes).

### 10.3 Passage text

When a block range is sent to the model, it is rendered as plain text: blocks joined by blank lines, with structural headings prefixed by "## " so the model sees the structure.

### 10.4 Chapter cache

Assembled chapters are cached in server memory by book id and chapter index for the life of the process. A chapter:
- `bookId: string`
- `bookTitle: string`
- `author: string`
- `index: number`
- `title: string`: from the book's chapter list, or "Chapter N"
- `readerUrl: string`: the library reader at this chapter
- `blocks: Block[]`
- `sections: Section[]`

---

## 11. The tutor brain

### 11.1 How a prompt is asked

Every tutor decision is one prompt to Claude that must answer with a single JSON object.

- **Persona** prefixed to every prompt: a warm, concise reading tutor helping someone learn from a book. Everything in a "say"-style field is spoken by text-to-speech, so it must be plain conversational sentences with no markdown, bullet points or emoji.
- **Suffix** on every prompt: respond with only the JSON object, nothing else.
- **Extraction:** take the text from the first "{" to the last "}" and parse it. If there is no such span, fail with "Tutor returned no JSON: <first 200 characters>".
- There is no schema validation and no retry. Should: validate each reply's shape and retry once on a parse or shape failure.

### 11.2 Memoisation

- The scan, checkpoint and wrap-up calls are memoised in server memory by their arguments. The memo stores the in-flight promise, so the client's warm-up request and its later real request share one model call.
- A failed call is removed from the memo so the next request retries.
- Goal matching, answer grading and notes grading are not memoised (their inputs are free text).
- The memo is unbounded and lasts for the process lifetime.

### 11.3 Scan

Input: book id, chapter index.

1. Layout = the chapter's section titles, in order.
2. If a cache file exists for this chapter (section 13.1) and its stored layout equals the current layout, return it. Section ids are positions, so a changed split invalidates the cache.
3. Otherwise build the prompt:
   - book title and author, chapter title;
   - the chapter as numbered sections ("[SECTION id] title" followed by its passage text), each section's text cut to an equal share of a 60,000-character budget;
   - asked for: `{overview: "2-3 spoken sentences on what the chapter covers and why it matters", sections: [{id, summary: "one sentence", concepts: ["2-4 short key ideas"]}], keyConcepts: ["5-8 most important ideas"]}`, with every section id exactly once.
4. Add the layout to the result, write it to the cache file (creating folders), and return it.

Result:
- `overview: string`
- `sections: {id: number, summary: string, concepts: string[]}[]`
- `keyConcepts: string[]`: not shown in the UI today
- `layout: string[]`: cache key only

### 11.4 Goal match

Input: book id, chapter index, goal text. Uses the scan.

Prompt: an outline of the chapter, one line per section, "[id] title: summary (concept; concept; …)"; the learner's goal; and the instruction to decide whether the chapter genuinely covers it.

Result:
- `inChapter: boolean`
- `relevantSections: number[]`: only the sections that directly teach it, usually one or two, most relevant first
- `say: string`: one or two spoken sentences. If covered, where and what they will get. If not, say so kindly and suggest something else this chapter does cover.

### 11.5 Checkpoint

Input: book id, chapter index, from and to block indexes. Memoised.

Prompt: the passage just listened to, from the chapter.

Result:
- `recap: string`: 2–3 spoken sentences summarising what was just learned
- `question: string`: one open review question on the most important idea (not trivia)
- `answerKey: string`: what a good answer should contain

### 11.6 Grade answer

Input: book id, chapter index, from, to, question, answer key, the learner's answer.

Prompt: the passage, the question, the answer key, the learner's answer, and "grade it fairly; reward understanding over wording".

Result:
- `score: number` (0–10)
- `say: string`: 1–3 spoken sentences. It states the score out of ten, what they got right, and corrects anything missing or wrong.

### 11.7 Grade notes

Input: book id, chapter index, from, to, the learner's summary.

Prompt: the passage just heard and the one-or-two sentence summary. Judge accuracy and whether it captures the main point. Do not mark down for leaving out secondary details. Score 8 or more for an accurate main point. Mark it inaccurate only if it misstates the passage or misses the main point.

Result:
- `score: number` (0–10)
- `accurate: boolean`
- `say: string`: 1–2 spoken sentences with the score out of ten and a correction or the missing main point if needed
- `betterSummary: string`: a model one-sentence summary

### 11.8 Wrap-up

Input: book id, chapter index, the kept section ids. Memoised by the sorted id list.

Prompt: the full text of the kept sections, joined and cut to 60,000 characters.

Result:
- `summary: string`: 4–6 spoken sentences on the chapter's key takeaways
- `quiz: {q: string, choices: [4 strings], answer: number (0–3), why: string}[]`: five questions that test understanding, with plausible distractors and the right answer's position varied. `why` is one spoken sentence explaining the right answer.

### 11.9 Claude socket client

How the server reaches Claude (Must, if using the same companion service):

**Protocol** (one job per WebSocket connection):
- Send `{prompt, sessionId: <new random UUID>, resume: false}` on open.
- Receive:
  - `{type: 'accepted'}` or `{type: 'queued', position}`: acknowledgement;
  - `{type: 'system' | 'assistant' | 'user', …}`: Claude's raw stream-json. Text content blocks of assistant messages are accumulated;
  - `{type: 'result', is_error, result}`: terminal. On success, return `result` (or the accumulated text if it is empty), trimmed;
  - `{type: 'error', reason}`: terminal failure. Reason "watchdog" becomes "The AI server timed out waiting for Claude."; anything else becomes "The AI job failed (<reason>)."
- Non-JSON frames are ignored.
- A connection error: "Lost the connection to the AI server at <url>."
- A close before any terminal frame: "The AI server closed the connection before finishing."
- A job timeout (default 6 minutes): "The AI server did not finish within <n>s."
- Errors carry a code: socket-down, claude-error, job-failed or timeout.

**Auto-start:** before each prompt, check that the service's TCP port accepts a connection (500 ms timeout). If not:
1. Find the service's checkout, which ships an idempotent `ensure_server.py`. Use an environment override, else a list of candidate folders.
2. Run `python3 ensure_server.py --port <port> --quiet` in that folder, detached, with output ignored, waiting at most 20 seconds for it to exit.
3. Check the port again (1 s timeout).
4. If it is still down, fail with "No AI server on <host>:<port>. Start it with: …".

The service runs strictly one job at a time, so warm-up requests can delay an interactive grade by a few seconds. That is accepted.

---

## 12. Eval harness (template sessions)

### 12.1 Purpose

Check the whole tutoring flow end to end, with no audio and no human. Each **template** scripts a learner. The harness runs a real session (the same module the browser uses) with a silent speaker, answers every ask as the template says, renders the dialog, and checks conditions against the trace. Model replies are recorded and replayed, so a rerun after a flow change takes seconds and costs nothing.

### 12.2 Running it

- `npm run eval` runs every template in `evals/templates/*.json`, sorted by file name.
- Extra words filter templates: a template runs if any word appears (case-insensitive) in its file name or name. Example: `npm run eval -- notes`.
- `--fresh` re-records every model reply instead of replaying.
- `--no-judge` skips the model-judged checks (they report SKIP and count as passed).
- It needs the tutor server up, at `TUTOR_URL` (default `http://localhost:18646`). It first calls `/api/health`. If that fails, it prints "Tutor server not answering at <url>. Start it: ./startup-ui.sh" and exits with code 2.
- No matching templates: "No templates matched.", exit 2.
- Console output per template: "▸ <name> … P/N PASS (12.3s)" or "… FAIL", followed by one indented "FAIL <label>: <detail>" line per failed check.
- Final lines: "X/Y templates passed · LLM L live, R cached" and "Report: <url>/evals/report.html (file: <path>)".
- Exit code 0 if every template passed, 1 otherwise.
- Each session has a 20-minute timeout. A timeout or learner error stops the session and is recorded as an error end.

### 12.3 Template format

- `name: string`
- `description: string?`
- `bookId: string`: a library book id
- `chapter: number`
- `settings: partial Settings?`: merged over the defaults
- `learner: Learner`
- `expect: Condition[]`: each `{check: string, …arguments, label?: string}`

**Learner:**
- `goals: string[]?`: goals typed in order. When they run out, the learner chooses "Just read the whole chapter".
- `known: 'none' | 'all' | 'not-relevant' | string[]`: which sections the learner already knows. `not-relevant` keeps only the goal's matching sections. A list gives exact section titles; an unknown title is a learner error. Default none.
- `notes: Reply?`, `answers: Reply?`: replies for notes stops and review questions. Default "good".
- `quiz: 'take' | 'decline'`: default decline.
- `quizAnswers: 'correct' | 'wrong'`: wrong picks the next choice round.

**Reply:** a string, or a list with one entry per occurrence (the last repeats). Keywords:
- `good`: for review, the answer key; for notes, a summary written by Claude acting as a diligent student who heard the passage;
- `wrong`: a fixed, confidently wrong, off-topic answer about gardening and tomato plants;
- `skip`: press the skip button;
- anything else is sent verbatim.

The learner always clicks Continue.

### 12.4 Checks

Each check returns pass or fail with a one-line detail. An unknown check name, or an exception inside a check, is a failure with that message. The label defaults to the check name followed by its arguments as JSON.

| Check | Arguments | Passes when |
|---|---|---|
| completes | | The session ended with phase done. |
| goalRejected | goal (1-based) | Goal n was judged not in the chapter, and the next goal prompt contains "try something else". |
| goalAccepted | goal, sections? (titles) | Goal n was judged in the chapter, and every listed section is among the relevant ones. |
| skipped | sections | No block from those sections was read. |
| readOnly | sections | Exactly those sections' blocks were read, completely and in order. |
| readNothing | | No block was read. |
| notesCadence | every?, min? | Each notes ask came after exactly `every` counted paragraphs since the last notes ask, review or continue; no run went past `every` without one; and there were at least `min` notes asks (default 1). |
| noNotes | | There were no notes asks. |
| checkpointMaxParas | max? | No run of counted paragraphs between checkpoints (review, continue, or a Recap line) exceeded `max` (default checkpointEvery). |
| checkpointAtSectionEnds | | After every section-ending block that was read, a Recap or Continue came before the next read. |
| recapBeforeQuestion | | There was at least one review question, and each came straight after a Recap line. |
| noReviewQuestions | | There were no review asks. |
| continueBetweenCheckpoints | | The number of continue asks equals the number of segments minus one. |
| reviewScore | min?, max?, nth? | All review scores (or the nth) are within range. |
| notesScore | min?, max?, nth? | Same, for notes scores. |
| scoreSpoken | | There was at least one graded non-quiz tutor line, and each contains its score as a digit or a word (zero to ten). |
| chapterSummary | | A "Chapter summary" line came after the last read. |
| quizOffered | | The quiz was offered exactly once. |
| quiz | questions?, score? | The number of quiz questions and the number answered right match. |
| noQuiz | | There were no quiz questions. |
| voices | | Every tutor line used the tutor voice, every read used the reader voice, and the two differ. |
| said | pattern, tag?, negate? | Some tutor line (with that tag, if given) matches the case-insensitive pattern; `negate` inverts it. |
| judge | criterion | Claude, reading the whole rendered transcript, decides that the criterion holds. It answers `{pass, reason}`, and the reason becomes the detail. |

"Counted paragraphs" means paragraph blocks that are not labels.

### 12.5 Shipped templates

1. **Off-topic goal, then on-topic goal; read only the matching section.** It asks about sourdough bread (rejected), then card testing (accepted), keeps only the matching section, answers well, and gets the quiz all right.
2. **Forced notes mode: good summary, then a wrong one.** Notes every 3 paragraphs. It reads only one section, scores the first summary 7 or more and the second 3 or less, and the judge checks the correction.
3. **Wrong review answers are scored low and corrected.** It reads two sections, scores 3 or less, gets the quiz 0 of 5, and says "0 out of 5".
4. **Learner already knows every section.** Nothing is read, the tutor says it "already knows everything", and there is no quiz.
5. **Whole chapter, no goal, review questions off.** On a four-scene test book, recaps come every 5 paragraphs as plain Continue stops.

Templates 1–4 use chapter 7 of a fraud-prevention book in the library; template 5 uses a small multi-voice test book.

### 12.6 Cassette

- Every relative `/api/…` fetch made by the session is routed to the running server through the cassette. Any other URL is an error.
- The cassette key is "METHOD url body". Concurrent identical requests (a warm-up plus the real request) share one recording.
- Direct model calls (the simulated learner's summaries and the judge) go straight to the Claude socket client, keyed "claude <prompt>".
- Each recording is a file `evals/.cache/<sha1 of key>.json` holding `{key: first 300 characters of the key, value}`. For HTTP the value is `{status, body}`.
- Failed requests are never recorded.
- Live and replayed counts are reported.

### 12.7 Rendering and report

The trace is turned into dialog lines:
- **tutor:** the text, plus its tag and "S/M" score;
- **ask:** purpose, prompt and numbered choices. Continue asks are not shown as asks;
- **learner:**
  - the answer text;
  - "(chooses: Just read the whole chapter)" for a skipped goal;
  - "(skips)" for other skips;
  - "[clicks Continue reading]";
  - "(already knows: A; B)" or "(knows none of these)";
  - "(chooses) <choice>";
- **read:** consecutive reads within one section are collapsed into "READ blocks a–b · n paragraphs · "<section>"", plus the first 110 characters of the first block;
- **info:**
  - "goal match: in chapter → A; B" or "NOT in chapter";
  - "reading plan: k segment(s): a–b, …";
  - "model summary shown: …" for an inaccurate notes grade;
  - "session done" or "session error: …".

Outputs in `evals/out/` (served by the app at `/evals/`):
- `<template file>.md`: name, description, "Book · Chapter · Checks P/N passed · time", settings and learner as inline JSON, a numbered PASS / **FAIL** / SKIP list of checks with details, and the plain-text dialog in a fenced block.
- `results.json`: `[{name, checks: [{check, label, pass, detail, skipped?}], ms, error?}]`.
- `report.html`: one self-contained page.
  - Its title is "Tutor evals · X/Y checks passed", with a subline giving the time, the template count, and how many model calls were live or replayed.
  - Each template is a collapsible card, open only if something failed. The summary shows a round badge "P/N" (green if all pass, red otherwise), the name, and muted "book · chapter · time".
  - Inside: the description, a numbered zebra list of checks (PASS green, FAIL red, SKIP muted, with the label in code and the detail below), and the dialog drawn as chat bubbles. Tutor is on the left in the tutor tint; asks have a dashed border; learner is on the right in the learner tint; reads are serif muted strips with a 3px left rule; info lines are small, centred and muted.
  - It uses the same palette as the app and follows the OS dark mode.

The plain-text transcript given to the judge uses these forms:
- "TUTOR [Tag S/M]: …"
- "TUTOR asks (purpose): …" with indented numbered choices
- "LEARNER: …"
- "[READ …] "preview""
- "  (info)"

---

## 13. Data model, persistence and API

### 13.1 Files on disk

There is no database.

| Path | Content | Notes |
|---|---|---|
| `data/<bookId>/ch<N>.scan.json` | The scan result: `{overview, sections: [{id, summary, concepts}], keyConcepts, layout: [section titles]}`, pretty-printed. | In the book id, any character other than letters, digits, `_`, `.` and `-` is replaced by `_`. Delete a file to force a rescan. A layout mismatch also forces one. |
| `evals/.cache/*.json` | Cassette recordings. | Delete, or run with `--fresh`, to re-record. |
| `evals/out/*` | Eval reports. | Overwritten on each run. |
| `server.log` | Build and server output. | Written by the launcher. |
| `client/dist/` | The built client. | Rebuilt by the launcher on every start. |

### 13.2 Browser storage

- Local storage key `tutor-settings`: the Settings object as JSON. Read once on load and merged over the defaults; written on every change. All access is wrapped so blocked storage only loses preferences.
- Nothing else is stored. Sessions are not persisted.

**Settings:**
- `readerVoice: string`: default "af_heart"
- `tutorVoice: string`: default "bm_george"
- `rate: number`: default 1
- `forcedNotes: boolean`: default false
- `notesEvery: number`: default 3
- `checkpointEvery: number`: default 10
- `reviewQuestions: boolean`: default true

### 13.3 Upstream service contracts

**Library service** (`LIBRARY_URL`), read only:
- `GET /api/library` → `[{id, title, author, totalWords, totalSentences, lastOpened, …}]`.
- `GET /api/books/:id` → `{id, title, author, slug, chapters: [{index, title, sentenceCount, wordCount?}], …}`.
- `GET /api/books/:id/chapters/:index` → `{content: <chapter HTML>, …}`. Sentences in the HTML are wrapped in elements with a `data-sentence` index.
- `GET /reader/:slugOrId?chapter=N`: the library's own reader page, linked from the book pane.
- A non-OK reply becomes the error "Library <path> → <status>".

**TTS service** (`TTS_URL`):
- `GET /api/tts?text&voice&format=mp3&useCache=true` → audio. It may set an `x-voice` header.
- `GET /api/voices` → `[{id, gender?, language?, engine?}]`.

**Claude socket service:** see section 11.9.

### 13.4 HTTP API

All endpoints are JSON unless noted. Errors are `{error: message}` with status 500 (the message comes from the failing step, such as a library error or a model error). Request bodies are limited to 1 MB.

**Health:**
- `GET /api/health` → `{ok: true}`. Used by the launcher and the eval harness.

**Books** (proxied and reshaped from the library):
- `GET /api/books` → `[{id, title, author, totalWords, lastOpened}]`. Only books with more than 0 sentences, sorted by lastOpened, newest first (books never opened go last).
- `GET /api/books/:id` → `{id, title, author, slug, readerUrl, chapters: [{index, title, sentenceCount, wordCount}]}`.
- `GET /api/books/:id/chapters/:ch` → Chapter (section 10.4).

**Tutor** (all POST with a JSON body; each returns the result described in section 11):
- `POST /api/tutor/scan {bookId, ch}` → Scan.
- `POST /api/tutor/goal {bookId, ch, goal}` → `{inChapter, relevantSections, say}`.
- `POST /api/tutor/checkpoint {bookId, ch, from, to}` → `{recap, question, answerKey}`.
- `POST /api/tutor/grade {bookId, ch, from, to, question, answerKey, answer}` → `{score, say}`.
- `POST /api/tutor/notes {bookId, ch, from, to, summary}` → `{score, accurate, say, betterSummary}`.
- `POST /api/tutor/wrap {bookId, ch, sections: number[]}` → `{summary, quiz: [{q, choices, answer, why}]}`.

**TTS proxy:**
- `/tts/<path>` → the same path and query on the TTS service, so the browser only ever talks to this origin.
- The reply passes through its status, body, `content-type` and `x-voice`.
- If the TTS service cannot be reached: 502 `{error: "TTS server unreachable at <url>: <message>"}`.

**Static:**
- `/evals/*` → files in `evals/out/`.
- Everything else → the built client, falling back to `index.html`. If the client has not been built, `/` returns the plain text "Client not built. Run: npm run build".

---

## 14. Live updates

There is no server push, polling or cross-tab sync. All liveness is inside the one browser tab:
- the session object is an observable store; the UI subscribes and re-renders on every state change (the original uses React's external-store hook);
- speech progress drives the highlight and auto-scroll;
- the busy line shows that a server request is in flight.

Two tabs may run separate sessions at once; they share only the server's memo and scan cache.

---

## 15. Visual design conventions

### 15.1 Principles

- **Calm and bookish.** A warm off-white paper background, white panels, one deep teal-green accent. The book text is set in a serif; everything else is in the system sans-serif.
- **Soft rounded corners** (6–14px) on panels, buttons, inputs, list rows and chat bubbles. This is the opposite of some sibling apps on the machine, which use square corners; keep the rounding here.
- **Numbered lists with zebra rows** for every list: books, chapters, sections, quiz choices, eval checks.
- **Thumb-only scrollbars:** a transparent track and a thin thumb in the line colour (8px, rounded 4px). Firefox uses thin scrollbars.
- **No icons and no emoji.** Every control is a text button.
- **Dark mode**, automatic from the OS preference, with no toggle.
- **Motion:**
  - reading-state changes fade over 0.2s;
  - auto-scroll is smooth;
  - the busy line pulses.
  - Should: honour prefers-reduced-motion.

### 15.2 Type

- UI: the system sans-serif stack (system-ui, -apple-system, Segoe UI, sans-serif) at the browser default size (16px). Form controls inherit it.
- Book text: Georgia, then Iowan Old Style, then serif; 1.08rem; line height 1.75.
- Code blocks: the system monospace at 0.85em.
- Panel headings: 1em, bold. The dialog heading is 1.05em. The app name is 1.1em, bold.
- Small or muted text: 0.85em. Tags and section markers: 0.72rem, uppercase, letter-spaced 0.06em.
- Numbers in readouts use tabular figures.

### 15.3 Colour

| Token | Light | Dark | Use |
|---|---|---|---|
| bg | #f6f4ef | #15171a | Page background. |
| panel | #ffffff | #1d2024 | Header, panels, tutor pane, buttons, inputs, dialog. |
| ink | #1f2328 | #e6e6e3 | Text. |
| muted | #6b6f76 | #9a9ea5 | Secondary text, tags, markers. |
| line | #e3e0d8 | #2e3238 | Borders, rules, scrollbar thumb. |
| zebra | #faf8f3 | #212428 | Even list rows, code block background. |
| accent | #2f6f62 | #5fb3a1 | Primary buttons, hover and selection outlines, links. |
| accent-ink | #ffffff | #0d1412 | Text on accent. |
| tutor | #eef5f2 | #1c2a27 | Tutor bubbles. |
| user | #f1eefb | #25223a | Learner bubbles. |
| hl | #fff0b8 | #4a4020 | The block being read. |
| relevant | #2f6f62 | #5fb3a1 | "Matches your goal" markers and badges. |
| good | #2e7d32 | #66bb6a | Score 8 or more. |
| ok | #b7791f | #e0a84a | Score 5 to 7.9. |
| low | #c0392b | #ef6b5b | Score below 5, errors, the listening state. |

The modal backdrop is black at 35% opacity.

### 15.4 Components

- **Buttons:** panel fill, 1px line border, rounded 8px, padding 7×14px. Hover (when enabled) turns the border accent. Disabled is 45% opacity with the default cursor.
  - Primary: accent fill, accent-ink text, accent border.
  - Ghost: transparent fill.
  - Listening: low-colour border and text.
- **Inputs, selects, textareas:** panel fill, 1px line border, rounded 8px, padding 6×10px. Textareas are full width and vertically resizable.
- **Panels:** panel fill, 1px line border, rounded 12px, padding 14×16px, a flex column so lists scroll inside.
- **Lists:** decimal numbers in a 2.4em gutter. Rows have 7×8px padding, rounded 6px, a pointer cursor and zebra even rows. Hover is a 1px accent outline; selected is a 2px accent outline. In a list, the title is on its own line and the subline is muted and small below it.
- **Chat bubbles:** rounded 10px, padding 9×12px, at most 92% wide. Tutor on the left, learner on the right, notes centred and plain.
- **Score:** bold, 0.85rem, coloured by band, inline after the tag.
- **Badge:** inline pill, 0.72rem, relevant-colour text and 1px border, fully rounded, padding 0×7px, 8px left margin.
- **Dialog:** panel fill, rounded 14px, padding 18×20px, up to 720px wide and 88% of the viewport high.
- **Section marker:** see section 6.1.

### 15.5 Layout metrics

- Header padding 10×20px.
- Setup: grid 1.2fr / 1fr / 1fr, 16px gap and padding.
- Session: the book pane is flexible; the tutor pane is 420px.
- Book pane padding 20px top, 48px sides, 40vh bottom.
- Tutor head padding 12×14px. Log padding 14px with a 10px gap. Ask area padding 12×14px.
- Breakpoint 900px:
  - Setup becomes one scrolling column, with panels capped at 60vh.
  - Session stacks the book over the tutor, each half the height. The book padding becomes 16px with 20vh at the bottom, and the tutor pane gets a top border instead of a left one.

---

## 16. Non-functional requirements

### 16.1 Local only, no auth

- The app binds to one port on localhost: 18646 in the original. Pick an unused high port and record it. There is no login, and it is single-user.
- There are no secrets. Claude access uses the machine's Claude Code login through the socket service, not an API key.
- The only external process the server may start is the Claude socket service's `ensure_server.py`, run detached so it outlives the server. The app never kills any process.
- The browser opens the library service's reader directly (the link in the book pane). Every other call goes through this server's origin.

### 16.2 Launcher convention

The app root has two files.

**`startup-ui.sh`**, an idempotent launcher:
- no argument: start the server if it is not up, then open the browser;
- `--status`: exit 0 if up, 1 if down;
- `--stop`;
- `--port`: print the port;
- `-f`: force a restart, which also rebuilds the client;
- `PORT=<n>` overrides the port;
- `NO_OPEN=1`: headless.

It declares the app name (`book-tutor`), the port, the health path `/api/health` and the log file. The start command is: install dependencies if `node_modules` is missing, build the client, then run the server. The script sources the machine's shared launcher library rather than re-implementing the flags. That library detaches the server, keeps a pidfile, logs to `server.log`, and waits on the health path.

**`startup-ui.notes.md`**:
- its first `PORT: <n>` line is machine-read by tooling;
- it also gives the UI URL, how to start, stop and check status, how the app starts (the build, then the detached server, logging to `server.log`), the client dev mode (Vite on port + 1, proxying to the server), the companion services and their URLs, gotchas (the scan cache location; the one-job-at-a-time socket), and how to run the evals and where the report is.

Should: an app logo (SVG, used as the favicon and as the header mark at the top left), per the machine's UI convention.

### 16.3 Configuration (environment)

| Variable | Purpose | Default |
|---|---|---|
| PORT | The app port. | 18646 |
| LIBRARY_URL | The library service. | http://localhost:4005 |
| TTS_URL | The TTS service. | http://localhost:4006 |
| CLAUDE_SOCKET_URL | The socket WebSocket URL. | ws://127.0.0.1:8787 |
| CLAUDE_SOCKET_HOST, CLAUDE_SOCKET_PORT | Used for the TCP up-check and for auto-start. | 127.0.0.1, 8787 |
| CLAUDE_SOCKET_DIR | The checkout holding `ensure_server.py`. | A list of candidate folders. |
| CLAUDE_SOCKET_TIMEOUT_MS | Per-job timeout. | 360000 (6 minutes) |
| TUTOR_URL | Where the eval harness finds the server. | http://localhost:18646 |

### 16.4 Robustness

- Server routes catch every error and return `{error}` with status 500. The message is also logged as "METHOD path: message".
- Failed model calls are not memoised, so retrying the same step works.
- Warm-up requests swallow their errors. The real request reports them.
- A broken audio clip resolves rather than hangs.
- A TTS fetch failure ends the session with an error. Should: degrade instead, by showing the text and continuing without audio after a notice.
- The scan cache invalidates itself when the chapter's section layout changes.
- Ending a session aborts everything cleanly: audio stops, the pending ask is rejected, and no error is shown.

### 16.5 Performance

- The chapter scan is the slowest call, since it sends up to 60,000 characters. It is cached on disk per chapter, so the second visit to a chapter starts at once.
- Each checkpoint is requested when its segment starts, so it is usually ready when reading reaches the stop. The wrap-up is requested when the last segment starts.
- The next paragraph's audio is preloaded while the current one plays. The client audio cache holds 24 clips. The TTS service also caches on its side (`useCache=true`).
- Chapters are parsed once per server process.
- The socket service runs one model job at a time. Warm-ups can queue ahead of an interactive grade; this is accepted.
- The book list is capped at 200 shown rows.

---

## 17. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton and launcher.**
- An Express server on one port with `/api/health`, static serving of the built client, and the SPA fallback.
- `startup-ui.sh` and the notes file, with detached logging to `server.log`.
- The header with the app name and tagline.

Exit: `./startup-ui.sh` builds and opens a blank Book Tutor page; `--status` works.

**M2. Library and chapter ingestion.**
- The book list, book and chapter endpoints against the library service.
- HTML → blocks, blocks → sections (section 10), and the chapter cache.
- The Setup screen's book and chapter panels.

Exit: you can search books and see a chapter's sections; spot-check the splits on a few real books.

**M3. Speech.**
- The `/tts` proxy and the voices list.
- The speaker (load, cache, prefetch, speak, pause, resume, skip, stop).
- The settings panel with local storage.
- A minimal Session screen that reads a whole chapter aloud in the book voice, with the highlight and auto-scroll.

Exit: clicking a chapter reads it aloud with Pause, Resume and Skip.

**M4. Model access and the scan.**
- The Claude socket client with auto-start.
- JSON extraction, memoisation, the scan prompt and its disk cache.
- The intro: say the overview in the tutor voice.

Exit: the tutor introduces the chapter in a second voice; a second visit is instant.

**M5. The full session script.**
- Goal matching with retry rounds, the section picker, skipping known sections.
- The reading plan, checkpoints with recap, question and grade, and Continue.
- Forced notes. The wrap-up, the quiz and the closing line.
- The log with tags and score colours, the busy line, the error line, and the ask box (text, choice, continue, sections).
- The warm-up requests.

Exit: a full lesson from goal to quiz works by typing.

**M6. Speech input and polish.**
- Speech recognition in text asks.
- Dark mode, the narrow layout, thumb-only scrollbars.
- The logo and favicon.

**M7. Eval harness.**
- The trace, the silent speaker, the scripted learner, the cassette.
- The checks (section 12.4), including the model judge.
- The markdown, JSON and HTML reports, and `/evals/` hosting.
- The five shipped templates.

Exit: `npm run eval` passes all templates, and a second run replays entirely from the cache.

---

## 18. Known oddities not to copy

- **Chapter numbering in Setup.** The chapter list is numbered from 0, but it hides short chapters, so the shown numbers drift from the real chapter indexes once a chapter is hidden. Number the rows by their real index, or 1-based without claiming to be indexes.
- **Paragraph counting is inconsistent.** The reading plan counts label and code blocks as paragraphs, but the notes cadence (and the eval checks) do not. Pick one definition (probably: prose paragraphs only) and use it everywhere.
- **Raw phase names** ("checkpoint", "wrap", "intro") appear as the tutor pane's status line. Show friendly text.
- **The review average includes notes scores** but is labelled "review avg", and the closing line says "Your review answers averaged". Either label it as both, or keep the two apart.
- **Number fields are not clamped.** Typing 1 into "Recap every" or 50 into the notes interval is accepted; only an empty or zero value falls back. Clamp to the stated ranges.
- **The quiz offer can do nothing.** If the wrap-up returned no quiz items and the learner picks "Pop quiz", the session silently skips to the closing line. Say there is no quiz, or hide the offer.
- **A TTS failure kills the session** with a bare "TTS failed (502)". Detect the TTS service up front on the Setup screen, and degrade gracefully during a session.
- **No reply validation.** Model JSON is parsed but never checked. A missing section summary or a malformed quiz item shows up as blanks or as a crash later. Validate against a schema and retry once.
- **The `/tts` proxy forwards only GET semantics.** It ignores the request method and body, and passes back only two headers. That is enough for today's calls, but it is not a general proxy.
- **Hard-coded paths in the socket client.** It checks one absolute folder on the author's machine first. Its comments and some messages were copied from another app ("pojo", "summarisation job"). Its failure hint says to run `node server.js`, though the auto-start uses a Python script. Resolve the folder from configuration only, and write messages for this app.
- **Unbounded server memory.** The memo and the chapter cache never evict, and the chapter cache never notices library changes until a restart. Bound them, or key them with the library's update time.
- **Settings are copied at session start**, and there is no way to change voices or speed during a session, even though speed could safely change live.
- **No favicon or logo.** The built page has an empty line where one was removed.
- **The block `sentence` index** from the library is extracted but never used. Either drop it, or use it (for example, to make "Open in reader" jump to the current sentence).
- **The client README** is the unmodified Vite template. Replace it, or drop it.
