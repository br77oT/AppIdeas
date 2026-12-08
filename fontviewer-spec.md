# Font Viewer: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

Font Viewer is a local, single-user web app for browsing a personal collection of downloaded fonts. You drop font **archives** (zip files from font sites or Google Fonts bundles) into one or more collection folders. The server unpacks them, reads each font file's name table, and the browser shows every face as one long numbered list, each row rendering your own sample text in that font.

Around the list the app offers:
- a sample-text field with four preset texts;
- typographic controls (size, letter spacing, case, synthetic bold and italic);
- an **Effects** panel (colour, opacity, line height, word spacing, small caps, decoration, outline, eight shadow kinds);
- a **Fancy** panel (gradient and pattern fills, hollow letters, shimmer animation, skew, rotate, tilt, backdrops, blend modes, variable-font axes);
- a detail view per font (large specimen, size ramp, character set, metadata, download, link to the source page);
- one-click copies of the font's file path, a ready-made "embed this font" prompt for a coding assistant, and the CSS (`@font-face` plus the current styling).

All styling applies to every row at once, so you compare the whole collection under the same treatment.

### 1.2 Users

- **The owner**: a developer or designer choosing a display font for a project. They download fonts in batches, often without unpacking them, and want to see them all quickly, try a heading treatment on all of them, and hand the chosen one to a coding assistant or paste its CSS.

There are no accounts, no auth and no multi-user features. Everything runs on localhost.

### 1.3 Goals

1. Zero manual unpacking: put archives in a folder, open the app, see every face.
2. Compare the whole collection at a glance under the same sample text and treatment.
3. Make it trivial to take a chosen font elsewhere: its real on-disk path, a prompt, or CSS that reproduces what is on screen.
4. Stay fast with a large collection: fonts load only when their row comes near the viewport.
5. Remember the user's sample text, size, effects and scroll position between visits.

### 1.4 Non-goals

- Installing fonts into the operating system.
- Editing fonts, subsetting or format conversion.
- Fetching fonts from the internet. The app only reads what is already on disk.
- Tagging, favourites, collections or any stored per-font data.
- Glyph-level inspection (a full glyph grid, OpenType feature toggles, kerning view).

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Collection folder** | A folder in the app root holding font archives. The defaults are `fonts/` and `fonts2/`. More can be configured. Only files directly inside it are considered. |
| **Archive** | A zip file in a collection folder. It is recognised by its first four bytes (the zip signature), not by its extension, so a renamed or partial download can still count. |
| **Font-site archive** | A single-family download from a free-font site, named with a hyphenated slug (for example `letter-sketch-font.zip`). It holds one or more font files at its root plus an `info.txt` with `license:` and `link:` lines. |
| **Google bundle** | A Google Fonts download. It holds one folder per family (named like `Press_Start_2P`), each with its own `OFL.txt` or similar licence file. A single-family Google download has the family name as the archive name instead. |
| **Extraction cache** | `.cache/extracted/<collection>/<archive name without extension>/`, a mirror of each archive's contents, kept between runs. A stamp file inside marks when it was extracted. |
| **Face (font)** | One font file found in an archive: `.ttf`, `.otf`, `.woff`, `.woff2` or `.ttc`. Each is one row in the list. |
| **Font id** | The first 12 hex characters of the SHA-1 of the font file's bytes. Identical files in different archives collapse into one face that lists every archive it came from. |
| **Family / subfamily** | From the font's name table (for example "Gc Nordix Demo" / "Bold"). When the name table is unreadable, a "pretty" name is derived from the file name. |
| **Sample text** | The text every row renders. Free text, or one of four presets. |
| **Style settings (fx)** | The full set of basic, Effects and Fancy settings (section 7). One set applies to every row and to the detail view. |
| **Backdrop** | An optional coloured box drawn behind the sample text. It is display-only and not part of the copied CSS. |
| **Embed prompt** | A one-line request for a coding assistant naming the font's family and real file path. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node with Express, plain JavaScript ES modules. One process on one port. It serves the API and the built client.
- **Font parsing:** fontkit, to read the name table, glyph count, units per em and variation axes. For a `.ttc` collection, the first font in it is used.
- **Unzipping:** the system `unzip` binary, called as a child process. It must be on PATH.
- **Client:** React 18, built by Vite into `dist/`. No router, no state library, no CSS framework. One stylesheet.
- **Fonts in the browser:** the CSS Font Loading API (`FontFace`), registering each face under a private family name.
- **Persistence:** none on the server (the index is rebuilt in memory at startup). The client keeps preferences in localStorage.

Runtime shape:
- In normal use there is **no dev server**. The launcher builds the client when needed, then starts the Express server, which serves `dist/` and the API on one port.
- For client iteration, Vite can run on its own port and proxy `/api` to the Express port. This is optional.

Module layout (suggested):
- `server/`: the HTTP entry point; the font indexer (archive discovery, extraction, licence detection, metadata, de-duplication).
- `client/src/`: the app shell and list; the detail view; the style-settings model (defaults, option lists, the text-style builder, the backdrop builder, the CSS exporter); the font loader (lazy, cached); small controls (toggle, slider, colour picker, select); line icons; clipboard helper; persisted state helper.
- `client/public/`: favicon (SVG) and touch icon.

---

## 4. Information architecture

### 4.1 Overall layout

A single full-height page in a vertical flex column:
1. **Top bar**, sticky at the top, white, with a bottom border. It grows downward when the Effects or Fancy panels are open.
2. **Font list**, the only scrolling area, filling the rest of the height.
3. **Detail overlay**, a modal over everything when a font is open.

There is no sidebar, no footer and no other page.

### 4.2 URL and navigation model

- `/` shows the list.
- `/#/font/<id>` opens that font's detail view. Must: on first load, after the font list arrives, a hash of this form opens the matching font (an unknown id opens nothing).
- While the app runs, the hash mirrors the open font: opening a font sets `#/font/<id>`, closing it clears the hash. It uses history replace, not push, so Back does not step through fonts.
- The hash is only written after the list has loaded, so it cannot erase a deep link before it is read.

### 4.3 Top bar

The bar is a grid with four areas on the first line and full-width areas below.

**Line 1, left to right:**
- **Title** "Font Viewer" (15px, semibold), followed by a muted count "<shown> of <total>" in tabular figures.
- **Sample text input**, taking the remaining width (minimum about 200px). Placeholder "Type sample text". No spell-check. It has only a bottom border, which turns accent on focus.
- **Preset buttons**: four borderless icon buttons. The one whose text equals the current sample is highlighted (accent icon on a pale accent fill). Each tooltip shows the preset name and its full text.

  | Preset | Icon | Text |
  |---|---|---|
  | Pangram | a "T" type glyph | The quick brown fox jumps over the lazy dog |
  | Alphabet | "A" plus a small "a" | the full upper-case alphabet, a space, the full lower-case alphabet |
  | Numerals | hash sign | 0123456789 followed by common symbols: $ £ € % & @ # ! ? ( ) [ ] { } / \ * + = < > |
  | Sentence | pilcrow | Handgloves & Sphinx of black quartz, judge my vow. |

- **Settings** gear button (always accent coloured). It opens a small flyout below it, right-aligned, titled "SETTINGS" (small uppercase muted heading). It holds one toggle: **Show license** (off by default). The flyout closes on an outside mouse-down or Escape.

**Line 2: controls row** (wraps as needed), left to right:
- **Size** slider, 12–140 px, default 44, wider than the others; value shown as "44px".
- **Spacing** (letter spacing) slider, −0.10 to 0.50 em in 0.01 steps, default 0; value "0.00em".
- **Case** select: As typed / Upper / Lower / Title.
- **Bold** and **Italic** toggles. Their labels are drawn in bold and italic respectively.
- **Sort** select: Name / File size / Glyph count.
- **Filter** input, placeholder "Filter by name", about 150px, bottom border only, pushed to the right.
- **Reset** button with a circular-arrow icon. It resets size, spacing, case, bold, italic and every Effects and Fancy setting to defaults. Disabled (40% opacity) when nothing differs from the defaults. It does not touch the sample text, sort, filter or Show license.
- **Effects** disclosure button with a chevron that rotates 180° when open. A small accent dot appears in the button when any Effects setting differs from its default.
- **Fancy** disclosure button, the same, for Fancy settings.

**Line 3: Effects panel** (when open), separated by a top border. **Line 4: Fancy panel** (when open). Their contents are in section 7.

Every slider in the app resets to its default on double-click and says so in its tooltip.

**Narrow screens** (under about 860px): line 1 becomes title and gear; the sample input, presets and controls each take a full line below; the filter loses its push to the right; list rows lose the sample indent.

---

## 5. Font collection and indexing (server)

### 5.1 Where fonts come from

- Collection folders default to `fonts` and `fonts2`, relative to the app root. `FONTS_DIRS` overrides the list (comma- or colon-separated). `FONTS_DIR` is accepted as a single-folder alias. Folders that do not exist are dropped silently.
- In each folder, every regular file whose first four bytes are the zip signature is an archive. Others are ignored. Archives are processed in sorted name order.
- The original collection: about 37 font-site archives in `fonts/` (handwriting, sketch, chalk and display faces, mostly `.ttf` with a few `.otf`; some ship several weights or a "Solid" and "Sketch" pair; two are duplicate downloads named "… (1).zip"; one is an unfinished browser download), and 4 multi-family Google bundles in `fonts2/` (named after the families they contain, such as "Mochiy_Pop_One,Oooh_Baby.zip"). Together they index to about 84 unique faces.

### 5.2 Extraction

For each archive:
1. The cache directory is `.cache/extracted/<collection folder name>/<archive name without extension>/`. Namespacing by collection folder means the same archive name in two folders cannot collide.
2. If the stamp file `.extracted` in that directory is at least as new as the archive, skip extraction.
3. Otherwise delete the directory, recreate it, and unzip into it **keeping the archive's folder layout** (Google bundles pair each family folder with its own licence file; flattening would lose that). Exclude any top-level `misc/` folder.
4. Reset permissions on everything extracted (directories 755, files 644), because some archives store mode 0000 and would extract unreadable.
5. Write the stamp file.

If unzip fails (for example a truncated download that starts like a zip), log "skipping <archive>: <reason>" and carry on. One bad archive must never stop indexing.

### 5.3 Per-archive metadata

- **info.txt** at the archive root (font-site downloads): parse `key: value` lines, case-insensitive keys, tolerating a byte-order mark and Windows line endings. `license` and `link` are used.
- **Licence files** anywhere in the archive: `OFL.txt`, `LICENSE.txt`, `LICENCE.txt`, `LICENSE`, `UFL.txt` (case-insensitive). Each gives a licence name for its directory, read from the first 4,000 characters:
  - "SIL Open Font License" in the text, or a file name starting with "ofl": "SIL Open Font License <version>", the version taken from a "Version x.y" phrase, else 1.1;
  - "Apache License … Version x.y": "Apache License x.y";
  - "UBUNTU FONT LICENCE": "Ubuntu Font Licence";
  - otherwise the first non-empty line, cut to 80 characters.

  The first licence file found per directory wins.

### 5.4 Per-face record

Every file with a font extension (case-insensitive) becomes a face, unless its content hash was already seen. In that case the archive name is added to the existing face's `archives` list (once) and nothing else changes.

Metadata comes from parsing the bytes. If parsing fails the face is still listed, with derived names and empty metadata.

- **Licence:** the nearest licence file at or above the font's own directory, without leaving the archive; else `license` from info.txt; else none.
- **Link (source page):** `link` from info.txt; else, if the font's own directory contains a licence file **and** the directory name (or, for a font at the archive root, the archive name) looks like a Google family folder (capitalised words joined by underscores, no hyphens), the Google Fonts specimen URL for that name with underscores turned into plus signs; else none.
- **Pretty name** (fallback when the name table lacks a name): from the file base name, drop a trailing "-xxxx" random slug of 4–6 letters or digits that font sites append; put spaces around "PersonalUse" as "Personal Use"; split camelCase; turn underscores and hyphens into spaces; collapse spaces.

The finished index is sorted by family, then full name, using locale comparison.

### 5.5 When indexing runs

- At startup. The server must **not start listening until the first index is built** (or has failed), so a health check on the font list means "indexed". A failed first index is logged and the server still starts with an empty list.
- On `POST /api/refresh`, which rebuilds and swaps the index in place without a restart. There is no UI for it.
- Log "indexed <n> fonts from <folders>" after each build.
- A cold cache (about 40 archives) takes a few seconds; a warm one is fast because only archives newer than their stamp are re-extracted. Deleting `.cache` forces a full re-extract.

---

## 6. The font list

### 6.1 Loading and empty states

- On load the client fetches the font list once.
- While the list is empty: "Indexing fonts…" (muted, generously padded).
- On a fetch failure: "Could not load fonts: <message>".

### 6.2 Filtering and sorting

- The filter matches, case-insensitively, as a substring of the family, the full name, or any archive name. It is trimmed. Empty shows everything.
- Sort:
  - **Name**: by family (locale comparison); faces of one family keep the server's order.
  - **File size**: largest first.
  - **Glyph count**: most first; unknown counts sort as 0.
- The title count shows "<shown> of <total>".
- Rows are numbered 1..n **in display order**, so numbers change with filter and sort.

### 6.3 Row anatomy

Each row is a white block with a bottom border. Hover tints the whole row pale accent.

**Head line** (wraps on narrow widths, baseline-aligned):
- the row number, two digits minimum ("01"), muted, 12px, tabular figures, in a column about 26px wide;
- the **family name**, semibold, a button that opens the detail view; underlined on hover;
- the subfamily, muted 12px, only when present and not "Regular";
- a meta line, muted 12px: "<FORMAT> · <size>" then " · <n> glyphs" when known, then " · Variable (<axis tags joined by comma>)" when the font has variation axes. Size reads "812 B", "54 KB" (no decimals) or "1.2 MB";
- the file name, in fainter 11px type;
- right-aligned: the licence pill (only when Show license is on and a licence is known: 12px muted text, 1px border, fully rounded), then the three copy buttons (section 9).

**Sample**: below the head, the whole sample area is one button that opens the detail view. It renders the sample text (a non-breaking space if the text is empty) in the face, at the chosen size, with the full style (section 7). It is indented about 38px so it lines up under the family name. When a backdrop is on, the sample sits inside the backdrop box, and the box takes the indent instead.

### 6.4 Lazy font loading

- Must: a face's file is fetched only when its row comes within about 400px of the visible area (an intersection observer that disconnects after the first hit).
- Until the face has loaded, the sample is drawn in the fallback sans-serif at 25% opacity, fading to full over 0.15 s when it is ready.
- Each face is registered once per page with the browser under a private family name derived from its id (`fv-<id>`), so two fonts with the same family name never clash. The load promise is cached by id; the detail view reuses it.
- A face that fails to load stays at the faint fallback. No error is shown.

### 6.5 Scroll memory

- The list's scroll position is saved (debounced about 150 ms after scrolling stops).
- After reload it is restored once, before first paint, as soon as there are rows. Saving must not begin until after the restore, or the initial 0 would overwrite the saved position.

---

## 7. Style controls

All settings live in one **fx** object plus the separate size. The client fills any missing keys from the defaults when it reads a stored copy, so settings added later work with old saved data.

The rendered style includes **only what differs from the defaults**, which keeps the copied CSS short.

### 7.1 Basic (controls row)

| Setting | Control | Range / options | Default | Effect |
|---|---|---|---|---|
| size | slider | 12–140 px | 44 | font size of row samples |
| tracking | slider | −0.10–0.50 em, step 0.01 | 0 | letter spacing |
| transform | select | none / uppercase / lowercase / capitalize | none | text transform (labels: As typed, Upper, Lower, Title) |
| bold | toggle | | off | weight 700. Most faces ship one weight, so the browser synthesises it. |
| italic | toggle | | off | italic style, usually synthesised |

### 7.2 Effects panel

Laid out as three wrapping groups.

**Group 1:**
- **Color**: colour picker, default near-black (`#1a1a18`, the page ink).
- **Opacity**: 10–100% in 5% steps, default 100%.
- **Line height**: 0.80–2.50 in 0.05 steps, default 1.25.
- **Word spacing**: −0.20–1.00 em in 0.01 steps, default 0.

**Group 2:**
- **Small caps**, **Underline**, **Strikethrough** toggles. Underline and strikethrough combine.
- **Outline**: 0–4 px in 0.25 steps; shows "off" at 0. A text stroke.
- **Outline color**: shown only when outline is above 0; default the app accent (dark green).

**Group 3:**
- **Shadow** toggle (default off). When on:
  - **Type** select, from the eight kinds below.
  - **Color** (hidden for Glitch, which uses fixed colours), default black.
  - **Strength** 5–100%, default 35%: the shadow colour's alpha.
  - **X** and **Y** −20–20 px (defaults 2 and 2) and **Blur** 0–40 px (default 4), each shown only for the kinds that use it.

| Kind | Uses | Look |
|---|---|---|
| Drop | X, Y, Blur | one offset blurred shadow |
| Glow | Blur | two centred blurred layers, at blur and twice blur |
| Neon | Blur | a thin white core and four centred layers of growing blur (at least 1, 2, 4 and 8 px) |
| Long | X, Y | a solid trail of stacked unblurred copies stepping out to (X, Y), up to 40 steps, fading towards the tail |
| 3D extrude | X, Y, Blur | the same trail without fading, plus one soft shadow at half the offset under the whole block |
| Retro double | X, Y | two hard copies, at (X, Y) full strength and (2X, 2Y) at 45% |
| Glitch | X | a red-magenta copy at −X and a cyan copy at +X, at the chosen strength |
| Emboss | none | a 1px white highlight below and a 1px shadow-colour line above |

### 7.3 Fancy panel

Four wrapping groups.

**Fill:**
- **Fill** select: Solid (default) / Gradient / Pattern / Hollow.
- **Pattern** select (Pattern only): Stripes (default) / Dots / Checker / Grain.
- **From** and **To** colours (Gradient and Pattern): defaults dark green and amber.
- **Angle** 0–360° in 5° steps, default 90° (Gradient, and Pattern with Grain).
- **Scale** 2–20 px, default 6 (Pattern).
- Hollow shows a hint: "Uses the Outline width and colour from Effects (1px if off)."

What the fills draw:
- Gradient: a linear gradient From→To at the angle.
- Stripes: 45° stripes of the two colours, each Scale px wide.
- Dots: From-coloured dots on a To background, on a 2×Scale grid.
- Checker: a two-colour checkerboard with 2×Scale cells.
- Grain: an SVG fractal-noise texture over the angled gradient.
- Hollow: transparent letters with an outline (the Effects outline, or 1px in the text colour when the outline is off).

**Motion and shape:**
- **Shimmer** toggle: a bright diagonal highlight sweeps across the letters, looping. **Speed** 0.5–8 s per sweep, default 2.5 s (shown when on).
- **Skew** −30–30°, **Rotate** −45–45°, **Tilt** −60–60° (a perspective rotation around the horizontal axis). All default 0.

**Backdrop:**
- **Backdrop** select: None (default) / Color / Gradient / Stripes.
- **Backdrop color** (when not None), default dark green. Color is solid. Gradient goes 135° from the colour to a 15% tint of it. Stripes are −45° bands, 14px wide, of the colour and a 25% tint.
- The backdrop is a padded box (about 14×18px) with rounded corners behind each sample. It isolates blending, so a blend mode mixes the text with the backdrop and not with the page.
- **Blend** select: the 14 CSS blend modes, from normal (default) through multiply, screen, overlay, darken, lighten, colour-dodge, colour-burn, hard-light, soft-light, difference, exclusion, hue and luminosity.

**Variable axes:**
- **Variable axes** toggle (default off). When on, four sliders: Weight (wght) 100–900, default 400; Width (wdth) 50–200, default 100; Slant (slnt) −20–20, default 0; Optical size (opsz) 6–144, default 14. All four are sent together as font variation settings.
- A hint below reads "<n> of <total> fonts are variable", or "No variable fonts in the collection — axes have no effect yet" when none are.

### 7.4 How the pieces combine (must)

- **Clipped fills.** Any fill other than Solid, or Shimmer, paints the letters with a background clipped to the text, the text fill made transparent, and the element made inline-block. Shimmer is the top layer over the fill (over the plain text colour when the fill is Solid). Its background is twice the element's width and its position animates from 150% to −50%.
- **Shadows on clipped text.** An ordinary text shadow would show through transparent letters. So when the letters are clipped, the shadow must be drawn with chained drop-shadow filters instead. Because each filter layer shadows everything before it, trails are built from equal small steps (at most 10), and the retro second copy is a second step of the same offset.
- **Transforms** (tilt, then rotate, then skew) make the element inline-block.
- Under reduced-motion preferences, the shimmer animation must stop.

---

## 8. Detail view

Opened by clicking a row's name or sample, or by a deep link.

- A full-screen dim overlay (dark at about 45%). Clicking outside the panel or pressing Escape closes it.
- The panel is centred, up to 1000px wide, white, rounded about 10px, as tall as the viewport allows minus about 32px top and bottom. Its body scrolls.

**Header bar:** the family name (16px), then right-aligned: the three copy buttons; **Source** (only when there is a link; opens in a new tab); **Download** (downloads the file under its own file name); **Close**.

**Body sections**, each separated by a line, each with a small uppercase muted heading:
1. **Specimen** (no heading): the sample text at a fixed 84px (or "Aa Bb Cc" when the sample is empty), in the face with the full style, inside the backdrop when one is on.
2. **Size ramp**: a numbered list at 14, 18, 24, 32, 48, 72 and 112 px. Each line shows the size in a muted 34px column, then the sample (or "The quick brown fox" when empty) on one line, cut with an ellipsis.
3. **Character set**: four lines at 28px: A–Z, a–z, 0–9, and punctuation (period, comma, colon, semicolon, ! ?, curly single and double quotes, en and em dash, brackets, braces, slash, backslash, & @ # $ % * + = < >).
4. **Details**: a key/value list (keys muted in a 110px column), leaving out empty values: Family, Style, Full name, File, Format, Size, Glyphs, Units/em, Version, License, Path, Archive (all archives, comma-separated), Copyright.

The detail view loads the face on open (reusing the cached load).

---

## 9. Copy actions

Three borderless icon buttons, on every row and in the detail header. Clicking one copies text and does not open the detail view. On success the icon turns into an accent check for about 1.4 s, and the tooltip and label change to "Path copied", "Prompt copied" or "CSS copied".

| Button | Icon | Copies |
|---|---|---|
| Copy path | folder | the absolute path of the extracted font file in the cache (not the archive), so another tool can use it directly |
| Copy prompt | speech bubble | "I want to embed and use this font <family> and <path>" |
| Copy CSS | code brackets | the CSS block below, built at click time from the current size and style |

Tooltips show the action name and, for path and prompt, the exact text that will be copied; for CSS, "@font-face plus the current size and effects".

**Copied CSS** contains:
- an `@font-face` rule: the family name, a `src` URL of just the file name with a format hint (truetype, opentype, woff or woff2; none for other formats), and `font-display: swap`;
- a `.sample` rule: the family with a sans-serif fallback, the font size in px, then every non-default style property in kebab-case;
- the shimmer keyframes, only when shimmer is on.

The backdrop is not part of the copied CSS.

Clipboard writes must fall back to a hidden-textarea copy when the async clipboard API is unavailable (non-secure contexts).

---

## 10. Data model, persistence and API

### 10.1 Files on disk

| Path | What |
|---|---|
| `fonts/`, `fonts2/` (or `FONTS_DIRS`) | input archives, user-managed |
| `.cache/extracted/<collection>/<archive>/` | extracted contents plus the `.extracted` stamp; safe to delete |
| `dist/` | the built client |
| `server.log` | server output, appended |

`.cache/`, `dist/`, `node_modules/` and `server.log` are git-ignored. Nothing else is written.

### 10.2 Font record

The index is an in-memory array of:
- `id: string`: 12 hex characters of the file's SHA-1.
- `file: string`: path relative to the extraction cache root.
- `fileName: string`: base name of the font file.
- `path: string`: absolute path of the extracted file.
- `name: string`: full name from the font, else the pretty name.
- `family: string`: family from the font, else the pretty name.
- `subfamily: string | null`.
- `format: string`: lower-case extension (ttf, otf, woff, woff2, ttc).
- `bytes: number`: file size.
- `glyphs: number | null`.
- `unitsPerEm: number | null`.
- `axes: {tag: {name, min, default, max}} | null`: variation axes; null when not variable.
- `version: string | null`.
- `copyright: string | null`.
- `license: string | null`.
- `link: string | null`: source page URL.
- `archives: string[]`: every archive file name the face was found in.

### 10.3 HTTP API

- `GET /api/fonts` → `{fonts: FontRecord[], fontsDir (the first collection folder), fontsDirs: string[]}`. Doubles as the health check.
- `POST /api/refresh` → `{ok: true, count}`, or 500 `{error}`. Rebuilds the index.
- `GET /api/fonts/:id/file` → the font bytes. 404 for an unknown id. Must refuse (400) a resolved path outside the cache directory. Cached as immutable for a year (the id is a content hash). With `?download=1`, it sends `Content-Disposition: attachment` with the file name.
- Any other GET → the built client's index.html (single-page fallback), plus static files from `dist/`.

There are no write endpoints for user data and no live-update channel.

### 10.4 Browser storage

localStorage, every key prefixed `fontviewer:`, values JSON. Writes are debounced about 200 ms so typing in the sample field does not write on every keystroke. Every read and write is wrapped, so blocked storage or junk from an older build only loses preferences.

| Key | Value |
|---|---|
| sample | the sample text (default: the Pangram) |
| size | number, default 44 |
| fx | the style-settings object |
| fxOpen, fancyOpen | whether each panel is open |
| showLicense | boolean |
| scroll | the list's scrollTop |

The filter, sort and open font are not stored (the open font lives in the hash).

---

## 11. Visual design conventions

### 11.1 Principles

- Quiet, light, paper-like chrome so the fonts are the only expressive thing on screen.
- **Numbered lists**: the font list, the size ramp and the details list are all numbered or keyed in a muted column with tabular figures.
- **Thumb-only scrollbars**: transparent track, a rounded grey thumb about 9px wide that darkens on hover. Firefox uses thin scrollbars.
- **No emoji or decorative icons.** Simple 2px-stroke line icons on a 24-unit grid in the current text colour, 14–18px: type, letters, hash, pilcrow, folder, speech bubble, code brackets, check, chevron, circular reset arrow, gear.
- **Toggle switches** instead of checkboxes everywhere: a 28×16px pill track (grey, accent when on), a 12px white knob with a soft shadow, a 0.15 s slide.
- **Flat sliders**: a 4px rounded track filled with accent up to the value and grey after, a 14px accent round thumb, no border or focus outline.
- Light theme only.

### 11.2 Type

- UI font: the system sans-serif stack, 14px with line height 1.5, antialiased.
- Title 15px semibold with slight letter spacing. Controls, buttons and selects 13px. Row meta 12px; file name 11px. Section headings in the detail view 12px uppercase, 0.08em tracking, muted, semibold.
- Font samples use the face itself with a sans-serif fallback, line height 1.25 (row) or 1.15 (specimen), breaking long words.

### 11.3 Colour

| Token | Value / description |
|---|---|
| bg | warm off-white (#f7f7f5) |
| panel | white |
| ink | near-black with a warm cast (#1a1a18) |
| ink-soft | warm mid grey (#6b6b64) |
| line | warm light grey (#e0e0da) |
| accent | deep green (#2f5d50), also the logo and browser theme colour |
| accent-soft | pale green (#e6efeb), for row hover and active icon buttons |

Overlay dim: near-black at about 45%. Fancy defaults pair the accent green with a warm amber (#e0a030).

### 11.4 Components

- **Buttons** (Source, Download, Close): 13px, 6×11px padding, off-white fill, 1px line border, 6px radius; the border darkens on hover.
- **Icon buttons**: 30×30px, borderless, muted; hover darkens the icon on a 5% black tint; "on" is accent on pale accent.
- **Disclosure buttons** (Reset, Effects, Fancy): borderless 13px text with an icon, 6×8px padding; a 6px accent dot marks changed settings.
- **Selects**: 13px, 1px border, 6px radius, white.
- **Text inputs** in the bar: bottom border only, transparent background, accent bottom border on focus.
- **Colour swatches**: about 26×22px, borderless, 5px radius.
- **Licence pill**: fully rounded, 1px border, 12px muted text, white.
- **Flyout**: white, 1px border, 8px radius, a soft drop shadow, at least 220px wide.
- **Detail panel**: 10px radius; ramp and fact lines 4px radius.

### 11.5 Layout metrics

- Top bar padding about 12×20px; grid gaps about 10px vertical, 16px horizontal.
- Row head padding about 14/24/6px; sample area padding about 0/24/20px; sample indent 38px.
- Sliders 120px wide (Size 150px); value readouts at least 46px.
- Detail panel up to 1000px wide, 32px outer margin; body padding about 8/20/28px; sections 18px apart.
- Single-column bar under 860px.

### 11.6 App mark

A serif capital "A" drawn as a single filled outline with its counter cut out, in the accent green, on a 32-unit grid. Used as the SVG favicon; a PNG touch icon matches it.

---

## 12. Non-functional requirements

### 12.1 Local only, no auth

- The app binds to one port on the machine (the original uses 16034; pick an unused high port and record it). No login, single user.
- External processes: only `unzip`, run per archive during indexing.
- The only files served are the built client and font files inside the extraction cache.

### 12.2 Launcher convention

The app root has two files:
- **`startup-ui.sh`**, an idempotent launcher that sources the machine's shared startup-ui helper library rather than re-implementing its flags:
  - no argument: start the server if it is not up, then open the browser;
  - `--status`: exit 0 if up, 1 if down;
  - `--stop`;
  - `--port`: print the port;
  - `-f`: force a restart;
  - `NO_OPEN=1`: headless.

  The project-specific part only says how to start the server: build the client first if `dist/index.html` is missing or anything in `client/` or the Vite config is newer than it (build output goes to the log; a failed build aborts the start), then start the server detached (for example with setsid and nohup), appending to `server.log`. The health path is `GET /api/fonts`, not `/`: the static page answers even when indexing failed. Allow a generous ready timeout (the original uses 90 s) for a cold cache.
- **`startup-ui.notes.md`**:
  - its first `PORT: <n>` line is machine-read by tooling;
  - it also covers the URL, start, stop and status, the log file, how fonts are found (archives, cache, licences, links, de-duplication, the refresh endpoint), the health path and the `unzip` requirement.

### 12.3 Configuration (environment)

| Variable | Purpose | Default |
|---|---|---|
| PORT | the server port | 16034 |
| FONTS_DIRS | collection folders, comma- or colon-separated, relative to the app root | fonts,fonts2 |
| FONTS_DIR | single-folder alias, used when FONTS_DIRS is unset | |
| STARTUP_UI_LIB | path to the shared launcher library | the machine default |

### 12.4 Robustness

- One unreadable archive, file, licence or name table never stops indexing; each failure is logged with the item's name and skipped.
- Archives are recognised by content, not extension.
- Extracted permissions are normalised.
- Settings read from storage are merged over defaults; storage failures are silent.
- A font that cannot be loaded by the browser stays as a faint fallback instead of breaking the list.

### 12.5 Performance

- Indexing is incremental through the extraction stamps; the in-memory index is small (one record per face).
- The font list is one request. Font files load lazily as rows near the viewport and are cached by the browser for a year.
- Should: if the collection grows into the thousands, add list virtualisation; the original renders every row.

---

## 13. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Indexer and API.**
- Archive discovery by magic bytes across collection folders; extraction with stamps and permission fixing.
- Metadata from the name table, content-hash ids and de-duplication, pretty-name fallback.
- `GET /api/fonts`, `GET /api/fonts/:id/file`, `POST /api/refresh`; listen only after the first index.

Exit: the API lists every face in the sample collection once, and a font file downloads.

**M2. Launcher and list.**
- `startup-ui.sh` and the notes file, build-if-stale, detached start, `server.log`.
- The top bar with title and count, sample input and presets; the numbered list with lazy font loading and the head line.
- Size slider, filter, sort.

Exit: `./startup-ui.sh` opens a scrollable list of every font rendering typed text.

**M3. Detail view and copy actions.**
- The overlay with specimen, ramp, character set and details; Source and Download; Escape and outside-click close; the hash deep link.
- Copy path, prompt and CSS with the check feedback; the clipboard fallback.

**M4. Basic and Effects styling.**
- Spacing, case, bold, italic; the Effects panel with all eight shadow kinds; Reset; changed dots.
- The style builder that emits only non-default properties, used by rows, detail and copied CSS.

**M5. Fancy styling.**
- Fills and patterns, hollow, shimmer, skew, rotate, tilt; the drop-shadow switch for clipped text.
- Backdrops and blend modes; variable axes with the variable-font count.

**M6. Persistence and polish.**
- localStorage for sample, size, fx, panels, Show license and scroll, with debounced writes and merge-over-defaults.
- The settings flyout and licence pills, licence detection and Google specimen links.
- Narrow-screen layout, reduced motion, favicon.

---

## 14. Known oddities not to copy

- **Absolute paths are exposed to the browser** in every font record, the details list and the Copy path and prompt tooltips. That is deliberate (the copies are meant for local tools), but the API should not need to send it on every list request. Consider returning the path only from a per-font request, or building it from the cache root on the client.
- **The detail specimen ignores the Size slider** (it is fixed at 84px), while the copied CSS from the same header uses the slider's size. Either label the specimen size or let the copy use what is shown.
- **The variable-axes sliders use fixed generic ranges** (for example weight 100–900) whatever the font's real axes report, and apply to every row including non-variable faces. Use each font's own axis ranges in the detail view, and say clearly that the row-wide sliders only affect variable faces.
- **`.ttc` files are indexed but browsers cannot load a collection through `FontFace`**, so such a row would stay faint forever, and the copied CSS gives it no format hint. Either extract the first face or mark collections as preview-unavailable.
- **The filter placeholder says "Filter by name"** but it also matches archive names. Say so, or narrow it.
- **Sort is not remembered** while almost every other setting is. Store it too.
- **The single-page fallback answers any unknown GET, including `/api/...` typos, with index.html.** Return 404 JSON for unknown `/api` paths.
- **The `fontsDir` field** in the list response is a leftover from the single-folder version; `fontsDirs` supersedes it.
- **No UI for re-indexing.** `POST /api/refresh` exists, but adding archives needs a manual request or a restart. A small "Rescan" action in Settings would close the gap.
- **The Vite dev script uses the framework's default port**, which other projects on the same machine also claim. Give it a fixed, recorded port if dev mode is kept.
- **Rounded corners and a light-only theme** differ from the square-cornered, auto-dark conventions of other apps in this series. That is a choice, not a bug; decide once for the rebuild.
