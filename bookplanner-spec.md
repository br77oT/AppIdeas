# BookPlanner: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

BookPlanner is a local, single-user web app for planning and writing long and short documents: presentations, blog posts and articles, how-to notes, and books. A book is a document whose chapters are other documents ("sub-documents").

For each document the author can:
- write down why the piece exists (the spark, the premise, the questions it answers, the core ideas) and have Claude challenge it;
- keep a research log of questions, answers and sources;
- shape a brain dump into an outline with Claude, then write each section by hand, by "Draft with Claude", or from a per-section prompt;
- park minor details ("extras") that stay out of exports but that the assistant can see;
- keep sources, tied to sections;
- check the draft against a template of expected sections;
- read a typeset preview with numbered figures and code snippets, edit it in place with tracked changes, and leave margin notes;
- have any of it read aloud, sentence by sentence, with the current sentence highlighted;
- build a slide deck, present it, and export it to PowerPoint;
- chat with an assistant that sees the whole document;
- open a Claude Code terminal scoped to the document.

Books add a book info page (pitch, status, length targets), a brainstorm, and a topic list that turns into sub-documents.

Home page headline: "Plan it before you write it."

### 1.2 Users

- **The author** is the only user: a technical writer or engineer who writes tutorials, internal docs, talks and books, often with code, diagrams and figures. They want to keep the reasoning behind a piece next to the piece, and to hear the draft read back.
- **Claude** is a second actor in two roles:
  - the in-app assistant and the AI buttons (outline, draft, rewrite, challenge, review, slides);
  - a Claude Code session in a terminal panel, which edits the document through the app's HTTP API.
- **Readers of the exports** (coworkers, blog readers, an audience) see only the Markdown, the slides or the PowerPoint file.

There are no accounts, no auth and no multi-user features. Everything runs on localhost.

### 1.3 Goals

1. Keep planning material (premise, questions, research, extras, prompts) beside the text, visible to the AI, and out of exports.
2. One text model: the Outline, Prompts, Preview, read-aloud and exports all show the same `sections[].content` Markdown.
3. Autosave everything, quietly, with a visible save state.
4. A reading view good enough to proof a technical book chapter: numbered figures and snippets, code line numbers, linked call traces, tracked changes, revision history, margin notes.
5. Read-aloud through a local neural TTS service, with a transport bar and keyboard control.
6. Work with no API key, through the local Claude CLI, or with an API key.

### 1.4 Non-goals

- Hosting, sharing, accounts, permissions. The account menu is a placeholder.
- Real-time collaboration. Other tabs and scripts are noticed, but the last whole-document save wins.
- Publishing, print layout or PDF export.
- A general diagram editor. Figures are written as text blocks in Markdown.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Document (doc)** | The main record. It has a title, a **type**, an optional **template**, a brief (goal and audience), **sections**, and planning data (ideas, research, book plan, slides, extras, sources, chat). |
| **Type** | One of: presentation ("Presentation"), article ("Blog / Article"), book ("Book"), notes ("Notes / Docs"). Each type has a label, an outline label ("Outline", or "Chapters" for a book) and a unit name ("Section", or "Chapter" for a book). |
| **Section** | One part of a document's text: a title, Markdown content, a level (1, or 2 for a sub-point), a status (idea, drafting, review, done), an optional word target, guidance text, and optional colour, tags and thumbnail. |
| **Book** | A document of type book, or any document that has sub-documents. |
| **Sub-document (part)** | An ordinary document with a `parentId` pointing at a book, and an `order`. Books are one level deep: a sub-document cannot have its own sub-documents, and a book cannot go inside another book. |
| **Set aside (excluded)** | A sub-document that stays in the book's list but leaves the book's text, exports, read-aloud, word count and numbering. |
| **Template** | A reusable list of expected sections (title, guidance, required flag, optional word target) for a type, plus **assistant instructions** (a persona) used for every AI call on documents that use it. Six are seeded. |
| **Brief** | `goal` and `audience` of a document. Shown in the header and given to the AI. |
| **Core ideas** | Per-document: what sparked it, the premise, questions the piece should answer and the core ideas, each question and idea with a status (Open, Holds up, Shaky, Dropped), plus the last "challenge" review from Claude. |
| **Research (Q&A)** | Per-document: research questions (question, answer, status Open/Answered/Dropped, sources), free "other information" notes, and other sources. |
| **Extras** | The "parking lot": relevant-but-minor details. Left out of exports by default; given to the AI. |
| **Sources** | Exported references: title, URL, note, optional section. |
| **Brain dump** | A per-document text box of raw notes that Claude shapes into an outline. Kept after use. |
| **Book plan** | Per-book: a free brainstorm, and **topics** (title, why, inspiration, status Maybe/In/Out, linked sub-document). |
| **Book info** | Per-book metadata: subtitle, author, status, deadline, length targets and free-text fields (pitch, takeaways, prerequisites, voice, notes). |
| **Draft (tracked changes)** | When a section is edited in the Preview's draft mode, the section stores the text it started from (`draft.base`). The Preview then shows every difference as a tracked change until it is accepted or rejected. |
| **Revision** | A per-section history entry `{at, text, kind}`, kept for the last 50 changes made in the Preview. |
| **Version** | A named snapshot of a whole document, stored outside the main data file. It can be viewed as Markdown, restored or deleted. |
| **Margin note** | A per-document note attached to one block of the Preview (a paragraph, list item, heading, code block or quote). Stored separately from the document. |
| **Figure / Snippet** | In the Preview, images, diagrams and figure blocks are numbered "Fig C-N"; multi-line code listings are numbered "Snippet C-K". C is the chapter number. |
| **Figure blocks** | Fenced code blocks with special languages that render as figures: `pipeline`, `trace`, `chunks`, `tree`, `chart`, and `callouts` (notes over the code block above). |
| **Read-along** | Reading a list of sentences aloud one clip at a time, with a highlight, a transport bar and keyboard control. |
| **Backend** | How Claude is called: **local** (the `claude` CLI through a local WebSocket "socket server", no key) or **api** (the Anthropic API with a key). |
| **Claude panel** | A terminal running a Claude Code session in the document's own folder, hosted by a separate local terminal-host service. |
| **Document folder** | `article-files/<folder>/` in the app root, served at `/files/<folder>/`. Holds pictures and files the document links to, and a generated `CLAUDE.md`. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node (version 22 or later, for the built-in WebSocket client and `.env` loading) with Express 5. Plain JavaScript ES modules. One process on one port.
- **Client:** React 19, built by Vite into `dist/`. In normal use the server serves `dist/` statically and falls back to `index.html` for any non-API path. A separate Vite dev server with hot reload is optional (the original runs it on the next port up and proxies `/api` to the server).
- **Storage:** one JSON file, `data/db.json`, held in memory and rewritten atomically (write a temp file, then rename) on every change. Named versions live in `data/versions/<docId>.json`. No database.
- **Shared module:** one module used by both client and server for ids, type labels, word counts, Markdown export, the template scan and the book info lists.
- **Fonts:** Inter (400, 500, 600, 700) for UI and Source Serif 4 variable for headings, both bundled locally (no network fonts).
- **Syntax highlighting:** highlight.js core with Python, Bash, JSON and JavaScript (aliases py; sh, shell, console; js, jsx, ts, tsx, typescript).
- **Terminal:** xterm.js with its fit add-on.
- **PowerPoint export:** pptxgenjs, loaded on demand in the browser.
- **Sentence subject tagging:** the `compromise` NLP library, loaded on demand.
- **Claude access:** the Anthropic SDK for the api backend; a WebSocket client for the local backend.
- **Speech:** a local TTS service (Piper or Kokoro voices), proxied by the server.

Module layout (suggested):
- `server/`: index (routes, live reload, system prompt), db, llm (backends), claude-socket (local backend client), tts (speech proxy), seed (templates), `style-guide.md` (writing rules given to the AI).
- `src/`: app shell, API client, components per tab and panel, the Markdown renderer, and helper modules for speech, sentence marking, tracked changes, margin notes, code lines, code callouts, charts, subject tagging and panel animation.
- `public/`: the favicon, which is also the header logo.

---

## 4. Information architecture

### 4.1 Overall layout

A full-height layout. The page itself never scrolls; each pane scrolls on its own. Top to bottom:

1. **App header**, 44px, across the full width.
2. **Body**, a grid of two columns:
   - the **documents sidebar**, default 330px, resizable, collapsible to a 44px rail;
   - the **main area**.
3. Inside the main area, top to bottom: the current view, then a **footer bar** of 43px that holds the speech controls or a tab's read-aloud transport.

When a document is open, the main area is a row:
1. the **book rail** ("TOC"), only for books and their sub-documents, default 250px, resizable, collapsible;
2. the **document column**: optional book bar, document header, tab bar slot, then a row of the scrolling tab body and the tab's side panels (contents and friends);
3. the optional **Claude panel**, 560px;
4. the optional **assistant panel**, 380px;
5. the **side rail**, 44px, always shown, with two icon toggles: Claude and Assistant.

Responsive rules:
- At 1100px wide or less, the Claude and assistant panels float over the page from the right (fixed position, full height, a drop shadow) instead of taking columns. Claude is at most 560px wide, the assistant at most 400px.
- At 760px or less, everything stacks into one column: the sidebar and book rail at most 40% of the height each, the contents panel above the page at most 30%, resize grips hidden, slides and templates in one column.

### 4.2 URL and navigation model

State lives in the URL hash:
- `#/` or empty: Home.
- `#/templates`: the templates page.
- `#/doc/<id>`: a document, on its remembered tab.
- `#/doc/<id>/<tab>`: a tab. Tab keys: `about`, `brainstorm`, `topics`, `details`, `ideas`, `qa`, `outline`, `prompts`, `preview`, `slides`, `extras`, `sources`, `scan`.
- `#/doc/<id>/<tab>/<item>`: an item within a tab, so links can point at a section, slide or sentence:
  - outline: a section id (scroll to it and flash it);
  - preview: a 1-based sentence number (scroll to it and set the read-aloud position there);
  - slides: a slide id;
  - about: the literal `goal`, which scrolls to and focuses the Goal field.

Navigation rules:
- Changing tab pushes a history entry. Changing the current item (the focused outline section, the current sentence, the selected slide) replaces the entry.
- Back and Forward re-read the hash, even when only the item changed.
- **Per-document view memory** (browser storage, one record per document): the last tab, and per tab the last item and scroll position. A bare `#/doc/<id>` restores all three. A link that names a tab and an item different from the remembered one jumps to the item instead of restoring the scroll.
- Scroll restore is retried for a few animation frames because tabs lay out in stages. A wheel or touch by the user cancels it.
- If a remembered tab does not apply to the type (for example a book tab on an article), fall back: `about` maps to `details`, other book tabs to `outline`; on a book, `details` maps to `about`.

### 4.3 App header

- **Left:** the logo (28px) and the word "BookPlanner" in the serif face, 20px, semibold. A link to Home.
  - The logo is a blue open book (`#3a5bd9`) with a white spine line and faint white text lines on the pages. It is also the favicon.
  - Should: Ctrl+click (Cmd+click) on the logo asks the server to focus this project's tile in an external "Claude in Browser" tool (section 10.8). The whole gesture is cancelled so no navigation happens. Plain clicks are unaffected.
- **Right:** a round 30px avatar button with a person silhouette. It opens an account menu: Profile and Settings (disabled, "Coming soon"), **Templates**, a separator, Sign out (disabled). The menu closes on an outside click or Escape.

### 4.4 Documents sidebar

**Header row:** the label "Documents" (same serif style as the brand) and a hide button (a panel icon). Hidden, the sidebar becomes a 44px rail with the word "Documents" written vertically and a show button. The choice is remembered.

**Controls, top to bottom:**
- **New document**, a full-width primary button, 30px tall. Opens the New document dialog.
- **Search** ("Search documents"): bottom border only, magnifier icon. Matches the title and any alternative title, case-insensitive.
- **Type filter chips:** "All (n)", then one per type with its icon and the first word of its label and count: "Presentation (n)", "Blog (n)", "Book (n)", "Notes (n)". Counts are of top-level documents.
- **Tag filter:** a row of tag buttons with counts, most-used first. Clicking one shows only documents with that tag; clicking again clears it. A tag nothing has any more is forgotten.
- **Sort** select, remembered: Recently edited (default), Oldest edit first, Title A–Z (natural number order).
- An error line, if a tag or thumbnail save failed (click to dismiss).

**List** (numbered, zebra rows, scrolls):
- Sub-documents are hidden unless a search or tag filter is active. Then they show with the meta "In <book title>".
- A book's row shows its number of sub-documents in place of a section count, and the latest edit time among the book and its parts.
- Each row is a fixed 66px tall, so this list and the book rail line up row for row:
  - a 40px thumbnail box (dashed when empty);
  - the type icon, then the title, clamped to two lines. When the document has alternative titles, the first alternative leads and the real title trails in grey on the same line; the tooltip lists all of them;
  - a meta line: "<Type label> (<section count>) · <time ago>" (the tooltip gives the exact edit time);
  - tag pills, if any;
  - a **Tags** button that appears on hover. It opens the tags-and-thumbnail editor (section 8.4) inside the row.
- The row of the open document is marked (a 3px accent bar on the left and a tinted background). When a sub-document is open, its book's row is marked.
- "Time ago": "just now", "<m>m ago", "<h>h ago", "<d>d ago" under 30 days, else a short date ("Nov 3", with the year if it is not this year). Labels refresh every minute.
- Empty list: "No documents yet."

**Footer** (top border):
- **Templates (n)**, a link to the templates page, accented while there.
- A status dot: green "Claude connected" or grey "Claude offline". Tooltip: "Claude: <backend label>", or "Claude unavailable: no API key, and the local Claude socket server (:8787) is down".

**Resizing:** a grip on the right edge. Drag to resize between 200px and the smaller of 640px and (window − 400px). Double-click resets to 330px. Left and Right arrow keys move it by 16px. The width is remembered.

### 4.5 Home

Centred, at most 720px wide:
- H1 "Plan it before you write it." (serif, 34px).
- The paragraph: "Outline a presentation, a how-to, a blog post or a book. Park the details you are not sure about, keep your sources, check the draft against a template, turn it into slides, and have it read back to you."
- **New document** (primary) and, when any document exists, "Continue "<title of the most recently edited document>"".
- A numbered list of five steps, each with a bold name: Outline, Extras, Sources, Template check, Slides, each with a one-line explanation.

### 4.6 New document dialog

A modal over a dimmed page (click outside to close):
- Heading "New document".
- **Title** input, autofocused, placeholder "Q3 ingestion pipeline update".
- **Kind:** a segmented control of the four types. Default Presentation. Changing it clears the template choice.
- **Start from template:** a select with "Blank", then an option group "For <type>" with matching templates, then "Other templates".
- The chosen template's description, in small muted text.
- **Cancel** and **Create** (primary). An empty title becomes "Untitled".

Create makes the document (sections copied from the template, section 5.1), refreshes the list and opens it.

### 4.7 Book rail ("TOC")

Shown to the left of the document column whenever the open document is a book, has sub-documents, or is a sub-document. It always shows the book.

**Header:** "TOC" and a hide button. Hidden, a rail with "TOC" written vertically. Remembered.

**Controls.** The block of controls is padded so the list below starts at the same height as the documents list in the sidebar.
- **Add row:** an input "New sub-document", a primary square **+** button (adds an article inside the book, at the end, and opens it), and an **Add an existing document** button. That button opens a menu of candidates: top-level documents that are not books and have no sub-documents. Picking one moves it into the book.
- **Search** ("Search sub-documents"): title, alternative titles and tags.
- **Tag filter** (as in the sidebar).
- **Sort**, remembered: Book order (default), Recently edited, Title A–Z.
- **Alt** toggle (on by default, remembered): show each part's first alternative title as its main title.

**List** (rows 66px, zebra, scrolls):
- A number: the part's place in the book, counting only parts that are in the book. A set-aside part shows a crossed-out eye instead, and its title is muted and italic.
- Thumbnail, title (with "Also <alt titles>" line, or the alternative-first form), "<k words>" ("· <time ago>" when sorted by recent edit), tags.
- When the book has a words-per-chapter target, a thin progress bar of the part's words against it.
- Actions (they do not open the row):
  - **Tags** (opens the tags-and-thumbnail editor);
  - **↑ ↓** reorder, only in book order with no search or tag filter;
  - **eye** toggles set aside / back in the book;
  - **trash** removes the part from the book. The document is kept and returns to the main list. If it was open, the book opens instead.
- Empty: "No sub-documents yet. Add the first one above." With a filter and no hits: "No matches."

**Book details** (pinned at the bottom, top border):
- Stats: "<n> sub-documents (+k set aside)", "<k> words", "Edited <ago>".
- **Goal** and **Audience** of the book, clamped to three lines. Clicking either opens the book's Book info tab at the Goal field.

**Resizing:** grip on the right edge, 200–560px, double-click resets to 250px, arrows by 16px, remembered.

### 4.8 Book bar

Above the document header, on the book and on each of its parts. 90px tall, white, with a bottom border, in three rows:
1. The **book title** (serif 20px, a button that opens the book; accent when the book itself is open), a **Book info** icon button, then navigation: **‹** previous, a **search combobox**, **›** next. The order is the book's own page, then its parts in book order.
   - The combobox shows the current item ("Book overview", "<n>. <title>" or "(set aside) <title>"). Focus clears it to search; Up and Down move the highlight; Enter opens; Escape closes. Results show "Also …" lines for alternative titles.
2. Stats: "Part i of n" (or "Set aside · n in book", or "n parts" on the book) " · <k> words · edited <ago>", then the book's **Goal** (click to edit it on Book info). The goal hides when the column is narrower than 560px.
3. When the book has a word target: a progress bar and "<pct>% of <k> words".

### 4.9 Document header

Pale background (`panel-2`), bottom border, padding 10px 20px 0. Rows:

1. **Title:** a borderless input, serif 20px semibold, placeholder "Untitled".
2. **Meta row:**
   - the type label, " · <template name>" if one is set, and a pencil button that opens Details (or Book info on a book);
   - if there are alternative titles: a button "**Also** <titles joined by ·>" that opens the same tab;
   - stats: "<k> words · <k> sentences · <n> pages · <m> min read · <save state>". Words and sentences count prose only. Tooltips explain the rules and give exact numbers;
   - when a target applies, a small progress bar and "<pct>% of book target" (on a book, against its book length) or "<pct>% of chapter target" (on a part, against the parent book's words per chapter);
   - right-aligned, a tight group of 30px square buttons:
     - **Read aloud** the whole document (speaker icon; a stop square while reading);
     - **Versions** (history icon, with a count badge), section 4.13;
     - **Export** (a menu): Markdown, Markdown + extras, Copy Markdown, JSON backup, a separator, Duplicate document, Delete document (red);
     - **Assistant** toggle (chat icon, accented when open).
3. **Goal line:** "**GOAL** <goal>", or muted "Not set — click to add a goal and audience". Clicking opens Details or Book info.
4. **Tabs** (section 4.10).

**Save state** text: "editing" (amber, changes waiting), "saving" (amber), "saved" (green), "error" (red).

**Counting rules:**
- Words are counted outside fenced blocks. Code and figure blocks add nothing.
- Sentences are counted with a sentence segmenter over prose lines only. Code, table rows, image lines and HTML lines are skipped, and list or heading markers are stripped.
- Pages = ceil(words / 275), at least 1. Read time = round(words / 238) minutes, at least 1.
- On a book, the totals include all parts that are in the book.
- Large numbers are shown compactly: 180000 → "180k", 12500 → "12.5k"; under 1,000 as is.

**Export file names** are the title with anything other than letters, digits, spaces and hyphens removed ("document" if empty). Files: `<name>.md`, `<name> (with extras).md`, `<name>.json`. On a book, the Markdown export is the whole book (section 11.4).

**Delete** confirms: "Delete "<title>"? This cannot be undone." plus, for a book, " Its n sub-documents will be kept and return to the main list." After deletion it opens the parent book, or Home.

**Duplicate** flushes pending edits, copies the document (and, for a book, all its parts, with topic links pointing at the new copies), titles it "<title> (copy)" and opens the copy.

**Stale notice.** When another tab, a script or Claude changes this document while this page has no save pending, a strip appears above the header: "This document changed outside this page. An edit made here before Reload saves over the outside change." with **Reload** (refetch) and **Dismiss**. The page never refetches under the reader by itself.

### 4.10 Tabs

The tab bar sits at the bottom of the header and overlaps its border. The active tab has the page background, a line border and medium weight; others are muted. Count badges show where a tab has items.

| Tab | Label | Shown for | Count | Section |
|---|---|---|---|---|
| about | Book info | books | | 5.3 |
| brainstorm | Brainstorm | books | | 5.4 |
| topics | Topics | books | topics | 5.5 |
| details | Details | non-books | | 5.2 |
| ideas | Core ideas | all | questions + ideas | 5.6 |
| qa | Q&A | all | questions | 5.7 |
| outline | "Outline", or "Chapters" for a book | all | | 5.8 |
| prompts | Prompts | all | sections with a prompt | 5.9 |
| preview | Preview | all | | 6 |
| slides | Slides | all | slides | 5.10 |
| extras | Extras | all | extras | 5.11 |
| sources | Sources | all | sources | 5.12 |
| scan | Template check | all | | 5.13 |

The default tab is Outline. The tab body scrolls on its own (padding 12px 20px 60px 28px; the extra left room is for the current-sentence bar). A "tab bar slot" between the header and the body lets a tab pin a toolbar that spans the page and its side panels (the Preview uses it).

### 4.11 Side rail and side panels

The 44px rail on the far right has two 32px icon toggles, accented when on:
- **Claude** (terminal icon): the Claude panel (section 10.7). Tooltip when open: "Hide Claude (the session keeps running)".
- **Assistant** (chat icon): the assistant panel (section 10.6).

Both open states are remembered across documents and reloads. The assistant defaults to open on windows wider than 1200px.

Panels slide: opening or closing any of the sidebar, book rail, Claude panel or assistant animates the grid column widths over 0.25s. The animation class is switched on only around a toggle, so dragging a resize grip stays instant. Panel content keeps its full width and is clipped while the column grows or shrinks, so text does not reflow mid-slide.

Both panels have a header of 90px (the same height as the book bar) with a serif 20px title, a muted subtitle and buttons.

### 4.12 Footer bar

43px, white, top border, across the main area. By default it shows the **speech bar** (section 9.4). A tab with read-along (Outline and Preview) replaces it with its own transport (section 9.3), which can grow the footer taller.

### 4.13 Versions menu

A dropdown from the history button in the header:
- A form: name input ("Version name, e.g. Draft 2") and **Save version**. An empty name becomes "Draft · <Mon D, h:mm AM>". Pending edits are flushed first.
- The list, newest first: name, "<date time> · <k> words", and actions:
  - **View** opens the version as plain Markdown text in a new browser tab, headed by a comment with its name and time;
  - **Restore** confirms ("Restore "<name>"? The current text is saved as a version first, so you can switch back."). The server saves the current state as a version named "Before restoring "<name>"", then puts the snapshot back, keeping the document's id, book membership, order, set-aside flag, tags and thumbnail. The page then reloads;
  - **Delete** confirms.
- "Loading…" or "No saved versions yet." The list loads up front, so the button can show its count.

### 4.14 Templates page

Two columns: a 300px list on a pale background, and the editor.

**List:** heading "Templates" with a **New** button; the hint "Reusable outlines. Each one also sets the assistant's persona for documents that use it."; numbered rows "<name>" with meta "<type label> · <n> sections".

**Editor** (autosaves 600 ms after the last change; shows "editing" or "saved"):
- Name (serif title input).
- Type select and a Description input.
- **Assistant instructions** — "like a custom GPT: how Claude should behave for documents using this template". A growing text area, placeholder "You are an editor who…".
- **Sections** heading with **Paste outline** and **Add section**:
  - **Paste outline** prompts for text: one section per line; list markers and numbers are stripped; a line starting with "?" is optional; guidance follows " — ", " – " or " - ". It replaces the section list.
  - Each section row (numbered): title, a **required** checkbox, a word target (books only, step 500), **Up**, **Delete**, and a guidance line ("Guidance — what goes here (shown as a hint while writing)").
- **Duplicate** (creates "<name> (copy)") and **Delete template** (confirms: "Documents using it keep their sections.").

New template defaults: name "New template", type presentation, one required section "Introduction".

**Seeded templates** (created when the data file is first made):

| Name | Type | Sections (optional ones marked ?) | Persona, in short |
|---|---|---|---|
| Project Update Deck | presentation | Context, Goal, What changed, How it works, Results, Risks & open questions, Next steps, ?Asks | Helps an engineer document project work for coworkers; concrete, short bullets, flags claims needing a number, date or source. |
| Idea / Design Proposal | presentation | Problem, Proposal, Alternatives considered, Design details, Cost & effort, Decision needed | A sharp reviewer pushing for a clear problem, honest alternatives and a specific decision. |
| Blog Post | article | Hook, The problem, The idea, Example / walkthrough, ?Caveats, Takeaway | A technical-blog editor who keeps the author's voice and cuts filler. |
| How-To Guide | notes | Who this is for, Prerequisites, Steps, Verify, ?Troubleshooting | Writes docs someone can follow alone at 2am: numbered steps, prerequisites, verification. |
| Novel — Three Acts | book | Opening image (3000), Inciting incident (3500), Crossing the threshold (4000), Midpoint (4000), All is lost (3500), Climax (4500), Resolution (2500) | A developmental editor tracking arcs, stakes and pacing. |
| Non-fiction Book | book | Introduction (3000), Chapter: The core problem (5000), Chapter: The framework (6000), Chapter: In practice (6000), ?Chapter: Objections (4000), Conclusion (2500) | A non-fiction editor: one argument per chapter, watch for repetition. |

Each seeded section also has one line of guidance (for example Context: "Why this project exists, in two or three sentences. Who asked for it?"). Numbers in brackets are word targets.

---

## 5. Document tabs

All tabs edit one in-memory copy of the document. Every change marks the document dirty and schedules a save 700 ms after the last change (section 11.3). All lists are numbered; most are zebra-striped. Planning tabs (Core ideas, Q&A, Brainstorm, Topics, Prompts' prompt and why fields) open with a hint that "The assistant sees this, but it never appears in exports."

### 5.1 New sections from a template

When a document is created from a template, each template section becomes a document section with: a new id, the title, empty content, the template's guidance, level 1, status "idea", and the template's word target (or 0).

### 5.2 Details (non-books)

At most 820px wide:
- **Type** select and **Template** select ("No template", then all templates). Changing type to or from book swaps Details and Book info.
- **Alternative titles** (section 5.2.1).
- **Goal** ("What should this document achieve?") and **Audience** ("Who is it for? What do they already know?"), growing text areas.

#### 5.2.1 Alternative titles

A list of other title ideas, kept with the document:
- Each row: an editable input, **Use** and **×**.
  - **Use** swaps: that alternative becomes the title, and the current title joins the alternatives.
- An add row: "Add another title idea, then Enter", with **Add**. Duplicates are ignored.

Alternative titles show in the header ("Also …"), in lists, in the book bar search and in the AI context.

### 5.3 Book info (books)

The book's own page, at most 820px wide:
- Type and Template selects, Alternative titles.
- A grid: **Subtitle** ("A short line under the title"), **Author** ("Your name or pen name"), **Status** (Not set, Idea, Planning, Drafting, Editing, Done), **Deadline** (a date), and a progress line "<k> words of <k> · <pct>% · <n> sub-documents" with a wide progress bar when a target is set.
- **Targets** section. Hint: "Rough numbers for an estimate, not rules. Pick a kind of book to fill in typical values, then adjust."
  - **Kind of book** select. Choosing one fills every target. Editing any target by hand sets it back to "Custom".

    | Kind | Chapters | Words per chapter | Sections per chapter | Paragraphs per chapter | Diagrams per chapter |
    |---|---|---|---|---|---|
    | Technical book | 10 | 18,000 | 30 | 260 | 15 |
    | Textbook | 14 | 12,000 | 20 | 180 | 12 |
    | Business / non-fiction | 12 | 5,000 | 6 | 70 | 1 |
    | Short guide / ebook | 8 | 2,500 | 5 | 35 | 3 |
    | Novel | 25 | 3,500 | 1 | 60 | 0 |

    Book length is filled as chapters × words per chapter.
  - Inputs: Book length (words), Chapters, Words per chapter, Sections per chapter, Paragraphs per chapter, Diagrams / images per chapter.
  - Number boxes other than Chapters accept "k" notation: "18k", "18,000" and "18000" all mean 18000. They display "18k" when not focused and the raw text while focused. Unparseable text is ignored.
  - A computed summary line, for example: "About 655 pages, 12.6 h to read. Each chapter about 66 pages, 76 min. 10 chapters × 18k words = 180k words. 150 diagrams in all." When chapters × words per chapter differs from the book length, it says "(over/under the book length by <k>)". With only length and chapters, it gives words per chapter. Minutes under 90 show as "N min", otherwise hours to one decimal.
- **Front and back matter:** three links "Define the preface →", "Define the introduction →", "Define the appendix →". Placeholders: "Coming soon".
- **Goal** ("What should this book achieve?") and **Audience** ("Who is it for?").
- Free-text fields with hints:
  - Pitch — "The back-cover blurb: what the book is and why someone should read it."
  - Reader takeaways — "What the reader can do or understand after finishing it."
  - What the reader should already know — "Skills, tools or background you assume."
  - Tone and style — "How it should sound: e.g. practical, friendly, code-first, no hype."
  - Notes — "Anything else about the book: publisher, format, links, ideas for later."

### 5.4 Brainstorm (books)

One large growing text area (22 rows minimum), placeholder "Ideas, half-thoughts, things readers keep asking, stories worth telling…", and a word count under it.

### 5.5 Topics (books)

Candidate topics for the table of contents.

**Toolbar:**
- A status filter (when there are topics): "All (n)", "Maybe (n)", "In (n)", "Out (n)".
- **Make <n> sub-documents** (primary): creates a sub-document for every topic marked In that has none. Disabled when there are none.
- **Copy contents:** copies the topics marked In as a numbered list. Shows "Copied" for 1.5 s.

**Topic rows** (edge-to-edge zebra rows with an accent bar on focus):
- The number (its position in the full list), an editable title, a status select coloured by status (In green, Maybe amber, Out muted; an Out title is struck through), **↑ ↓**, **Delete**.
  - Delete confirms only if the topic has text: "Delete the topic "<title>"? Its sub-document, if any, is kept."
- Two side-by-side text areas: "Why it should be included" ("What does the reader get from it?") and "Inspiration" ("A book, video, conversation or experience that prompted it").
- **Open "<part title>"** if linked, else **Make sub-document**.

**Making a sub-document** from a topic creates an article inside the book with the topic's title. Its Core ideas "What sparked it" is filled with "Why it's in the book:\n<why>" and "Inspiration:\n<inspiration>". The topic is linked to it and set to In.

**Add form** (a card at the bottom): Topic, the two text areas, **Add topic**. New topics start as Maybe. If the filter hides them, the filter returns to All. Focus returns to the title box.

Empty: "No topics yet. Add the first one below." or "No topics with this status."

### 5.6 Core ideas

Intro: "Step 1, before the outline: why this piece exists. Come back while drafting and mark what still holds, what got shaky and what you dropped."

Blocks (each with a serif 19px heading and a muted hint):
1. **What sparked it** — "The prompt, question, conversation or annoyance that started this. Paste it raw." A growing text area.
2. **Premise** — "The one claim the piece makes, in a sentence. If you can't write it yet, that's the first thing to fix."
3. **Questions it should answer** — "What a reader should be able to answer after reading. Mark one Dropped if it turns out not to be interesting."
4. **Core ideas** — "The few points the piece stands on. If one stops holding up, the outline built on it probably needs to change too."
   - Both lists: numbered rows with editable text, a status select (Open, Holds up, Shaky, Dropped; dropped text is struck through), a Read button and Delete; an add row with an example placeholder and **Add**.
5. **Challenge it** — **Read all** (premise, questions and ideas), and **Challenge with Claude** (primary; "Challenge again" once there is a review; "Stop" while running).
   - Hint: "Claude checks whether the premise is true and interesting, whether the questions are worth answering, and where the draft has drifted."
   - The request asks Claude, as a sharp, fair editor, to check: (1) the premise: true and interesting, and who would disagree; (2) the questions: which are worth answering, which are obvious, vague or answered everywhere, with a better question if there is one; (3) the ideas: strong or weak; (4) the draft: where the outline drifts from these ideas or fails to answer the questions. It ends with the one change that would most improve the piece.
   - The reply streams into a card and is saved on the document with its time: "Last challenged <date time>", Read, **Clear**, then the rendered Markdown.
   - Disabled when Claude is offline, or when the block is empty.

### 5.7 Q&A (research log)

Intro: "Your research log: questions, what you found and where you found it. The assistant sees all of this, but it never appears in Markdown exports."

**Questions** block:
- A status filter (All, Open, Answered, Dropped, with counts).
- Add row: "What do you need to find out?" and **Add question** (primary). New questions go to the top.
- Each question (numbered):
  - the question (bold, growing text area);
  - the answer ("What you've found so far");
  - its **sources**: rows of Title ("Title or who said it"), URL, Note ("What it says or supports"), with **Open** (only when the URL looks like a web address; a bare domain gets https:// added), **Add to Sources** ("In Sources" once it is there), **Delete**; then **Add source**;
  - a status select (Answered green; Dropped muted and struck through), Read (when answered), **Delete** (confirms if it has an answer or sources).

**Other information** block: "Background, quotes, numbers and links that don't belong to one question." A text area ("Paste anything worth keeping.") and its own source rows.

**Add to Sources** copies the source to the document's exported Sources list (title, normalised URL, note, no section). A source counts as already there when a Sources entry has the same URL, or, without a URL, the same title.

### 5.8 Outline ("Chapters" on a book)

The main writing view. It has a contents panel on the right (section 8) whose entries are the sections.

**Toolbar:**
- **Brain dump → outline** (toggles the brain dump card).
- **Add section** / **Add chapter** (appends an empty section at the level of the last one).
- **Titles only** / **Show text** (compact mode).
- **Read all sections** / **Read all chapters** / **Stop**.
- Right: "Template: <name>", if any.

**Brain dump card** (open by default when there are notes, or when no section has text):
- Hint: "Paste or type everything you know — meeting notes, Slack threads, half-sentences. Claude shapes it into sections (following "<template>") and moves minor details to Extras."
- A text area saved as the document's `brainDump`.
- Buttons:
  - **Build outline** (no sections yet) or **Rebuild outline** (replaces the sections; confirms if any section has text: "Replace the current outline? Existing section text will be lost, and so will the prompts of sections whose titles change.");
  - **Append as new sections**;
  - **Clear** (confirms);
  - an offline hint when Claude is unavailable.
- The structured call (section 10.4) returns sections and extras.
  - New sections get status "drafting" if they have content, else "idea".
  - On rebuild, a new section whose title matches an old one (case-insensitive) keeps the old guidance, word target, prompt and why.
  - Returned extras are appended to Extras.
  - The card closes afterwards.

**Section cards** (a list, 10px apart; sub-points indented 36px with a pale background):
- **Head row:**
  - a number for level-1 sections ("1", "2" …; "Chapter 1" on a book), none for sub-points;
  - the title input (bold 15px, borderless until hover; placeholder "<Unit> title");
  - a status select (idea, drafting, review, done);
  - **Read** / **Stop** (reads from this section to the end);
  - a **More** menu: Move up, Move down, Indent (sub-point) / Outdent, Insert below, Move to Extras, a colour picker (none plus nine colours), Delete (red).
- **Body** (hidden in compact mode):
  - a growing text area with the content. The placeholder is the section's guidance, else "Notes, bullets or prose…";
  - while that section is being read aloud, the text is replaced by a read-only view of the same text split into sentence spans, with the current sentence highlighted. Clicking it stops reading so it can be edited.
- **Foot row:**
  - "<n> words", and on a book "/ target [number box, step 500]" with a progress bar;
  - a muted "Guidance" hint with the guidance as tooltip, when the section has both guidance and text;
  - **Draft with Claude** (empty section) or **Expand with Claude** (has text); "Stop" while running.
- A section with a colour gets a 10% tint of that colour as its background.
- Focusing a card makes it the tab's current item (in the URL).
- A linked section (from the URL) scrolls to centre and flashes for 1.6 s.
- **Move to Extras** turns the section into an extra "<title>: <content>" and removes it.

**Draft / Expand with Claude:** pending edits are flushed, then a chat request streams the reply into the section:
- empty: "Draft the <unit> "<title>" (<guidance>). Use what the rest of the document says. Return only the body text, no heading. If you would need facts I have not given, write them as [TODO: ...]."
- with text: "Expand and improve the <unit> "<title>". Keep my points and voice. Return only the new text that should follow what is already there, no heading." The reply is appended after the existing text and a blank line.

**Read-along:** the items are, per section, the title then each sentence piece of the content (section 9.2). Section titles are the section starts for the transport. A side marker (a 3px accent bar with the sentence number) sits beside the current sentence. The transport's track takes each section's colour from the contents panel.

Empty: "No sections yet. Use the brain dump above or add one." ("chapters" on a book).

### 5.9 Prompts

Side-by-side writing: each section has a prompt and a reason on the left and its text on the right. The right side is the section's own content, so it is the same text the Outline, Preview and exports use.

**Toolbar:**
- **Add section**;
- **Write <n> missing** (primary): writes every section that has a prompt and no text, in order, stopping at the first failure; or **Stop** while writing;
- "<k> of <n> sections have a prompt";
- an offline hint.

Column heads: "Prompt, and why it's here" and "Text (the same text as the Outline)".

**Rows** (cards):
- Head: number, title input, ↑, ↓, Delete (confirms if there is a prompt or text).
- Left:
  - prompt ("What should this section say? Paste the points, tone, examples and length you want.");
  - "Why I added this section" ("What does the reader need this for? If you can't say, maybe it should go.");
  - **Write from prompt** / **Rewrite from prompt** (primary, needs a prompt), or **Stop**;
  - **Undo rewrite** when a previous text is kept: it swaps the text with the one from before the last rewrite.
- Right: the content text area (read-only while writing), "<n> words" or "Writing…", and Read.

**Writing a section:**
- The instruction: "Write the <unit> "<title>" of this document from my prompt. This text replaces whatever that <unit> says now. Stay consistent with the rest of the document and don't repeat it. Return only the body text, no heading. If you would need facts I have not given, write them as [TODO: ...]." followed by the why (if any) and the prompt.
- The reply streams into the content. A blank title is filled from the first line of the prompt (60 characters at most). An "idea" status becomes "drafting". The text from before is kept as `prevContent` for Undo.
- If the stream ends with an error marker (section 10.3), the old text is put back and the error is shown.
- After each section the document is saved, so the next section sees it.

### 5.10 Slides

**Toolbar:**
- **Build from outline** (instant; needs sections);
- **Generate with Claude** (primary; "Generating…") with a slide count box (3–30, default sections + 2, clamped 5–15) and "slides";
- **Add slide**;
- right side: **Read deck**, **Present**, **Export .pptx**.

Building or generating replaces the slides; if slides exist it confirms "Replace the current slides?".

**Build from outline:**
- A title slide: the title, with the goal and "For: <audience>" as lines.
- One slide per level-1 section. Content lines come from list lines, or prose split into sentences, with markers stripped. The first five become bullets; the rest become speaker notes.
- Level-2 sections are added as a bullet on the previous slide.

**Generate with Claude:** a structured call for about N slides: a title slide first, one per key idea, ending with next steps or a takeaway; 3–5 bullets under 12 words each; speaker notes of 2–5 sentences; extras only if essential.

**Editor** (two columns: a 220px numbered slide list, and the editor, at most 760px):
- A 16:9 **preview** of the selected slide. White, dark text.
  - Content slides: an H2 with a 0.5cqw accent underline, then bullets.
  - The first slide is a title slide: the heading, then the bullets as plain lines.
  - Sizes scale with the preview width (heading 4.2% of the width, bullets 2.6%).
- The title input, Read, **Up**, **Down**, **Delete**.
- "Bullets — one per line" text area. Bullets are stored as one newline-separated string.
- "Speaker notes" ("What you say out loud").
- The selected slide is the tab's URL item.

**Present:** full screen on a near-black background.
- The slide is centred as large as fits, with its notes in muted text under it.
- A floating bar: Prev, "i / n", Next, **Narrate** (when speech works), Exit.
- Keys: Right, Space or PageDown next; Left or PageUp previous; Escape exits. Clicking the slide advances.
- **Narrate** reads each slide (its title, then its notes, or its bullets if there are no notes) and advances 0.9 s after each finishes.

**Export .pptx** (wide 16:9 layout, white backgrounds):
- Title slide: title 40pt bold dark at the vertical middle, bullets 20pt grey under it.
- Content slides: title 30pt bold, a short accent bar (`#3A5BD9`) under it, bullets 22pt with spacing.
- Speaker notes are added as notes. File "<title>.pptx".

Empty: "No slides yet. Build them from the outline — instantly, or with Claude writing tighter bullets and speaker notes."

### 5.11 Extras

Intro: "The parking lot: details that are relevant but feel too minor, too risky or too "in the weeds" for the main text. They are left out of exports, but the assistant can see them and tell you which ones actually belong."

- Add row: "e.g. We also tried Kafka first but dropped it after the load test" and **Park it** (primary). New extras go to the top.
- **Read all extras**.
- Each extra (numbered): editable text, a section select ("Not tied to a section" or "<n>. <title>"), Read, a promote button, Delete.
  - The promote button reads **Move into section** when tied to a section (its text is appended to that section after a blank line), else **Make a section** (a new section titled with the first 60 characters). The extra is then removed.
- Empty: "Nothing parked yet."

### 5.12 Sources

- An add card: Title ("Title (doc, ticket, paper, person)"), URL, Note ("Why it matters / what it supports"), a section select ("Whole document" or a section), **Add source**. A title or a URL is required; a missing title takes the URL.
- A filter by section ("All sections") and **Copy as list**. The list format is "n. Title — URL (note)".
- Each source (numbered): editable bold title, **Open** (when there is a URL), Delete; URL and Note inputs in muted style; a section select; a tag pill with the section name.
- Empty: "No sources yet." or "No sources for this section."

### 5.13 Template check

- **Check against** select ("Choose a template"). The default is the document's template, else the first template of the same type.
- **Use as this doc's template** when the chosen one differs.
- **Review with Claude** (primary; "Stop review" while running).

**Scan** (computed in the browser):
- Each template section is matched to the unused document section with the most similar title. Similarity is computed on lower-cased words, with punctuation and common stop words ("the", "a", "and", "of", "to", "for", "in", "on", "with", "what", "how", "why", "your", "our" …) removed: the words in common divided by the smaller word count. A match needs at least 0.5. Each document section is used once.
- Status: **Covered** (25 words or more), **Thin** (1–24), **Empty** (0), **Missing** (no match).
- Score: covered rows / all rows, as a percentage (100 with no rows).

**View:**
- A summary: the score big in serif with "sections covered", "<k> of <n> required sections are written. <m> missing." (or "Nothing missing."), and **Add all missing**.
- Numbered rows: template title (" · optional" if so), guidance, "Matched: "<doc section title>"" when the titles differ, a status badge ("Covered · 120w"), and **Add** on missing rows.
  - Badges: covered green, thin and empty amber, missing red.
  - Added sections take the template title, guidance and word target.
- "Not in the template: <titles>" for document sections nothing matched.
- **Review with Claude** streams a review into a card ("Claude's review", Read). It asks, per template section, whether the document covers it and what is missing or weak, then the 3 highest-impact fixes, then which extras deserve to move into the main text and where.

Without a template: "Pick a template to scan this document for missing or thin sections."

---

## 6. The Preview tab

The Preview is a typeset reading view of the document's Markdown (on a book, the whole book). It is where the author proofreads, listens, edits in place with tracked changes, and leaves margin notes. It is the most complex screen in the app.

### 6.1 What it renders

- The source is the document exported as Markdown (section 11.4) without slides and without extras, plus an invisible marker line before each section, `<!--sec:<docId>:<sectionId>:<draftStartedAt>-->`, so the preview can wrap, edit and track each section.
- Sections with a pending draft show their tracked changes against `draft.base` (section 6.6).
- Heading levels shift down two: the document title (`#`) renders as H3 (serif 26px), level-1 sections (`##`) as H4 (serif 20px), sub-points (`###`) as H5 (15px).
- Each section is wrapped in a block tagged with its document id and section id.
- Body text 14px, line height 1.65; paragraphs 12px apart.
- On a book, parts follow the book's own sections, each part's headings pushed down one level, so a part title is an H4.

### 6.2 Figures and snippets

After rendering, the preview numbers figures and code listings:
- **What counts as a figure:**
  - an image alone in its paragraph (its title attribute is the caption);
  - a figure block (pipeline, trace, chunks, tree, chart; its `title:` line is the caption);
  - a code block whose text looks like a diagram: box-drawing characters, arrows such as `-->` or `==>`, or a first word such as graph, flowchart, sequenceDiagram, classDiagram, stateDiagram, erDiagram, gantt, journey, mindmap or digraph.
- **What counts as a snippet:** a highlighted code listing with two or more lines, or one headed `# file: <name>`, that is not inside a trace.
  - Its caption is the file name (plus " (continued)" when the header says so).
  - Otherwise it is the first-line comment, or the language name.
  - For shell, the caption describes the commands: "Install numpy and anthropic, then run rag.py". The rules: pip/uv/npm/pnpm/yarn install → "install <packages>"; python → "run <script>"; export → "set <VAR>"; mkdir → "create <dirs>"; cd → "go to <dir>"; git clone → "clone the repo"; docker up/build → "start the containers" / "build the image"; curl → "call the API with curl".
- Each figure is wrapped in a figure element with a caption "**Fig C-N** <caption>". Each snippet gets "**Snippet C-K** <caption>". Figures and snippets are counted separately.
  - C is the chapter: the part's position in its book for a part, 1 for a lone document.
  - In a whole-book preview, C starts at 0 and steps up at each part title, and the counters restart.
  - A figure inside a removed tracked block gets no number.
- Figures are at most 600px wide (traces 780px, side pipelines 860px; images and code fit their content). Captions are 12.5px muted with the bold label in the text colour.
- A `callouts` block stays attached right after its code inside the figure.
- **Legend boxes:** a paragraph that is just a bold "Legend" (or "Legend:") followed by a list is boxed together, smaller, on a light grey background.

### 6.3 Code in the preview

- **Line numbers.** Code blocks headed `# file: <name>` get a gutter of line numbers. The header line has no number. A later block headed `# file: <name> (continued)` continues that file's numbering; a header without "(continued)" starts the file again. Other highlighted snippets of two or more lines are numbered from 1 and are not linkable. The gutter matches the code's font and line height.
- **File references.** Inline code in the prose that names a known file (for example `` `quick_rag.py` ``) is coloured and links to line 1 of that file.
- **Trace line links** (`file:line` in a trace) and file references:
  - Click: jump to that line in the code (the line lands at the height where the link was, or halfway down). A "← Back" button (or "← Back to step N" from a trace step) appears by the code. Browser Back returns to the link and flashes it; Forward jumps again.
  - Ctrl+click (Cmd+click): **pin** the whole file in a floating panel. The panel is draggable by its header, resizable from its corner, and remembers its position and size. Its header reads "<file> · line N · drag to move, corner to resize · Esc to close", with a close ×. The target line is highlighted and placed level with the link. Escape closes it.
  - **Peek** (an option on every trace, "Show code when hovering a line number"): hovering a trace line link shows a popup with 11 lines either side, the target line highlighted, placed to the right of the trace and kept on screen.
- When a document shows the same file more than once (a skeleton, then the real code), links go to the last copy.
- **Copy buttons:** each snippet has one above its code and one in its caption. A one-line command gets one at its right. Copying drops the `# file:` header line. The button shows a check (or a failure state) for 1.6 s.
- **Callouts** (section 7.7) draw bands and numbered notes over a code block.

### 6.4 Section links

Every heading gets a hover "#" link to `#/doc/<id>/preview/<its first sentence number>`. The "#" is drawn by CSS, so heading text and read-aloud are unchanged. Clicking it smooth-scrolls to the heading, puts the link in the URL (replacing the entry) and copies the full link, then briefly shows "copied".

### 6.5 Preview bar

A toolbar pinned at the top of the tab, spanning the page and its side panels. Square 28×26px icon buttons in a joined group, accented when on, all remembered:
- **Indent under main headings:** indents everything that belongs to each top-level heading. Kept in step with the same button in the contents panel.
- **Figures and snippets in the contents:** lists each figure and snippet as a row under its heading in the contents panel. Remembered per document.
- **Line numbers on headings:** shows each heading's line number in the document's Markdown to its left, in a small grey monospace. The count skips the invisible markers and removed tracked blocks.
- **Highlight pronouns (n):** highlights every pronoun outside code with a pale yellow background (`#fde68a`; dark mode `#854d0e`). The button shows the total.
  - The pronoun list: I, me, my, mine, myself, your, yours, yourself, yourselves, he, him, his, himself, she, her, hers, herself, it, its, itself, we, us, our, ours, ourselves, they, them, their, theirs, themselves, these, those, whom, whose, which, what, whoever, whatever, whichever, someone, somebody, something, anyone, anybody, anything, everyone, everybody, everything, no-one, nobody, nothing, each, either, neither, ones. Also "one" when it ends a phrase or comes before that, which, who, whose or of.
  - Highlights must not change the text. Use the CSS Custom Highlight API or an equivalent overlay.
- **Pronoun count per sentence (n):** shows each sentence's pronoun count as a small number after its last word. The button shows how many sentences have pronouns.
- **Underline sentence subjects (n):** underlines the main subject of each sentence (2px blue). In a compound sentence it underlines the subject of each independent clause. Rules:
  1. split at ";" and at ", and" / ", so" / ", but" / ", yet";
  2. skip an opening subordinate clause or prepositional phrase up to its comma;
  3. the subject is the words from the clause start up to the first finite verb, minus adverbs right before the verb and anything from a relative pronoun on;
  4. a comma before any verb ends an opening phrase;
  5. no words before the verb (an imperative) means no subject.
  Inline code spans count as one noun. Uses a part-of-speech tagger loaded on first use.
- Quoted text ("…" or “…”, marks included) is always coloured teal (`#0f766e`; dark `#5eead4`), outside code.
- All highlights recompute after any change to the page.

At the right end of the bar:
- When tracked changes exist: "<n> changes", **✓ Accept all** (green) and **✕ Reject all** (red), joined.
- In draft mode: the hint "Drafting · click a section to edit it" or "Drafting · use the pencil to edit", and the **Click to edit** toggle.
- **Draft** toggle (pencil): "Start a draft: edit sections with the pencils; your changes are tracked".
- **History** toggle, when any section has history.
- **Notes** toggle: show or hide the margin notes.

### 6.6 Editing in place and tracked changes

**Opening an editor:**
- A **section pencil** appears beside the heading of the section under the mouse: "Edit this whole section (changes are tracked)".
- A **paragraph pencil** appears left of the block under the mouse (a paragraph, list item, quote or table): "Edit this paragraph (changes are tracked)".
- Pencils hide 400 ms after the mouse leaves.
- In **draft mode** with **Click to edit** on, a click anywhere in a section (not on a link, button, callout, code link or chart) opens the section editor.

**The editor** is laid over the section (or the paragraph), as wide as the section, with an accent border and shadow:
- Header: "Editing "<title>"" or "Editing a paragraph of "<title>"", "Ctrl+Enter saves · Esc cancels", **▶ Play** / **■ Stop**, **Cancel**, **Save**.
  - Play reads the editor's text as it is now. Table rule rows are dropped, table cells are read as separate sentences, and `{logo:…}` marks are skipped.
- A spell-checked text area that grows with its content (at least the section's height, or 160px).
- **Rewrite selection:** selecting text shows a bar "Rewrite selection (<n> chars)", an input ("What should change? e.g. shorter, no pronouns, define the term") and **Rewrite**.
  - Enter submits; Escape stops or closes it; **Stop** while running; then **Undo rewrite**.
  - The request sends the whole section for context and the selection, and asks for only the replacement text in the same Markdown, keeping inline code, links and formatting, and following the writing style rules.
  - The reply replaces the selection, keeping the selection's own leading and trailing whitespace. The new text is then selected.
- A paragraph editor finds the paragraph's text in the section's content. If the same text appears twice, it takes the copy nearest the expected position. If the text cannot be found as one piece, it falls back to the whole section.

**Saving:**
- A paragraph is spliced back into the current content where it was, or wherever it is now.
- If the text changed:
  - the first change starts a draft: `draft = {base: <content before>, startedAt: now}`;
  - the content is replaced and a revision is logged (section 6.7);
  - if the text is now equal to `draft.base`, the draft is dropped.
- The page keeps the edited paragraph or heading at the same screen position after the preview rebuilds.

**Showing changes:**
- A word-level diff of `draft.base` against the content. Tokens are words, whitespace runs, and whole fenced blocks (a fence counts only at the start of a line). Common ends are trimmed, then an LCS on the middle.
- Inserted words: a 1px wavy blue underline (`#2563eb`). Deleted words: red strike-through (`#dc2626`). Deletions come before insertions in each change, and both share one change number.
- A changed fenced block shows the old block as a "REMOVED" block (red left bar, faded) and the new one as an "ADDED" block (blue left bar).
- Under the heading of each section with changes, a bar: "Tracked changes since <date time>", **▶ Before** and **▶ With changes** (slate buttons that read the section aloud as it was, or as it is), **✓ Accept** and **✕ Reject** for the whole section.
- Hovering any change shows a small toolbar just above it: **✓ Accept** / **✕ Reject** for that one change. Every part of that change is highlighted while hovered.
- Accepting a change folds it into the base. Rejecting it puts the base's words back into the text. When base and text match, the draft is dropped.

**Read-aloud and changes:** by default, deleted text is not read. **▶ Before** re-marks the sentences for the original side (inserted text skipped, deleted text read) and reads just that section.

### 6.7 Revision history

- Each section keeps its last 50 revisions: `{at, text, kind}`. Kinds: Original, Edited, Accepted, Rejected, Accepted all, Rejected all, Restored.
- The first logged change also records the text it started from as "Original".
- An accept does not change the text but is still logged.
- **History panel** (section 6.9): one heading row per section with history, then its revisions newest first: "<Kind> · <date time> · +<added> −<removed>" (word counts against the previous revision).
  - Clicking a row opens the **revision viewer**.
  - **↺** restores that revision.
- **Revision viewer** (a modal): "<section title>", "<Kind> · <time> · version k of n · marked against the version before", **‹ Older**, **Newer ›**, **↺ Restore**, **Close**. The body renders the revision with its differences from the previous revision marked.
- **Restore** puts the revision's text back as a tracked change: it starts a draft if none, and logs "Restored".

### 6.8 Margin notes

- Notes attach to blocks: headings, paragraphs, list items, code blocks and quotes.
- **Wide layout** (the tab body has at least 960px of content width): a 270px notes column on the right, with a faint sticky "NOTES" label. Clicking the blank column level with a block opens a note there. Notes sit level with their block and are pushed down so they never overlap.
- **Narrow layout:** notes sit under their block. Alt+click a block to start a note.
- A note is a small card: white, a 1px border, a 3px top border in the note colour (`#f2c27a`), a borderless 13px text area that grows, and a state line ("saved" briefly, or "not saved").
- Notes save 600 ms after typing stops, and with keep-alive when the page unloads. An emptied note is deleted.
- Each note is keyed by "<section slug>-b<block index>". The section slug comes from the nearest H4 heading text; a repeated slug gets "-2", "-3". The note also stores an anchor: the block's first 48 characters, lower-cased.
  - After an edit, a note whose key now points at a different block finds its block again by the anchor. It is then saved under the new key and the old key is deleted.
  - A note whose block is gone stays stored, hidden, in case the block comes back.
- Notes live outside the document (section 11.2), so the document's autosave never overwrites them.
- Hidden by the Notes toggle (remembered). Never printed.

### 6.9 Side panels of the Preview

The Preview has five side panels, each a contents-style list (section 8) in its own column, plus an icon rail to their right that toggles each:

| Panel | Rows | Row actions |
|---|---|---|
| TOC | Headings (with colours and code/diagram/image markers taken from the matching section), optionally figures and snippets | |
| Figures | Each numbered figure, by caption | |
| Snippets | Each numbered snippet, by caption | |
| Changes | Each section with changes, then one row per change: "was → now", "+ now" or "− was", each side cut to 48 characters | ✓ keep / ✕ undo (a section row resolves all its changes) |
| History | Section 6.7 | ↺ restore |

- Rail buttons are disabled ("No <panel> in this document") when the panel has no rows.
- When figures and snippets are listed in the TOC, they appear as rows one level below the heading they sit under. Figures have a teal left line, snippets a purple one, and the "Fig 2-4" or "Snippet 2-1" tag is shown in italics with a colon.

### 6.10 Reading the preview aloud

- **Sentences** come from the rendered blocks: headings H3–H6, paragraphs, list items, table cells (row by row), quotes, and trace descriptions. Code blocks are skipped.
  - A heading is always one sentence.
  - H3–H5 sentences are section starts.
  - Each sentence is wrapped in spans that share its index. A sentence crossing inline markup becomes several spans with the same index.
- In a trace in screenplay mode, a step's code row can be read as one sentence. The code is made speakable: comments dropped, "a.b" read as "a dot b", "==" as "is equal to", "!=" as "is not equal to", "=" as "equals", underscores as spaces, brackets and quotes removed. It is read only when "Read code lines aloud" is on.
- Sentences inside folded trace rows are skipped while reading.
- **Double-click**, or Ctrl+click, a sentence to read from there.
- The current sentence has a soft accent background. When stopped, the current position is shown as a 2px accent underline instead (the "cue").
- A side marker (a 3px accent bar with the sentence number) sits left of the current sentence.
- While playing, the page keeps the current sentence on screen (it scrolls when the sentence is within 70px of the top or 130px of the bottom).
- The current sentence number is the tab's URL item. Opening a link to sentence N scrolls there once.
- The transport (section 9.3) gets:
  - section names with their depth (a lone first heading at the shallowest level counts as the title);
  - colours from the contents panel;
  - **markers** for images, diagrams and code, placed after the last sentence before them. An image marker carries its source; code and diagram markers carry their text.

### 6.11 Keeping the reader's place

The preview rebuilds its HTML when the Markdown changes (after a save, a version change or a side-of-changes switch). Before rebuilding it records the first paragraph or heading at the top of the view and its offset. After rebuilding it puts that element back at the same offset, again as each image loads and as side panels open, for up to 3 s. A wheel or touch by the user cancels this. After an editor save, the edited block is the anchor.

---

## 7. Markdown dialect and figure blocks

One renderer is used everywhere: the Preview, assistant answers, Claude reviews, and the revision viewer. It escapes all HTML first. It is line-based and deliberately small.

### 7.1 Blocks

- Headings `#`–`######` (shifted down two levels, at most H6).
- Bullet lists (`-`, `*`, `•`) and numbered lists (`1.` or `1)`), one level.
- Quotes (`>`), one line per quote element.
- Paragraphs: each non-blank line is its own paragraph.
- **Tables:** consecutive lines starting with `|`, the second being a rule row (`|---|`).
  - A cell that is just `<` merges into the cell on its left (a column span).
  - A row whose first cell is empty continues the entry above: no rule between them, and the same zebra stripe. Zebra stripes count entries, not rows.
  - Tables scroll sideways when too wide. The first column does not wrap.
  - Without a rule row, the lines render as paragraphs.
- **Fenced code** (three backticks, with a language): highlighted when the language is known, plain otherwise. Special languages render figures (sections 7.3 to 7.8).
- **Panels:** a line `:::panel <Label>` opens a boxed aside (pale background, an uppercase accent label); a line `:::` closes it. Panels never span sections.
- In sections, each paragraph, list item, quote and table records its source line range, so the paragraph editor can find it.

### 7.2 Inline

- `` `code` ``, `**bold**`, `*italic*`.
- Links `[text](https://…)` open in a new tab. Site-relative links `[text](/files/…)` are same-tab, and download when they end in .zip, .pdf, .tar, .gz, .py, .md, .txt or .csv.
- Images `![alt](https://…)` or `![alt](/files/…)` only, lazy-loaded, full width at most.
- `{logo:name}`: a company logo, about 1.25em high, inline. Known names: numpy, sentence-transformers, anthropic, anthropic sdk, claude api, claude, klarna, uber, walmart, github, amazon, lumen. An unknown name renders as a lettered badge.
- `{swatch:#hex}` or `{swatch:name}`: a round colour patch, 2em, inline.
- `{patch:#hex}`: a 48px square colour patch.
- Tracked-change marks (internal private-use characters) become `ins` and `del` elements.

### 7.3 `pipeline` — flow diagrams

Rows of step cards built from HTML (not an image), styled by the app theme. One instruction per line, fields separated by `|`:

| Line | Meaning |
|---|---|
| `title: Caption` | The figure caption. |
| `lane: Name \| note \| <px> \| merge` | Starts a row of steps. The note can name files (`.py`, `.js`, `.md` …), shown in italics. Optional extra space above. `merge` draws curved connectors from each card into the shared box below. |
| `align: center` | Centres every row. |
| `animate: on` | Animates the flow (below). |
| `size: 96x140` | Fixes every card's width and height; rows never wrap and scroll sideways. |
| `...` | The next step follows without an arrow. |
| `[n] Step \| detail \| icon` | A card. `[n]` sets its tag (else 1, 2, 3 …; once any step in a lane has a tag, untagged steps have none). `[-]` means no number. The icon is optional and is guessed from the name. |
| `[n] Step \| detail \| icon \| under` | Starts a second row under the previous card, with an arrow down into it. `under \| Other` lines it up with card Other in another lane. |
| `[n] Step \| detail \| icon \| -> Other \| label` | A square-cornered wire to card Other in another lane, through the gap between lanes, with an optional label. |
| `shared: Name \| detail \| above \| below` | A box between two lanes. A label that starts with a step's name ("Store writes", "Search reads") draws the link from that step: an arrow down from the lane above (writes), or an arrow out and back in for the lane below (reads). |
| `shared: Name \| detail \| \| \| right` | Puts the shared box in a column on the right, wired to steps marked `writes` (one arrow in) or `reads` (out and back). |

- **Icons:** braces, rerank, ingest, doc, split (scissors), embed, db (cylinder), question, search, prompt, answer, model (sparkle), code, user, tool, test, chart. They are guessed from words in the name: rank/sort; ingest/import/upload; load/doc/file/read; split/chunk; embed/vector; store/index/database; question/ask/query; search/retrieve/find; prompt/context; answer/reply/respond; llm/model/claude/generate; code/run; user/customer/human; tool/call; test/case; eval/metric/score.
- **Look:** each card has a 1px border, a 3px top border in its lane colour (four lane colours rotate), a number tag, an icon, a bold name and a small detail line. Arrows "→" sit between cards. Vector-store cards get a store style.
- **Wires** are drawn as an SVG overlay after layout and again on resize. They are square-cornered, 2px, with arrowheads, in the colour of the lane they serve. Parallel wires in one gap are offset 7px apart. Labels sit beside the drop into the lower step.
- **Animation:** a play/stop button. Lane by lane, a copy of each card's icon travels along the arrow to the next card, and along wires, and the card it reaches pulses. A wire up into an earlier lane is followed as a call and returned from.
  - Options (checkboxes, remembered): "Icon at each waypoint", "Line between waypoints", "All lanes at once".

### 7.4 `trace` — call screenplays

A list of function calls in order, with the data after each one. One line per entry, fields separated by ` | `:

| Line | Meaning |
|---|---|
| `title: Caption` | Caption. |
| `actor: NAME \| what it is \| what it does` | A legend row. |
| `> $ python rag.py \| what \| data \| ACTOR \| chips \| file:line` | The starting command: step 1; everything after nests under it. |
| `call() \| what \| data \| ACTOR \| chips \| file:line` | One call. Indent two spaces per level for calls made inside the one above. In data, `\n` starts a new line. |

- **Chips:** "~2 s · blocks · network · async in a server". Times (starting with `~ < > ≈` or with ms/s/min) go beside the file link; "block…", "async…" and other words become typed chips beside the data.
- **Actors** get a number and a colour the first time they appear in a rendered document and keep them in every trace after that. Ten colours rotate: `#2563eb #c2410c #0f766e #7c3aed #be185d #4d7c0f #0891b2 #a16207 #dc2626 #475569`.
  - Each actor gets an icon picked from its name and description: script, plug (SDK or client), cloud (API, network, server), cube (class), fn (function), folder (files, disk, standard library), grid (numpy, matrix), box (library or package), chip (model, LLM, embedding), else a dot.
  - Known logos are used instead.
- **Legend table:** #, Actor, What it is, and What it does (only if any actor has one).
- **Each step row:** a clock "m:ss.s" (when the call starts), a fold button when it has nested calls ("+N hidden" when folded), the step number, the actor badge, the call (code if it ends in ")", else italic), the `file:line` link (line numbers zero-padded to a common width), the description, the data (monospace, pre-wrapped), the chips, and the actor icon. Rows indent 20px per depth.
- **Clock:** a call starts where its previous sibling ended (or where its parent started) and lasts its own time estimate or as long as its nested calls, whichever is longer. A range such as "2–3 s" counts as its midpoint.
- **Options** on every trace, shared app-wide and remembered:
  - **Screenplay mode:** taller rows with the source line of each step shown (two dimmed lines of context either side), chips beside the code row, and an async call's wait drawn as its own row. The row's height grows with the logarithm of the wait, from 22px to 96px.
  - **Read code lines aloud** (screenplay only).
  - **Show code when hovering a line number.**
  - **Expand all** and **Collapse all** buttons.

### 7.5 `chunks` — text chunking illustration

Header lines `size:` (default 800), `overlap:` (default 150) and `title:`, then a `---` line, then sample text.
- The figure computes chunks with one rule: a window of `size` characters ends at the last paragraph break in the window when that break is in the window's second half, else with a hard cut. The next window starts `overlap` characters before the cut.
- The figure shows:
  - a "Chunking rules" box restating the four rules with the numbers;
  - the text with each chunk tinted (three tints rotate), the overlap striped in both chunks' tints, and a numbered badge where each chunk starts;
  - a legend, one line per chunk: "Characters a–b." plus why it ended there, and a line explaining the stripes.

### 7.6 `tree` — file trees

An optional `title:` line, then a box-drawing tree (`├──`, `└──`, `│`). A `# comment` after a name shows in a column on the right. Each four-character prefix becomes a guide cell so the lines join up. Folders (names ending in "/") and files get icons. In "fixtures/company.jsonl" the folder part is grey.

### 7.7 `callouts` — notes over code

Placed right after a code block; one line per range: `1-6 | Setup | Imports and the embedding model. | gray`.
- Each range gets a light band behind its lines, with a rule above every band but the first, in the range's colour.
- Each range's numbered note sits over the right edge of the code, one line below the top of its range. When a note is taller than its range, the code opens a gap after the range.
- Hovering a note picks out its lines, fades the rest, and shows a button that copies that range's code.
- Line numbers are the gutter numbers; a `# file:` header line has no number.

### 7.8 `chart` — SVG charts

The body is JSON. Common fields: `type`, `title` (caption), `headline` (drawn at the top in bold), `sub`, `unit` ("$" and "$M"-style units go before the number; "%" and "x" after; others after a space). Width 680px. Colours come from the theme, so charts work in dark mode.

| Type | Fields |
|---|---|
| line | `x` labels, `series [{name, values, accent?}]`, `marks [{at, text}]`, `projectedFrom?` |
| bars | `x`, `bars [{name, values, tone: good\|bad\|accent\|muted}]`, `line?`, `ref? {value, label}`, `projectedFrom?`. Negative values draw down from zero. |
| stacked | `x`, `series` stacked bottom-up, `totals?`, `ref?` |
| hbar | `items [{name, value, lo?, hi?}]`, with the target range drawn over each bar |
| scatter | `points [{name, x, y, x2?}]`, `xLabel`, `yLabel`; `x2` draws an arrow from x to x2 |
| lines3d | Many funds' performance over time in a turnable 3D box (below) |

- Axes use "nice" tick steps (1, 2, 2.5 or 5 times a power of ten) and always include zero.
- **lines3d** (Should, a specialised chart): `funds [{name, strategy, vintage, tvpi[], dpi[]}]` or `sample {count, seed, asOf}` for generated illustrative funds; `metric` tvpi, dpi or ncf.
  - The x axis is fund age in years, y the metric, and depth one lane per fund.
  - Controls: metric buttons (TVPI, DPI, Net cash flow), view 3D or Flat, depth order Vintage or Strategy, a "Strategy medians" checkbox, and strategy filter chips with counts.
  - Drag to turn. Hover shows a tooltip. Click a line to pin it for comparison (pins listed with values, each removable, and Clear).
  - It is drawn on a canvas after the page renders, and its controls are kept out of read-aloud.

### 7.9 Rules for figure blocks

- Figure blocks render the same in the assistant chat as in the preview.
- Interactive pieces (wires, merges, animation) must work wherever the HTML lands, so build them as self-contained custom elements or equivalent components that draw themselves when attached and redraw on resize.

---

## 8. Contents panel and shared list widgets

### 8.1 The contents panel

A collapsible, resizable column to the right of a tab's page. The Outline uses one (entries are sections); the Preview uses five (section 6.9). Each instance can keep its own remembered settings.

**Layout:**
- Default 250px; resizable from its left edge between 160px and 520px (and at most 45% of the window). Double-click resets; arrows move by 16px.
- Collapsed: a 36px strip with a show button and the label written vertically. The collapsed state is remembered per panel.
- Hidden entirely when there are fewer entries than its minimum: 2 for the main contents, 1 for the others.
- When the first entry is the only one at the top level (the document title), it is hidden unless **T** is on, so sections number from 1.

**Header:** the label and tools (28px square buttons, accented when on, all remembered):
- **Follow** (on by default): mark the entry for the part of the page in view, and keep it visible in the list. The list scrolls on its own; the page never moves.
- **Expand all**, **Collapse all**.
- **Top-level background:** gives each top-level section a background tint, on the page and in the list. Eight colours rotate (blue, green, orange, purple, teal, pink, yellow, red), so neighbours differ.
- **Indent under main headings.**
- **B:** bold or regular-weight titles.
- Hide.

**Tools row:**
- Search ("Search <label>"): titles and tags.
- A sort select when entries have edit times: Document order, Recently edited. Sections record their last edit time on the server.
- A joined button group:
  - **1** simple numbers (each level counts from 1);
  - **#** outline numbers (1, 1.2, 1.2.3);
  - **1–n** running numbers for every entry at the far left;
  - **T** show the document title;
  - **wrap** long titles, or keep one line with an ellipsis;
  - **markers at the far right**, or after the title;
  - **thumbnails** on or off;
  - extra tools from the tab (the Preview adds "figures and snippets in the contents");
  - level buttons **1**, **2**, **All** (fold to that depth; remembered and re-applied when the list's shape changes).
- The tag filter.

**Rows:**
- A fold chevron on entries with children (not while searching, filtering or sorting by recent edit).
- An optional thumbnail (28px), the number, and the title. "Step N" phrases in a title are picked out.
- Code, diagram and image markers (small icons), from what the section's Markdown contains:
  - diagram: a fenced block in mermaid, plantuml, dot, graphviz, d2, diagram, ascii, flowchart, pipeline, trace, chunks or tree, or an unlabelled block with box drawing;
  - code: any other fenced block;
  - image: an image outside code.
- Tag pills.
- Levels: top level bold; level 2 indented 30px, medium weight; deeper levels indented further and muted.
- Rows have a light rule between them, a faint zebra, a hover tint and a 3px accent bar when marked. A row with a colour uses that colour's tint (14%, 22% on hover, 28% when marked).
- Clicking a row smooth-scrolls the page to it and marks it.
- When the panel allows editing (the Outline), a **Tags** button appears on hover. It opens the tags, thumbnail and colour editor for that section.
- "No matches." when nothing is shown.

**Colours on the page:** the panel publishes each entry's colour (its own colour, else its top-level rotation colour when Top-level background is on) on the page element, so the read-aloud track can paint its sections to match.

### 8.2 Tags, thumbnail and colour editor

Used on document rows, book rail rows and contents rows:
- A thumbnail picker: click, drop or paste an image. It is shrunk in the browser to at most 160px on the longest side and stored as a WebP data URL (quality 0.85). Buttons: **Add image** / **Change image**, **Remove**.
- Optionally, a colour row: none plus nine colours.
- A tag input: Enter or comma adds; Backspace on empty removes the last; tags in use elsewhere are suggested; tags are trimmed, spaces collapsed, a leading "#" dropped, and duplicates ignored case-insensitively.
- **Done**. Escape closes.

### 8.3 Section colours

| Name | Hex |
|---|---|
| red | `#e5484d` |
| orange | `#f76b15` |
| yellow | `#f5b700` |
| green | `#30a46c` |
| teal | `#12a594` |
| blue | `#3e63dd` |
| purple | `#8e4ec6` |
| pink | `#d6409f` |
| gray | `#8b8d98` |

A tint is the colour mixed at a percentage over the panel colour. The swatch picker shows round swatches with a "none" option.

### 8.4 Numbered zebra lists

Every list uses one pattern: no bullets, the number in its own 20px column, right-aligned, muted, 11px, tabular figures; even rows on the zebra colour.

---

## 9. Read-aloud and speech

### 9.1 Speech service

- Speech comes from a separate local TTS service ("TTSLite", Piper and Kokoro voices) at `http://127.0.0.1:4006`. The app does not start it.
- The browser never calls it directly. The server proxies (section 11.6):
  - `GET /api/speak?text&voice` returns an MP3 clip. Text is trimmed and cut to 800 characters. Clips are cacheable for a day.
  - `GET /api/voices` returns the voice list and the service's default voice.
- One speech queue for the whole app: starting any read stops the previous one.
- **Cleaning text before speech:** Markdown marks, link targets, image syntax and HTML are stripped. A fenced code block becomes the words "code block omitted".
- **Chunking:** text is split into sentences, then into clips under 220 characters (long sentences split at commas, then at spaces).
- The next clip is fetched while the current one plays, so there is no gap.
- **Speed:** 0.5× to 3×, in 0.1 steps, pitch preserved. Numpad + and − change it anywhere in the app. Remembered.
- **Voice:** remembered. Changing voice while reading re-reads the current sentence in the new voice.
- Errors shown in the footer:
  - "Could not get speech from TTSLite (:4006). Is it running?"
  - "Click the page once to allow sound, then try again." (the browser blocked autoplay)

### 9.2 Sentence lists

A read-along is a list of items: `{text, section?: title, start?: bool}`.
- The Outline builds it from sections: each title is an item that starts a section, then each sentence of the content.
- The Preview builds it from the rendered page (section 6.10).
- Other tabs (Core ideas, Extras, a slide, an assistant answer) read plain text through the same queue without a transport.
- **Read buttons** everywhere share one look: a small button with a speaker icon and "Read", turning into "Stop" with a square while that item is reading.

### 9.3 Transport bar

Shown in the footer by tabs with read-along. Should match this in full; Must have the buttons and keys.

**Buttons** (left to right): previous section, previous sentence, **play/pause** (primary, round), next sentence, next section, stop.

**Keys** (when focus is not in a text field):
- Space: play or pause.
- Left / Right: previous / next sentence.
- Shift+Left / Shift+Right: previous / next section.
- Escape: stop.

**Playhead track** (fills the rest of the bar):
- A thin track with a fill up to the current sentence, and a round knob.
- **Section bands:** each section is a coloured band under the track, using its colour from the contents panel, else a neutral tint.
- Ticks at section starts. Section names written under the track.
- **Markers** for images, diagrams and code (small icons on the track). Hovering a marker shows a popup preview: the image, or the first lines of the code or diagram.
- Click or drag anywhere on the track to seek to that sentence.
- "<n> / <count>" at the right.

**Toggles** beside the track: show section names, show media markers, and a **⋯ options** menu:
- tilt the names;
- rich icons and thumbnails in markers;
- popup size (small, medium, large) and position (at the marker, or a corner);
- coloured names;
- stack names in rows, staggered, or in a staircase: **climb** (each name a row lower), **pack** (as few rows as fit), or **section** (by depth);
- vertical names;
- glass footer (translucent).
All remembered.

**Height:** when names are stacked, the footer grows to max(98px, 44px + rows × 13px).

**Side marker:** a 3px accent bar beside the current sentence with the sentence number 12px to its left, in the page margin.

### 9.4 Speech bar

The default footer content when no transport is shown:
- While reading: a pulsing dot, "Reading aloud", **Pause**/**Resume**, **Stop**.
- An error line, if any.
- **Speed control:** −, "<speed>×" (click resets to 1.0×), +.
- **Voice button:** opens a popover with voices grouped by engine (Kokoro, Piper …), each with gender and region, the current one marked; a speed slider; and **Test**, which says "This is how I will sound when reading your document."

---

## 10. Claude and AI features

### 10.1 Backends

Two interchangeable backends behind one small interface (`stream text`, `structured JSON`, `available?`, `label`):

**api** (Anthropic API, needs a key):
- Model: `CLAUDE_MODEL`, default `claude-opus-5-5`.
- Uses the streaming Messages API with server-side fallback enabled (beta `server-side-fallback-2026-07-01`, fallback "default"), effort "medium", max output 64,000 tokens.
- Structured calls use JSON-schema output formatting.
- A refusal ends the text with "[The model declined this request.]". Hitting max tokens is an error: "Response was cut off (max_tokens)."

**local** (no key; the user's own Claude Code CLI):
- A separate local "socket server" at `ws://127.0.0.1:8787` runs the `claude` CLI, one job per connection.
- The conversation is flattened into one prompt:
  1. "Answer directly from the text below. Do not use tools, read files or run commands."
  2. `<instructions>` with the system prompt;
  3. `<conversation>` with `<turn role="user|assistant">` blocks;
  4. "Reply to the last user turn."
- Structured calls ask for JSON that matches the schema, take the text from the first `{` to the last `}`, and retry once if it does not parse.
- Socket protocol (JSON frames):
  - client → server: `{prompt, sessionId: uuid, resume: false, model?}`;
  - server → client: `accepted`; `queued {position}`; `assistant {message: {content: [{type: "text", text}]}}` (streamed text); `result {is_error, result}`; `error {reason}`.
- Job timeout 10 minutes (configurable). Error codes: socket-down, claude-error, job-failed, timeout, aborted.
- If the port is closed when needed, the server tries once to start the socket server (`python3 ensure_server.py --port 8787 --quiet`, detached, from a configured or known folder) and waits up to 20 s.

**Choosing:**
- `LLM_BACKEND=api|local` forces one.
- Otherwise: api when `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` is set, else local.
- Label for the UI: the model name, or "local Claude Code (ws://127.0.0.1:8787)".

### 10.2 System prompt

Every AI call on a document is sent with a system prompt built fresh from that document, in this order:
1. The template's assistant instructions, else "You are a writing partner who helps turn rough ideas into clear documents."
2. The **writing style rules**, read from a Markdown file on every call so edits apply at once. There is a single copy, and the rules must not be pasted into templates. The original has ten rules:
   - describe software literally;
   - avoid pronouns;
   - use active voice;
   - no idioms;
   - complete sentences;
   - no filler words;
   - sentences of 25 words or fewer;
   - no jargon;
   - no adverbs;
   - no colons or em dashes in prose.
3. "The user writes presentations, documentation, blog posts and books in a planning app. Answer in Markdown. Be direct; no preamble."
4. The template's expected sections, one per line: "- Title (optional): guidance".
5. `<core_ideas>`: spark, premise, questions and ideas with statuses. Instruction: point out where the draft drifts from them.
6. `<research>`: questions, answers, statuses, notes and sources. Instruction: treat open questions as unanswered; do not invent answers.
7. For a book: `<book_plan>` with the brainstorm and topics, noting that topics marked Out were rejected.
8. For a sub-document: "This is part N of M in the book "<title>"" (or that it is set aside), the book's goal and audience, the book info lines, and the titles of all parts in order.
9. For a top-level document: its own book info lines, if any.
10. Alternative titles.
11. `<document>`: the document as Markdown, including extras. For a book, the whole book with its parts. Then a note that the "Extra details" list is not in the main text.

### 10.3 Streaming chat endpoint

`POST /api/ai/chat` streams plain text. The client reads the stream and shows text as it arrives.
- The last message must be from the user.
- Errors after streaming has begun are appended to the stream as "\n\n[Error: <message>]". The client treats a reply ending in that marker as a failure.
- Closing the request (Stop) aborts the model call.
- Used by: the assistant, Draft/Expand, Write from prompt, Rewrite selection, Challenge, and Review.

### 10.4 Outline from notes

`POST /api/ai/outline {docId, notes}` → `{sections: [{title, content, level: 1|2}], extras: [string]}`.
- The prompt asks for <unit>s (on a book, "chapters (level 1) with optional scenes or sub-points (level 2)"; otherwise sections and sub-sections), following the template's sections when there is one.
- It must keep the author's wording, invent no numbers or facts, and put minor details in extras.
- Empty notes become "(no extra notes — work from the current document)".

### 10.5 Slides

`POST /api/ai/slides {docId, count}` → `{slides: [{title, bullets: [string], notes}]}`. Count is clamped to 3–30, default 8. Errors return 502 with `{error}`.

### 10.6 Assistant panel

A chat beside the document (380px column, or an overlay when narrow).
- **Header:** "Assistant"; the subtitle "Persona: <template name>" or "General writing partner", then " · sees this document". Buttons: auto-read toggle (read each answer aloud when it finishes; remembered), **Clear** (confirms), hide.
- **Empty state:** six quick prompts as buttons:
  - What's missing?
  - Which extras belong?
  - Tighten
  - Questions coworkers will ask
  - Title ideas
  - Summarize
  Each sends a fuller prompt (for example "Which of my extras actually belong in the main text, and where?"). Once the chat has started, the first three stay as small chips above the composer.
- **Messages:** user messages in a tinted bubble; answers rendered with the Markdown renderer (section 7) in a readable answer view:
  - **Read** reads the answer; double-clicking a sentence reads from there; the current sentence is highlighted.
  - Actions under each answer: **Copy**, **Add as section** (a new section; the title is the answer's first line, stripped of Markdown), **Park in extras**.
- **History** is stored in the document (`chat`). Only the last 20 messages are sent. Pending edits are flushed before sending.
- If a reply comes back empty, the user's message is removed and put back in the composer.
- **Composer:** a growing text area; Enter sends, Shift+Enter makes a new line; **Send** or **Stop**. Offline, the placeholder explains how to connect Claude and sending is disabled.

### 10.7 Claude panel (Claude Code terminal)

A 560px panel with a real terminal running a Claude Code session in the document's own folder. The terminal sessions are hosted by a separate local tool, "Claude in Browser" (CIB). BookPlanner only connects to it. Should; the rest of the app must work without it.

**Opening the panel** calls `GET /api/docs/:id/claude`. The server:
1. Picks the document folder: the folder most often referenced as `/files/<folder>/` in the document's text, else `<slug of the title>-<last 4 characters of the id>`.
2. Creates `article-files/<folder>/` if needed.
3. Writes `CLAUDE.md` there, overwriting it every time. Its content:
   - a header comment saying BookPlanner writes it;
   - the document id;
   - how to read the document (`curl` GET) and save it (PUT the whole document, fetched fresh, never partial or stale);
   - how to save a version before a large change (`POST …/versions {"name": "Before Claude: <what>"}`);
   - that the text is in `sections[]` (`title`, `content`, `level`) and that edits should be done by a short script that GETs, changes and PUTs;
   - that the folder is served at `/files/<folder>/`, and how to link files from the text;
   - the Markdown extras the renderer understands.
4. Returns `{dir, ws, http, up}`: the folder, the CIB WebSocket and HTTP addresses, and whether CIB answers (`GET /sessions` with a 2 s timeout). The CIB port is read from that tool's `startup-ui.notes.md` (`PORT:` line), default 3131.

**Panel:**
- Header: "Claude", subtitle "Claude Code · <folder path>". Buttons: **New session** (starts a fresh one; the old keeps running in CIB), **End** (kills the session), hide.
- Body: an xterm terminal. Background `#14171a`, text `#e6e6e6`, 13px system monospace, 5000 lines of scrollback. It fits the panel and reports its size on resize.
- **Session:** the CIB session id is remembered per document in browser storage, so reopening reattaches.
  - Hiding the panel, leaving the document or closing the page **parks** the session (it keeps running) instead of ending it.
- **Messages** over the CIB WebSocket:
  - CIB → client: `out` (terminal data), `exit`, `session {sid}`, `cwd {fellBack, requested}`.
  - client → CIB: `in` (keystrokes), `resize {cols, rows}`.
  - Close code 4000 means "Opened in another view".
- **Status lines:** "Connecting…", "Folder not found: <path>" (when CIB fell back to another folder), "Disconnected" with **Reconnect**, "Claude in Browser is not reachable".
- **CIB not running:** "Claude in Browser is not running (<http address>)." with **Start Claude in Browser**. The server runs that tool's `startup-ui.sh` detached with `NO_OPEN=1`; the panel retries after 4 s.
- Server proxies: `POST /api/cib/start`, `POST /api/cib/:sid/park`, `POST /api/cib/:sid/kill`.
- Claude's saves reach the open page through live updates (section 12), which shows the stale notice.

### 10.8 Logo jump (Should)

- Ctrl+click (Cmd+click) on the header logo asks the server (`POST /api/cib/focus`) to call a local launcher service ("SlickRun", `localhost:16012`, with a token from the user's config folder) to bring the CIB tile for this project folder to the front.
- If that fails, the client posts to CIB's own `/goto` endpoint.
- Tooltip: "Ctrl+click: edit this app in Claude in Browser".

### 10.9 Offline behaviour

- The client polls `GET /api/health` at startup and shows the result in the sidebar footer.
- When Claude is unavailable, every AI button is disabled with a hint. The AI endpoints return 503 with one of:
  - "The local Claude socket server (:8787) is not running and could not be started."
  - "No Claude API key. Add ANTHROPIC_API_KEY=... to .env in the project root and restart."
- Nothing else depends on Claude.

---

## 11. Data model, persistence and API

### 11.1 Files on disk

| Path | Content |
|---|---|
| `data/db.json` | `{docs: [Doc], templates: [Template], notes: {docId: {noteId: Note}}}`, 2-space JSON. Created with the seed templates on first run. |
| `data/versions/<docId>.json` | `[Version]`, oldest first. |
| `article-files/<folder>/` | Pictures and files per document, plus the generated `CLAUDE.md`. Served at `/files/`. |
| `server/style-guide.md` | The writing style rules (section 10.2). |
| `.env` | Optional configuration (section 14.3). |
| `server.log` | Server output when started by the launcher. |

- `DATA_DIR` overrides the data folder.
- All state is held in memory. Every change rewrites `db.json` atomically (write `db.json.tmp`, then rename).
- `data/` is not committed to git.

### 11.2 Records

**Doc**
- `id: string` — 8 random base-36 characters plus the last 4 base-36 characters of the current time.
- `title: string`
- `type: "presentation" | "article" | "book" | "notes"`
- `templateId: string | null`
- `brief: {audience: string, goal: string}`
- `altTitles: string[]` — alternative titles.
- `sections: [Section]`
- `ideas: {spark, premise: string, questions: [Idea], ideas: [Idea], review: {text, at} | null}`
- `research: {questions: [ResearchQuestion], notes: string, sources: [Source]}`
- `bookPlan: {brainstorm: string, topics: [Topic]}` — books.
- `bookInfo: {subtitle, author, status, deadline, preset, targetWords, chapters, targetChapterWords, sectionsPerChapter, paragraphsPerChapter, diagramsPerChapter, pitch, takeaways, prerequisites, voice, notes}` — books. All strings; numbers are parsed when used.
- `brainDump: string`
- `slides: [{id, title, bullets: string (newline-separated), notes}]`
- `extras: [{id, text, sectionId: string | null}]`
- `sources: [{id, title, url, note, sectionId: string | null}]`
- `chat: [{role: "user" | "assistant", content}]`
- `parentId?: string` — the book this is a part of.
- `order?: number` — position in the book.
- `excluded?: boolean` — set aside.
- `tags?: string[]`, `thumbnail?: string` — a `data:image/…` URL.
- `createdAt, updatedAt: ISO string`

**Section**
- `id, title, content: string` — content is Markdown.
- `level: 1 | 2`
- `status: "idea" | "drafting" | "review" | "done"`
- `guidance: string`, `wordTarget: number`
- `color?: string` — one of the nine colour names.
- `tags?: string[]`, `thumbnail?: string`
- `prompt?, why?: string` — Prompts tab; `prevContent?: string` — for Undo rewrite.
- `editedAt?: ISO string` — set by the server.
- `draft?: {base: string, startedAt: ISO string}`
- `revisions?: [{at, text, kind: "original" | "edit" | "accept" | "reject" | "accept-all" | "reject-all" | "restore"}]` — at most 50.

**Idea** `{id, text, status: "open" | "holds" | "shaky" | "dropped"}`

**ResearchQuestion** `{id, question, answer, status: "open" | "answered" | "dropped", sources: [{id, title, url, note}]}`

**Topic** `{id, title, why, inspiration, status: "maybe" | "in" | "out", partId: string | null}`

**Template** `{id, name, docType, description, assistant, sections: [{title, guidance, required: boolean, wordTarget?: number}]}`

**Note** `{text, anchor}`, keyed by note id (section 6.8).

**Version** `{id, name, createdAt, words, doc: Doc}`

### 11.3 Saving from the client

- The client keeps one working copy of the open document. Every edit marks it dirty and schedules a save 700 ms after the last change.
- A save PUTs the whole document. The response `{updatedAt, edited: {sectionId: editedAt}}` is merged into the working copy, so edit times stay current without a refetch.
- Edits made while a save is in flight trigger another save afterwards.
- `flush()` waits for any pending save. AI calls, duplicate, versions and navigation flush first.
- Leaving a document saves it.
- Tags, thumbnails, book membership, order and set-aside flags are changed through their own endpoints, never by the document PUT (the server keeps the stored values).

### 11.4 Markdown export

One function builds Markdown from a document with options: include extras (off), include slides (on), include brief (on), include sources (on), section markers (off).

Order:
1. `# <title>`
2. `**Goal:** …` and `**Audience:** …` when set.
3. Each section: `## <title>` (or `### ` for level 2) and the content. Book chapters are titled "Chapter N: <title>".
4. `## Slides`, then per slide `### Slide N: <title>`, its bullets as a list, and `> Speaker notes: …`.
5. With extras: `## Extra details (not in the main text)` as a list.
6. `## Sources`, as "N. <title> — <url> (<note>)".

**Whole book:** the book's own Markdown (without sources), then each part in book order (set-aside parts skipped), with every heading pushed down one level (not inside code fences), then the book's sources.

### 11.5 Document API

All JSON unless stated. Errors are `{error: string}` with 400, 404, 502 or 503.

```
GET    /api/docs                          → [DocSummary]  newest edit first
         DocSummary: {id, title, type, templateId, updatedAt, sectionCount,
                      words, parentId, order, excluded, altTitles, tags, thumbnail}
POST   /api/docs  {title, type, templateId?, parentId?}   → 201 Doc
         (with parentId: appended to the book; sections from the template)
GET    /api/docs/:id                      → Doc
PUT    /api/docs/:id  Doc                 → {updatedAt, edited: {sectionId: editedAt}}
         keeps stored parentId, order, excluded, tags, thumbnail;
         stamps editedAt on sections whose title, content or level changed
POST   /api/docs/:id/duplicate            → 201 Doc  ("<title> (copy)", parts copied)
DELETE /api/docs/:id                      → 204  (parts return to the main list; notes deleted)

GET    /api/docs/:id/parts                → [DocSummary] in book order
PUT    /api/docs/:id/parts/order  {ids}   → {ok}
         400 "The list of sub-documents has changed. Reload and try again."
PUT    /api/docs/:id/parent  {parentId | null}   → {ok}
         400 "That book no longer exists." | "A document can't be inside itself."
             | "A sub-document can't have its own sub-documents."
             | "A book can't go inside another book."
         taking a part out also clears excluded
PUT    /api/docs/:id/excluded  {excluded}  → {ok}
PUT    /api/docs/:id/meta  {tags?, thumbnail?}   → {ok, tags, thumbnail}
         thumbnail must be a data:image/ URL ("" clears);
         400 "Thumbnail must be an image data URL."

GET    /api/docs/:id/versions             → [{id, name, createdAt, words}] newest first
POST   /api/docs/:id/versions  {name?}    → 201 summary  (default "Version <local date time>")
GET    /api/docs/:id/versions/:vid/markdown   → text/plain
POST   /api/docs/:id/versions/:vid/restore    → Doc  (saves "Before restoring "<name>"" first)
DELETE /api/docs/:id/versions/:vid        → 204

GET    /api/docs/:id/notes                → {notes: {noteId: {text, anchor}}}
PUT    /api/docs/:id/notes/:noteId  {text, anchor}  → 204  (empty text deletes)

GET    /api/docs/:id/claude               → {dir, ws, http, up}
```

### 11.6 Other endpoints

```
GET    /api/templates                     → [Template]
POST   /api/templates  {partial}          → 201 Template
PUT    /api/templates/:id  Template       → Template
DELETE /api/templates/:id                 → 204

POST   /api/ai/chat  {docId?, messages: [{role, content}]}   → text/plain stream
POST   /api/ai/outline  {docId, notes}    → {sections, extras}
POST   /api/ai/slides  {docId, count}     → {slides}

GET    /api/speak?text&voice              → audio/mpeg  (header X-TTS-Cache: hit|miss)
         503 when TTSLite is down, 502 on other failures
GET    /api/voices                        → {defaultVoice, voices: [{id, engine, gender, region}]}

GET    /api/health                        → {ok, llm: boolean, backend, model}
GET    /api/events                        → text/event-stream  (section 12)
POST   /api/reload  {doc?, tab?}          → {ok}  (asks open pages to reload)

POST   /api/cib/start | /api/cib/:sid/park | /api/cib/:sid/kill | /api/cib/focus
GET    /files/*                           → static files from article-files/
```

- Request bodies up to 10 MB (thumbnails are inline).
- Every request may carry `X-Client-Id` (a random id per page load), so the page can ignore its own change events.

---

## 12. Live updates

One Server-Sent Events stream, `GET /api/events`:
- On connect: `event: hello`, data `{build}`, with a retry of 1 s. A comment ping every 25 s keeps it open.
- **Build changes:** the build id is the server start time. A file watch on the built client (400 ms debounce) gives a new id when `index.html` changes and sends `hello` to every page. A page whose build id changed reloads itself. So a rebuild updates every open tab.
- **Document changes:** after any successful non-GET request under `/api/docs` (except margin notes), the server sends `event: docs` with `{id, client}`.
  - The page that made the change (same client id) ignores it.
  - Other pages refresh the documents list.
  - If the changed document is open, the editor shows the stale notice (section 4.9), unless it has a save pending.
- **Reload request:** `POST /api/reload {doc?, tab?}` sends `event: reload`. A page reloads only if it shows that document (and tab, if given), and only if it has no pending or running save and no focused text field. Scripts and Claude use it after bulk changes.

---

## 13. Visual design conventions

### 13.1 Principles

- Quiet, document-first. Most chrome is white or off-white with thin grey rules; colour is kept for meaning (type icons, status, section colours, tracked changes).
- Square controls: inputs and buttons have no rounding. Cards, menus and modals are rounded.
- Every list is numbered and zebra-striped (section 8.4). No decorative icons in content; small line icons in toolbars only.
- Scrollbars are 11px with no visible track and a square thumb in the line colour.
- Light and dark themes follow the system setting.
- Panels slide; nothing else animates much (hover tints, a short flash on linked items).

### 13.2 Type

- UI: Inter 13px, line height 1.5.
- Headings, titles, brand and panel titles: Source Serif 4 (variable, optical sizing), with Georgia as fallback.
  - Brand 20px; document title 20px semibold; home headline 34px; panel titles 20px; Core ideas block headings 19px.
- Preview body 14px / 1.65; H3 serif 26px, H4 serif 20px, H5 15px.
- Code: the system monospace (ui-monospace, SF Mono, Menlo, Consolas) at 12–12.5px.
- Small labels: 11px uppercase with 0.06em letter spacing, muted.

### 13.3 Colour tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| bg | `#fcfcfb` | `#15171c` | page |
| panel | `#ffffff` | `#1d2027` | panels, cards |
| panel-2 | `#fbfaf8` | `#22262e` | document header, sidebars |
| zebra | `#f3f2ee` | `#20232a` | even rows |
| line | `#e4e1da` | `#2f333c` | borders, rules |
| text | `#1f2430` | `#e7e8ec` | text |
| muted | `#6b6f7a` | `#9599a4` | secondary text |
| accent | `#3a5bd9` | `#7d98ff` | primary, links, active |
| accent-soft | `#e8edfc` | `#263156` | active backgrounds |
| danger | `#c2413b` | `#ff7b72` | delete, errors |
| ok | `#2f8f5b` | `#5cc98a` | saved, covered, progress |
| warn | `#b7791f` | `#e2b04a` | editing, thin |
| note | `#f2c27a` | `#c9954a` | margin notes |

- Muted variants for change tools: ok-muted `#4f8a64`, bad-muted `#b4565b`, and a slate `#5f7189` for the listen buttons.
- Syntax colours (light): keyword `#a626a4`, string `#3f7d1f`, number `#b35900`, comment `#8a8f98`, function `#3a5bd9`, builtin `#0f7f8a`.
- Type colours (icon line and a 20% fill):

  | Type | Light | Dark | Icon |
  |---|---|---|---|
  | article | `#0f9d58` | `#4cd38a` | page with a folded corner |
  | presentation | `#e8590c` | `#ff9a57` | screen with a small chart |
  | book | `#8b3fd9` | `#bb8cf5` | open book |
  | notes | `#d6336c` | `#f77fa8` | pencil |

- Tracked changes: insert `#2563eb` (wavy underline), delete `#dc2626` (strike-through). Pronouns `#fde68a`. Quotes `#0f766e`. Subjects `#2563eb`.

### 13.4 Components

- **Buttons:** padding 6×12px, 1px line border, panel background, square. `small`: 3×8px at 12px. **Primary:** accent fill, white text. **On** (toggles): accent-soft fill, accent border and text. **Danger:** danger text. Disabled at 0.5 opacity.
- **Inputs and selects:** the same box. Focus: accent border.
- **Icon buttons:** 28–32px squares; side-rail buttons have 6px rounding.
- **Badges:** pills, 11px. Status badges: covered green, thin amber, missing red.
- **Progress bars:** 100×5px, line-colour track, ok fill.
- **Cards:** 10px radius, line border, a soft shadow.
- **Menus and popovers:** panel background, line border, a shadow `0 8px 24px rgba(0,0,0,.18)`.
- **Modal:** 520px wide, 14px radius, over a dim backdrop.
- **Rows:** active rows get a 3px accent bar on the left and an accent-soft background.
- **Tabs:** square, muted; the active tab takes the page background and a line border, joined to the body.
- **Slide preview:** 16:9 with sizes in container-width units.

### 13.5 Layout metrics

| Item | Size |
|---|---|
| App header | 44px |
| Footer bar | 43px (grows with stacked transport names) |
| Book bar, panel headers | 90px |
| Sidebar | 330px default, 200–640px |
| Book rail | 250px default, 200–560px |
| Collapsed rails | 44px (sidebar, book rail), 36px (contents) |
| Contents panel | 250px default, 160–520px |
| Assistant | 380px |
| Claude panel | 560px |
| Side rail | 44px |
| List rows in sidebar and book rail | 66px |
| Tab body padding | 12px 20px 60px 28px |
| Margin notes column | 270px, needs 960px of content |
| Overlay panels below | 1100px |
| Single column below | 760px |

---

## 14. Non-functional requirements

### 14.1 Local only, no auth

- Binds to localhost. No accounts, no logins, no CORS. Anyone who can reach the port can read and change everything.
- No network calls except to Claude (api backend) and to the local helper services (socket server, TTSLite, CIB, SlickRun).
- Fonts and libraries are bundled.

### 14.2 Launcher convention

The project root has the machine-wide launcher pair:
- `startup-ui.sh`: a thin wrapper that sets `NAME=bookplanner`, `PORT=10225`, `HEALTH_PATH=/api/health`, `LOG=server.log`, a 90 s ready timeout, and a start function, then sources the shared library (`$STARTUP_UI_LIB`, default `<claude-config-dir>/skills/startup-ui/lib.sh`).
  - The start function installs dependencies if missing, builds the client, then starts `node server/index.js` detached (`setsid nohup`) with output appended to `server.log`.
  - Flags (from the library): none = start if down and open the browser; `--status` (exit 0 when up); `--stop`; `--port`; `-f` (restart and rebuild); `NO_OPEN=1` (headless); `PORT=` to override.
- `startup-ui.notes.md`: the first line `PORT: 10225` is machine-read. It also gives the URL, the start/stop/status commands, how the app starts, where data lives, the companion services (Claude socket server, TTSLite and where to start it), and gotchas: client changes need `-f` to rebuild; start-up failures land in `server.log`; the style rules live in one file read on every call.
- Port 10225 is recorded in the machine's port registry. A dev server with hot reload, if used, takes 10226.

```
./startup-ui.sh            # start if needed and open
./startup-ui.sh --status
./startup-ui.sh -f         # rebuild and restart after client changes
./startup-ui.sh --stop
```

### 14.3 Configuration

Environment variables, also read from `.env` in the project root (an `.env.example` lists them):

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | 10225 | HTTP port |
| `DATA_DIR` | `./data` | data folder |
| `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` | empty | api backend; empty means local |
| `LLM_BACKEND` | auto | `api` or `local` |
| `CLAUDE_MODEL` | `claude-opus-5-5` | model for api (and passed to local) |
| `CLAUDE_SOCKET_HOST` / `_PORT` / `_URL` | 127.0.0.1 / 8787 | local socket server |
| `CLAUDE_SOCKET_DIR` | known folders | where to start the socket server from |
| `CLAUDE_SOCKET_TIMEOUT_MS` | 600000 | per-job timeout |
| `TTS_HOST` / `TTS_PORT` / `TTS_URL` | 127.0.0.1 / 4006 | TTSLite |
| `TTS_TIMEOUT_MS` | 30000 | per-clip timeout |
| `SLICKRUN_PORT` | 16012 | logo jump |

The CIB location should also be configurable rather than a fixed path (section 16).

### 14.4 Robustness

- Must: a crash mid-write never corrupts `db.json` (temp file and rename).
- Must: a failed save shows "error" and keeps the edits in the page; the next change retries.
- Must: unknown routes under `/api` return 404 JSON; other paths get the client (or "Client not built. Run: npm run build" if there is no build).
- Must: AI and speech failures show a message near the button that failed and never lose text. A failed rewrite restores the previous text.
- Must: margin notes save with keep-alive on page unload.
- Should: a missing helper service (TTSLite, socket server, CIB) shows a one-line hint with what to start.

### 14.5 Performance

- Fine for about 50 documents and books of about 200k words in one page.
- Typing must never wait on the network: saves are debounced and run in the background.
- The Preview rebuilds only when its Markdown changes, and keeps the reader's place (section 6.11).
- Highlights (pronouns, subjects, quotes) must not change the DOM text; recompute them after the page settles.
- Heavy libraries (PowerPoint export, the part-of-speech tagger, the terminal) load on demand.
- The single client bundle is over 500 kB; Should split it.

---

## 15. Suggested build order

**M1. Skeleton and storage.**
- Server with the JSON store, seed templates, document and template CRUD, `/api/health`, static client.
- App shell: header, sidebar (list, search, type chips, sort), Home, New document dialog, hash routing.
- Exit: create, rename, list, delete and reopen documents after a restart.

**M2. Writing tabs.**
- Document header with stats and save state, autosave, tab bar with view memory.
- Details, Outline (cards, statuses, reorder, indent, colours), Extras, Sources, Template check (local scan), Markdown and JSON export.
- Exit: a document can be planned and written end to end without Claude, and exported.

**M3. Claude.**
- Both backends, the system prompt, the chat stream, outline and slides endpoints.
- Assistant panel; Brain dump → outline; Draft/Expand; Core ideas with Challenge; Q&A; Prompts with Write missing; Review.
- Exit: every AI button works on both backends, and offline mode disables them cleanly.

**M4. Preview.**
- Markdown renderer with tables, panels and inline extras; highlighting; figure and snippet numbering; code line numbers, file links, pin and peek; contents panel with all its tools; section links.
- Exit: a technical chapter with code and images reads well, and every figure and snippet has the right number.

**M5. Read-aloud.**
- TTS proxy, speech queue, speech bar, voices, read buttons; transport with keys and playhead; Outline and Preview read-along with highlights and side marker.
- Exit: a whole document can be listened to, paused, skipped by sentence and section, and resumed from a link.

**M6. Drafting in the Preview.**
- Section and paragraph editors, Rewrite selection, tracked changes with accept and reject at every level, revisions and the history viewer, Changes panel, margin notes, versions.
- Exit: an edit made in the Preview can be reviewed, listened to before and after, accepted or rolled back, and survives a reload.

**M7. Books.**
- Parent and part endpoints, book rail, book bar, Book info with targets, Brainstorm, Topics, whole-book preview and export, duplicate with parts.
- Exit: a book with ten chapters can be planned from topics, reordered, partly set aside, and exported as one file.

**M8. Slides and figures.**
- Slides tab with build, generate, present, narrate and .pptx export.
- Figure blocks: pipeline, trace, chunks, tree, callouts, chart (lines3d last).
- Exit: each figure block in the sample data renders and animates as described.

**M9. Integration and polish.**
- Live updates and the stale notice; Claude panel and CIB; logo jump; tags, thumbnails and colours; preview bar analysis tools; launcher and notes.
- Exit: a change made by Claude in the terminal shows in the open page, and `./startup-ui.sh -f` rebuilds and reloads every tab.

---

## 16. Known oddities not to copy

- **Hard-coded paths.** The CIB project folder, the logo-jump folder, the TTSLite start path and the socket server folder are absolute paths for one machine. Make them configuration.
- **Placeholders.** The account menu (Profile, Settings, Sign out) and "Front and back matter" links do nothing. Leave them out until they work.
- **Last save wins.** Two pages editing the same document overwrite each other's whole document; the stale notice only warns. Should send the `updatedAt` it started from and reject stale saves, or save per section.
- **Mixed save paths.** Tags, thumbnails and book membership cannot be set by the document PUT, which silently keeps the stored values. Either document this in the API or accept them.
- **The chat stream does not send the client id**, unlike other requests.
- **Book info stores numbers as strings.** Store numbers.
- **Margin notes are keyed by heading slug and block position**, rescued by a 48-character anchor. Moving or renaming headings orphans notes. Key them to section ids and a stable block id.
- **Versions are separate from documents.** Deleting a document leaves its versions file behind. Deleting a version does not check that it exists. Restoring a version reloads the whole page.
- **Duplicate copies everything**, including the chat history and revision history. Should copy only content and planning data.
- **Trace actor colours are module-global**: their numbering depends on render order and resets on each render.
- **Type chips** in the sidebar count only top-level documents, while search shows sub-documents too.
- **Rounding is inconsistent**: square buttons and inputs beside 10px-radius cards and 6px rail buttons. Pick one rule.
- **Dead CSS** (for example an unused assistant rail rule) and one very large stylesheet. Split styles per component.
- **One large client bundle** (over 500 kB). Split the Preview, figure blocks and terminal.
- **The model id and the beta flag are pinned** in code. Keep them in configuration.
