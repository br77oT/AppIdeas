# Bookr Library: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, data, file formats, flows and interfaces. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:

- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.
- Placeholders in angle brackets, such as `<library-dir>`, stand for values chosen at install time.

This spec covers one service of a larger product. Three sibling specs cover its neighbours. Treat them as dependencies:

- **bookrreader-spec.md**: the React web UI that this service serves and that calls most of the API below.
- **ttsserver-spec.md**: the speech synthesis service on port 4006, reached through this service's `/tts` proxy.
- **claudesocket-spec.md**: the Claude socket service on port 8787, which runs the AI jobs this service queues.

---

## 1. Purpose and users

### 1.1 What it is

Bookr Library is the backend of a personal e-book library that reads books aloud. It:

- takes ebook and document files in ten formats and converts each into a folder of chapter HTML plus numbered sentences;
- serves those books to a web reader, an Android app and other copies of itself;
- keeps accounts, reading positions, notes, tags, collections and sharing for each user;
- renders offline MP3 narration for a book, in one voice or with one voice per character;
- queues AI work (summaries, chapter reports, study aids, questions) to a local Claude service;
- serves the built web UI and proxies speech synthesis, so the browser only ever talks to one origin.

The key idea is the **sentence index**. Every sentence in a chapter carries a number in the HTML and in a JSON file. Playback, highlighting, notes, bookmarks, AI citations and audio timestamps all refer to that number.

### 1.2 Users

- **The owner**: runs the service on their own computer and uses it there with no login.
- **Household or LAN readers**: sign in with an account, or continue as the owner with a PIN.
- **Remote readers**: accounts with their own private books, shared books and connections.
- **Anonymous visitors**: can see a user's public page if that user turned it on, the demo shelf, and the Android download page.
- **Programs**: the Android app (book sync), a second copy of the service (peer access), and a separate read-later app that shares the account files.

### 1.3 Goals

- Any supported file becomes readable and speakable without manual work.
- A heavy conversion must never freeze or crash the server.
- A large PDF opens as soon as it is readable, while the slow polish continues.
- Book data stays in plain files that can be inspected, copied and repaired by hand.
- User data survives re-conversion: notes follow their text, not their old number.

### 1.4 Non-goals

- No DRM removal. No cloud storage of its own.
- No real payments. The store records a "purchase" without taking money.
- No multi-server operation. One process owns the data files.
- The service does not synthesise live speech. That is ttsserver-spec.md.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Book** | One imported document: a folder under the library directory plus one record in the library index. |
| **Book id** | A cleaned file name, an underscore and a 13-digit millisecond timestamp. It is also the folder name. |
| **Slug** | A URL-friendly form of the book id. Most book routes accept an id or a slug. |
| **Library index** | `metadata.json` at the top of the library directory, holding every book record. |
| **Chapter** | The unit the reader loads. A spine item in an EPUB, ten pages in a PDF, the whole document for short formats. |
| **Sentence** | The smallest readable unit. It has an `index` that matches a `data-sentence` attribute in the chapter HTML. |
| **Converter** | The module that turns one format into chapters, sentences, a table of contents and a cover. |
| **Import job** | One conversion, run in its own process and tracked by the import queue. |
| **Partial result** | A book that is already readable while its converter finishes cosmetic work. Also called fast open. |
| **Structure** | The resolved answer to "where are the contents page, the chapters and the first real page?" |
| **Page furniture** | Running heads, page numbers and watermarks in a PDF that must not be read aloud. |
| **Page-image page** | A PDF page whose background is a full raster of the page, so its HTML text must be hidden. |
| **Variant** | The same source book converted by a different converter, linked by a shared group id. |
| **Owner** | The user a book is private to. No owner means the book is shared with every account. |
| **Share level** | What an owner grants on a private book: nothing, `connections` or `public`. |
| **Connection** | A mutual link between two users. |
| **Local user** | A built-in admin account given automatically to requests from the same machine. |
| **Demo user** | A built-in, passwordless account that sees a small shelf and may write only a few things. |
| **Peer** | Another copy of this service whose shared books can be browsed and imported. |
| **Board** | A user's shelf of books in progress. The bottom shelf is a second, lower-priority one. |
| **Collection** | A named list of books and files with a priority, a due date, notes and tasks. |
| **Arrangement** | A saved layout of books in free-form groups on a canvas. |
| **Wish** | A book the user wants but does not have. It can sit in an arrangement. |
| **Companion** | A shell script a user attaches to a book, run on the server's own machine. |
| **Report** | Many small AI summaries of one chapter, each tied to a sentence range. |
| **Relay** | The phone remote-control service, a separate program this service can check and restart. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):

- **Node.js 22 or newer**, plain JavaScript, **Express 4**. The built-in WebSocket client and recursive file watching are used.
- **multer** for uploads, **cheerio** for HTML and XML parsing, **adm-zip** for EPUBs and ZIP exports, **marked** for Markdown, **sanitize-filename**, a cookie parser.
- **better-sqlite3** for the two small databases, in WAL mode.
- **@anthropic-ai/sdk**, optional. Only one feature uses it directly.

External programs, each needed only for the feature named:

| Program | Used for |
|---|---|
| pdf2htmlEX | The default PDF converter. A bundled copy is looked for first, then a local install, then the system path. |
| poppler tools (`pdftohtml`, `pdftoppm`, `pdftotext`, `pdfinfo`, `pdfimages`, `pdftocairo`) | The second PDF converter, covers, page text, figures, page thumbnails. |
| Ghostscript | Finding figures in PDFs. |
| ImageMagick | Cover thumbnails and cover normalisation. |
| Calibre `ebook-convert` | MOBI and AZW3. |
| Piper | Offline narration voices. |
| ffmpeg | Resampling and MP3 encoding. |
| docker | Switching the Kokoro speech engine between GPU and CPU. |
| git, ssh, rsync, npx | Publishing exports. |
| A desktop file opener | "Open folder" on the same machine. |

A missing optional program must only disable its own feature.

### 3.1 Processes

1. **The server**: one process on port 4005. It serves the API, the book files, the UI build and the `/tts` proxy. It is the only process that writes the library index during normal running.
2. **Import workers**: one child process per import job. Each has its own process group and a memory cap. See section 5.
3. **Background audio generation**: runs inside the server process, with Piper and ffmpeg as children.
4. **Maintenance scripts**: run by hand. See section 18.6.

Dependencies reached over the network: the TTS service (default `http://127.0.0.1:4006`), the Claude socket service (default `ws://127.0.0.1:8787`), and optionally Dropbox, peers, web search, ratings sites and publishing hosts. None of them may stop the server from starting.

### 3.2 Request order

The order below is part of the behaviour, because it decides what needs a login:

1. JSON body parsing, limit 50 MB.
2. Peer routes, public-page routes and `/u/:username`. These run before login.
3. The login check (section 8).
4. Auth routes, then the store router.
5. `/demo`, then the demo write gate.
6. Static UI files: `/assets` cached for a year as immutable, everything else in the build for an hour. The index page is never served by this step.
7. The `/tts` proxy.
8. `/library` files, behind the private-book check and the cover-width handler.
9. The API.
10. Page routes, then a catch-all that returns the UI's index page.
11. An error handler that always answers JSON as `{error}`, with the error's own status or 400.

The catch-all must not answer for `/api/`, `/library/` or `/tts/`, for paths ending in a 1–8 character file extension, or for requests that do not accept HTML. Those get a plain 404.

### 3.3 Serving the UI

- The UI build lives in `<app-root>/web/dist` by default.
- The index page is sent with `Cache-Control: no-cache`.
- If there is no build, page requests get 503 in plain text saying so. The API keeps working.
- Page routes: `/`, `/library`, `/collection/:id`, `/upload`, `/browse`, `/arrange`, `/status`, `/paste`, `/multivoice`, `/help`, `/help/sharing`, `/sharing`, `/fix`, `/pdf-pages`, `/mobile`, `/audition`, `/bookmarks`, `/settings`, `/reader`, `/reader/:id`, `/test`, `/login`, `/u/:username`. All return the same index page.

### 3.4 The `/tts` proxy

- Everything under `/tts` is forwarded to the TTS service with the prefix removed.
- Method, headers and body pass through. The `Host` header is replaced.
- Because JSON bodies were already parsed, the proxy must write the parsed body out again with a correct length.
- Status, headers and body stream back unchanged.
- If the browser disconnects, the upstream request is cancelled.
- If the service is unreachable: 502 with `{error}` naming the target.
- A login is required.

---

## 4. Storage layout

### 4.1 Directories

```
<app-root>/server/
  library/                 <library-dir>; may be a symlink to a large disk
    metadata.json          the library index
    <bookId>/              one folder per book
    .trash/<bookId>/       deleted books
  data/                    irreplaceable user state
    users.json  sessions.json  local-pin.json
    sharing.json  peers.json  dropbox.json
    demo-books.json  kokoro-mode.json
    collections.db
    userdata/<userId>.json
    userdata/photoread/<userId>/<sessionId>.json
    note-images/<userId>/<file>   and  note-images/<userId>/trash/<file>
    reimport-backups/
  store/data/              store-config.json, store.db, uploaded logo
  cache/                   disposable
    fs-indexes/  browse-covers/  dropbox-covers/  page-thumbs/
  mobile/                  version.json, releases.json, apk/
  templates/standalone/    the reader used by exports
  processing-config.json   sentence settings
```

Rules:

- `library`, `data`, `store/data` and `cache` must never be committed to source control.
- `cache` can be deleted at any time. Everything in it is rebuilt.
- JSON state files should be written to a temporary file and renamed. The original does this only for the AI caches (see section 20).
- Files holding credentials (`peers.json`, `dropbox.json`) are written with owner-only permissions.

### 4.2 One book's folder

| Path | Contents |
|---|---|
| `<original file>` | The imported source, under its original name. Kept so the book can be converted again. |
| `chapters.json` | The chapter manifest. |
| `toc.json` | The table of contents. |
| `structure.json` | Contents page, chapter positions, start of content. |
| `metadata.json` | What the converter read from the document. Information only. |
| `content.html` | A copy of the first chapter, or the whole document for simple formats. |
| `chapters/chapter_N.html` | One chapter with sentence spans. |
| `chapters/sentences_N.json` | That chapter's sentences. |
| `chapters/audio_N.mp3`, `audio_N_timestamps.json` | Rendered narration, single or quote mode. |
| `chapters/audio_N_multivoice.mp3` and its timestamps | Multi-voice narration. |
| `cover.jpg`, `cover-120.jpg`, `cover-360.jpg`, `cover-720.jpg` | The cover and its resampled copies. Other widths appear on demand. |
| `pages/`, `pdf2htmlex.css` | pdf2htmlEX output: one HTML file and one background image per page, and the shared stylesheet. |
| `pages/.orig/` | Original page backgrounds, kept before a raster replaced them. |
| `figures/`, `figures.json` | Figures cut out of a PDF. |
| unpacked EPUB content | An EPUB is unzipped into the folder, so images and styles keep their relative paths. |
| `avatars/`, `character-avatars.json` | Character pictures, and a map from name to file. |
| `characters-cache.json` | The book's speakers with quote counts. |
| `voice-assignments.u<userId>.json`, `voice-overrides.u<userId>.json` | One user's voices. The same names without the `.u<userId>` part are older shared files, read as a fallback. |
| `proper-nouns.json`, `capitalized-terms.json` | Cached term lists. |
| `summaries.json`, `reports.json`, `learn.json` | Cached AI results. |

AI results live with the book, not the user: they describe the text, so every reader shares them.

### 4.3 Book ids and slugs

- **Id**: take the file name without extension, remove download-site tags, turn spaces into underscores and other non-word characters into hyphens, collapse runs, cut to 86 characters, then add `_` and the current time in milliseconds.
- **Slug**: the same clean-up applied to the id, at most 100 characters. Letter case is kept. Cleaning a slug again must give the same slug.
- **Lookup**: exact id first, then equality of slugs. A rebuild must not find trashed books by the normal routes.

Because converted PDF chapters contain absolute addresses that include the book id, a book folder must not be renamed. A rebuild should write relative addresses instead.

### 4.4 The library index

`metadata.json` holds `{books: [record]}`. A record:

**Identity and origin**
- `id: string`
- `title: string`, `author: string`
- `titleBefore?: string`: the title before an automatic clean-up
- `originalFilename: string`
- `sourcePath?: string`: where a file-browser import came from; used to detect repeats
- `type: string`: file extension without the dot
- `converter?: 'pdf2htmlex' | 'pdftohtml'`: PDFs only
- `variantGroup?: string`: shared by books made from the same source
- `ownerId: string | number | null`: null means shared
- `dateAdded: ISO time`, `lastOpened: ISO time`
- `fileCreated?`, `fileModified?`: times of the source file
- `trashedAt?: ISO time`: set only while in the trash

**Bibliographic**
- `isbn?`, `publishDate?`, `publisher?`, `description?`, `tagline?`: strings
- `authorWebsite?`, `authorEmail?`, `publisherEmail?`: strings
- `ratings?`: the last ratings lookup (section 10.7)

**Content facts**
- `pageCount: int`, `totalSentences: int`, `totalWords: int`
- `tocAvailable: bool`
- `tocTop: string[]`: up to 10 top-level contents titles, 120 characters each
- `structure?: {unit, tocAt, contentStart, contentStartSource, pageOffset, chapterCount}`
- `fixedLayout?: bool`: true for pdf2htmlEX books
- `pageImageMode?: bool`: every page is an image
- `pageImagePages?: int[]`: which pages are images
- `processing?: bool`: true while the slow tail of a fast open is running

**Audio**
- `hasAudio?: bool`, `audioChapters?: int[]`, `audioGeneratedAt?: ISO time`

**Presentation**
- `spine`: a generated book spine (section 4.5)

When a converter finds no title, or the title is just the file name, the title and author are parsed from the file name. The parser understands "Title (Authors) (tags)", fields joined by " -- ", "{Author}(year){id}" and common seller prefixes, and it removes tags left by download sites.

### 4.5 Generated spines

Each book gets a fake spine once, so a shelf view looks the same on every visit.

- `v: int`: generator version. A change rebuilds every spine on the next read.
- `color`, `ink`, `band`: one of 14 muted cloth colours with matching text and rule colours.
- `width: int`: 35–90 px. It grows with the square root of the page count and reaches the maximum at 900 pages. Without a page count, use words divided by 450, then chapters times 12, then 200 pages.
- `heightPct: int`: 88–100.
- `font`, `scale`, `weight`, `caps`: picked from short lists. About one in four is in capitals.
- `twoLine: bool`: the author gets a second line when the spine is at least 46 px wide.
- `outline: bool`, `outlineColor`: about 38% of spines.
- `tilt: int`: a few degrees, on about 18% of spines.
- `gap: int`: 3–14 px of space before the book, on about 38% of spines.
- `html: string`: the escaped inner markup, with the title and the author's surname.

Every choice comes from a hash of the book id, so it is stable.

---

## 5. Import pipeline

### 5.1 Ways in

| Way | Route | Notes |
|---|---|---|
| Upload | `POST /api/upload` | One file, up to 100 MB. |
| File browser | `POST /api/fs/import` | A path on the server's own disk. |
| Dropbox | `POST /api/fs/import` with a `dropbox:` path | The file is downloaded first. |
| Peer | `POST /api/fs/import` with a `remote:` path | The original is fetched from the other service. |
| Second conversion | `POST /api/books/:id/reflow` | Makes a reflowable variant of a fixed-layout PDF. |
| Re-conversion | a maintenance script | Keeps the same id and record. |

Accepted extensions: `.pdf .epub .mobi .azw3 .txt .rtf .html .htm .md .markdown`.

A new book is shared unless the importer asks for private, in which case `ownerId` is the importer.

Importing a path that is already in the library returns the existing book with `alreadyImported: true`. The match is on source path, then on original file name. Tags on the file are copied to the new book.

### 5.2 The queue

- Default one job at a time, first in, first out.
- Default time limit 30 minutes per job. Default memory cap 2048 MB per worker.
- Each job runs in a new child process that leads its own process group. Timeout or cancel kills the whole group, so converter programs die too.
- Two requests for the same source while one is queued or running: the second is refused with 409 and the first job's id.
- Jobs live in memory. The last 50 finished jobs are kept. A restart forgets them all, and stopping the server kills running workers.

**Job fields:**
- `id: string`
- `label: string`: the file name
- `status: 'queued' | 'running' | 'done' | 'failed' | 'timeout' | 'cancelled'`
- `step: string | null`: what the worker is doing now, in words
- `partial: bool`: the book can already be opened
- `error: string | null`
- `book: record | null`, `toc: entry[] | null`
- `queuedAt`, `startedAt`, `finishedAt`: epoch milliseconds
- `queuePosition: int | null`
- `elapsedMs: int`
- `log: string[]`: the last 40 of up to 200 lines

### 5.3 Worker protocol

Messages between server and worker are plain objects:

- Server to worker: `{type: 'convert', payload: {filePath, originalName, bookPath, pdfConverterChoice}}`.
- Worker to server: `{type: 'progress', step}`, `{type: 'partial', result}`, `{type: 'done', result}`, `{type: 'error', error}`.

The worker's output text goes into the job log. The worker writes only inside the book's folder. It must never touch the library index. The server registers the book when the result arrives.

**Converter result:** `{title, author, isbn, publishDate, publisher, description, toc, chapters, pageCount, totalSentences, totalWords, pageImageMode, pageImagePages, fixedLayout, structure}`. Fields a format cannot supply are left out.

### 5.4 Flow of one import

1. The server creates the book folder and puts the source file in it.
2. The job is queued. The caller gets 202 with a job id and a poll address.
3. The worker picks the converter by extension and runs it.
4. For a slow PDF, the worker sends a partial result once chapters, sentences, contents and the first page are on disk. The server registers the book with `processing: true`, and the reader can open it.
5. The converter finishes. The worker detects the structure and makes the cover thumbnails.
6. The server writes the final record. If the book was already registered, it updates that record in place, keeping `id`, `dateAdded` and `ownerId`, and clears `processing`.

**Failure:** before a partial result, the folder is removed and nothing is registered. After one, the book is kept and only `processing` is cleared.

### 5.5 Structure detection

Runs after every PDF, EPUB, MOBI or AZW3 conversion. It must never fail an import. The result is written to `structure.json`.

- `unit: 'page' | 'section'`: pages for PDFs (1-based), chapter indexes for EPUB-like books
- `total: int`
- `tocAt: int[]`: where the contents pages are
- `contentStart: int`, `contentStartSource: string`
- `pageOffset: int | null`: PDF page number minus printed page number
- `pageOffsetSupport?: int`: how many pages agreed
- `readerPages?: int`: only when the conversion has a different page count from the PDF
- `chapters: [{title, at, printedPage?, level, source}]`
- `detectedAt: ISO time`

**For PDFs:**

1. Extract all page text in one pass, with layout kept. Give up after 3 minutes.
2. Read the printed number from the first or last lines of each page. Accept a bare number, a roman numeral, or a number at the edge of a line of at most 70 characters.
3. The offset is the most common difference between physical and printed numbers. It needs at least 5 pages that agree, and must be between 0 and 200.
4. The contents page is the first page in the opening part of the book (12%, at least 25 pages) that has a "Contents" heading or 5 lines ending in page numbers. Continue while following pages look like a list.
5. For each contents entry at level 0 or 1, try its page number as it is and shifted by the offset. Check which page opens with that title, in its first 12 lines. The reading that fits more entries wins for entries that cannot be checked. Also try one or two pages after, and one before. Record the confidence in `source`.
6. Content starts at, in order: a printed page 1 confirmed by the following pages; the page the offset gives for printed page 1; the first chapter that is not front matter; the first page after the contents with at least 180 words. A chapter heading verified on its page is an upper limit for the first two.

**For EPUB-like books:**

1. Read the package guide and the navigation landmarks, and map their addresses to chapters by file name.
2. The contents section is the declared one, or one titled "Contents", or one of the first 8 that is mostly links.
3. Content starts at the declared body if it looks like a real section: not a front-matter title, and long enough (30% of the median length, at least 150 words). Otherwise it is the first section after the contents that passes the same test.
4. The chapter list comes from top-level contents entries, or from the reading order when there are none.

Front-matter titles include cover, copyright, dedication, contents, foreword, preface and acknowledgements. "Introduction" is deliberately not front matter. Back-matter titles include appendix, glossary, notes, references and index. Titles that are file names or long hexadecimal strings are ignored.

---

## 6. Converters

### 6.1 Output contract

Every converter must leave this in the book folder:

**`chapters.json`**: an array of

- `index: int`: the number used in file names and addresses
- `file: string`, `sentencesFile: string`
- `href: string`: the source address of the chapter, or empty
- `title: string`
- `startPage?`, `endPage?: int`: PDFs
- `startSentence?: int`: the first sentence number of the chapter. Written by reprocessing. `GET /api/books/:id` instead returns the number of sentences in the chapters before this one
- `sentenceCount: int`, `wordCount: int`

**`toc.json`**: an array of `{id, title, href, level, children?, number?}`. For PDFs, `href` is `#page-N`. For EPUBs it is the source address with an optional fragment.

**`sentences_N.json`**: an array of `{index: int, text: string, textForSpeech?: string}`.

**Chapter HTML**: a full HTML document in which each sentence is wrapped in `<span class="sentence" data-sentence="N">`. One sentence may have several spans with the same number.

Sentence numbering differs by format. In PDF books, each chapter starts again at 0. In EPUB, MOBI and Markdown books, numbering continues through the whole book. A client must never assume that a sentence number equals its position in the chapter.

### 6.2 PDF, default converter (pdf2htmlEX)

Produces a fixed-layout book that looks like the printed page. Real text sits over a background image.

1. Read the document information. Find the contents by text in the first 15 pages, as a fallback.
2. Render page 1 as the cover, 400 px on its long side.
3. Run pdf2htmlEX with one HTML file per page, embedded fonts and CSS, and separate images. The time limit is 10 seconds per page, with a minimum of 10 minutes. A killed run fails the import. Never accept a partial set of pages as a book.
4. Check whether the text is real. If more than 20% of sampled characters are private-use codes, run again and force the PDF's own character map.
5. Require the main HTML file, which is written last. Copy its style blocks to `pdf2htmlex.css`. That file can be hundreds of megabytes, so scan it as text. Do not parse it into a tree.
6. Remove page furniture (section 7.5).
7. Build chapters of 10 pages titled "Pages a-b". Each page sits in `<div class="page-container" id="page-N" data-page="N">` with a page marker that is never read aloud.
8. Build sentences with a book-wide vocabulary (section 7).
9. Take the contents from the PDF outline. An outline entry with no target gets the page of its first descendant that has one. If there is no outline, use the contents found by text, and then the chapter list.
10. Write everything and send the partial result.
11. Re-render pages whose figures went missing (section 6.3).
12. Cut out figures (section 6.4).

A flat outline of numbered chapters is folded: a number entry followed by a title becomes one chapter, sections nest below it, and back matter stays at the top level.

### 6.3 Page-image repair

pdf2htmlEX sometimes leaves figures blank. Only those pages are repaired.

- A page is suspect when its embedded images cover at least 2% of the page and the ink in its background is under 35% of that area.
- Such a page is rendered from the PDF at 300 DPI and replaces the background. The original background is kept in `pages/.orig/`.
- Because the new image contains the text, the page container gets the class `page-image`, and the reader hides the HTML text.
- `pageImagePages` lists these pages. `pageImageMode` is true only when every page was replaced.

The owner can review and change this per page (section 16.11).

### 6.4 Figures

Goal: give the reader each figure as its own image, for a side panel.

- **Detection**: render each page at 50 DPI in grey with text removed. Join ink closer than 6 px. Keep boxes that are at least 12% of the page width and 6% of its height, at least 1% inked, and not an empty frame. Drop boxes that touch three or more page edges. Drop boxes where at least 90% of the rows are one flat tone, which are rules and table shading.
- **Crop**: render each box from the PDF at 150 DPI with its text, plus a small margin, as `figures/p<page>-<n>.png`.
- **`figures.json`**: `[{page, x, y, w, h, file}]`, with positions as fractions of the page.
- **Placement**: insert an invisible `<figure class="pdf-figure">` over the figure's place, before the first text line below its top. The caption goes in the image's alternative text and in a hidden caption element. A caption is the nearest line that starts with a word like "Figure" or "Exhibit" and a number, plus the lines it wraps onto.

The step is repeatable and must not change sentences.

### 6.5 PDF, reflowable converter (pdftohtml)

Produces a plain text flow that suits small screens.

- Conversion limit 2 minutes. Pages are split, then grouped in tens.
- Page numbers and print timestamps are dropped. A paragraph ends at `.`, `!` or `?`, or after a line shorter than 40 characters.
- The contents come from the text of the first 15 pages.

### 6.6 EPUB

- Unzip the book into its folder. Find the package file through the container file.
- Read title, author, publisher, date, ISBN and a description of up to 1200 characters.
- Cover: the declared cover, then a manifest item whose id contains "cover", then a file name match.
- Contents: the NCX, which may be nested, then the EPUB 3 navigation document.
- One chapter per item in the reading order. The chapter index is the position in that order, so **numbers can have gaps** where an item could not be read.
- Parse chapters as XML, and expand self-closing tags so a browser reads them correctly. Remove index-term anchors that would otherwise swallow the following text.
- Image addresses stay relative. The API rewrites them when it serves a chapter (section 16.5).

### 6.7 MOBI and AZW3

Convert to EPUB with Calibre, limit 5 minutes, then follow section 6.6.

### 6.8 HTML

A saved web page is mostly menus. The converter:

- detects the character set;
- keeps the article: the first likely container with at least 200 characters of text;
- removes scripts, navigation, forms, share bars and similar;
- keeps a small whitelist of styles, lifts images into figures and makes addresses absolute;
- splits a site name from the title;
- writes one chapter.

### 6.9 Markdown, plain text and RTF

- **Markdown**: rendered to HTML and split into chapters at top-level headings.
- **Plain text**: one chapter. Paragraphs come from blank lines.
- **RTF**: one chapter, at most 5000 paragraphs. The title is the first line.

A rebuild must run the same sentence step for plain text and RTF as for every other format. The original does not (section 20).

---

## 7. Text processing

### 7.1 Sentence splitting

The goal is sentences that sound right when read aloud and that match what is highlighted.

**What is processed.** Paragraphs, divs, headings, list items, definition terms, table cells, captions, block quotes and code listings. Scripts, styles and page markers are skipped. Text inside nested blocks is processed once, in its own block. A container that mixes its own text with nested blocks is first split, so the nested blocks keep their markup.

**Where a sentence ends.**
- After `.`, `!` or `?` followed by a space.
- Before an opening quotation mark, and after a closing quotation mark that follows punctuation. Dialogue and its attribution become separate sentences.
- Before a bullet character.
- Not after common abbreviations (Mr, Dr, etc, e.g., vol, pp, fig and so on), inside decimal numbers, or after a name initial. A single capital before a common sentence opener does end a sentence, so "Plan B. The…" splits.

**What is joined again.** PDF lines break in the middle of sentences, so pieces are merged when:
- the piece starts with a lowercase letter;
- the previous piece has an open bracket, or ends in "see also";
- the piece is only a citation such as "Name, 2006).";
- the previous line has no end punctuation and the two share a style, a printed line, or an obvious mid-phrase ending such as "of the";
- the previous line ends in a split word with a hyphen.

**What is never joined.** Headings, list items and table cells with their neighbours; lines of a code listing; runs of four or more capitalised words; lines that start with a section number; anything once the sentence has reached 400 characters. The one exception to that cap is rejoining a split word.

**Code listings.** Each line is one sentence. The publisher's colour markup and the indentation must stay exactly as they were.

**Images.** An image inside a sentence stays at the same place in the sentence.

**Anchors.** Ids inside a rebuilt paragraph are kept as empty anchors at its start, so contents links still work.

### 7.2 Split words

"ref- erencing" becomes "referencing" in the spoken text. The displayed text is unchanged. The decision uses word counts from the whole book: if the joined form occurs, drop the hyphen; if both halves are common words on their own, keep it; otherwise drop it.

### 7.3 Settings

`processing-config.json` is read on every run, so no restart is needed:

| Key | Default | Meaning |
|---|---|---|
| `splitUppercaseRuns` | true | Runs of capitals become their own sentence. |
| `uppercaseRunMinWords` | 4 | How many words make a run. |
| `splitBulletItems` | true | A bullet starts a sentence. |
| `dehyphenateWrappedWords` | true | Section 7.2. |
| `splitNumberedLines` | true | A line starting with a number starts a sentence. |

### 7.4 Citations

On request, the processor also wraps citations in `<span class="attribution">` and adds `textForSpeech`, the sentence without them. It recognises forms such as "(Name, Year)", "(see also Name, Year)", lists of these, page and chapter references, "ibid." and "op. cit.". Normal imports do not turn this on.

### 7.5 Page furniture

In pdf2htmlEX books, a text line is removed before sentence splitting when it is in the edge zone (the lowest or highest 12% of the page, or off the page) and one of these holds:

- it is only a page number of 1–4 digits;
- the same text, ignoring digits, appears at the same height on at least 3 pages;
- its height is a furniture position: at least 20 lines appear there and 90% of them are already known furniture.

Text that cannot be seen is also removed: a font size below 1 px, or a transparent colour. If more than half of the book's text is transparent, the book is a scan with a text layer, and that text must be kept.

### 7.6 Who is speaking

Speaker tagging gives each sentence a speaker. It is used for character voices and avatars. It works on rules, without AI.

- **Output per sentence**: `{index, speaker, isDialogue, confidence}`. Narration gets the speaker `Narrator`. Dialogue with no clear speaker gets `Unknown`.
- **Order of evidence within a paragraph**:
  1. an explicit attribution, such as a name with a speech verb;
  2. an action whose subject is a character;
  3. `Unknown`, when a speech verb has an unnamed subject;
  4. turn-taking: the most recent different speaker.
- Pronouns resolve to the last male or female character mentioned. Gender hints are computed over the whole book and cached until a sentence file changes.
- Honorifics are removed from names. Pronouns, common words and bare titles are not names. "The detective said" gives a speaker such as "The Detective" when no name is known.
- A name addressed inside a quotation is not its speaker.
- In first-person text, "I" is the narrator.
- **Gender**: `male`, `female` or `unknown`, from the pronouns that follow the name in narration.
- **Age band**: `child`, `young`, `adult`, `senior` or `unknown`, from descriptive words within 45 characters of the name. Two hits are needed, or one for a minor character.

### 7.7 Names and key terms

**Proper nouns** (`proper-nouns.json`), built on first request and again when `chapters.json` is newer:

- `bookId`, `extractedAt`
- `summary: {totalNouns, byCategory}`
- `nouns: [{name, displayName, category, totalCount, chapters: [{chapterIndex, count, sentences}], firstSeen: {chapter, sentence}}]`
- `chapterNouns: [{chapterIndex, title, nouns, sentenceNouns}]`

Categories: person, place, organization, product, event, work, other. A single word is dropped when the book also writes it in lowercase and never capitalises it in mid-sentence, or writes it in lowercase at least three times as often.

**Capitalised terms** (`capitalized-terms.json`), built on request: `{bookId, scannedAt, chapterCount, words, acronyms, twoWord, threeWord}`. Each list holds up to 30 `{term, count}` entries seen at least twice. Words at the start of a sentence do not count. Roman numerals and text in full capitals are not acronyms.

### 7.8 Reprocessing without losing notes

Improving the sentence step changes the sentence numbers. Notes must follow their text.

1. Read the old sentences.
2. Unwrap the sentence spans in the stored chapters and run the processor again.
3. For each saved item, take the old sentence's text, or the quote stored on the note. Find the new sentence in the same chapter where one text starts with the other. Prefer the longest match.
4. Move bookmarks, notes, things to remember and the reading position of **every** user. An item with no match keeps its old number and is counted.
5. An item created after the renumbering is already right and must be left alone.

The reply reports how many items matched. Do-not-read marks are not moved; a rebuild should move them too.

---

## 8. Users, login and access

### 8.1 Accounts

- `data/users.json`: `{nextId: int, users: [user]}`.
- **User**: `{id: int, username, email, passwordHash, isAdmin, createdAt}`.
- User names are 2–32 characters: letters, digits, `_`, `.` and `-`. They are unique without regard to case.
- Passwords have at least 4 characters in the original. A rebuild should require more. The hash is scrypt with a random salt, stored as `salt:hash`.
- The first account registered is an admin. Registration is open.
- **Public user object**, as returned by the API: `{id, username, email, isAdmin, local, demo}`.

Two accounts are built in and are not in the file:
- **Local** (`id: "local"`): admin.
- **Demo** (`id: "demo"`): not an admin.

### 8.2 Sessions

- `data/sessions.json` maps a 32-byte random hexadecimal token to `{userId, createdAt, expiresAt}`. A session lasts 180 days.
- Cookie `bkr_session` holds the token: HTTP-only, same-site lax.
- Cookie `bkr_uid` holds the user id and is readable by scripts. The UI uses it to separate browser storage by user. It must never be trusted by the server.
- The read-later app on the same host reads the same files. Cookies are shared between ports, so one login covers both.

### 8.3 Who you are

For each request, in order:

1. A valid session cookie gives that user.
2. A direct connection from the same machine gives the Local user. "Direct" means the socket address is loopback **and** no proxy header is present. Without the second test, a reverse proxy on the same machine would make every visitor an admin.
3. Otherwise there is no user.

With no user, API requests get 401 `{error: "Not logged in"}`. Page requests are redirected to `/login?next=<path>`. These paths are open: `/api/auth/`, `/login`, `/favicon`, `/demo`, `/mobile`, `/api/mobile/`, `/u/`, `/api/public/`, `/css/`, `/fonts/`, `/assets/`.

### 8.4 Continue as Local from the LAN

A visitor whose socket address is in a private range may choose "Continue as Local" on the login page. They must enter a PIN.

- The PIN has 4–8 digits and is stored hashed in `data/local-pin.json` as `{hash, updatedAt, seeded}`.
- Five wrong tries lock that address out for 10 minutes. The count is in memory.
- An admin can change the PIN. The status call says whether it is still the default one.
- A rebuild must not ship a default PIN. Generate one on first start and show it locally, or keep the feature off until a PIN is set.
- An environment variable turns the whole feature off.

### 8.5 Demo

- `GET /demo` creates a demo session and redirects to `/library`, or to `next` if that is a path on this site. `reset=1` starts again with clean demo data.
- The shelf is the list in `data/demo-books.json` (`{bookIds: []}`), or the 4 newest shared books.
- The demo may write only: logout, positions, bookmarks, do-not-read marks, arrangements, wishes, tags, pins, the board and its notes, and collections. Every other write gets 403 "The demo account is read-only".
- A rebuild must also limit what the demo can **read**: no file browser, no job list, no peer key, no trash, no status pages. The original only limits writes.

### 8.6 What a user can see and change

**See a book** when any of these is true:
- it has no owner;
- the user owns it;
- its owner set the share level to `public`;
- its owner set it to `connections` and the two users are connected.

The demo user also needs the book to be on the demo shelf.

**Change a book** (its metadata, cover, audio and files) when it has no owner or the user owns it.

Per-user actions on a visible book need only the right to see it: tags, pin, board, board note and review. A rebuild should add the bottom shelf, voice overrides and multi-voice settings to that list, because they are stored per user too.

A private book returns 403 `{error: "This book is private"}` on every `/api/books/:id` route and on `/library/<bookId>/...` files.

### 8.7 Same-machine-only actions

Some actions affect the server's own computer: opening folders, moving files to trash, running companion scripts, restarting services, shutting down, and bulk repairs. They must be limited to requests from that machine.

The test must use the socket address, with the same proxy rule as section 8.3. It must not use the `Host` header, which any caller can set. Where this document says **local only**, it means this.

---

## 9. Sharing, public pages and peers

### 9.1 The sharing graph

`data/sharing.json`:

- `connections: [{users: [id, id], since}]`
- `requests: [{from, to, at}]`
- `invites: {<code>: {userId, createdAt}}`
- `shares: {<userId>: {<bookId>: 'connections' | 'public'}}`
- `pages: {<userId>: {enabled, blurb}}`

Ids are compared as strings. At startup, entries for missing users and books are removed.

Rules:
- A connection request to someone who already sent you one accepts theirs.
- Each user has one invite code. Opening `/connect/<code>` while logged in connects the two users at once and goes to the sharing page. Rotating the code makes the old one useless.
- Only the owner sets a share level. Books with no owner cannot be shared, because everyone already sees them.

### 9.2 Public page

When a user enables it, `/u/<username>` shows their public books and public collections to anyone, with a blurb of up to 500 characters. Each book offers its cover, the original file and a ZIP for the mobile app. If the page is off, or the user does not exist, the answer is 404 in both cases.

### 9.3 Peers

Two copies of the service can browse each other's shared books.

- Each copy creates a random key on first use and stores it in `data/peers.json` as `{key, peers: {<base address>: {key}}}`.
- A caller sends it in the `X-Peer-Key` header. A wrong key gets 401 `{error: "Bad peer key"}`.
- Only shared books that are not in the trash and still have their source file are offered.
- A peer appears in the file browser as a root named `remote:<base address>`. A book there has the path `remote:<base address>#<bookId>`.

---

## 10. Library features

### 10.1 The library list

`GET /api/library` returns every book the user can see, with the user's own state merged in. Pinned books come first, most recently pinned at the top, then the rest with the newest first.

Added to each record:
- `slug`, `coverUrl`
- `audio: {status: 'none' | 'partial' | 'full', total, withAudio, needed, multivoice}`
- `progressPercent: number`, `lastOpened`: this user's
- `tags: string[]`, `sharedTags: string[]`
- `pinnedAt`, `boardAt`, `boardNote`, `bottomShelfAt`
- `rating`
- `isPrivate`, `share`, `sharedBy`, `canEdit`
- `hasCompanion`: only for same-machine requests

### 10.2 Tags

- Tags belong to a user, not to a book. Two users tag the same book independently.
- Normalise: trim, collapse spaces, cut to 40 characters, remove repeats without regard to case.
- A user has a tag list that may include tags not used yet. Deleting a tag removes it from the list and from every book.
- Files in the file browser can be tagged too. Their tags move to the book on import.
- Bulk changes take lists to add and to remove.

### 10.3 Shelves

- **Pin**: keeps a book at the front.
- **Board**: books in progress, each with a note of up to 2000 characters.
- **Bottom shelf**: for books set aside.

Each is a time stamp per user and book, so the order is known.

### 10.4 Collections

A collection holds books and file paths, and works as a small reading project.

- `id: int`
- `name: string ≤120`, `description: string ≤4000`
- `priority: 0–3`, `dueDate: date | null`
- `hidden: bool`
- `visibility: 'private' | 'connections' | 'public'`
- `bookIds: string[]`
- `files: [{path, name, exists, imported}]`
- `notes: {<ref>: string}`: up to 4000 characters each
- `added: {<ref>: time}`
- `tasks: [{id, title ≤500, dueDate, done, createdAt, doneAt}]`
- `createdAt`, `updatedAt`

Sorted by priority (highest first), due date, then name. When shared, a viewer sees only the books they may see. `hiddenCount` says how many were left out.

### 10.5 Arrangements, wishes and note boards

**Arrangement**: named layouts per user. Each has `groups`:
- `id ≤40`, `title ≤200`, `desc ≤4000`
- `tint: 'panel2' | 'ac' | 'ok' | 'warn' | 'bad' | ''`, `alpha: 0.1–1`
- `x`, `y`, `w ≥160`, `h ≥90`
- `items: [{bookId, note} | {wishId, note} | {path, name, note}]`

**Wish**: `{id, title ≤300, author ≤200, addedAt}`. At most 5000.

**Note board**: one free canvas per user and book:
- `items` (≤2000): `{id, x, y, w ≥150, h ≥60 | null, kind: 'image', src, caption}` or `{…, kind: 'note', noteId}`
- `links` (≤5000): `{id, from, to, label}`
- `strokes` (≤3000): `{id, color, width: 1–32, points}`, up to 4000 points each

### 10.6 Covers

- Source order: the converter's cover, or one the user uploads or picks from the web.
- An uploaded cover may be 12 MB. It is fitted into 1600 × 1600, flattened onto white and saved as JPEG at quality 90.
- Standard copies are 120, 360 and 720 px wide. They are sharpened by a good downscale filter, saved at quality 88, and never enlarged.
- `/library/<bookId>/cover-<w>.jpg` works for any width. The width is rounded up to a multiple of 30, at most 720. A non-standard width redirects (302) to the rounded one, which is made on first request and kept.
- At most 4 on-demand resizes run at once. Each writes to a temporary file and renames it. On failure, the full cover is sent.
- At startup, missing copies are created a few seconds after the server is up.

### 10.7 Ratings and book details

- A user can rate a book from 0 to 5 and write a note of up to 4000 characters. This is private to the user.
- Public ratings come from two bookshop and review sites, looked up by ISBN, and by title and author otherwise. Both are read from public web pages, because neither has a free API.
- Result: `{goodreads: {rating, count, url} | null, amazon: {rating, count, url} | null, fetchedAt}`.
- A hit is cached on the book for 30 days. A miss is cached for 24 hours.
- A search result must match the title. Study guides and summaries are skipped, and the edition with the most ratings wins.
- If a site blocks the plain request, an optional browser-automation service may load the page instead. Without it, that source returns null.

### 10.8 Reading state

**Position**: `{chapterIndex, sentenceIndex, percent}`. `sentenceIndex` here is the **place in the chapter**, not the `data-sentence` value. Saved per user and book.

**Last click**: the last sentence the user clicked, kept separately from the playing position.

**Recent chapters** (`GET /api/me/chapters`): for recently read books, the contents entries with a state of `done`, `current` or `ahead`. It needs no AI and no book text on the client.

**Listening time**: the client posts seconds per clock hour. The server adds them up per user, book and hour, and accepts at most 3600 seconds per post.

**Opens**: opening a book adds one row with the time.

**Activity**: the most opened and most listened books since a given time.

### 10.9 Notes, bookmarks and images

Per user and book, one record:
- `bookmarks: []`, `notes: []`: up to 5000 each
- `remember: []`: things to remember, up to 5000
- `trash: []`: deleted entries, up to 5000
- `updatedAt`

An entry is owned by the client. The server relies on these fields: `chapterIndex`, `sentenceIndex` (a `data-sentence` value), `sentenceEndIndex?`, `text`. If a save leaves out `remember` or `trash`, the stored lists are kept. A list that is too long gets 413.

**Note images**: PNG, JPEG, WebP or GIF, up to 5 MB, from a data address or an `https` address. They are stored per user. Deleting moves an image to the user's trash, unless `purge=1`. It can be restored.

### 10.10 Do-not-read marks

- `marks` (≤5000): passages the voice must skip in one book.
- `rules` (≤500): text patterns to skip, with `scope: 'book' | 'all'`. Rules with scope `all` apply to every book and are stored once per user.

### 10.11 PhotoReading sessions

A guided five-step reading method. Each session is one file:

- `id`, `bookId`, `title ≤120`
- `step: 'prepare' | 'preview' | 'photoread' | 'activate' | 'postview'`
- `fields: {}`, `stepNotes: {}`
- `highlights: []`, `notes: []`: up to 2000 each
- `createdAt`, `updatedAt`

Texts are cut at 20,000 characters.

### 10.12 Trash

- Deleting a book moves its folder to `.trash/` and sets `trashedAt`. The record stays.
- Restore moves it back. Purge deletes the folder and the record for good.
- A rebuild must show and change only the trash the user is allowed to edit.

### 10.13 Housekeeping

- **Status**: total size and size per book, split into audio and original file, plus folders with no record.
- **Orphans**: folders with no record can be listed (`dryRun=1`) or removed. Local only.

---

## 11. File browser and Dropbox

### 11.1 Browsing

The browser starts at the home directory of the account that runs the server, and must never go above it. It skips hidden files. It lists folders and supported files. Each file shows its size, dates, tags, and whether it was already imported.

Three kinds of path work everywhere a path is accepted:

| Path | Meaning |
|---|---|
| a normal absolute path | A local file or folder. |
| `dropbox:/Folder/File` | Dropbox. |
| `remote:<base>` and `remote:<base>#<bookId>` | A peer and one of its books. |

### 11.2 Indexes

Searching needs an index. The user adds root folders.

- One file per root: `{builtAt, root, truncated, dirs: [{name, path}], files: [{name, path, dir, size?, modified?, title?}]}`.
- A build walks at most 100,000 folders and skips hidden folders and package folders.
- Local roots are watched. Changes cause a rebuild after 5 quiet seconds.
- Search is a plain substring match on file name and title. It returns at most 200 folders and 200 files. `noIndexes: true` tells the UI to offer adding one.
- "All files" returns up to 25,000 entries.

### 11.3 File covers

A scan makes covers for files that are not imported yet.

- The key is a hash of path, modified time and size, so a changed file gets a new cover.
- Limits per request: 500 new local files, 500 from peers, and 15 Dropbox downloads of up to 300 MB each. `truncated: true` means "call again".
- A scan walks at most 5000 folders.

### 11.4 File actions, local only

- Open the folder on the desktop.
- Copy files into a downloads folder. A name clash adds " (2)".
- Move a file to a `_trash` folder beside it. Never delete it.

### 11.5 Dropbox

- The user creates a Dropbox app, and the app key, secret and refresh token are stored in `data/dropbox.json`.
- `GET /api/dropbox/status` gives a login address. The user pastes the code back.
- Folder listing is recursive, 2000 entries per page. Downloads stream to disk.

---

## 12. AI features

### 12.1 How a job runs

All but one AI feature go through the Claude socket service. See claudesocket-spec.md for its protocol. This service:

1. Opens one connection per job and sends `{prompt, sessionId, resume: false}`.
2. Reads `accepted`, `queued` with a position, `assistant` text, then `result` or `error`.
3. If nothing is listening, starts the service with its own "ensure" script and waits up to 20 seconds.
4. Gives up after 6 minutes by default.

Error codes passed to the UI: `socket-down`, `claude-error`, `job-failed`, `timeout`.

That service runs one job at a time. A job takes about 15 seconds when nothing is ahead of it.

### 12.2 Live updates

Long AI calls answer with server-sent events on the POST request itself. Event names and data are in section 17.2. The HTTP status is 200 once the stream starts, so failures after that arrive as an `error` event. If the browser disconnects, the server stops after the current step. Finished work is kept.

### 12.3 Caching and staleness

- Every cached result stores `sourceHash`: the first 16 hexadecimal characters of a SHA-256 of the text it came from.
- If the chapter text no longer matches, the entry is stale and is made again on request. `force` always makes it again.
- Cache files are written to a temporary file and renamed.

### 12.4 Summaries

- **Purpose**: help a reader recall or preview one chapter.
- **Input**: book title, author, chapter title, and up to 60,000 characters of chapter text with paragraph breaks kept.
- **Styles**: `brief` is one paragraph of 2–4 sentences. `full` is a summary paragraph, 3–6 key points and an optional list of terms.
- **Output**: simple Markdown with headings, bold and bullets only. The prompt forbids outside facts and any preamble.
- A chapter with fewer than 200 characters is refused.
- **Entry**: `{text, style, chapterTitle, sourceHash, sourceChars, truncated, createdAt, tookMs}`.

### 12.5 Chapter reports

A report is a set of small summaries. Each is tied to the sentences it describes, so the UI can show it beside the text and jump to it.

**Kinds**: `sections`, `paragraphs`, `outline`.

**Cutting the chapter.** The server numbers the units. The model must answer by number and never makes up a location.

- `sections`: at headings. With no headings: at pages, then in groups of 6 paragraphs.
- `paragraphs`: every N paragraphs, N from 1 to 10, default 3. A PDF has no paragraph markup, so use N times 4 sentences.
- `outline`: each paragraph is one unit.
- Units under 120 characters are dropped. Each is cut at 4000 characters.

**Batches**: at most 12 units or 24,000 characters per job, one after another. An outline is one job over at most 45,000 characters.

**Output asked for**: a JSON array. Sections and paragraphs give `{unit, title, summary}` with a title of at most 6 words and a summary of at most 45 words. The outline gives 6–25 entries of `{level: 1–3, title, summary, unit}` in reading order.

**Reading the answer**: accept a code fence, some text around the array and trailing commas. Drop any unit number that was not sent, and any repeat.

**Report**: `{kind, mode, note, groupSize, chapterTitle, items, unitCount, partial, sourceHash, sourceChars, createdAt, tookMs}`.
**Item**: `{n, title, summary, label, startSentence, endSentence, level?}`.

A batch with no usable answer is tried once more. Finished batches are saved as they arrive with `partial: true`.

### 12.6 Ask about this book

- **Input**: a question of up to 2000 characters, the chapter, the sentence on screen, and the last 6 turns of the conversation.
- **Context**: up to 24,000 characters of the chapter. A longer one keeps its first 60% and its end, with the gap marked.
- **Behaviour asked for**: answer in 1–3 short paragraphs from the text, say when going beyond the book, admit not knowing, and avoid spoilers.
- Streamed. Not cached.

### 12.7 Learn

Study aids for technical chapters.

- **Input**: up to 45,000 characters of text, and code blocks numbered by the client: up to 120 blocks of 700 characters each, or 350 when there are more than 40.
- **Output**: one JSON object, `{code: [{i, represents, concept}], definitions: [{term, definition}]}`, with up to 25 definitions. Code blocks are answered by number.
- Answered as plain JSON when finished. Cached per chapter.

### 12.8 Author and publisher lookup

The one feature that calls the Anthropic API directly, because it needs web search.

- **Input**: author, title and publisher. No author gives 400.
- **Output**: suggestions `{authorWebsite, authorEmail, publisher, publisherEmail, summary}`. Nothing is saved until the user accepts.
- Up to 5 rounds when the API pauses a long search.
- 501 without the SDK. 502 without credentials or a usable answer. `{refused: true}` when the model declines.

---

## 13. Offline narration and characters

Live playback uses the TTS service through `/tts`. This section covers pre-rendered MP3 files, which work offline, in exports and on the phone.

### 13.1 Modes

| Mode | Voices | File |
|---|---|---|
| `single` | One narrator. | `audio_N.mp3` |
| `quote` | A narrator, plus one shared voice for all dialogue. | `audio_N.mp3` (replaces single) |
| `multivoice` | Each character's own voice; the narrator for the rest. | `audio_N_multivoice.mp3` |

### 13.2 Voices and engines

- A voice id that matches a local Piper model uses Piper directly.
- Any other id goes to the TTS service (`POST /api/tts` with `{text, voice, speed, format: "wav", useCache: false}`), which fronts Kokoro.
- With no id, the first Piper model is used.
- One book may mix engines. Only the engines a run needs must be available.

### 13.3 Rendering a chapter

1. Read `sentences_N.json`. For `quote` and `multivoice`, tag speakers first (section 7.6).
2. Render each sentence, two at a time. Use `textForSpeech` when present. Keep each result in a temporary cache named by sentence and voice, so a broken run can continue.
3. Convert everything to mono, 16-bit, 22,050 Hz.
4. A sentence shorter than 2 characters becomes 0.1 s of silence. A failed one becomes 0.5 s of silence and is marked `error`.
5. Join the pieces with a 0.3 s pause after each normal sentence.
6. Encode as mono MP3 at a low variable bit rate, and write the timestamps file.

**Timestamps file**: `{chapterIndex, voiceId, engine, multiVoice, audioMode, quoteVoiceId, totalDuration, sentenceCount, generatedAt, sentences: [{index, start, end, duration, text, speaker?, error?}]}`. Times are in seconds. `index` is the `data-sentence` value. `text` is cut to 100 characters.

### 13.4 Rendering a book

- Runs in the background, one chapter after another. One run per book at a time.
- `onlyMissing` skips chapters that already have audio in the same mode and voice.
- A chapter that fails is recorded in `errors`, and the run continues.
- Status is in memory. After a restart, the state is read from the files on disk.
- At the end, `hasAudio` and `audioChapters` on the record are updated for `single` and `quote`.
- A rebuild should run this in a worker process, like imports, and should allow cancelling.

### 13.5 Characters

- The character list is every dialogue speaker in the book with `quoteCount`, `chapterCount`, `gender` and `ageBand`, most quotes first. It is cached in `characters-cache.json`.
- **Voice assignments** are per user: `{enabled: bool, voiceAssignments: {<name>: {voiceId, gender?, ageBand?}}}`. A gender or age set by the user wins over the inferred one.
- **Voice overrides** are per user, for single sentences: `{overrides: {"<chapter>:<sentence>": voiceId}}`.
- The narration run must use the assignments of the user who started it (see section 20).

### 13.6 Avatars

- Upload a picture (up to 5 MB), fetch one from an address, or generate one.
- Generated avatars are SVG drawings made locally, with no network. Styles: `portrait` (default, a restrained drawn face shaped by gender and age), `cameo` (a Victorian paper silhouette) and `monogram` (initials on a muted tile).
- The same book and name always give the same picture.
- Avatars belong to the book, so every reader sees them.

---

## 14. Export, mobile, store and service controls

### 14.1 Standalone export

Turns a book into a small static website that reads and plays without any server.

```
index.html       the reader with all text inside it
standalone.css
standalone.js
audio/N.mp3      for chapters with usable audio
README.txt       how to open or host it
```

- All text is placed inside the page, because a browser blocks data requests when a page is opened from disk. Audio stays in separate files.
- Images are placed inside too: up to 1.5 MB each and 24 MB in total. The summary counts the ones left out. They are found by file name.
- Payload: `{id, title, author, generatedAt, avatars, chapters: [{title, html, sentences: [{index, speaker}], audio, timestamps: [{index, start}], multivoice}]}`.
- Multi-voice audio is preferred when asked for and present. Audio without timings is left out.
- The reader offers contents, play and pause, sentence and section skip, seek, speed 0.5–3, volume, underlined quotes, a width switch, and a speaker badge with avatar.

**With a password**: the text and the audio are encrypted with AES-256-GCM. The key comes from PBKDF2 with SHA-256, 210,000 rounds and a random 16-byte salt. Each encrypted block is a 12-byte nonce, the ciphertext, then the 16-byte tag, which is the layout browsers expect. Such a copy must be served over HTTP, and the README says so.

### 14.2 Publishing

| Target | How | Result |
|---|---|---|
| ZIP | Download. | The file, with chapter and audio counts in two response headers. |
| GitHub Pages | Create the repository if needed, push one fresh commit, turn Pages on. | `{repoUrl, pagesUrl}` |
| Own server | `mkdir` over SSH, then rsync with delete. Uses the machine's SSH key and never asks for a password. 12 s connection limit. | `{target, url}` |
| Vercel | Upload files by hash, create a production deployment. | `{project, url, deploymentUrl}` |
| Cloudflare Pages | Create the project if needed, upload with the vendor's command-line tool. 10-minute limit. | `{project, url}` |

Rules:
- Credentials arrive with each call. They must never be stored or logged, and must be removed from any error message.
- Pass credentials in a header, standard input or an environment variable, never in a command line.
- Repository and project names are checked. Host, user and path are rejected if they contain shell characters.
- Warn before overwriting. The GitHub push replaces the repository's history, and rsync deletes files that are not in the export.

### 14.3 Book sync for devices

The Android app keeps its own copies of books.

- **Manifest**: `{id, record, files: [{path, size}], totalBytes}`. The app fetches files one by one and can continue after a break. This is the preferred way.
- **File**: one path from the manifest. The server must check that it stays inside the book folder.
- **ZIP**: everything under `<bookId>/`, plus `book.json` with the record, minus `trashedAt` and `ownerId`.
- Audio is left out unless asked for.

### 14.4 Android releases

The download page must work without a login, so that a new phone can get the app.

- `mobile/version.json`: `{version, notes: string[]}`, edited by hand to start a new version.
- `mobile/releases.json`: `{releases: [{version, build, date, file, size, sha256, notes}]}`, newest first, written by the app's deploy script. The build number only goes up. The newest 5 files are kept.
- `mobile/apk/`: files named `bookr-<version>-b<build>.apk`.
- The files are read on every request, so a new release needs no restart.
- Only names that match the pattern and exist on disk are listed or served. `pendingDeploy` is true when the version file is ahead of the newest release.

### 14.5 Store

An optional storefront over the shared library. It is a demonstration: no payment is taken, and it does not limit who can read what.

- **Store mode** is switched on for a browser with `?store=1` and off with `?store=0`. It is kept in a cookie.
- Pages: store, cart, shelf and admin. They are plain pages, separate from the main UI.
- An admin lists books and sets whether each can be rented or bought, whether it is free, and its price. New books default to rentable, purchasable and 999 cents.
- **Renting** lasts `loanDays`, up to `rentalLimit` at once. **Buying** has no end.
- Checkout takes a list. Each item succeeds or fails on its own.
- Branding: name, page title, tagline, currency symbol and logo.
- **Reader reports**: any reader can report a problem with a chapter. Admins see them, newest first, and mark each `new`, `read` or `resolved`. This works whether or not store mode is on.

### 14.6 Companion scripts, local only

A user can attach a shell script to a book, for example to open a project that goes with it. It may run when the book opens (`autorun`). The script runs with the server's own rights in the book's folder. Because this is full control of the machine, the socket-address test in section 8.7 is essential. The script is stored per user, up to 20,000 characters.

### 14.7 Phone relay controls, local only

The relay is a separate program that lets a phone control playback on the computer. The reader page shows whether it is up.

- **Status**: calls the relay's `/health` with a 1.2 s limit and returns `{up, port, health?, installed, dir}`.
- **Restart**: runs the relay's own launcher with force and without opening a browser, waits up to 30 s, and reports the state after that.
- The port is read from the `PORT:` line of the relay's notes file, with 17674 as the default.
- A missing relay must never affect reading.

### 14.8 Speech service controls, local only

- Show or change where the Kokoro engine runs: `gpu` or `cpu`. These are two docker containers that share one port, so starting one stops the other. The choice is saved in `data/kokoro-mode.json`.
- Restart the TTS service or the Kokoro container.
- Start the TTS service when it is down.
- Before signalling a process, the server must check that its working directory is the TTS service's folder.

---

## 15. Data model and persistence

Section 4 covers the book folder and the library index. Section 8 covers accounts. This section covers the rest.

### 15.1 Per-user file

`data/userdata/<userId>.json`, one object:

| Key | Shape |
|---|---|
| `positions` | `{<bookId>: {chapterIndex, sentenceIndex, percent, lastOpened}}` |
| `lastClicks` | `{<bookId>: {…}}` |
| `tags` | `{<bookId>: string[]}` |
| `tagList` | `string[]` |
| `fileTags` | `{<path>: string[]}` |
| `pins`, `board`, `bottomShelf` | `{<bookId>: time}` |
| `boardNotes` | `{<bookId>: string}` |
| `reviews` | `{<bookId>: {rating, note, reviewedAt}}` |
| `companions` | `{<bookId>: {script, autorun}}` |
| `preferences` | free object, merged at the top level |
| `arrangeLayouts` | `{<name>: {updatedAt, groups}}` |
| `wishes` | `[]` |
| `notesBoards` | `{<bookId>: {items, links, strokes}}` |
| `toread` | `[{id, bookId, href, title, chapterIndex, …}]` |
| `bookmarks` | `{<bookId>: {bookmarks, notes, remember, trash, updatedAt}}` |
| `noread` | `{books: {<bookId>: {marks, rules, updatedAt}}, globalRules: []}` |

A missing key means empty. Known preferences include the theme, the default PDF converter and which books use a light display. The UI may add others, and the server keeps what it does not know.

A rebuild should consider moving this to SQLite. One file per user is rewritten on every position save.

### 15.2 Collections database

`data/collections.db`:

**collections**: `id` integer key, `user_id` text, `name`, `description`, `priority` integer 0–3, `due_date` text, `hidden` 0/1, `visibility` text default `private`, `created_at`, `updated_at`.

**collection_items**: `id` integer key, `collection_id`, `kind` (`book` or `file`), `ref` (a book id or a path), `added_at`, `note`. Unique on collection, kind and ref. Deleted with the collection.

**collection_tasks**: `id` integer key, `collection_id`, `title`, `due_date`, `done` 0/1, `created_at`, `done_at`. Deleted with the collection.

Indexes on `user_id` and on each `collection_id`.

### 15.3 Store database

`store/data/store.db`. Despite its name, it also holds reading statistics.

**catalog**: `book_id` text key, `in_store`, `rentable`, `purchasable`, `is_free` (0/1), `price_cents` integer default 999, `added_at`. Filled once from the shared library.

**acquisitions**: `id` integer key, `user_id`, `book_id`, `kind` (`rent` or `buy`), `acquired_at`, `expires_at`, `returned_at`, `price_cents`.

**book_opens**: `id` integer key, `user_id`, `book_id`, `opened_at`.

**listen_time**: `user_id`, `book_id`, `hour` (`YYYY-MM-DDTHH`), `seconds`. The first three form the key.

**book_reports**: `id` integer key, `user_id`, `username`, `book_id`, `book_title`, `chapter_index`, `chapter_title`, `excerpt`, `message`, `status`, `created_at`.

`store/data/store-config.json`: `{storeName, pageTitle, tagline, logoPath, currency: "$", loanDays: 14, rentalLimit: 5}`.

A rebuild should put reading statistics in their own database.

### 15.4 Backups

A script, run nightly by the system scheduler, copies `data` and `store/data` to another place.

- Plain files are mirrored, and files deleted at the source are deleted in the copy.
- SQLite files are left out of the mirror. Each is copied with SQLite's online backup to a temporary name and renamed, so the copy is consistent while the server runs.
- The target folder is set by `BACKUP_DIR`.
- Books and the cache are not covered. The owner must back up `<library-dir>` separately: it also holds edited metadata, AI results, avatars and voice assignments.

A rebuild should keep several dated copies, so that a bad file is not mirrored over the only good one. It should also encrypt them, because they contain password hashes, live session tokens and Dropbox credentials.

---

## 16. HTTP API

### 16.1 Conventions

- Base address: `http://<host>:4005`. JSON in and out, unless stated.
- Authentication: the `bkr_session` cookie, or a direct connection from the same machine.
- Errors: `{error: string}`, sometimes with more fields. Codes used: 400 bad input, 401 not logged in, 403 not allowed, 404 not found, 409 conflict, 413 too large, 500 failure, 501 not available here, 502 a dependency failed, 503 no UI build.
- `:id` for a book accepts an id or a slug. `:index` is a chapter index.
- Book routes return 404 for an unknown or trashed book, and 403 for a private one.
- A write on a book the user may not change gets 403, except for the per-user routes in section 8.6.
- **[local]** marks a local-only route, **[admin]** an admin route, **[open]** a route that needs no login.

### 16.2 Login

```
POST /api/auth/register   [open] {username, email?, password} -> {user} + cookies
POST /api/auth/login      [open] {username, password}         -> {user} + cookies
POST /api/auth/logout     [open]                              -> clears cookies
GET  /api/auth/me         [open]                              -> {user}, or 401
GET  /api/auth/local      [open] -> {available, pinRequired, user}
POST /api/auth/local      [open] {pin} -> a Local session
GET  /api/auth/local/pin  -> {set, isDefault, canManage, updatedAt}
POST /api/auth/local/pin  [admin] {pin}
GET  /demo?reset=1&next=/path   [open] -> redirect with a demo session
```

### 16.3 Imports and files

```
POST /api/upload?pdfConverter=pdf2htmlex|pdftohtml&private=1
     multipart field "file"
     -> 202 {success, jobId, status, poll}
     -> 409 {error, jobId}                     same file already importing
GET    /api/jobs         -> {concurrency, timeoutMs, jobs: [job]}
GET    /api/jobs/:id     -> job (section 5.2)
DELETE /api/jobs/:id     -> cancels; 404 unknown, 409 already finished

GET  /api/fs/list?path=  -> {root, path, parent,
                             dirs: [{name, path}],
                             files: [{name, path, ext, size, modified, created,
                                      tags, imported: {id, title, coverUrl}|null, coverUrl}],
                             vocab: string[]}
POST /api/fs/import      {path, pdfConverter?, private?, async?}
                         -> {success, alreadyImported, book, toc}
                         -> 202 {success, jobId, poll}      when async
GET    /api/fs/indexes   -> {roots: [{path, name, dropbox, remote, watched, building,
                                      builtAt, dirs, files, truncated}]}
POST   /api/fs/indexes   {path, peerKey?}
DELETE /api/fs/indexes   {path}
POST   /api/fs/reindex   {path?}
GET    /api/fs/all       -> {files: [{…, rootName, rel, title}], truncated, noIndexes}
GET    /api/fs/search?q= -> {query, dirs, files, truncated, noIndexes?}
POST   /api/fs/scan-covers {path} -> {scanned, failed, skipped, truncated, covers: {path: url}}
GET    /api/fs/cover/:key?w=      -> JPEG
PUT    /api/fs/tags      {path, tags}
POST   /api/fs/tags/bulk {paths, add, remove} -> {success, changed, tags: {path: []}}
POST   /api/fs/open-folder [local] {path}
POST   /api/fs/download    [local] {path} | {paths}
                           -> {success, dest} | {success, dir, copied, errors}
POST   /api/fs/trash       [local] {path} -> {success, dest, trashDir}

GET  /api/dropbox/status -> {configured, connected, authUrl}
POST /api/dropbox/auth   {code}
```

`tags` and `vocab` in the list reply are this user's file tags and known tag names.

### 16.4 Library and shelves

```
GET  /api/library                 -> [record + user state]   (section 10.1)
GET  /api/library/recent?limit=5  -> the last opened books
GET  /api/library/status          -> {libraryPath, totalBytes,
                                      books: [{id, title, author, type, inLibrary, trashed,
                                               dateAdded, pageCount, totalBytes, audioBytes,
                                               originalBytes, audio}]}
DELETE /api/library/orphans?dryRun=1 [local]
                                  -> {dryRun, removed: [{id, bytes}], freedBytes}

GET  /api/tags                    -> the user's tags
POST /api/tags                    {tag}
POST /api/tags/delete             {tag} -> {success, books}
PUT  /api/books/:id/tags          {tags}
POST /api/library/tags/bulk       {bookIds, add, remove} -> {success, changed, tags}

PUT  /api/books/:id/pin           {pinned: bool}
PUT  /api/books/:id/board         {onBoard: bool}
PUT  /api/books/:id/bottom-shelf  {on: bool}
                                  -> {success, bookId, title, changed, bottomShelfAt}
PUT  /api/books/:id/board-note    {note}

DELETE /api/books/:id             -> moves to the trash
GET    /api/trash                 -> trashed books
POST   /api/trash/:id/restore
DELETE /api/trash/:id             -> removes for good
DELETE /api/trash                 -> {deleted}
POST   /api/books/:id/open-folder [local]
```

### 16.5 Reading a book

```
GET /api/books/:id
    -> record + {slug, coverUrl, toc, structure, audioChapters, hasAudio,
                 totalSentences, totalWords,
                 chapters: [{index, title, href, startPage?, endPage?,
                             sentenceCount, wordCount, startSentence}]}
GET  /api/books/:id/processing-status -> {processing, pageImageMode, pageImagePages: int}
GET  /api/books/:id/structure         -> structure.json
GET  /api/books/:id/content           -> {content}
GET  /api/books/:id/chapters/:index   -> {content, index, sentences}
GET  /api/books/:id/chapters/:index/sentences
GET  /api/books/:id/chapters/:index/speakers
     -> {index, speakers: [{index, speaker, isDialogue, confidence, voiceId}],
         distinct, hasAssignments}
GET  /api/books/:id/chapters/:index/audio?multivoice=true
     -> {available, mp3Url, mp3Size, timestamps, isMultivoice, hasMultivoice}
     -> 404 {error, hasMultivoice}
GET  /api/books/:id/images
     -> {images: [{chapterIndex, chapterTitle, src, alt, sentenceIndex,
                   type: img|svg|background|file|cover}], count}
GET  /api/books/:id/proper-nouns?refresh=1      (section 7.7)
GET  /api/books/:id/capitalized-terms
POST /api/books/:id/capitalized-terms/scan
     -> {scanned, words, acronyms, twoWord, threeWord}
GET  /api/books/:id/variants  -> [{id, slug, converter, current}]
POST /api/books/:id/reflow    -> {success, alreadyExists, book, toc}
GET  /library/<bookId>/<path>  -> any file of the book
```

Notes:

- `GET /api/books/:id` also records that the book was opened. Polling must use `processing-status`, which records nothing.
- Chapter replies rewrite image addresses to absolute ones. Each is looked up beside the chapter's source file first, then in the usual EPUB content folders.
- If a book has a flat contents list but many more chapters than entries, the API builds a two-level contents from chapter headings. It needs at least two headings that look like chapters.
- `reflow` answers when the conversion is finished, which can take minutes. It is for PDFs only. The new book shares a `variantGroup` with the old one and takes its title, author, owner and, if needed, cover.

### 16.6 Book details

```
GET  /api/books/:id/info
     -> {id, title, titleBefore, tagline, author, description, publishDate, publisher, isbn,
         type, converter, fixedLayout, originalFilename, sourcePath, fileSize, fileModified,
         fileCreated, folderSize, dateAdded, lastOpened, pageCount, chapterCount, totalWords,
         totalSentences, hasAudio, ownerId, canEdit, coverUrl, tags, rating, note,
         reviewedAt, ratings}
PUT  /api/books/:id/info      any of: title ≤300, author ≤300, tagline ≤200,
                              description ≤5000, publisher ≤200, publishDate ≤40
PUT  /api/books/:id/review    {rating: 0–5, note ≤4000}
GET  /api/books/:id/ratings?refresh=1  -> ratings (section 10.7); 502 on failure
POST /api/books/:id/cover              multipart "cover" ≤12 MB -> {success, coverUrl}
POST /api/books/:id/cover/from-url     {url} (https)            -> {success, coverUrl}
PUT  /api/books/:id/discover           {authorWebsite?, authorEmail?, publisherEmail?} ≤500 each
POST /api/books/:id/discover/ai-enrich -> suggestions (section 12.8)
```

### 16.7 Per-user state (`/api/me`)

```
GET|PUT  /preferences                    PUT merges the top level
GET|PUT  /position/:bookId               {chapterIndex, sentenceIndex, percent}
GET|PUT  /lastclick/:bookId
GET      /chapters?limit=12              (1–50)
         -> {books: [{id, slug, title, author, type, coverUrl, lastOpened, bookPercent,
                      currentOrdinal, chapterCount,
                      chapters: [{ordinal, title, chapterIndex, sentenceIndex, page,
                                  sentenceCount, percent, state: ahead|current|done}]}]}
GET      /toread   -> {items}
POST     /toread   {bookId, href, title, chapterIndex}
DELETE   /toread/:id
GET      /bookmarks -> [{book: {id, slug, title, author, type, coverUrl, readable},
                         bookmarks, notes, remember, updatedAt}]
GET|PUT  /bookmarks/:bookId              {bookmarks, notes, remember?, trash?}; GET may be null
GET|PUT  /noread/:bookId                 {marks, rules: [{…, scope: book|all}], updatedAt}
POST     /note-images                    {data: <data address>} | {url, fallback}
                                         -> {success, image, bytes}
GET      /note-images/:file
DELETE   /note-images/:file?purge=1
POST     /note-images/:file/restore
GET|PUT  /notes-board/:bookId            GET may be null
GET      /arrange                        -> {layouts: [{name, updatedAt, groups, books}]}
GET|PUT|DELETE /arrange/:name
POST     /arrange/:name/rename           {name}; 409 if it exists
GET|PUT  /wishes                         {wishes}
GET      /photoread/:bookId              -> {sessions}
POST     /photoread/:bookId
PUT|DELETE /photoread/:bookId/:sessionId
POST     /listen/:bookId                 {seconds, hour: "YYYY-MM-DDTHH"}
                                         -> {success, added, totalSeconds}
GET      /listen/:bookId                 -> {totalSeconds, byHour: [{hour, seconds}],
                                             opens: {opens, lastOpened}}
GET      /listen/:bookId/recent?since=   -> {since, totalSeconds, bookSeconds}
GET      /activity/top?since=<ISO>&sinceHour=
         -> {since, sinceHour, books: [{bookId, opens, lastOpened, seconds, listenHours}]}
```

`hour` is the client's local clock hour.

### 16.8 Collections

```
GET  /api/collections            -> the user's collections
POST /api/collections            {name, description?, priority?, dueDate?, hidden?, visibility?}
GET  /api/collections/shared     -> collections shared with the user: {owner, books, hiddenCount, …}
GET|PUT|DELETE /api/collections/:id
POST /api/collections/:id/items         {bookIds?, paths?}
POST /api/collections/:id/items/remove  {bookIds?, paths?}
PUT  /api/collections/:id/items/note    {bookId, note}
POST /api/collections/:id/tasks         {title, dueDate?}
PUT|DELETE /api/collections/:id/tasks/:taskId
```

### 16.9 Sharing, public pages and peers

```
PUT  /api/books/:id/share        {level: connections|public|null}
POST /api/library/share/bulk     {bookIds, level} -> {changed, skipped}
GET  /api/sharing                -> {me, page: {enabled, blurb, url, publicBooks},
                                     invite: {code, url},
                                     connections: [{id, username, since, sharesWithMe, seesFromMe}],
                                     incoming, outgoing, books, collections}
PUT  /api/sharing/page           {enabled, blurb}
POST /api/sharing/requests       {username}
POST /api/sharing/requests/:userId/accept | /decline
DELETE /api/sharing/requests/:userId
DELETE /api/sharing/connections/:userId
POST /api/sharing/invite/rotate
GET  /connect/:code              -> connects, then redirects to /sharing?connected=

GET  /api/public/:username       [open]
     -> {user: {id, username}, blurb,
         books: [{id, slug, title, author, type, totalWords, dateAdded, tags, coverUrl,
                  originalFilename, originalSize, downloadUrl, syncZipUrl, readerUrl}],
         collections}
GET  /api/public/:username/cover/:id | /download/:id | /sync-zip/:id?audio=1   [open]

GET  /api/peer/library           [X-Peer-Key]
     -> {books: [{id, title, originalFilename, dateAdded, size}]}
GET  /api/peer/cover/:id         [X-Peer-Key]
GET  /api/peer/original/:id      [X-Peer-Key]
GET  /api/peer/key               -> {key}   (needs a login; a rebuild must make it admin only)
```

### 16.10 AI, voices, audio and export

```
GET    /api/ai/status                           -> {up, url, dir, canStart}
POST   /api/ai/start                            501 when there is no starter script
GET    /api/books/:id/summaries                 -> {summaries: {<index>: entry}}
POST   /api/books/:id/summaries/:index?force=1  {style: brief|full, force?}   event stream
DELETE /api/books/:id/summaries/:index
GET    /api/books/:id/reports                   -> all cached reports
GET    /api/books/:id/reports/:index/:kind/units?groupSize=
       -> {kind, mode, note, groupSize, chars, units, batches, preview}
POST   /api/books/:id/reports/:index/:kind      {force?, groupSize?}          event stream
DELETE /api/books/:id/reports/:index/:kind
POST   /api/books/:id/ask                       {question, chapterIndex, excerpt, history}  event stream
GET    /api/books/:id/learn                     -> {chapters}
POST   /api/books/:id/learn/:index              {blocks: [{i, label, snippet}], force?}
                                                -> {result, cached}

GET    /api/books/:id/characters?refresh=1
       -> {multivoiceEnabled, characters: [{name, quoteCount, chapterCount, gender,
                                            ageBand, avatar, voiceId}]}
GET|PUT /api/books/:id/multivoice               {enabled?, voiceAssignments?}
GET|PUT /api/books/:id/voice-overrides          {overrides}
GET    /api/books/:id/character-avatars         -> {avatars: {<name>: url}}
GET    /api/books/:id/characters/generated-avatar?name=&style=   -> SVG
POST   /api/books/:id/characters/avatar         multipart "name", "avatar"
POST   /api/books/:id/characters/avatar/from-url  {name, url}
POST   /api/books/:id/characters/avatar/generate  {name, gender, ageBand, style}
DELETE /api/books/:id/characters/avatar?name=

GET    /api/audio-voices                        -> {voices: [{id, label}]}   Piper voices
POST   /api/books/:id/generate-audio            {voiceId, mode, quoteVoiceId, onlyMissing}
       -> {message, bookId, mode}
GET    /api/books/:id/audio-status
       -> {status: not_started|generating|completed, mode, totalChapters, completedChapters,
           currentChapter, startedAt, completedAt, errors: [{chapter, error}], audioChapters}

GET    /api/books/:id/export/preview  -> {chapters, withAudio, audioBytes,
                                          coverage: {single, quote, multivoice}}
POST   /api/books/:id/export/zip        {password?, includeAudio?, multivoice?} -> ZIP
                                        headers X-Export-Chapters, X-Export-Audio
POST   /api/books/:id/export/github     {token, repo, privateRepo, …zip options}
POST   /api/books/:id/export/vps        {host, user, remotePath, port, baseUrl, …}
POST   /api/books/:id/export/vercel     {token, project, teamId, …}
POST   /api/books/:id/export/cloudflare {token, project, accountId, …}

GET    /api/books/:id/sync-manifest     -> {id, record, files: [{path, size}], totalBytes}
GET    /api/books/:id/sync-file?path=
GET    /api/books/:id/sync-zip?audio=1
```

### 16.11 Maintenance, services and helpers

```
GET  /api/pdf-pages/books        -> {books: [{id, title, pageCount, rasterPages, wholeBook}]}
GET  /api/pdf-pages/:id
     -> {id, title, wholeBook, dpi: 300,
         pages: [{page, bg, mode: raster|vector, imageArea, ink, threshold,
                  verdict: no-figure|unmeasured|figure-dropped|figure-drawn,
                  hasOriginal, canRestore}]}
GET  /api/pdf-pages/:id/thumb/:page?layer=bg|true   -> 320 px JPEG
POST /api/pdf-pages/:id/:page    {mode: raster|vector} -> {success, page, mode, updated}

GET  /api/fix/code-sentences          [local] -> {scanned, affected, running}
POST /api/fix/code-sentences          [local] -> {fixed, skipped, failed}; 409 if already running
POST /api/fix/code-sentences/:bookId  [local]
POST /api/books/:bookId/reimport      [local] {position?}
     -> {success, before, after, chaptersChanged,
         notes: {matched, unmatched, users}, position, tocNested}

GET|PUT /api/books/:id/companion      [local] {script, autorun}
POST /api/books/:id/companion/run     [local]
GET  /api/remote-control/status       [local] -> {up, port, health?, installed, dir}
POST /api/remote-control/restart      [local] -> state; 404 no launcher; 502 {error, detail}
GET  /api/tts-server/compute          [local] -> {mode, running: {gpu, cpu}}
POST /api/tts-server/compute          [local] {mode: gpu|cpu}
POST /api/tts-server/restart          [local] {service: tts|kokoro}
POST /api/tts-server/start            [local]
POST /api/admin/shutdown              [local]

GET  /api/mobile/version              [open] -> {version, notes, latest, pendingDeploy, releases}
GET  /mobile/bookr-latest.apk         [open]
GET  /mobile/apk/:file                [open]

GET  /api/websearch?q=    -> {query, results: [{title, url, snippet}]}
GET  /api/imagesearch?q=  -> {query, images: [{image, thumbnail, title, source, width, height}], count}
GET  /api/imageproxy?url= -> an image; https only, ≤8 MB
GET  /api/test            -> conversion check data for the /test page
```

`layer=bg` shows the stored background, and `layer=true` shows the page as the PDF draws it. The owner compares them to decide whether a page needs to be an image. Changing a page refreshes the record's page lists, the copy of the first chapter and the cached thumbnails.

Despite its name, `reimport` does not convert the file again. It runs section 7.8 on the stored chapters.

A developer tool for the sentence processor has three more routes: `GET /api/test/sentence-processing/files`, `POST …/process` with `{file, markAttributions}`, and `POST …/save`.

### 16.12 Store

```
GET  /api/store/config                     -> store config + {storeMode, isAdmin, user}
GET  /api/store/catalog                    -> {items: [{id, title, author, cover, type, rentable,
                                               purchasable, isFree, priceCents, entitlement}], config}
GET  /api/store/status?book_id=            -> {inStore, entitlement: {kind, status, daysLeft}|null}
POST /api/store/checkout                   {items: [{book_id, kind: rent|buy}]}
                                           -> {ok, acquired, errors: [{book_id, error}]}
GET  /api/store/shelf                      -> {items, config, activeRentals}
POST /api/store/return                     {book_id} -> {ok}
POST /api/store/report                     {book_id, message ≤4000, book_title?, chapter_index?,
                                            chapter_title?, excerpt?} -> {ok, id}
GET  /api/store/admin/reports?status=      [admin] -> {items, newCount}
POST|DELETE /api/store/admin/reports/:id   [admin] {status}
GET  /api/store/admin/books                [admin] -> {items, config}
POST /api/store/admin/catalog              [admin] {book_id, listed, rentable, purchasable,
                                                    isFree, priceCents}
POST /api/store/admin/config               [admin] any branding or loan field
POST /api/store/admin/logo                 [admin] multipart "logo" ≤5 MB
```

---

## 17. Jobs and live updates

### 17.1 Which work uses which method

| Work | Where it runs | How the client follows it |
|---|---|---|
| Import | A child process | Poll `GET /api/jobs/:id`, about once a second. |
| Slow tail of a PDF | The same child | Poll `processing-status`. When it clears, offer to reload. |
| Offline narration | The server process | Poll `audio-status`. |
| Summaries, reports, questions | The Claude service | Server-sent events on the POST. |
| Learn, ratings, author lookup | The request itself | Wait for the reply. |
| Index builds | The server process | Poll `GET /api/fs/indexes`. |

There is no general event channel. Import jobs and audio status are lost on a restart.

### 17.2 AI event streams

Each event has a name and one line of JSON.

| Event | Data | Sent by |
|---|---|---|
| `status` | `{phase: "starting", chars, truncated?, title}`. Reports add `{kind, mode, note, units, batches}`. | all |
| `status` | `{phase: "queued", position}` | all |
| `status` | `{phase: "batch", batch, batches, units, done, total}` | reports |
| `status` | `{phase: "retry", batch}` or `{phase: "empty-batch", batch}` | reports |
| `delta` | `{text}`: the next piece of the answer | summaries, ask |
| `items` | `{batch, items, done, total}` | reports |
| `done` | `{summary, cached}`, `{report, cached}` or `{text, chapterTitle}` | all |
| `error` | `{error, code?}`. Reports add `partial`. | all |

A cached result sends only `done`. The stream ends after `done` or `error`. Because these are POST requests, a browser must read the response body itself. The built-in event-source client cannot send a POST.

---

## 18. Non-functional requirements

### 18.1 Security

The service listens on all interfaces, so that phones can reach it. Everything on the network is therefore a possible caller.

- Use the socket address for "local" checks, never a request header (section 8.7).
- Start external programs with a list of arguments, never through a shell. File names come from users.
- Every path from a request must be resolved and checked against its allowed root.
- Chapter HTML comes from strangers. Remove scripts, event handlers and embedded frames at import. Serve book files with a policy that blocks scripts, or from another origin.
- Serve uploaded SVG files so that they cannot run scripts.
- Any route that fetches an address given by the user must refuse private and loopback targets, including after a redirect, and must stop reading at the size limit.
- Check ownership on list routes too: recent books, status, jobs, trash and static files. Never serve the library index as a file.
- Limit login attempts. Set the secure flag on cookies when the site uses HTTPS.
- Refuse cross-site writes. The same-site cookie helps, but the automatic Local user has no cookie at all, so also check the `Origin` header.
- Behind a reverse proxy, the automatic Local user must be off. That is the default as long as the proxy adds its usual headers.

### 18.2 Limits

| Item | Limit |
|---|---|
| JSON body | 50 MB |
| Book upload | 100 MB |
| Cover, avatar, note image, logo | 12 MB, 5 MB, 5 MB, 5 MB |
| Proxied image | 8 MB |
| Import time, worker memory | 30 min, 2048 MB |
| Peer, Dropbox file for a cover | 300 MB |
| Import jobs kept | 50 |
| Index walk, "all files" reply, search reply | 100,000 folders, 25,000 files, 200 + 200 |
| Bookmarks, notes, reminders, trash | 5000 each |

### 18.3 Robustness

- Heavy work must not run on the server's event loop. Imports already do not. Audio joining, export and search over the whole library should not either.
- Write JSON state to a temporary file, then rename it. If a file exists but cannot be parsed, **stop and report it**. Never continue with an empty store, because the next save would destroy the data.
- Only the server process writes the library index. Scripts must re-read it just before they write, or run while the server is stopped.
- Optional programs and services may be missing. Say which one in the error.
- On SIGTERM or SIGINT: stop running imports, then exit.
- A failed cosmetic step (figures, page images, thumbnails, structure) is logged and never fails an import.

### 18.4 Performance

- Books of 1000 pages and libraries of several hundred books are normal.
- Never parse the main pdf2htmlEX output as a tree.
- Extract PDF text once per book, not once per page.
- Open a large PDF at the partial result, without waiting for page images.
- The library list must not read every book's folder on every call. Cache what it learns.

### 18.5 Configuration

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | 4005 | The server's port. |
| `UI_DIST` | `<app-root>/web/dist` | The UI build. |
| `TTS_URL` | `http://127.0.0.1:4006` | Target of the `/tts` proxy. |
| `TTS_SERVER_URL` | `http://localhost:4006` | TTS service for offline narration. A rebuild should use one variable for both. |
| `LIBRARY_PATH` | `<app-root>/server/library` | Library for the narration tool only. A rebuild should use it everywhere. |
| `PIPER_PATH`, `FFMPEG_PATH` | `piper`, `ffmpeg` | Programs. |
| `PIPER_VOICES_DIR` | the user's Piper voices folder | Piper models. |
| `IMPORT_CONCURRENCY` | 1 | Imports at once. |
| `IMPORT_TIMEOUT_MS` | 1800000 | Time limit per import. |
| `IMPORT_MAX_HEAP_MB` | 2048 | Memory per import worker. |
| `CLAUDE_SOCKET_URL`, or `CLAUDE_SOCKET_HOST` and `CLAUDE_SOCKET_PORT` | `ws://127.0.0.1:8787` | The Claude socket service. |
| `CLAUDE_SOCKET_DIR` | none | Where its starter script is. |
| `CLAUDE_SOCKET_TIMEOUT_MS` | 360000 | Time limit per AI job. |
| Anthropic API credentials | none | Author lookup only. |
| `CHROMERIP_URL`, `CHROMERIP_BROWSER` | a local service | Optional browser automation for ratings. |
| `REMOTE_DIR` | none | The phone relay's project folder. |
| `BKR_TRUST_LOCAL` | off | `1` treats proxied loopback requests as Local. Dangerous behind a public proxy. |
| `BKR_LAN_LOCAL` | on | `0` turns off "Continue as Local". |
| `BKR_LOCAL_PIN` | none | The first LAN PIN. |
| `BACKUP_DIR` | none | Backup target. |

### 18.6 Maintenance scripts

Each must have a dry run, work on one book or all, and be safe to repeat.

| Script | Purpose |
|---|---|
| Build structure | Detect structure for books imported before that step existed. |
| Clean titles | Parse titles and authors again from file names. Keeps the old title. |
| Extract PDF figures | Add figures to older PDF books. |
| Rebuild PDF backgrounds | Undo old whole-page images and repair only pages that need it. |
| Rebuild PDF chapters | Redo furniture and sentences from the stored pages. |
| Nest PDF contents | Fold a flat outline into chapters. |
| Reprocess sentences | Section 7.8 without the notes step. |
| Re-import a book | Convert again in place. Copies the old chapters aside first. |
| Re-anchor user data | Save sentence texts before a re-import, then move positions and notes after it. |
| Scan for lost blocks | Compare stored EPUB chapters with their source for missing images and text. |
| Scan for missed code | Find code that would be read aloud as prose. |
| Generate cover thumbnails, fetch Dropbox covers | Fill the caches. |

### 18.7 Launcher convention

The app root has two files:

- **`startup-ui.sh`**, an idempotent launcher:
  - no argument: start what is not running, then open the browser;
  - `--status`: exit 0 if up, 1 if down;
  - `--stop`, `--port`;
  - `-f`: force a restart;
  - `NO_OPEN=1`: do not open a browser.
- **`startup-ui.notes.md`**: the first `PORT: 4005` line is read by other tools. The rest covers addresses, logs, companions and problems.

Order of start: the TTS service, the phone relay if present, the UI build if any source file is newer than it, then this server. A failed build keeps the old one. A missing TTS service or relay must not stop the reader.

Servers run detached and log to files in the app root (`startup-ui.log` and `tts.log`). Before signalling a process, the launcher checks that its working directory is inside the project. It never stops processes by name or by port alone.

A new server asks an old one to stop through `POST /api/admin/shutdown` and waits up to 4 seconds for the port. If the port is still taken, a rebuild must exit with a clear message.

### 18.8 Containers

A container image with Node and a compiler toolchain (for SQLite) is enough for the API. It does not include pdf2htmlEX, poppler, Ghostscript, ImageMagick, Calibre, Piper or ffmpeg. Without them, only EPUB, HTML, Markdown, text and RTF imports work. The library, data, store data and cache must be mounted as volumes. Behind a reverse proxy, check that the Local user is not reachable.

### 18.9 Tests

Keep automatic checks for: sentence splitting on a set of hard cases, page furniture, speaker tagging against marked samples, file name clean-up, structure detection, and peer search. Fixtures must not contain copyrighted book text.

---

## 19. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton and storage.** The server, launcher and notes file; the library index with safe writes; the book folder; serving the UI and its catch-all; the JSON error handler.
Exit: a hand-made book folder is listed and its files load.

**M2. EPUB and text formats.** The sentence processor; the EPUB, HTML, Markdown, text and RTF converters; contents and chapter routes; covers and thumbnails.
Exit: an EPUB opens with numbered sentences, and the UI can read it through the `/tts` proxy.

**M3. The import queue.** Worker processes, limits, cancelling, duplicate detection, job routes.
Exit: a converter that hangs or runs out of memory leaves the server working and no files behind.

**M4. Accounts and reading state.** Users, sessions, the Local user, private books, positions, bookmarks, notes, tags, preferences.
Exit: two users read the same book with separate notes, and neither can open the other's private book.

**M5. PDF.** Both converters, furniture, fast open, page-image repair, figures, structure detection, reflow.
Exit: a 400-page PDF opens before its page images are finished, and no running heads are read aloud.

**M6. File browser.** Browsing, indexes, search, covers, imports by path; then Dropbox.
Exit: a file found by search is imported once, however often it is clicked.

**M7. Organising.** Shelves, collections, arrangements, wishes, note boards, do-not-read marks, trash, activity.

**M8. AI.** The socket client, event streams, summaries, reports, ask, learn.
Exit: a report's items jump to the right sentences, and a stopped report keeps its finished batches.

**M9. Narration and characters.** Speaker tagging, characters, avatars, voices, offline audio in three modes.
Exit: a chapter plays in multi-voice with correct highlighting.

**M10. Sharing and devices.** Connections, public pages, demo, peers, book sync, Android releases.

**M11. Export and publishing.** ZIP, password protection, the four publishing targets.

**M12. Extras.** Store, ratings, author lookup, companion scripts, relay and TTS controls, maintenance pages and scripts, backups.

---

## 20. Known oddities not to copy

### 20.1 Security

Follow section 18.1 in full. The first version did not meet all of it, so do not copy its request checks, file access or address fetching.

### 20.2 Data safety

- The library index, users, sessions and user files are written directly, without a rename. An index that cannot be parsed is treated as empty. Together, a crash during a write can lead to the loss of the whole index.
- Starting the server kills whatever holds its port after a short wait, without checking what it is.
- Cancelling a job that is still queued leaves its folder behind.
- Book lookup also finds trashed books, whose folders have moved, so their routes fail in different ways instead of answering 404.
- `GET /api/library` and `GET /api/books/:id` change stored data.
- Collections store numeric user ids as text with a decimal part, such as "4.0". Use one id type everywhere.

### 20.3 Behaviour

- Multi-voice narration reads the old shared assignments file, while the API saves assignments per user. Voices a user picks therefore do not reach the rendered audio.
- After a run with `onlyMissing`, `audioChapters` lists only the chapters of that run, not all chapters with audio.
- Audio status reports `completed` even when every chapter failed.
- Offline audio ignores the reader's text clean-up settings, because the choice to skip code is made only in the browser.
- Plain text and RTF books get sentence markup in another form and no sentences file, so narration, speakers and reports do not work for them.
- Several features loop over chapters by position, while EPUB chapter numbers can have gaps. The last chapters of such a book can be missed by term lists, characters, narration and export.
- The bottom shelf, voice overrides and multi-voice settings are refused for a private book shared with the reader, although they are stored per user.
- Book sync leaves out normal audio by default but not multi-voice audio.
- The routes that start and restart the TTS service still look for its folder under an old name, so they fail. They also assume port 4006, whatever `TTS_URL` says.
- Converted PDF chapters contain absolute addresses with the book id.
- The text search for a PDF's contents has a filter written for one specific book.
- Importing from the command line uses separate, older code with fewer features. Use one pipeline.
- The launcher's notes say the port is fixed, but the server reads `PORT`.
