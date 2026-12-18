# Bkr2 (Bookr reader): product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.
- `<projects-root>`, `<library-dir>` and similar are placeholders for paths on the machine it runs on.

This document covers the product as a whole and its front ends: the web reader, the browser extensions, the Read Later app and the root launcher. Three services it depends on have their own specifications, and appear here only as the calls the UI makes:

| Service | Port | Specification |
|---|---|---|
| Library backend (import, storage, accounts, per-user data, AI endpoints) | 4005 | bookrlibrary-spec.md |
| Speech server (voices, synthesis, cache) | 4006 | ttsserver-spec.md |
| Claude socket service (runs the AI jobs) | 8787 | claudesocket-spec.md |

---

## 1. Purpose and users

### 1.1 What it is

Bkr2 is a self-hosted reading room. You give it a document (PDF, EPUB, MOBI, AZW3, TXT, RTF, HTML or Markdown). It converts the document to sentence-marked HTML, shows it in a browser, and reads it aloud with the spoken sentence highlighted. You can follow with your eyes, listen away from the screen, or just read.

What it offers:
- a **reader** with live speech, pre-rendered MP3 audio, per-sentence highlighting, several voices, speed and volume controls, a sleep timer and an auto-hiding interface;
- a **library** of covers or of book spines on shelves, with tags, pins, ratings, collections, trash and sharing;
- **importing** by upload, by dropping a file, by browsing the server's disk, or by pasting text;
- **annotations**: bookmarks, notes, minor notes, categories, reactions, margin notes, pictures, section notes, a notes board, and a "do not read" list;
- **AI features** on a section or the whole book: summaries, reports, questions and answers, code explanations, definitions;
- **study aids**: proper nouns, key terms, figures, code listings, structure, statistics, a photoreading workflow, a slide show;
- **multi-voice** reading, where each character of a novel gets its own voice;
- a **phone layout**, a phone remote control, and a page to download the Android app;
- two **companion front ends**: a browser extension that reads any web page aloud, and a small Read Later app.

### 1.2 Users

- **The reader**, the main user: one person with a few hundred books, mostly technical PDFs and EPUBs plus some novels, who listens while doing something else and takes notes.
- **People they share with**: accounts on the same server connected to the owner, and anonymous visitors of a public shelf page.
- **A phone on the same network**, either as a reading device or as a remote for the desktop reader.
- **Desktop helpers**: hotkey scripts that toggle play from anywhere.

### 1.3 Goals

1. Press play and hear the book within a second or two, with the spoken sentence always visible.
2. Never lose the place: position survives reloads, devices and re-imports.
3. Mark a sentence without stopping the audio, by key, click or long press.
4. Open any file on the disk as a book in one click, even before the import finishes.
5. Every setting is searchable from one dialog, and nothing needs a page reload.
6. The page text stays the book's own markup. Every decoration is added on top and can be switched off.
7. AI output is cached and anchored to the section, so it costs once and is found again.

### 1.4 Non-goals

- Editing book text.
- DRM removal.
- Cloud hosting at scale. It is a home server for a few accounts.
- Native mobile code. The Android app is a separate project that wraps the same UI.
- A storefront. The backend has one (`/store`), outside this document.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Book** | One imported document with an id, a URL slug, metadata, chapters and user data. |
| **Section / chapter** | One stored HTML unit of a book, loaded one at a time. The UI says "section" for navigation and "chapter" for progress. |
| **Sentence** | The smallest spoken unit: an element carrying a `data-sentence` number. One sentence may span several elements with the same number. |
| **Sentence index** | Position of a sentence in the section's list, counted from 0. Not always the same as its `data-sentence` value. |
| **Play position** | The sentence that will be spoken next. Independent of the scroll position. |
| **Live TTS** | One audio clip per sentence, requested from the speech server as it is needed. |
| **MP3 mode** | Playback of a pre-rendered audio file per chapter, with a table of start and end times per sentence. |
| **Browser voice** | Playback through the browser's own speech synthesis. No server needed. |
| **Narrator / quote / character voice** | The voice for ordinary text, for quoted speech, and for a named speaker. |
| **Multivoice** | Reading each character's quotes in that character's assigned voice. |
| **Speaker** | The person a quoted sentence is attributed to by the import pipeline, with a confidence. |
| **Reflow / Fixed** | The two PDF conversions. Reflow gives selectable flowing text. Fixed keeps the exact page as positioned text over a page image. |
| **Variant** | The same source converted both ways. Variants share a variant group and show as one card. |
| **Shelf** | Pinned books with a "why am I reading this" note (the "board" in the API). Opened with Ctrl+O. |
| **Bottom shelf** | A short row of books being read now. |
| **To-read chapter** | A table-of-contents entry of any book, marked to come back to. |
| **Collection** | A named group of books and files with a description, priority, due date, tasks and notes. |
| **Bookmark / note / minor note** | A marked sentence or range; the same with text; a short note hidden from the main list by default. |
| **Do not read** | Sentences and rules the voice passes over. |
| **Margin** | A column beside the text where notes sit level with their sentence. |
| **Beside** | A side pane that keeps the last few figures and code listings in view. |
| **Learn** | The panel that lists code listings and definitions, with optional AI explanations. |
| **Skin** | A full restyling of the app, on top of the light or dark theme. |
| **Flyout** | A panel that slides out from the left rail, over the text. |
| **Panel** | A column docked at the right of the text. Only one is open at a time. |
| **Job** | One queued or running import, polled until it finishes. |
| **Fast open** | Opening a book while its import is still running, as soon as its first part is readable. |

---

## 3. Recommended stack and runtime shape

### 3.1 Stack

- **Front end:** TypeScript, React 18, React Router 7, Vite. Plain CSS files with custom properties. No component library.
- **Text analysis in the browser:** the `compromise` library, loaded only when nouns or verbs are highlighted.
- **Audio:** one `<audio>` element, plus Web Audio for reverb and chimes.
- **Host:** Express, with a reverse proxy to the two backends.
- **Tests:** Vitest with jsdom for pure logic, and a headless-browser smoke run over every route.

### 3.2 Processes

```
browser ── one origin ──► library backend (4005)
                           ├─ serves the built web app
                           ├─ /api, /library/<id>/…, /export
                           ├─ /tts/*  ──► speech server (4006) ──► Kokoro container (8880, optional GPU)
                           └─ AI jobs ──► Claude socket service (8787)

browser (localhost only) ──► phone-remote relay (17674, optional separate project)
Read Later (4007) ──► speech server (4006)
browser extension ──► speech server (4006)
```

- In normal use the library backend serves the web app's build output itself, so the whole product is on one address. A second host on port 4010 exists for development only. It serves the same build and proxies both backends.
- **One origin is a requirement.** Sign-in uses an http-only session cookie, so the browser must see the app, the library and the speech API under one address. The speech API appears at `/tts`, with the prefix removed before forwarding.
- The app owns the bare path `/library` (the bookshelf). The backend owns everything under `/library/<bookId>/` (a book's own files). A proxy rule must respect that trailing slash.
- The host must not time out long requests, because AI answers stream for minutes. If a backend is down the host answers 502 with a short JSON message that names it.

### 3.3 Host and proxy rules

| Path | Goes to |
|---|---|
| `/api/…`, `/library/<…>`, `/export/…`, `/store-static/…`, `/connect/…`, `/store`, `/store/…`, `/mobile/…`, `/demo` | library backend |
| `/tts/…` | speech server, prefix stripped |
| `/__config` | the host itself: the two backend addresses |
| `/assets/…` | build files, cached for a year (hashed names) |
| other static files | cached for an hour |
| anything else | the app's index page, never cached |

### 3.4 Configuration

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | 4010 | Development host port |
| `HOST` | all interfaces | Bind address, open so a phone can connect |
| `LIBRARY_URL` | `http://localhost:4005` | Library backend |
| `TTS_URL` | `http://localhost:4006` | Speech server |
| `DIST_DIR` | the project's build folder | What the host serves |
| `VITE_LIBRARY_URL`, `VITE_TTS_URL` | empty | Build-time override to call a backend directly. Needs CORS. Not the normal setup |
| `REMOTE_DIR` | a sibling project | Folder of the phone-remote project, for its start script |

### 3.5 Launcher

The project root must have one idempotent launcher, `startup-ui.sh`:

| Call | Effect |
|---|---|
| no flag | Start what is down, then open the app |
| `-f` | Force a restart |
| `--status` | Exit 0 if up, 1 if down |
| `--stop` | Stop both servers |
| `--port` | Print the port |
| `NO_OPEN=1` | Do not open a browser |

Start order and rules:
1. Start the speech server, logging to its own file.
2. Start the optional phone-remote relay with that project's own launcher, if the folder exists.
3. Rebuild the web app when any source file, public file, index page or build setting is newer than the last build. A failed build must keep the old one.
4. Start the library backend, logging to its own file.

Both servers run detached. Before signalling a process the launcher must check that its working directory belongs to this project. The speech port is the one exception: it is reserved, and any other holder is stopped.

A `startup-ui.notes.md` file beside it holds the port in its first `PORT: 4005` line, for other tools.

### 3.6 Other root scripts

- **Toggle play** (for a system hotkey). Ask the relay for open reader tabs. Toggle the one played most recently. If none has played, play the active one. If none is open, open the last book and press play once it has sentences, waiting up to 30 s. Start the servers first if needed.
- **Go to player.** Raise the window of that same tab. With an "open" flag, open the last book in a new window if none is up, without playing.
- **Emulated phone.** Open a throwaway browser profile at 390 × 844 with pixel ratio 3, signed in through the demo route, on a chosen book. Can save a screenshot.
- **Backup.** Nightly online copy of the SQLite database plus a mirror of the data folder to a backup directory.
- **Speech container.** A compose file with two profiles, `gpu` and `cpu`, for the optional Kokoro engine on port 8880.

### 3.7 Client architecture rules

- **Chapter HTML is not React's.** React inserts the section's HTML once. Everything after that (highlighting, underlines, badges, figures) edits the live nodes directly. A section can hold thousands of sentence elements, so re-rendering on every sentence would be far too slow. This is a must.
- **One player object** owns all playback state. React learns about changes through callbacks.
- **Settings are announced** on the document as an event carrying a key and a value. Any control that shows the setting listens, so the same setting can appear in several places and stay in step.
- **Pure logic is separate** from the DOM (shelf packing, code detection, list filters, quote splitting), so it can be unit-tested.

---

## 4. Information architecture

### 4.1 Pages

| URL | Page |
|---|---|
| `/` | Home: upload box, recent books, trash |
| `/library` | Library: grid, shelf or list. `?tag=`, `?type=`, `?collection=` filter it |
| `/upload` | Upload queue |
| `/reader/<slug>` | Reader (also `/reader?id=<id>`) |
| `/browse` | Files on the server's disk. `?path=`, `?q=`, `?embed=1`, `?narrow=1` |
| `/import-wait?path=` | Waiting page that becomes the reader |
| `/paste` | Paste and read |
| `/arrange` | Free board of book groups. `?layout=` |
| `/bookmarks` | Every bookmark and note across books |
| `/collection/<id>-<name>` | One collection |
| `/sharing`, `/u/<username>` | Sharing settings; a public shelf |
| `/multivoice?id=` | Character voices of one book |
| `/audition` | Voice audition |
| `/settings` | Network PIN and the settings catalogue |
| `/help`, `/help/sharing` | Help |
| `/login` | Sign in, register, demo. `?next=` |
| `/mobile` | Android app download |
| `/status`, `/fix`, `/pdf-pages` | Maintenance: disk use, repairs, PDF page rendering |
| `/test`, `/pdf-toc-test`, `/tests/sentenceProcessing`, `/design-system` | Developer pages |
| anything else | "Not found", with links home and to the library |

`/index.html` redirects to `/`.

### 4.2 Top navigation

Pages other than the reader have one bar: **Book viewer, Recent, Library, Files, Arrange, Bookmarks, Sharing**. "Book viewer" opens the most recently opened book, or the library when there is none. The bar is hidden when a page is framed inside the reader.

### 4.3 Things present on every page

- **Import jobs panel** (section 7.3).
- **Book hover preview** (6.6).
- **Right-click share menu** on any book (6.9).
- **Link clicks.** Ctrl+Alt+click on an app link opens it in a background tab. Ctrl+Shift+click on a book pins it to the bottom shelf. A bare Ctrl+Shift chord must not trigger anything else.
- **Live reload.** While the tab is visible the app checks a small build stamp every 2 s, and reloads when a new build is out.
- **Theme before paint.** A short script in the page head applies theme, skin, fonts and layout choices before the first paint, so there is never a white flash.

### 4.4 Reader layout

```
┌──┬───────────────────────────────────────────────┬──┐
│  │ header: title · history · zoom · contents ·   │R │
│L │         page · modes · tools chevron          │  │
│e ├────────┬──────────────────────┬───────┬───────┤r │
│f │contents│ section text         │margin │ right │a │
│t │ panel  │ (slide bar on top,   │column │ panel │i │
│  │        │  foot box at bottom) │/beside│ (one) │l │
│r ├────────┴──────────────────────┴───────┴───────┤  │
│a │ thumbnails · progress bars · play options     │  │
│i │ transport bar                                 │  │
└──┴───────────────────────────────────────────────┴──┘
```

- The layout fills the window height. Only the panes scroll.
- **Left rail**, 52 px wide. From the top: logo (home); contents; Books; Library; Shelf (with a dot when it has books); a **To read** menu (Bottom shelf, Chapters, To-read chapters, Collections); a **Modes** menu (Slides, Photoread); a **More** menu (Reading log, Stats, Note categories, Files, Upload, Paste); a names toggle that adds text labels; the light/dark toggle; Settings with a pin lock; the account; and "?" for help.
- **Right rail**, also 52 px: Margin, Ask, Beside; Code, Definitions; Second view, Structure, Analysis, Do not read, Book info, Minor notes, Arrange notes (with a count); names toggle.
- **Header**, 50 px. See 5.1.
- **Bottom band.** See 8.6.
- **One right panel at a time.** Opening another replaces it. The names panel sits at the left and closes the contents panel.
- **One flyout at a time**, anchored between the header and the bottom band. It closes on an outside click or Escape, unless it is Settings with the pin on, or the Books flyout, which stays docked.
- Keyboard focus and Escape: Escape closes the topmost thing first (dialog, then menu, then flyout, then panel, then selection). Two Escapes within 500 ms toggle a clear screen (5.9).

### 4.5 Reader link parameters

| Parameter | Effect |
|---|---|
| `chapter` or `ch`, `sentenceIndex` or `s` | Open at that section and sentence |
| `ch` with `ds` | Open at the element whose sentence number is `ds`, 150 ms after the section appears |
| `toc` | Open at that contents entry. Beats every other position |
| `collection` | Keep a collection selected in the flyouts |
| `panel=readingLog` | Open the reading log |
| `pr=1` | Start photoreading |
| `arrange=notes`, `arrangeCh=<n>` | Open the notes board |
| `speed`, `serverSpeed`, `volume`, `mute`, `sleep` | Override settings for this visit |

As you read, the address hash is replaced (not pushed) with the current section and sentence, so a copied address opens at the same place.

---

## 5. Reading

### 5.1 Header

Left to right: rail toggle; optional small cover; title; author and year; web lookup of the title; back and forward; account chip; zoom group (minus, percentage, plus, "Fit"; for fixed PDFs "Fit W", "Fit H" and centre vertically); phone-remote light (localhost only); contents toggle; page box; phone mode; clean modes; full screen; tools chevron.

- The **page box** accepts a page number and jumps to the section holding that page, using the start and end pages stored per section.
- **Back and forward** step through the last 3 jumps (contents clicks, search hits, note clicks).
- Titles are shown without bracketed groups, and an ALL-CAPS title is re-cased. A long title is cut at the first subtitle separator. The full title is in the tooltip.

The **tools chevron** opens a sheet of buttons in rows:

| Row | Contents |
|---|---|
| Read | Search, Bookmarks, Remember, Notes, Deleted, Shortcuts |
| Tools | Proper nouns, Key terms, Images, Photoread sessions, Section notes, Web search, Generate MP3, Share, Companion*, Re-import* |
| AI | Summary, Reports, Learn, Code snippets |
| Skim | Fade text, Titles only |
| Discover | More by this author, similar books, reviews |
| Display | Zoom, opacity (20–100 %), icons-only header, hide rail lines, two columns |
| PDF view | Fit width, fit height, two pages, single page, centre vertically |
| PDF background | No background |
| Debug | Open folder*, raw text, citations, speakers, code highlight, sentence boundaries, book CSS, code statistics |
| Multivoice | Link to the voices page, speaker deck preview |
| Dialogue | Quotes, Characters, quote avatars, "who's speaking" (off, floating, stacked) |

Items marked * appear only when the app is opened at localhost.

### 5.2 Loading a section

1. Fetch the section's HTML and sentence list. Keep the previous and next section in memory. Fetch them 300 ms after the current one settles.
2. Insert the HTML. Repair image addresses (including SVG image links and parent-folder paths inside EPUBs). Remove embedded styles unless "keep book styles" is on. Unwrap anchor elements that swallowed whole paragraphs.
3. Build the map from sentence number to elements.
4. Apply the enabled decorations (5.6).
5. Scroll to the target. Images and fonts arrive late, so the scroll target must be corrected while the page settles: re-check each frame until the target has held still for 3 frames, for at most 1.5 s. Any wheel, touch, pointer or key press from the user cancels the correction.

Every navigation takes a ticket. A response for an older ticket is dropped, so fast clicking can never land on the wrong section.

A wide table gets its own horizontal scroll box. Code blocks get a copy button.

### 5.3 Section end and moving on

- Each section ends with "End of the section" and a "Next: <title>" button.
- **Auto-scroll sections** (on by default, inactive while playing): scrolling 150 px past the end opens the next section, and past the start the previous one. The count resets after 700 ms without scrolling, with 8 px of tolerance at the edge. After a change, leftover wheel momentum is swallowed until 200 ms of quiet (at most 1.5 s). PageDown and PageUp at the edge do the same.
- When playback reaches the end of a section it continues with the next one from its first sentence.
- **Heading chime** (off by default): a soft two-note bell when the voice reaches a level 1 or 2 heading, for listeners away from the screen.
- Going back to a previous section lands at its foot.

### 5.4 Position memory

The place is a section index plus a sentence index, with a percentage. It must be saved to three places: the address hash, this browser, and the account (at most every 1.5 s).

On open, the first of these that exists wins: link parameters, address hash, this browser, the account.

Other remembered places: the last double-clicked sentence of each book, kept per account and drawn as a rule above that sentence; the second view's own place (12.2); the scroll state of flyouts.

Photoreading suspends position saving, so flipping through a book does not lose the place.

### 5.5 Sentence highlight and following

- The spoken sentence is painted with a see-through tint (section 18.3), never a solid block. All elements with that sentence number are painted.
- The tint fades in over 0.4 s. Moving to the next sentence must cost a class change on a few elements, not a render.
- **Follow** (on by default): when the spoken sentence leaves the middle band of the pane (30–70 % of its height), scroll it smoothly to the centre. Inside the band, do nothing.
- **Teleprompter** (option): keep the spoken sentence pinned at 38 % of the pane height.
- **Soft highlight** (option): a paler tint.
- **Look-ahead bar** (option): a pill at the bottom listing the names coming up in the rest of the block, up to 12.
- A fixed-layout PDF page is a picture with positioned text, so the highlight is drawn over the picture.

### 5.6 Text decorations

Each is a switch. Each wraps text once and then only toggles a class on the page.

| Decoration | Look |
|---|---|
| Underline quotes | 2 px orange-brown underline, state carried across a block |
| Underline names | dotted blue underline; up to 500 names of 3+ letters |
| Double-underline nouns | double dark-blue line, from part-of-speech tagging |
| Highlight verbs | violet, semi-bold |
| Highlight key terms | teal, semi-bold |
| Speaker badges | a small coloured name before each quoted sentence, with a sticky legend |
| Quote avatars | the speaker's picture beside the quote |
| Attributions | marks "he said" phrases that can be skipped |
| Citations (debug) | author-year, "see/cf.", multiple, page, ibid. forms |
| Sentence boundaries (debug) | four rotating background colours |

Part-of-speech tagging runs in chunks of 40 elements per frame, so the page never freezes. Speaker colours: grey for the narrator, red for unknown, and for a name a hue from a hash of the name at 55 % saturation and 38 % lightness.

### 5.7 Code in the text

Many PDF conversions lose the "this is code" markup, so the reader must find it.

- **By font:** a run where at least 55 % of the characters are in a monospace font, and which is not a term inside a sentence (at least 24 characters of prose beside it).
- **By text:** lines scoring 0.7 or more on code-like patterns, in runs of at least 3 lines with gaps up to 2, making up at least 35 % of the block, with no line over 120 characters.
- Excluded: prose bullets, sentences full of function words, labelled traces, inline terms.

The result tags each sentence as code or not. "Skip code", "Plain code", the Code panel, Learn and Beside all use that tag.

**Format code** (option) turns a run of plain paragraphs that is really a listing into one monospace block with guessed indentation, with a button to restore the original. Listings get light syntax colouring for Python and JavaScript, unless the publisher already coloured them.

A listing imported without sentence elements can never be spoken. The play options link to the repair page (16.3) for that book.

### 5.8 PDF and column modes

| Setting | Default | Behaviour |
|---|---|---|
| Zoom | 100 % | 50–300 % in steps of 10 %, also with Ctrl+wheel. Remembered |
| Fit width | on | Page width fills the pane. May go as low as 20 %. Not saved as a zoom |
| Fit height | off | Whole page visible. Excludes fit width |
| Two pages | off | Facing pages. Forces single-page turning |
| Single page | off | One page or spread at a time, running on into the next section |
| Centre vertically | off | |
| No background | off | Hide the page picture, leave the text |
| Two columns | off | For reflowed text, only when the pane is at least 720 px wide |

- A manual zoom ends any fit mode. Fits are recomputed on resize and when fonts arrive.
- In two-column mode the text is cut into rows one screen tall. One wheel flick moves one row (40 px threshold, 350 ms lock). PageUp and PageDown move by rows.
- Ctrl+PageDown and Ctrl+PageUp move a screen with 60 px of overlap and no animation.
- A badge shows "p. 4–5 / 120". Hover arrows at the pane's sides turn pages.
- Pages whose text is drawn with outline fonts must stay selectable.
- Double-clicking a page marker opens the source PDF at that page.

### 5.9 Immersive reading

- **Hide controls while playing** (off by default): 5 s after playback starts, the rails, header and bottom band slide away in 300 ms. Any mouse, key or touch input brings them back after a 400 ms guard, and they hide again later.
- Two Escapes within 500 ms toggle the same clear screen by hand. After a manual return it waits 20 s before hiding again.
- Pausing by keyboard keeps the clear screen. Pausing by mouse restores it.
- The first time, a toast says "Esc Esc brings the controls back".
- The contents panel stays up, with the book's cover, title and author at its head, unless "Clear the contents too" is on.
- Separate switches hide the rail, the bottom band, the progress bars (hidden by default on phones), the transport text, the second play button and the covers. Two faint corner buttons restore them.

### 5.10 Skimming and reading speed aids

- **Fade text**: body text at 20 % opacity, headings at full. Good for skimming.
- **Titles only**: headings only.
- **Read titles only**: the voice speaks headings and skips the rest.
- **Raise bottom bar**: shortens the app by 100 px, for screens whose lower edge is hard to reach.

### 5.11 Slide show

One entry of the contents at a time, remembered per book. Not available for fixed-layout PDFs.

- The slides are the contents entries visible at the current depth. Everything outside the slide is hidden.
- A bar at the top: previous, a dropdown of slides, next, "n / total" in the section and the book, options, minimise. Minimised it is a corner tab, "Show header (n/m)".
- Options: reveal paragraph by paragraph, manual advance, show chapter name, show section progress. With reveal on, text appears only when moving forward.
- A foot button reads "Continue" or "Next section", with key 1. With manual advance the voice stops at the slide's end until it is pressed.
- Figures at least 80 px across move to a side pane, 180 px wide up to 70 % of the space.
- Keys: 1 continue; 2 and 3 replay the last 5 or 10 sentences; 7 to the top; Alt+← and Alt+→ previous and next slide.

### 5.12 Thumbnails

A strip of small pictures, 84 px high, above the transport. One row for pages, one for figures of at least 60 px. Thumbnails are built only when they scroll into view. Click jumps.

---

## 6. Library

### 6.1 Library page

A toolbar, then the books. The toolbar has a text filter (title and author; never remembered, so a forgotten filter cannot hide books), type chips (all, pdf, epub, mobi, txt, rtf, html, md), tag chips with counts, **Select books**, **Collections**, **Lite view**, a **Settings** menu, and **Shelf view**.

- The tag and type filters are remembered, but a value in the address wins.
- Order: pinned books first (newest pin first), then newest added. Inside a collection: most recently opened first.
- Two conversions of the same PDF show as one card with small "Fixed" and "Reflow" links. The fixed version represents the pair.
- A tag can be created empty, and deleted from all books after a confirmation.

### 6.2 Book card

Tiles at least 185 px wide, 1 rem apart. Each has:
- the cover in a 5:6 box. Without a cover: a gradient by file type with the type name;
- title (two lines), author, tagline, word count and date added, tag chips;
- a reading progress bar 4 px high, falling back to this browser's position when the account has none;
- badges: full or partial offline audio, multi-voice, my rating as five stars, who shared it or how I share it;
- hover buttons: edit tags, add to tag cart, pin to top, pin to shelf, pin to bottom shelf, share level, delete (to trash, after a confirmation).

The tag editor is a small popover: chips with ×, an input (Enter or comma adds), and existing tags to click. Each change saves at once.

Covers must be requested at the size they are drawn (stored widths 120, 360 and 720 px, or any multiple of 30 px), and fall back to the full cover when a smaller one does not exist yet.

### 6.3 View settings

| Setting | Default | Effect |
|---|---|---|
| Lite view | off | No borders or gaps, like a contact sheet |
| Fill covers | on | Crop covers to fill the tile, keeping the top |
| Collection pills | off | A "+ collection" pill on each card |
| Hover preview | on | 6.6 |
| Spine ground | cloth | Shelf view: cloth colour, whole cover, a strip of it, or that strip tiled |
| Blend | none | How the cover mixes with the cloth colour: multiply, screen, overlay, difference, luminosity |
| Outlined titles, label shadow, lean, uneven gaps | on | Shelf details |
| Calm hover | on | Fade the rest of the shelf instead of lifting the book |
| Plain shelf, hide labels | off | Colour blocks; no lettering |
| Pinned & recent on top | on | Two extra shelves first |

### 6.4 Shelf view

The same filtered books, as spines standing on shelves.

- Each spine's colour, ink, width, height, font, tilt and gap come from the library backend and are stored on the book, so a book always looks the same.
- A row is 276 px tall with 24 px of side padding. Books are packed left to right until the next one would not fit. The board under each row is 10 px thick. Rows are re-packed on resize.
- Variety, fixed per book by a hash of its id: about 12 % of books face front (cover visible, never for landscape covers), and about 9 % start a lying pile of 2–4 books.
- A leaning book reserves the width it swings into. The first and last book of a row lean inwards or stand straight.
- A title too long for its spine wraps to a second column if the spine is wide enough. Otherwise the lettering shrinks in steps of 0.06, down to 0.56 of its size.
- "Strip" uses the first 3 % of the cover's width. "Tile" repeats it every 12 px.
- The measured cover proportions are cached per book, limited to between 0.45 and 1.05.

Three modes:
- **Shelf**, sorted by title, published year, last read or most read. With the option on, the first shelf is the pinned books and the second the newest.
- **Custom shelf**: drag to rearrange, × to hide a book, add a blank space (64 px) or a picture by address. A panel lists hidden books with "Show". Kept in this browser.
- **List**: one row per book, with title, subtitle, author, year and progress.

### 6.5 Selecting and the tag cart

- **Select books** turns clicks into ticks. A bar offers: select all shown, clear, tag name with add or remove, collection with add or remove, share level, send to cart, done. Not available in shelf view.
- The **tag cart** is a panel of books dragged from any view. It survives filters and reloads. It can tag, untag, add to a collection or be emptied, and keeps its books afterwards so several tags can be applied. On a narrow screen (900 px or less) it is a docked bar with a count.

### 6.6 Hover preview

Resting on a book for 2 s opens a card at the bottom right with a large cover, the title, a line of facts and the publisher's description. Leaving closes it, unless the pointer moves onto the card. Escape and clicks close it.

### 6.7 Collections

**Dock** (right side): quick-create box, a full form behind "+", an option to show hidden ones, and a row per collection with its priority dot, small covers, item count, open-task badge, due label and share tag. Clicking a row filters the grid. A folder button opens details. "Shared with me" lists other people's.

**Details drawer:** name, description, priority (none, low, medium, high), due date, hidden, share level, delete. Then tasks (text, optional due date, done), books (with a note each, resume link with percentage, remove) with a "+ book" search box, and files (add by path, import, remove). The collection's own page shows the same drawer inline.

**Side panel** (option): every collection as a strip of covers with a comment per book, or one collection as a list. Sort by last opened, recently added, title, author, progress, or commented first.

Rules:
- Order: priority, then those with a due date, then the date, then the name.
- Due labels: "today", "tomorrow", "3d overdue", "in 5d", or a short date. Overdue is red.
- Books and files can be dropped on a row, the drawer, a strip, or "New collection".
- The "+ collection" pill shows memberships as chips. Typing filters. Enter adds to the exact match or creates it. The list stays open so several can be ticked.
- Importing a file that is in a collection replaces the file item with the book.

### 6.8 Trash and home

The home page has the upload box, the 20 most recent books (a filter searches the latest 200), and the trash with restore, delete permanently and empty. A recent card also shows the year and "12 days ago".

### 6.9 Sharing

Three levels per book and per collection: **Only me**, **My connections**, **Public page**.

- **Connections** are mutual. They are made by a request and acceptance, or by opening an invite link while signed in. Rotating the link kills the old one. Two people who request each other are connected at once.
- **Public page** at `/u/<username>`, off until switched on, with an optional line of text. Visitors can filter, read (sign-in needed), download the original, or fetch a zip for the phone app. `?book=` scrolls to one book and rings it.
- A shared collection shows only books the viewer may already see, and counts the rest.
- A connection sees my tags on my book until they edit them. After that they have their own.
- Right-click on a book offers **Copy public link**, **Copy link for connections** and **Stop sharing**. It sets the level for you. If the public page is off it asks to switch it on. The link is also shown in a selected text box, because a plain-http page on the network has no clipboard access.

### 6.10 Arrange board

The library on the left, a free board on the right.

- **Groups** are boxes with a title, a purpose line, a tint (six choices) and an opacity (10–100 %). New ones are 300 × 240, the minimum is 160 × 90. They are moved by the title bar and resized at the corner.
- **Cards** are books, files not imported yet, or **wishes** (books to buy: title and author). Each has a "Why here?" note. One card per item per group.
- Drop on a group to add, on empty space to make a group. Dragging a selected row carries the selection. Shift and Ctrl select ranges and single rows.
- Left list options: unplaced only, files, wishlist, sort (title, newest, oldest, last opened, author). It draws at most 400 rows.
- Toolbar: named layouts (new, rename, delete, one per address), + Group, **Tidy** (rows left to right, 24 px apart), list mode (groups in reading order, positions unchanged), two filters, tags on cards.
- Saves 600 ms after a change, and when the page closes. The board grows 400 px past the furthest group.

---

## 7. Importing

### 7.1 Upload page

Drop or choose any number of files: PDF, EPUB, MOBI, AZW3, TXT, RTF, HTML, Markdown. Duplicates by name and size are ignored. They convert one after another.

| Option | Default | Meaning |
|---|---|---|
| Generate MP3 audio | off | Pre-render narration after import, polling up to 30 minutes |
| Private | off | Only my account sees the book |
| Open in the reader | remembered | When a single file finishes |
| PDF converter | Reflow | Reflow (selectable, flowing) or Fixed layout (exact page) |

Each row shows name, size and the real step ("Extracting sentences — chapter 3/12", "Queued (#2)"), with cancel, and "Open now" as soon as the book is readable.

### 7.2 How an import runs, seen from the UI

1. The upload answers at once with a job id (status 202). If the same file is already importing it answers 409 with the existing job's id, and the UI follows that job instead of failing.
2. The UI polls the job every 1.5 s.
3. The job carries a status (queued, running, done, failed, timeout, cancelled), the current step, the place in the queue and, once readable, the book.
4. With one file and no audio to make, the reader opens on the first readable version. A chip in the reader then says the book is still being processed, polling every 4 s, and offers **Reload** when the rest is ready.

### 7.3 Import jobs panel

A floating panel on every page. It lists running and queued imports with their step, an **Open** link and cancel. It polls every 2 s while something runs and every 15 s otherwise. Finished jobs stay until dismissed, but only those this page saw running.

### 7.4 Dropping a file on the reader

Dropping a book file on the reader's header or bottom band imports it and opens it in a **new tab**, so the current book keeps its place. The tab must be opened inside the drop gesture (pop-up blockers), showing "Importing <name>…" until ready. The converter is the account's preference.

### 7.5 Files page

Browses the server's disk and opens books straight from it.

- **Listing:** breadcrumb (click a blank part to type or paste a path), an "up" row, folders, files. List or large-cover view. Sort by name, size, date or tag; clicking again reverses. Filters: tag, untagged, folders only, hide folders.
- **File row:** cover or type icon, "EXT · size · date", a badge ("Click to import", an import step, or "In library"), and an inline tag editor. Tags belong to the file path and carry over to the book.
- **Click** imports if needed and opens. Ctrl+click opens in a new window. Ctrl+Alt+click opens a background tab on the waiting page. Ctrl+Shift+click pins to the bottom shelf.
- **Search** looks only in indexed folders. Until results arrive the current folder is filtered locally. The query lives in the address.
- **Indexed folders** sidebar: add the current folder, re-index one or all, remove, and a "watched" mark. Two remote kinds: a Dropbox folder (connect once with a pasted code), and another instance of this app by address and peer key. A button shows this instance's own peer key.
- **Tools:** scan covers (this folder, or the remote roots while searching), open in the file manager, show or hide the collections and tag-cart column.
- **Right-click:** add to tag cart, pin to bottom shelf, copy to `<downloads-dir>/Bkr2`, move to trash. The last two are for local files only.
- The last listing is cached and shown at once while the fresh one loads. The last folder is remembered, with a fallback to the root if it is gone.
- **Embedded** in the reader it has no page chrome, adds no history entries, and opens books in the host reader. "Narrow" mode is one column, two tiles wide, with a remembered scroll position.

### 7.6 Paste and read

Copy from a web page, mail or document, press Ctrl+V, and it is read with the same highlight.

- Accepts rich HTML, raw HTML, Markdown and plain text, and dropped text files. Scripts and page-breaking markup are removed. "Keep original styling" is optional. Markdown copied from a code editor is recognised as Markdown.
- Text is split into sentences by block, in place, so links and bold survive.
- Controls: back 5, previous, play, next, forward 5, chime at headings, voice, server speed, playback speed. Click a sentence to jump. Space plays; + and − change speed.
- The last 20 pastes are kept in this browser. Nothing is uploaded.

### 7.7 Re-import

From the reader, at localhost only: converts the book again from its source, keeps notes, and reopens at the mapped position. Use it after the converter improves.

---

## 8. Playback

### 8.1 Sound sources

| Source | When | How it works |
|---|---|---|
| **Live TTS** | Default | One clip per sentence from the speech server |
| **MP3** | The chapter has a pre-rendered file and "MP3 audio" is on (default on) | One file per chapter with sentence start and end times |
| **Browser voice** | Chosen by the user, or when no server is available | Browser speech synthesis, one voice, no per-role volume |

A **live / MP3** switch and a small indicator sit in the transport bar. Clicking the indicator swaps single-voice and multi-voice audio. Double-clicking it toggles live speech.

### 8.2 Live playback rules

- For each sentence: work out its text and voices (8.4, 8.5), fetch the clips, play them, then move to the next sentence. Leave 100 ms between sentences, and 500 ms between two voices inside a sentence.
- The next sentence's clips should be ready before they are needed. With **Pre-load audio** on (off by default) the player keeps up to 20 sentences ahead and refills when half are used.
- Any seek, stop, voice or text setting change makes clips in flight stale. A stale clip must never play.
- Sentences with fewer than 2 characters of speakable text are skipped.
- A clip that fails skips to the next sentence. A speech server that is **down** stops playback and opens a dialog with the reason and a **Start server** button. Before a retry the player asks the server for a real engine probe, with a 3 s limit. A failed check is never remembered, so the next press of play tries again.
- A run of sentences to be skipped (code, do-not-read lines, or everything but titles) is jumped in one step, not sentence by sentence.

### 8.3 MP3 playback

- The current sentence follows from the audio time and the timing table. Seeking to a sentence sets the audio time to its start.
- The chapter ends 0.1 s before the stated total, to avoid clipped endings.
- The file is already mixed, so only the master volume applies. Text rules such as "skip code" seek past the sentences instead.
- A book may have single-voice files, multi-voice files, or both.

### 8.4 Voices

- **Voice:** grouped by quality and engine, from the speech server. Hidden voices are left out. A "CPU only" filter keeps voices that need no GPU.
- **Quotes voice** (off): quoted text in a second voice. On first use the app picks a voice different from the narrator's.
- **Multivoice** (on, when the book has assignments): each quote in its speaker's voice.
- **Order of choice for a quoted span:** the per-quote override, then the character's assigned voice, then the quotes voice, then the narrator. The narrator is the voice assigned to "Narrator" if there is one, else the chosen voice.
- Quotes are recognised in straight, curly and angle forms. A quote still open at the end of a sentence continues into the next, for at most 8 sentences. Neighbouring pieces in the same voice are merged. Parentheses inside quotes go to the narrator.

### 8.5 What is read

| Setting | Default | Effect |
|---|---|---|
| Skip code | off | Pass over code sentences |
| Plain code | off | Read code without brackets and terminators. Excludes skip code |
| Skip do-not-read lines | on | Section 11.7 |
| Section titles only | off | Speak only headings |
| Skip attributions | off | Drop "she said" |
| Skip (parens) | off | Drop parenthetical asides |
| Skip citations | off | Drop a parenthesis holding one name and a year |
| Quiet (parens) | off | Speak them at 80 % volume |
| Say "web link" for URLs | off | Replace addresses |
| Shorten links | off | Read only the first 6 characters after the scheme. Wins over "web link" |

Always: words split by a line-end hyphen are joined. In code, `//` and `/*` are spoken as "comment" and `*/` as "end comment".

### 8.6 Bottom band

From top to bottom: thumbnails (option), progress bars, play options (option), transport bar.

**Progress bars.** Two rows, Chapter and Book. Click seeks. Hover shows "42 % (n / total)". The right label gives position, percentage, remaining time, page of pages, and pages left. Numbers are zero-padded with the padding dimmed, and columns line up between the rows. Remaining time assumes 5 s per sentence divided by the speed, at least one minute. A book without real pages counts 400 words per page.

**Transport bar.**

| Control | Action |
|---|---|
| −5 / +5 | Jump 5 sentences. A skipped run counts as one |
| Previous / next | One sentence. With Ctrl: one page (or 20 sentences). With Ctrl+Alt: one section |
| Play | 56 px, with two progress rings: chapter inside, book outside |
| Muted badge | Shown when muted; click to unmute |
| Bookmark | Mark this sentence, with a short pop animation |
| Follow, thumbnails, titles only, to top | Toggles and jump |
| Second play button | Start at the first sentence visible on screen |
| Info | Chapter, page, audio source, count, remaining time for chapter and book, file type |
| Listen clocks | Total and last 24 hours for this book; click opens Stats |
| Service lamps | Speech server and Kokoro (12.6) |
| Timer pill | Remaining sleep time |
| Toggles | Progress bars, info, play options |

**Play options** groups: Voice, Speed, Read aloud, Scrolling, Text marks, Volume. Each control is the same setting as in Settings.

### 8.7 Speed, volume, effects

- **Server speed** (0.5–2): the voice is rendered faster. **Playback speed** (0.5–4): the clip is played faster, pitch kept, with no new rendering. They multiply. Steps for + and −: 0.5, 0.75, 1, 1.25, 1.5, 1.75, 2, 2.5, 3, 3.5, 4. The new value flashes for 900 ms.
- **Smooth speed** (off): the server limits the model's own speed-up and stretches the rest, so words do not run together.
- **Volumes:** master, narrator, characters, quotes voice. Volume is master × role × 80 % for quiet parentheses. Muted is separate and remembered.
- **Reverb:** off, room (0.7 s tail, 8 ms delay) or hall (2 s, 25 ms), with an amount from 0 to 100, default 50, where 100 is a 50 % wet mix.

### 8.8 Sleep timer

5, 10, 15, 20, 30, 45, 60 or 90 minutes. At the end the sound fades over 5 s, playback pauses, and a small box asks "Still listening?". **Keep listening** restarts the same time. The box closes itself after 45 s. If nothing is playing when the time ends, a chime sounds instead. Timing must not drift when the computer's clock changes.

### 8.9 Listening time

Counts seconds only while sound is playing and not muted. Sent every 20 s, on pause and when the tab hides or closes, in hourly buckets of local time. Shown as a total, the last 24 hours, and a chart of 24 bars by hour of day. Can be hidden.

### 8.10 Phone remote

When the relay is running, each open reader registers with it, with a retry delay growing from 1 s to 10 s. The phone can play and pause, jump 5 sentences, choose a contents entry, switch books, write a note, and set speed and volume. The header light (localhost only) polls every 20 s. Click opens the remote, Ctrl+click restarts the relay.

---

## 9. Contents, search and navigation

### 9.1 Contents panel

- A flat list drawn with indentation. An entry's parent is the nearest earlier entry with a lower level. A book without a contents list uses its chapters.
- **Depth**: 1, 2 or All. Arrows open and close single branches; Alt+click a whole branch. The clicked row must not move under the pointer. Both are remembered.
- Options: numbers (own numbering, or the book's), one-line titles, see-through panel, scroll to the current entry. Width by dragging, from 160 px to 70 %, default 30 %; double-click resets.
- **Where am I:** the active entry is the last heading above a line one third down the pane. At the very end of a section it is the last entry. When the active entry is inside a closed branch, its nearest visible ancestor carries the highlight. The list scrolls only when the active row comes within 40 px of its edge.
- Top-level entries show a duration.
- Click goes to the heading. Ctrl+click also plays from there. If the anchor is missing, use a heading with the same text.
- Right-click: add to or remove from the to-read chapters, copy a link.
- Marks on rows: has a summary, has a report, is on the to-read list.

### 9.2 Search

Ctrl+F opens a panel that searches every section in the browser, 300 ms after typing stops. Up to 100 results with 200 characters of context, grouped by section. Click jumps and flashes the sentence. The section index is built once per book.

### 9.3 Keyboard

Keys work when no text field has focus.

| Key | Action |
|---|---|
| Space | Play or pause |
| ← → | 5 sentences; with Shift one |
| + − | Playback speed |
| M | Mute |
| B | Bookmark the current sentence and the one before. Again removes it |
| R | Back 5 sentences |
| bb, rr | Bookmark or "remember" the selected text |
| xx | Do not read this sentence |
| PageUp / PageDown | Screen, page or row, by mode |
| Ctrl+PageUp / PageDown | One screen, no animation |
| Alt+PageUp / PageDown | Previous or next PDF page, and read it |
| Ctrl+F, Ctrl+K | Search the book; search all settings |
| Ctrl+O, Ctrl+Shift+O | Shelf; files |
| ? | Shortcut list |
| Esc, Esc Esc | Close the top thing; clear the screen |

**Letter keys** (on by default). Single: f follow, h shelf, u play options. Typed twice within 800 ms: aa back 5, dd forward 5, cc settings, ee files, gg beside, ll books, nn notes, ss search, tt contents. They never fire while typing or photoreading. The buttons' tooltips show them.

### 9.4 Mouse and touch on a sentence

| Gesture | Action |
|---|---|
| Double-click | Move the play position here |
| Alt+click, Shift+click, Ctrl+Shift+click | Play from here |
| Ctrl+click | Bookmark on or off |
| Shift+drag | Paint a range of sentences into one bookmark. Painting again from the same start redraws it |
| Right-click, or a 700 ms press | Context menu |
| Click a flag or margin bar | Write a note about it |
| Ctrl+wheel | Zoom |

**Context menu:** Play from here; Move play position here | Add bookmark; Add to Things to Remember | Do not read this; Never read lines like this… | Add note; Add minor note | Copy text; Copy link to sentence | Find a picture…; Search the web.

### 9.5 Flyouts from the left rail

Short (60 % height) and Glass (see-through) are options on most of them.

| Flyout | Contents |
|---|---|
| **Shelf** | Pinned books with a "why this book?" note, 10 recent reads, 10 recent imports, optionally library pins. Writing a note on a recent read pins it. A search also looks in the library. Views: list, rows, columns. Enter opens the first match; Escape clears, then closes. Each list keeps its scroll place |
| **Books** | Docked. Columns: Files (the embedded page), Recent (40), This week, Pinned, Collections. Each column folds. "This week" is ranked by opens plus one point per 10 minutes listened |
| **Library** | All books, last opened first, with a filter |
| **Bottom shelf** | One row of covers, oldest pin first |
| **Chapters** | Recently opened chapters as cards, grouped by book, with bars for book and chapter progress |
| **To-read chapters** | Marked contents entries of every book, this book's first |
| **Collections** | Choose one; its books become the list, and links keep the choice |
| **Reading log** | The last four days side by side, most-listened books first. Pin or hide a book per day. Marks are kept 30 days in this browser |
| **Stats** | Listening chart, 24 bars |
| **Files** | The embedded files page |
| **Settings** | Section 14 |
| **Characters** | Faces of the book's characters: upload, drop, web picture, or generated in one of several styles |
| **Note categories** | 11.4 |

---

## 10. Panels about the book

| Panel | What it does |
|---|---|
| **Proper nouns** | People, places and organisations with counts and colours by category. Click cycles through the places. Each can hold a picture, a description and a link, in this browser only |
| **Key terms** | Capitalised terms found by a scan: acronyms, single, two-word, three-word. Click cycles through the places with a 1.6 s flash |
| **Images** | Every figure; click to jump |
| **Quotes** | Every quote with its speaker. A voice can be forced for one quote |
| **Code snippets** | Every listing of the section or, after a scan, of the book |
| **Structure** | Where the contents page is, where the real content starts, and each chapter matched to its true page, with a verified mark |
| **Analysis** | A table per chapter: words, pages (300 words each), reading time (238 words a minute), sections, paragraphs, code, pictures; totals and averages |
| **Book info** | Edit title, tagline, author, publisher, date, description (up to 5,000 characters), cover (file or address), tags. My rating (1–5) and my note (up to 4,000). Goodreads and Amazon ratings with refresh |
| **Discover** | Links to search the author, similar books and reviews, plus contact details. An AI lookup fills only empty fields |
| **Picture** | Image search for a selected name. A click saves the picture into the note |
| **Web search** | Results in the panel, pages in a frame, or in a new tab |
| **Second view** | 12.2 |

Short subjects in an image search get the book title added, to avoid unrelated results. A pasted https address is used directly.

### 10.1 Generated audio and export

**Generate MP3** renders narration ahead of time: choose a voice, a mode (single, narrator plus quotes, multi-voice), and "only missing chapters". Progress is polled every 2 s.

**Share** builds a standalone copy of the book: optional audio (none, single, quote, multi-voice; fills in what is missing) and an optional password. Targets: a zip file, GitHub Pages, Vercel, Cloudflare Pages, or your own server over rsync. Access tokens are typed each time, used once, and never stored.

### 10.2 Companion script

At localhost only: a small shell script per book that can run by hand or whenever the book opens, for example to start a notebook. The edit box must say clearly that it runs on the server's machine.

### 10.3 Character voices page

A table of every detected character: avatar, name, quote count, gender, age band and voice. Gender and age are guesses from the text and can be corrected. Buttons: auto-assign (round robin inside each gender, most-quoted first, keeps manual choices), reset voices, generate missing avatars, re-scan the book, preview a voice. A master switch turns multivoice off for the book. Changes save at once.

### 10.4 Voice audition

`/audition` lists every voice, including hidden ones. Each has four demo sentences (narrative, dialogue, technical, numbers) and a custom one, a rating (good, ok, bad), a gain from −18 to +18 dB baked into its audio, a description, dated comments, and a hide switch. Filters: text, engine, gender, rating. **Pre-render all** fills the server's cache, two at a time.

---

## 11. Annotations

### 11.1 Types

| Type | What it is |
|---|---|
| **Bookmark** | A sentence or a run of sentences, with up to 200 characters of its text |
| **Note** | Text about a sentence, with the quote, a category, a colour, reactions, optionally a picture |
| **Minor note** | A note kept out of the main list |
| **Thing to remember** | A note in the "Thing to remember" category, holding the quote (up to 500 characters). Older items live in their own list |
| **AI note** | Question and answer saved from Ask (13.4) |
| **Section note** | One free text per section, saved 600 ms after typing. This browser only |
| **Do-not-read mark or rule** | 11.7 |

### 11.2 How marks look

| Mark | In the text |
|---|---|
| Bookmark | A small flag at its start, or in the margin gutter |
| Thing to remember | A 3 px green bar on the right |
| Noted sentence | 2 px underline in the note's colour (option, on) |
| Selection in progress | Pale blue |
| Do not read | Grey wash, faint text, struck through |

### 11.3 Saving

- A change updates the screen and this browser at once, then the account 1.2 s later, as one record per book.
- On open, the account's copy wins. If the account has none, the local one is uploaded. An edit made before the account's answer arrives beats that answer.
- **Deleted** holds removed items of all kinds, up to 300, with restore and delete forever. A note's picture follows it in and out of the trash.

### 11.4 Categories, colours, reactions

Default categories: Thing to remember (blue), Question (orange), Research item (violet), Good quote (green), Pivotal idea (red), Eureka (yellow). They can be renamed, recoloured, reordered, added, deleted and restored to the defaults, for the whole account. A note's own colour beats its category's. Swatches: #E5484D, #F76B15, #FFC53D, #46A758, #12A594, #0090FF, #6E56CF, #D6409F, #8D8D8D.

Eight reactions: thumbs up, thumbs down, check, question, warning, idea, heart, laugh. Each is on or off.

### 11.5 Notes panel

- **Only notes on screen** (on): the list follows what is visible. For a PDF the unit is the page.
- Options: also list bookmarks and things to remember; hide minor notes; underline noted sentences; filter by category. The head shows "(n of m)".
- **Minor notes column**: quick entry (Enter saves), with rows level with their sentence and an arrow to it.
- The note dialog saves with Ctrl+Enter and has a "minor" box. Editing a note never moves its anchor.

### 11.6 Margin column and gutter

**Margin** (off by default), 250 px beside the text:
- Cards sit level with their sentence and are pushed down to leave 8 px between them. An arrow links card and sentence. Hovering a card lights its line.
- Click an empty place to write a note for that line. Enter saves, Shift+Enter makes a new line, Escape discards, clicking away saves.
- Bookmarks, AI reports and cards whose sentence is gone ("orphans") share the column.
- **Names beside the text** (option): up to 3 names per sentence, 4 per line. Holding Ctrl over the column makes names clickable: find a picture, or write a note.
- If the window is too narrow, writing falls back to the dialog.

**Gutter** (option): bookmark flags at the left edge with a line to the sentence. Click writes a note; Ctrl+click removes.

### 11.7 Do not read

- Mark single sentences, or write **rules**: text that a line starts with, contains, or equals; or a section with that title, up to the next heading of the same or higher level.
- A rule has case matching, a scope (this book or all books), and an on/off switch. The panel shows how many lines each one hits.
- Quote styles are treated as equal when matching.
- Hovering a silenced line says why. Right-click offers "Read this aloud again", or shows the rule responsible.

### 11.8 Notes board

A canvas for one section's notes, opened from the right rail. Section chips with counts on top, the notes list at the side.

- Cards are 240 px wide (at least 150 × 60). Tools: select, connect, draw, erase. One labelled line per pair of cards, up to 200 characters.
- Pens: 8 colours, widths 2, 4 and 8. The eraser has a 12 px radius.
- Pictures by address, upload, paste or drop, up to 5 MB.
- Deleted notes stay as ghost cards. Saves 700 ms after a gesture.

### 11.9 Bookmarks page

All bookmarks, notes and things to remember of every book. Chips per kind with totals, a text filter with matches highlighted, grouped by book or newest first. Click opens the book at the sentence.

---

## 12. Reading aids

### 12.1 Beside

Keeps the last 5 figures (80 px or more) and listings (2 lines or more) in view next to the text. Options: how many (up to 8), keep what has gone past, for how many sentences (1–40), float, wrap lines. Each item can be pinned or jumped to. Width 220 px up to 70 %, default 340 px.

### 12.2 Second view

The same book in a second pane with its own section, scroll place, player and voice. 320 px or wider, default 520. It always uses live speech.

### 12.3 Photoreading

A five-step method for a fast first pass: Prepare (2–3 min), Preview (5–8), PhotoRead (3–5), Activate (10–20), Postview (5–10). Each step has a goal, a checklist, a tip and notes. A session also stores purpose, what you already know, trigger words, questions and takeaways. Sessions are kept on the account and saved 800 ms after a change.

The **flip mode** turns pages by itself every 1, 2, 3, 4, 5, 8, 10, 15, 20 or 30 s (default 5), overlapping by 40 px, with a scrubber for the section and one for the whole book. H highlights and N notes a selection; both also go to the normal lists. Escape leaves and returns to the place you started from.

### 12.4 Speaking avatar

In multivoice books, a floating face shows who is speaking. Off, floating, or stacked with the last 4 speakers, in two sizes.

### 12.5 Wide helpers

- **Mute notice**: a bar at the bottom right whenever playback runs while muted. Click unmutes.
- **Favicon**: the book's cover with a yellow bar, and a badge while playing.
- **Reading mode**: full screen.
- **Report a problem** sends the place and a message to the backend.

### 12.6 Service lamps

At localhost only, polled every 20 s: one lamp for the speech server, one for Kokoro. Click restarts and waits up to 45 s. A switch changes Kokoro between GPU and CPU.

---

## 13. AI features

### 13.1 Common rules

- Every AI call goes to the library backend, which queues one job at a time for the Claude socket service. A job takes about 15 s. See claudesocket-spec.md.
- Answers stream as server-sent events read from a normal request:

```
status  { queued position, or "running" }
delta   { text }                       one or more
items   { partial structured items }   reports only
done    { final result, cached: true|false }
error   { message }
```

- While waiting, show the place in the queue and a running clock.
- Results are stored by the backend per book and section. Opening a panel again must show the stored result without a new job. "Redo" forces a new one.
- A failed or cancelled job must not overwrite a stored result.
- The prompts belong to the backend. Their inputs and outputs are described here by purpose only.

A **status pill** in each AI panel reads Checking, Starting, AI online or AI offline. A check is valid for 15 s. Offline shows a **Start it** button.

### 13.2 Summary

Input: the section's text and a style (Detailed or Brief). Output: prose, streamed. The panel has generate, redo, copy and delete, and a list of every summary of the book. A very long section is cut, and the result says so. Rows in the contents panel show which sections have one.

### 13.3 Reports

Input: the section as numbered sentence groups, and a kind. Output: a list of items, each with a title or label, a short summary, and the first and last sentence it covers.

| Kind | One item per |
|---|---|
| Sections | Heading inside the section |
| Paragraphs | Group of paragraphs: 2, 3 (default), 4, 5 or 8 |
| Outline | Point, with a level |

- Before a run that needs more than 3 batches, show the cost: "N units · M AI jobs · several minutes".
- Batches appear as they finish. Cancel keeps the finished part.
- Clicking an item jumps there. "Show in margin" draws the items level with the paragraphs they describe.

### 13.4 Ask

A box at the foot of the text reads "Ask or Comment …" and opens the dialog. The same thread can stay open as a panel.

- Input: the question, the section, the sentence being read as an excerpt, and the thread so far. Output: prose.
- Answers are limited to the section and must avoid spoilers of later text.
- One thread per section. A switch widens it to the whole book. The rail badge counts exchanges, up to "99+".
- An exchange becomes an AI note only when its answer has arrived.
- Enter sends, Shift+Enter makes a new line. Deleting a section's conversation moves it to the trash.

### 13.5 Learn

A pane beside the right rail, docked or floating, at least 320 px wide, with two views: **Code** and **Definitions**. Scope: section or whole book.

- **Plain engine**, in the browser: code from the detector (5.7); definitions from definition lists first, then from sentences with defining phrases, 40–1,200 characters.
- **AI engine.** Input: numbered code blocks (index, label, snippet). Output: for each, one line on what it does. A sweep over the whole book asks first and skips what is stored.
- Cards show 4 lines of code or the definition, with page and percentage, the caption or heading, Jump and Copy. Text and kind filters. "Open" makes a printable page of all cards. The rescan button becomes Stop while it runs.

### 13.6 AI in other places

Book details lookup (10), character genders and ages where the backend uses a model, and generated avatars. The avatar drawing styles are a setting.

---

## 14. Settings

### 14.1 The settings flyout

Opened from the rail, with a pin that keeps it open. At its head is a search box. Contents: theme presets, page and text colour pickers with a hex field and a contrast score, recolour, invert, table borders, skin, interface font, book font, line and letter spacing, covers, progress bars, notes, do-not-read, margin, beside, slide show, import converter, export and import.

**Every font** can be seen in a second flyout beside it. Samples are small images, so opening the list does not download every font.

### 14.2 Search all settings

Ctrl+K opens one dialog over about 77 settings in nine groups: Reading aloud, Voice, Text & marking, Movement, Notes, Slide show, Appearance, Import, Debug.

- Every row is the same control as in its own panel. A change in one place shows in the other at once.
- Each setting carries a label, a hint and extra search words ("dark" finds the theme). All words typed must match. A label starting with the query ranks first, then one containing it, then word matches.
- Typing in the flyout's search box opens the dialog with that text, and no keystroke may be lost on the way.
- `/settings` shows the same list, read-only, with the name of the panel that holds each one.

### 14.3 Where settings live

- **This browser**, per account: everything, written at once.
- **The account**, as a mirror: theme, skin, fonts, shelf look, categories, import converter and similar looks. A new device takes the account's copy only where it has no choice of its own.
- **Export and import** writes every reader setting to a JSON file.

### 14.4 Theme

| Preset | Base | Page | Text |
|---|---|---|---|
| Day | light | #FAFAF7 | #17191C |
| Sepia | light | #F4ECD8 | #4A3B27 |
| Grey | light | #CFCFCB | #20242A |
| Night | dark | #15191E | #C7CED7 |
| Black | dark | #000000 | #B4BBC4 |
| Terminal | dark | #050A05 | #33FF66 |
| Amber | dark | #1C1C1C | #FFA62B |
| DOS | dark | #0000AA | #E0E0E0 |
| Ice | dark | #0B1220 | #7FE7FF |
| Synth | dark | #1A1030 | #FF7AD9 |

The last five are "for fun" and sit in their own row. "Follow system" switches the base with the device.

- Custom colours keep the current base. The contrast score uses the WCAG formula.
- **Recolour book text** and **Invert PDF pages** follow the theme until set by hand: on for a dark page, off for a light one. Inverting is the only way to darken a fixed page, because it is a picture.
- **Table borders** are on. **Force borders on every table** is off, because layout tables would get boxes too.
- Changing the preset never resets borders or scrollbar choices.
- Another open tab follows a theme change at once.

### 14.5 Type

- Book fonts: as the book sets it (default), Plus Jakarta Sans, Literata, Source Serif, Atkinson Hyperlegible, Lexend, Georgia, Gloock, a Japanese mincho, and for fun Cal Sans, Special Elite, Homemade Apple, Press Start 2P, JetBrains Mono.
- Interface fonts: a similar list plus the system font.
- Line spacing: packed 0.9, dense 1.0, compact 1.15, tight 1.35 (default), snug 1.6, normal 1.9, loose 2.2. Letter spacing from −0.06 em to +0.06 em. Both beat the book's own styles, but never touch code.
- All fonts are served by the app. No font service is called.

### 14.6 Skins

A skin restyles the whole app. Each can "own the page" (keep its own page colours over the chosen theme, off by default) and "own the font".

| Skin | Look | Day / night |
|---|---|---|
| Standard | As designed (section 18) | both |
| Console | Amber telemetry screen: near-black warm glass #0E0805, 1 px orange frames #B8501E, amber text #F09A3E, spaced mono capitals, solid amber bars for "selected", scan lines and a vignette, pictures tinted amber | dark |
| Zine | Photocopied newsprint: paper #EAEAEA, ink #111111, typewriter type, heavy frames with hard offset shadows, black label bars, halftone corners, greyscale pictures | day only |
| Rice | Tiling-desktop terminal: #1D2021 behind #282828 panes, tan frames #C9A26B, cream text #D4BE98, pastel chips with dark text, 6 px corners | night only |
| Spec Sheet | Industrial data sheet: off-white #F3F3F1, thin black rules, spaced mono capitals, heavy grotesque titles, an orange rail #FF5A1F with dark green ink #12351F | day only |
| Composer | Green-phosphor music tracker: black glass #050805, one green #62C65C for everything, inverted bars, scan lines | night only |

- Skins change custom properties first, then shapes. Book text keeps the reading font unless the skin owns it.
- Console, Zine and Spec Sheet swap the round play button for a 44 px square key with two flat progress bars inside.
- Day-only and night-only skins force that base and hide the light/dark button.
- **Show original** opens the reference picture a skin was drawn from.

**Composer** adds a strip of function keys, 46 px high: F1 help, F2 library, F3 and F4 previous and next sentence, F6 next region (Shift back), F7 contents, F8 bookmark, F9 play, F10 settings. Keys with no target on the page are dimmed. Arrow keys, Home and End walk the focused strip, and an INFO line names the focused item.

---

## 15. Phone and small screens

### 15.1 Phone layout in the reader

Used at 768 px or less, or when the pointer is coarse and the window is under 900 px wide, or when switched on by hand.

- The rail stays visible, 77 px wide with 50 px buttons, above every sheet. Shelf, Stats, Upload, Files, Paste, theme and photoreading move into an **Extra modes** menu.
- The bottom band takes the full width. Play is 48 px, other buttons 40 px. Previous and next sentence are dropped, because ±5 stay.
- **Contents** covers the whole text area.
- **Tools** drops from the top. **Play options** is a sheet from the bottom: at most 70 % of the height, 16 px top corners, sliding in 0.28 s, respecting the safe area. A dim layer behind closes either.
- Right panels lie over the text, 260 px wide. Text padding drops to 1.5 rem and the font to 1 rem.
- Progress bars are hidden by default.
- **Clean mode** hides everything but the text.
- Press and hold for 700 ms opens the sentence menu.
- Flyouts must not focus their search box, or the keyboard pops up.

### 15.2 Other pages

Library: one column at 768 px or less; the tag cart and collections become docked bars at 900 px or less. The theme colour of the browser's address bar follows the theme and skin.

### 15.3 Network use

- The phone opens the same address as the desktop, on the local network, over plain http. Things that need a secure page (clipboard) must have a fallback.
- Speech goes through the same address, so only one port has to be reachable.
- Maintenance actions (re-import, open folder, companion script, service lamps, remote light) are for localhost only, and must be refused by the server, not just hidden.

### 15.4 Android app page

`/mobile` shows the latest build of the separate Android app: version, size, date, notes, a download button, install steps and older builds. No sign-in needed. It says when a newer version exists but is not deployed.

---

## 16. Accounts and maintenance pages

### 16.1 Sign-in

- Sign in with user name or email and password, or register with both.
- **Continue as Local**: one click on the machine itself. From the local network it can ask for a PIN of 4–8 digits.
- **Try the demo**: an account with a few sample books.
- `?next=` sends you back, and must accept only paths inside the app.
- After sign-in the page must load fully again, because the account id picks the prefix for everything kept in the browser.

### 16.2 Settings page and status

- `/settings` has the network PIN card for administrators, with a warning while the PIN is still the one the app ships with.
- `/status` lists every book folder on disk: type, pages, offline audio coverage, audio size, source size, total, share of disk. It marks trashed books and **orphans** (folders no book points to), which can be removed after a confirmation.

### 16.3 Repairs

`/fix` finds books whose code listings were imported without sentence elements, so they can never be spoken. The table shows silent listings and chapters. Fix one, or all after a confirmation. A second run must change nothing. `?book=` limits it to one.

### 16.4 PDF page rendering

`/pdf-pages` shows, for a fixed-layout book, why each page is kept as text or replaced by a picture: figure area, ink found and ink needed, with a thumbnail of the background and of the true page. Filters: pages with a figure, pictures, all. Each page can be switched between **Vector text** and **Page image**, and the book is rewritten at once.

### 16.5 Developer pages

Conversion check (a row per book with covers, metadata and sample sections side by side with the source), PDF contents debug, sentence-splitting test, and the design-system page where a click on a swatch copies its colour.

---

## 17. Data model, persistence and API used

### 17.1 Main shapes

```
BookSummary {
  id, slug, title, author, type, converter, tags[], coverUrl, dateAdded, lastOpened,
  audio { status: none|partial|full, total, withAudio, multivoice },
  progressPercent, rating, tagline, description, publisher, publishDate, chapterCount,
  pinnedAt, boardAt, boardNote, bottomShelfAt, trashedAt,
  isPrivate, canEdit, share: null|connections|public, sharedBy, sharedTags[],
  variantGroup, pageImageMode, hasCompanion,
  spine { color, ink, band, width, heightPct, tilt, gap, font, scale, weight, caps, twoLine, outline }
}
Book = BookSummary + {
  processing,
  toc[]      { title, href, level, children[] }
  chapters[] { index, title, href, sentenceCount, wordCount, startSentence, startPage, endPage }
}
ChapterPayload { index, content (HTML), sentences[] }
Sentence       { index, text, textForSpeech?, speaker? }
                 the client adds: isCode, noRead, noReadWhy, heading
Mp3Timestamps  { sentences[] { index, start, end }, totalDuration }
Speakers       { speakers[] { index, speaker, isDialogue, confidence, voiceId }, distinct[], hasAssignments }
Position       { chapterIndex, sentenceIndex, percent }
Bookmark       { id, chapterIndex, chapterTitle, sentenceIndex, sentenceEndIndex, text, createdAt, source }
Note = Bookmark + { note, context, category, color, minor, reactions[], role,
                    media, image, imageSource, imageTitle, updatedAt, source: …|ai|photoread }
TrashItem      { id, kind, entry, deletedAt }
NoReadRule     { id, text, mode: starts|contains|exact|section, caseSensitive, scope: book|all, enabled }
ImportJob      { id, label, status, step, partial, error, book, queuePosition, elapsedMs, queuedAt, startedAt, finishedAt }
Collection     { id, name, description, priority 0–3, dueDate, hidden,
                 visibility: private|connections|public, bookIds[], files[], notes{}, tasks[] }
ToreadItem     { id, bookId, href, title, chapterIndex, addedAt, bookTitle, missing }
ArrangeLayout  { groups[] { id, title, desc, tint, alpha, x, y, w, h,
                 items[] { bookId | path+name | wishId, note } } }
PhotoreadSession { id, bookId, title, step, fields{}, stepNotes{}, highlights[], notes[] }
ReportItem     { title, summary, label, level, startSentence, endSentence }
```

### 17.2 In the browser

Keys in local storage carry the account's prefix, taken from a readable cookie with the account id. The first account also reads older keys without a prefix. Kept only here: section notes, noun notes, custom shelf, reading-log marks, pastes, contents state, per-book slide-show switch, panel widths and scroll places. Kept here and on the account: position, marks, do-not-read, theme and look.

### 17.3 Library backend calls

Full contract in bookrlibrary-spec.md. The UI uses:

| Area | Calls |
|---|---|
| Library | `GET /api/library`, `/api/library/recent?limit=`; `DELETE /api/books/:id`; `/api/trash` with restore and delete; `/api/tags`, bulk tag and share |
| Book | `GET /api/books/:id`, `/content`, `/chapters/:n`, `/chapters/:n/sentences`, `/images`, `/info`, `/structure`, `/proper-nouns`, `/capitalized-terms`, `/speakers`, `/processing-status` |
| Book edits | `PUT` pin, board, board-note, bottom-shelf, tags, share, info, review; `POST` cover, reimport |
| Import | `POST /api/upload` (202 with job id, or 409 with the running job); `/api/jobs`, `/api/jobs/:id` |
| Audio | `/chapters/:n/audio`, `/audio-status`, `POST /generate-audio`, `/api/audio-voices`, `/voice-overrides`, `/multivoice`, `/characters` |
| Me | `/api/me/preferences`, position, bookmarks, lastclick, noread, notes-board, note-images, photoread, listen, toread, arrange, wishes, chapters, activity |
| AI | `/summaries/:n`, `/reports/:n/:kind`, `/ask`, `/learn/:n` under a book; `/api/ai/status`, `/api/ai/start` |
| Collections | `/api/collections` with items, notes and tasks; `/api/collections/shared` |
| Files | `/api/fs/list`, search, indexes, reindex, scan-covers, tags, download, trash, import; `/api/dropbox/*`; `/api/peer/key` |
| Sharing | `/api/sharing` with page, requests, connections, invite; `/api/public/:username` |
| Web helpers | `/api/websearch`, `/api/imagesearch`, `/api/imageproxy` |
| Export | `/export/preview`, `/zip`, `/github`, `/vercel`, `/cloudflare`, `/vps` under a book |
| Service | `/api/auth/*`, `/api/tts-server/*`, `/api/remote-control/*`, `/api/library/status`, `/api/fix/*`, `/api/pdf-pages/*`, `/api/mobile/version`, `/api/store/report` |

### 17.4 Speech server calls

Through `/tts`. Full contract in ttsserver-spec.md.

| Call | Use |
|---|---|
| `GET /api/voices` (`?includeHidden=1`) | Voice lists |
| `GET /api/tts?text&voice&speed&format&useCache&smoothSpeed&effects` | One clip |
| `GET /api/health` (`?probe=1`) | Up, or really able to speak |
| `GET /api/config`, `/api/cache/stats` | Limits and cache, used by the audition page |
| `PUT /api/voice-meta…` and its notes | Ratings, gain, descriptions, hiding |

### 17.5 Staying up to date

There is no push channel. The UI polls, and only while something needs it:

| What | Interval |
|---|---|
| Import jobs | 1.5 s for a followed job; 2 s or 15 s for the panel |
| Book still processing | 4 s |
| MP3 generation | 1.5–2 s |
| Service lamps, remote light | 20 s |
| Build stamp | 2 s while visible |

### 17.6 Save delays

Position 1.5 s; marks and do-not-read 1.2 s; categories 0.8 s; section notes and boards 0.6–0.7 s; photoreading 0.8 s; listening time 20 s. Anything unsaved must also be sent when the page hides or closes, with a request that survives it.

---

## 18. Visual design conventions

### 18.1 Principles

- Every colour is a named custom property defined in one file. No raw colours in pages.
- Two themes share the same names. In the dark theme surfaces get **lighter** as they come forward.
- The frame is quiet, the book is the page. Accent blue means "active" or "link". Yellow is the logo and switched-on modes. Teal is play.
- Cards have square corners. Controls have 9 px, panels 12 px, pills fully round.
- Lists have no flat decorative icons. Icons are thin line drawings in the text colour.

### 18.2 Colours

| Role | Light | Dark |
|---|---|---|
| App background | #EFEFEC | #101317 |
| Panel / quieter panel | #FFFFFF / #FAFAF7 | #171B21 / #1B2027 |
| Sunken, hover | #ECEEF0 | #0C0F12, #232932 |
| Line / strong line | #ECEEF0 / #D9DCDA | #2A313A / #3A424D |
| Text strong / body / dim / faint | #17191C / #3F444B / #6E747D / #8B909A | #E3E8EE / #C3CAD3 / #98A1AC / #939CA7 |
| Accent / hover / as text | #1E88C7 / #15709F / #1E6FA3 | #2A76AB / #3E97D2 / #7CC0EC |
| Accent tints | #EEF6FB, #DCEEF9 | #16232D, #1C3243 |
| Rail / tile / icon | #1B2942 / #2A3D60 / #8B909A | #0C1014 / #1E2733 / #939CA7 |
| Header / line | #E9EFF6 / #D3DEEA | #161A20 / #262D36 |
| Active contents row | #24466F, white text | #2F6EA8, white text |
| Play button / hover | #0C6B5B / #095548 | #2FA48C / #268C77 |
| Playing | #C43D21 | #C4553B |
| Logo yellow | #F7C51E | #E8BE2A |
| Good / warning / bad | #4C9A3F / #B45309 / #C43D21 | #5FB06D / #C98A2E / #C24E3A |
| Verb / key term | #6D28D9 / #0F766E | #B08CF0 / #4DD0B5 |

### 18.3 Reading surface

| Role | Light | Dark |
|---|---|---|
| Page / text | #FAFAF7 / #17191C | #15191E / #C7CED7 |
| Spoken sentence | #3EEEFF at 18 % | #3EEEFF at 24 % |
| Its fade-in start | #3EEEFF at 4 % | #3EEEFF at 6 % |
| Soft highlight | rgb(140 200 240) at 45 % | rgb(90 150 200) at 34 % |
| Search highlight | #F9EDB2 | #4A3F16 |
| Selected sentences | #C9E4F4 | #1F3D50 |
| Do not read | rgb(110 116 125) at 16 % | rgb(150 160 175) at 20 % |

- Spoken text keeps the page's text colour, so the highlight works on any custom page.
- Dim text and lines on the page are mixed from the page and text colours (62 % and 12 %), so any pair the user picks stays coherent.
- Sentences have 3 px corners and 2 px side padding.
- Pictures are dimmed in the dark theme (brightness 0.78).

### 18.4 Type and sizes

| Element | Value |
|---|---|
| Interface font | Plus Jakarta Sans, then system fonts |
| Book text | 1.15 rem, line height 1.35, padding 2 rem × 3 rem |
| Header buttons | 0.8 rem, weight 600, at least 33 px |
| Contents rows | 0.875 rem; durations 0.7 rem |
| Rail | 52 px wide; buttons 36 px; logo tile 34 px |
| Header and pane heads | 50 px |
| Transport buttons | 44 px round; minor 34 px; play 56 px |
| Play rings | Two 2.5 px rings, 3 px and 6 px outside the button |
| Progress tracks | 6 px |
| Flyout | 420 px wide, 12 px right corners |
| Margin column | 250 px |
| Right panels | 260–340 px |
| Learn pane | 320 px or more |
| Dialog | 400 px, 2 rem padding, 12 px corners, black at 50 % behind |

### 18.5 Shadows, motion, stacking

- Shadows: cards `0 1px 2px` at 5 %, pop-ups `0 8px 24px` at 14 %, menus `0 1px 2.5px` at 8 %. Stronger in the dark theme.
- Motion: 0.15–0.2 s for hovers, 0.18 s for flyouts, 0.3 s for panels. Rings sweep in 0.35 s. All of it stops when the system asks for reduced motion.
- Stacking, low to high: page furniture, flyouts (700), rail (991), dialogs (1000), dim layer (1100), phone sheets (1200), phone contents (1300), phone rail (1400).
- Scrollbars are thin, with an optional groove.

### 18.6 File-type colours

Covers without a picture use a gradient: PDF red, EPUB blue, TXT green, RTF yellow to orange, HTML violet.

---

## 19. Browser extension: Read Aloud

Reads any web page aloud, sentence by sentence, through the speech server. It does not use the library.

### 19.1 Ways to start

| Action | Effect |
|---|---|
| Select text, then right-click "Read selection aloud", Ctrl+Shift+S or the pop-up | Read the selection |
| "Read whole page aloud", Ctrl+Shift+D or the pop-up | Read the article |
| "Start reading from here", or Ctrl+Shift+click | Read the article from that sentence |
| Ctrl+Shift+E | Open the bar paused; again closes it |
| Ctrl+double-click while open | Continue from that sentence |

The article is the first reasonably sized block among the article and main elements and common content containers, otherwise the body. Menus, headers, footers, sidebars and hidden text are skipped. A page can opt out with a `no-read-bookr` class on its body.

### 19.2 The bar

Fixed at the top of the page, inside a shadow root so the page's styles cannot reach it. Play, previous, next, speed (0.5–4), volume and mute, narrator, quote and alternate voices each with a test button and their own volume (0–200 %), highlight, follow, pre-fetch, progress slider with a preview while dragging, voices page, and debug switches. Keys: Space, ← →, + −, Escape.

A banner appears when the speech server cannot be reached, with **Retry**, which resumes at the same sentence.

### 19.3 Behaviour

- Text is split into sentences that remember their place in the page. Block boundaries always end a sentence. Abbreviations, initials and decimals do not.
- The current sentence and the quoted part are painted with the CSS Custom Highlight API, so the page's elements are never changed. Yellow at 45 % for the sentence, sky blue at 45 % for the quote.
- Each clip is fetched as WAV at normal speed through the extension's background worker, then played with Web Audio. Both steps avoid the page's content security policy. Speed is applied in the browser by a pitch-preserving stretch, so changing it needs no new audio.
- Up to 5 sentences are fetched ahead, one at a time.
- Addresses are spoken as "web link", plus the domain if it is under 15 characters.
- **Reddit:** reads only posts and comments. Options: skip user names (on), skip votes and buttons (on), hide ads while open (on), read votes (off).
- **Hacker News:** reads titles, story text and comments. Option: read user names, in a voice of their own.
- **Alt voice** (both): every other comment in a second voice.
- Several builds may be installed; starting one closes another's bar.

### 19.4 Voices page and pop-up

The pop-up sets and tests the server address and starts reading. The voices page lists every voice with a test, a volume, a hide switch and a description. Changes reach open bars at once.

### 19.5 Builds

Chrome nests menu items in a submenu when an extension has more than one. A build script therefore makes four packages: selection only, whole page only, from here only, and full. Loading the first three gives three top-level items. Unpacked builds reload themselves when a stamp file changes.

### 19.6 Userscript twin

The same core for Tampermonkey-style managers: selection reading, the bar, highlighting, quote voice, speed and debug. It fetches through the manager's own request function and plays through an audio element, so a site with a strict media policy can block it. It has none of the newer features (whole page, Reddit and Hacker News rules, alternate voice, voices page).

---

## 20. Read Later

A small separate app on port 4007: save a web page now, read or hear it later.

**Saving.** An extension with one shortcut, Alt+Shift+S, saves the page at once and flashes a tick or a cross on its icon. The pop-up has an editable title and tags with suggestions. It extracts the readable article with the Readability library and also keeps the full page. Saving the same address again refreshes the text and merges the tags.

**List.** Newest first, with site, author, "saved 3d ago", excerpt, tags, listening time (150 words a minute) and a progress bar. Tag chips and a text box filter. Actions: listen, edit tags, open original, open the raw copy, delete.

**Reader.** Title, text, play, previous, next, voice, speed. Click a sentence to jump. Space, ← →, Escape. The next sentence is fetched while the current one plays. Progress is saved 800 ms after a change, and starts again from the top after the end. `#a=<id>` opens an article.

**Look.** Navy top bar #1B2942, page #F6F7F9, white cards, round tag chips.

```
POST   /api/articles           { url, title, byline, siteName, excerpt, content, textContent, rawHtml, tags[] } → { id, updated }
GET    /api/articles           list of metadata
GET    /api/articles/:id       metadata + content
GET    /api/articles/:id/raw   the saved page
PATCH  /api/articles/:id       { tags?, progress? { sentenceIndex, percent }, opened? }
DELETE /api/articles/:id
GET    /api/tags               { tag: count }

Article { id, ownerId, url, title, byline, siteName, excerpt (≤500), tags[], wordCount,
          savedAt, lastOpened, progress, hasContent, hasRaw }
```

Each article is a folder with its metadata, the clean text and the raw page. Accounts are shared with the library backend. Articles are private to their owner.

A rebuild should fold this into the main app: an article is a short book, and the reader already does everything this one does.

---

## 21. Non-functional requirements

### 21.1 Performance

- Highlighting the next sentence must take well under a frame, in a section of several thousand sentences.
- Decorations run in pieces and never block typing, scrolling or sound.
- The library must stay smooth with several hundred books: small covers, lazy loading, no re-render on hover.
- Moving to the next section should feel instant, because it is already loaded.
- Tool pages should be loaded on demand. The reader's first load matters most.

### 21.2 Reliability

- Sound must not stop because of a slow or failed clip. Only a speech server that is down stops it.
- A backend that is down gives a readable message, never an endless spinner.
- No mark may be lost on a fast close, a lost connection, or two open tabs of the same book. The last write wins for a whole book record. That is accepted.
- The same import can never run twice.

### 21.3 Security and privacy

- Signed-in data is served only to its owner, and shared books only at their level. Hiding a button is not protection: the server checks.
- Book HTML comes from files of unknown origin. Scripts and event handlers must be removed before it enters the page. The same goes for pasted content and saved articles. A raw saved page must be shown in a sandbox, not on the app's own origin.
- Actions on the machine (open folder, shell script, restart services, delete files) are refused unless the request comes from localhost.
- The network PIN must not ship with a usable default.
- Deploy tokens are never stored or logged.
- Nothing is sent to outside services except what the user asks for: web and image search, ratings, deploys, and AI jobs. The AI panels should say that section text is sent to the model.

### 21.4 Accessibility

- Everything reachable by keyboard. Dialogs trap focus and give it back. Menus move with the arrow keys.
- Text on the page and on every skin meets WCAG AA. The custom colour picker shows the score.
- Reduced motion is respected everywhere.
- State is never shown by colour alone.

### 21.5 Compatibility

Current Chrome, Firefox and Safari, on desktop and on phones. The extension needs Chrome 105 or newer for in-page highlighting.

### 21.6 Tests

- Unit tests for the pure parts: quote splitting, text rewriting, code detection, shelf packing, list filters, do-not-read rules, position choice, time formats.
- A smoke run that opens every page and every panel against a stub backend and fails on any error.
- Scripted flows for: import then play, seek, section change while playing, mark and reload, phone layout.

---

## 22. Suggested build order (milestones)

**M1. Shell and library.** One origin with the proxy, sign-in, home, library grid, cards, tags, pins, trash.
Exit: books from the backend can be browsed, filtered, tagged and opened.

**M2. Reading.** Section loading, contents panel, next and previous section, position memory, zoom, theme, deep links.
Exit: reload on any device returns to the same sentence, and a deep link lands correctly with late images.

**M3. Live speech.** The player, highlight, follow, transport, keyboard, speed, volume, voices, error dialog.
Exit: a whole chapter plays into the next without a gap or a wrong sentence, and a stopped speech server is explained.

**M4. Importing.** Upload queue, jobs panel, fast open, dropping on the reader, files page, waiting page.
Exit: a file on the server's disk is being read aloud within a few seconds of one click.

**M5. Marks.** Bookmarks, notes, categories, trash, context menu, painting, notes panel, margin, do not read, bookmarks page.
Exit: marks survive a fast close and appear on a second device.

**M6. Richer sound.** MP3 mode with timings, quotes voice, multivoice, skip rules, sleep timer, listening time, MP3 generation.
Exit: the same chapter sounds right in all three modes and the highlight stays in step.

**M7. PDF and phone.** Fit, two pages, page turning, columns, phone layout, immersive mode.
Exit: a fixed-layout PDF and a reflowed book are both comfortable on a phone.

**M8. AI and study.** Summary, reports, ask, learn, names, terms, figures, beside, structure, analysis.
Exit: stored results come back without a new job, and each item jumps to its place.

**M9. Library extras.** Shelf view, collections, arrange, sharing, public page, flyouts, reading log.
Exit: a collection and a public link work between two accounts.

**M10. Looks and the rest.** Skins, fonts, settings search, slide show, photoreading, notes board, second view, phone remote, export, repair pages.
Exit: every setting is found by Ctrl+K and every skin passes the smoke run.

**M11. Companions.** The browser extension, then Read Later, as a page of the main app.
Exit: any article can be heard in place, or saved and heard later.

---

## 23. Known oddities not to copy

**Likely bugs**

1. Three line spacings (packed, dense, compact) and all letter spacings are missing from the script that runs before the first paint, so the text jumps on load.
2. The settings search assumes "Arrow keys" is off by default and reverb is 30. The reader itself uses on and 50. Before the reader has loaded, the dialog can show the wrong value.
3. The Read Later server still looks for the sign-in code and login page in folders that have since moved, so it probably cannot start.
4. Do not copy how the first version handles imported and saved HTML. Follow the clean-up and sandbox rules in section 21.
5. Read Later clears its port at start by killing whatever holds it. The old root `run.sh` does the same with patterns and ports. Both can stop unrelated programs.
6. Follow section 21 for the network PIN rather than the first version.
7. The summary panel has no cancel button, although the logic for it exists.
8. Opening the Picture panel closes Notes, although the picture belongs to a note.
9. Jumping from Beside or Learn during a slide show does not reveal the slide that holds the target.
10. Escape inside the photoreading note box does not leave photoreading.
11. The message shown when the AI service is down names a fixed folder.

**Structure**

12. Section notes and noun notes exist only in one browser, while every other mark follows the account.
13. "Things to remember" exist twice: as notes in a category, and as an older list with its own panel.
14. Four overlapping ways to pin a book (library, shelf, bottom shelf, collections), and two names for the shelf ("board" in the data).
15. "Auto-scroll" and "Auto-scroll sections" are different settings with nearly the same name. So are "Beside" and "glance", and "Learn" and "Code snippets".
16. The phone layout is written twice in the styles, once for small windows and once for the manual switch. They have already drifted apart: the list of panels differs. Use one condition.
17. One style sheet of 17,000 lines with later rules overriding earlier ones, plus many inline exceptions per skin.
18. The reader page holds nearly every feature. Compose it from independent parts, and put an error boundary round each panel so one failure cannot blank the book.
19. About 1 MB of script is loaded at once.
20. Settings are announced in two ways, and some places build the event by hand.
21. Several notes in the code and the docs say that the files, login, paste and status pages are served by the backend. They are part of the app now.
22. The settings export still carries an old product name. The app has had at least four: TTSLite, Bookr, Bkr2 and pojo. Choose one.
23. Two hosts can serve the same build (4005 and 4010), and browser storage is separate for each, so settings seem to vanish when you switch.
24. The userscript and the extension are separate copies of the same code and no longer match. Build both from one source.
25. At the same speed setting, "Smooth" is really faster than normal rendering, because the voice model falls short of high speeds. Either measure and match, or explain it beside the switch.
