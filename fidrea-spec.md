# FidRea: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

FidRea is a local, single-user research dashboard about **alternative mutual funds**. It has two halves:

1. **A data pipeline** of Python scripts, run by hand, that pull public data and write JSON and CSV files to disk:
   - a large retail broker's public fund screener and fund detail pages (the "fund-data provider"), for the 216 share classes in its "alternative" screen (asset class Alternative, seven Morningstar categories);
   - SEC EDGAR bulk data sets (N-PORT holdings, N-CEN census, Form D private offerings, Form ADV adviser filings, the series/class and ticker lists) and EDGAR full-text search;
   - site icons and logos for fund families, holdings and companies.
2. **A dashboard**: one static HTML page plus a few script files, served by a tiny local server. It reads the data files at runtime and draws everything in the browser with hand-built SVG (and an optional WebGL 3D chart).

What the dashboard offers:
- **Funds**: a screener-style results table that mirrors the provider's own view tabs and columns, with a criteria sidebar, sorting, paging, CSV download, a "holds this stock" filter and a hover panel of each fund's holdings;
- **Charts and Viz**: about fifteen charts over the funds in the current criteria (scatters, category bars, star and Lipper cards, "vs S&P 500", a contribution-calendar, a 360° radial of fund families, a heat table, a dot matrix, a bubble poster of the 50 largest funds, a family grid);
- a **fund page** per share class, with the provider's tabs (Summary, Performance & Risk, Composition, Fees & Distributions, Ratings), plus Holdings (full SEC holdings), Analysis (the provider's commentary) and All Data;
- **Compare**: up to five funds side by side, with a growth-of-$10,000 chart in 2D or a 3D ridge view;
- **360° by holding**: type a company or security and see which funds hold it;
- **Alt lists**: All potential alts (about 38,000 registered and private funds from six sources, with strictness levels and de-duplication), EDGAR finds (a scored model), Original 216, and IPOs the broker's funds took part in;
- **Tools**: an alt-fund recommender, an advisor wizard, a portfolio allocation view and a "what if I had bought" calculator;
- **Things to know**: plain-English explainers;
- **Project** pages: review visualisations, a notes and todo page, and three "programme" views built on sample data.

No branding of the data provider is used in the UI chrome. The header brand reads "Fund Research".

### 1.2 Users

- **The researcher**, the main user: someone studying the liquid-alternatives market who wants every public fact about these funds in one place, grouped and charted, and wants to find alternative funds the provider's screen does not see.
- **People shown the dashboard**: colleagues, advisers or managers who are walked through charts, tools and the programme views. Several pages are written for them (plain-English leads, "Explain" panels, glossaries).

There are no accounts, no auth and no multi-user features. Everything runs on localhost. The dashboard itself makes no external calls except links the user clicks and the provider's commentary documents (which are shown from local copies).

### 1.3 Goals

1. One place to browse the 216 alternative share classes the way the provider shows them, plus charts the provider does not have.
2. Nothing dropped: every field the source returns is reachable somewhere (the All Data tab, unmapped fields appended to formatted sections).
3. Widen the universe beyond one screen: find every US fund with a sign of being alternative, say why, and let the user choose how strict to be.
4. Link funds to what they actually hold, from SEC filings, in both directions (fund → holdings, holding → funds).
5. Every view is bookmarkable: all state that matters lives in the URL hash or in browser storage.
6. Re-running a scraper and reloading the page is all it takes to refresh. No restart, no build step for the UI.

### 1.4 Non-goals

- Live prices or scheduled refresh. Scrapers are run by hand.
- Investment advice. Every tool says so.
- Editing fund data. The only thing the dashboard writes is the todo list.
- Hosting, sharing, accounts.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Fund-data provider** | The broker whose public fund screener and fund pages are the source for the 216 funds, their returns, fees, ratings and growth series. Its JSON services are undocumented. |
| **Screen / the 216** | The provider's screener filtered to asset class Alternative and seven Morningstar categories (codes TR, MX, RV, EN, M1, 13, ED: Multistrategy, Systematic Trend, Event Driven, Macro Trading, Multi-Asset Overlay, Equity Market Neutral, Relative Value Arbitrage). 216 share classes; also called "Current Alts" and "Original 216". |
| **Share class** | One ticker and CUSIP. Several classes of one fund share a portfolio. Most lists can show one row per class or one row per fund. |
| **Portfolio / series** | The fund itself (SEC "series", id like S000012345). Net assets at portfolio level are shared by all its classes; summing them across classes double-counts. |
| **Fund family** | The fund company (screener field `fundFamilyName`). Used for logos, grouping and the family charts. |
| **CUSIP** | The 9-character security id. The key for a fund's detail files and its fund-page URL. |
| **Field group (subject area)** | One block of screener fields, such as `volatility` or `expensesAndFees`. The screener is asked for all 17. |
| **Detail section** | One block of a fund page's data (about 80–90 per fund), each with `subjectAreaData`, `showSection` and `sectionDetails` (a display name and field labels). |
| **Growth of $10k** | The provider's hypothetical growth of $10,000 series, per period (YTD, 1, 3, 5, 10 years), for funds and four benchmark indexes. |
| **Benchmarks** | S&P 500 (SP001), Russell 2000 (RS002), MSCI EAFE (MS032), Bloomberg US Aggregate Bond (LB001). |
| **N-PORT** | The SEC's monthly portfolio holdings report for registered funds, published quarterly as bulk tab-separated data sets. |
| **N-CEN** | The SEC's yearly census filing for registered funds; flags interval funds and ETFs and gives average net assets. |
| **Form D** | The SEC notice filed when a private fund raises money. Gives fund type (hedge, private equity, venture, other), amount sold, filing date and place. |
| **Form ADV, Schedule D 7.B.1** | Advisers list the private funds they manage, with each fund's Form D file number. Used to give a private fund its family (adviser). |
| **Potential alt** | Any fund found by at least one of six sources: Morningstar category, holdings model, fund name, interval fund, unlisted closed-end fund, Form D private fund. |
| **Source tag** | Which of the six sources found a fund: `category`, `holdings`, `name`, `interval`, `closedend`, `privatefund`. |
| **Strictness level** | 1 Any sign, 2 Likely (default), 3 Strong, 4 Morningstar. Each fund gets the highest level its evidence reaches; a list shows funds at or above the chosen level. |
| **Duplicate** | One fund filed as several vehicles (feeder/master, onshore/offshore, parallel funds). Grouped by a normalised name; all but the biggest are marked "duplicate of …" and hidden by default. |
| **EDGAR model** | A logistic regression scoring each N-PORT series for "looks alternative" from holdings signals and its name, trained on Morningstar categories. Output: a probability and plain-English reasons. |
| **EDGAR status** | For a flagged fund: `new` (no Morningstar category at the provider), `alt` (alternative category but outside the 216), `ours` (in the 216), `other` (wrong guess). |
| **Holding group** | All spellings of one issuer across N-PORT filings merged under one key, with a display label, a ticker if known and a logo. |
| **Alias / same / notHeld** | Hand rules for holding search: everyday names for legal names, short spellings to merge, and famous private companies no fund holds. |
| **Logo tone** | Whether a family's wordmark is colourful, all light or all dark, so the right variant shows on each theme. |
| **Long / short logo** | Long = the family's wordmark; short = its square icon. Two settings toggles choose which to show. |
| **Explain panel** | A side panel opened by an "Explain" button, describing where a page's data comes from. |
| **Programme views** | Three pages about a fund-data onboarding programme. All numbers are sample data. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Pipeline:** Python 3 scripts using only the standard library, except NumPy for the regression and Pillow for logo image processing. Each script is a CLI that is safe to re-run: it skips files already on disk unless given `--force`.
- **Server:** a single Python standard-library HTTP server (threaded), bound to 127.0.0.1 on one port. It serves the project folder as static files, maps `/` to the dashboard page, gzips text files, and has two small API routes (save the todo list; jump to the editing tool).
- **Client:** plain HTML, CSS and JavaScript with no framework and no build step. One page (`dashboard.html`) holds the main script and most styles; separate script files hold tools, notes, review, programme views, the list template and the submenu, and a separate stylesheet (`tools.css`) styles them. Load order matters: the page's own script defines the shared helpers; the extra scripts use them as globals.
- **Charts:** hand-built SVG. No chart library.
- **3D:** three.js (vendored locally under `vendor/three/`, loaded through an import map, only when the 3D chart opens), with its orbit controls, fat-line and CSS2D label add-ons. An SVG fallback renderer exists for the same chart.
- **Fonts:** system UI fonts. A few poster charts use serif or condensed stacks that fall back to local fonts.

Runtime shape:
- The page fetches `data/screener.json` (1.2 MB), the logo manifest, Lipper ranks and extra compare funds on load, then renders the route.
- Heavier files load only when a page needs them: fund details per CUSIP, growth series per ticker, the holdings index (4 MB), the holdings search file (1.6 MB), the tools file, the alts list (4.7 MB, started immediately but not awaited), EDGAR candidates, IPOs.
- Every loaded file is cached in memory for the session.

---

## 4. Information architecture

### 4.1 Overall layout

The page never scrolls as a whole (Must). It is a full-height column:

1. **Top bar**: brand, main menu, a spacer, the settings gear.
2. **Second-line submenu** (always shown; see 4.4).
3. **Scroller**: the only scrolling area. It holds the page body, centred, max width 1600px (some pages go full width).
4. **Compare tray**: pinned to the bottom when funds are picked for comparison.
5. A single floating **tooltip** element, positioned fixed, inside the themed root so it gets theme colours.

Because only the middle scrolls, its scrollbar never covers the header or the tray.

### 4.2 URL model

Routing is by URL hash. Every view is bookmarkable. Changing filters replaces history entries where noted, so the back button is not flooded.

| Route | Page | Query parameters |
|---|---|---|
| `#/currentalts/{tab}` | Funds results (table) | `sort`, `dir` (asc/desc), `page`, `category` (pipe-separated), `q`, `hold` (holding group key), `view` (`table` or `charts`), `at` (chart id) |
| `#/currentalts/overview?view=charts&at={id}` | One chart, full width | `at` aliases: `sp` → vs S&P 500, `largest` → 50 largest |
| `#/fund/{cusip}/{tab}` | Fund page | tab: summary, performance-risk, composition, fees-distributions, ratings, holdings, analysis, all |
| `#/compare/{tab}` | Compare | `tickers` (comma list, max 5), `mode` (`2d`/`3d`) |
| `#/holding` | 360° by holding | `q` (free text), `k` (exact holding group) |
| `#/alts` | All potential alts | `level` (1–4), `type`, `ptype` (private fund type), `src`, `q`, `sort`, `dir`, `page`, `per` (`fund`/`family`; default per ticker), `dups=show`, `closed=show`, `notk=hide`, `plain=hide`, `fam` |
| `#/edgar` | EDGAR finds | `show` (new/alt/ours/other/all), `level`, `q`, `sort`, `dir`, `page`, `per` |
| `#/original` | Original 216 | `q`, `sort`, `dir`, `page`, `per=fund` |
| `#/ipos` | IPOs | `role`, `year`, `q`, `sort`, `dir`, `page` |
| `#/tools`, `#/tools/{recommend,advisor,allocation,whatif}` | Tools | `cats` on the recommender (pipe list) |
| `#/learn`, `#/learn/{section}` | Things to know | |
| `#/review/{growth,build,space}` | Review | |
| `#/notes` | Notes and todo | |
| `#/programme/{progress,quality,advisors}` | Programme views | |
| `#/list-template` | The list template demo (not in any menu) | `q`, `has3`, `sort`, `dir`, `page` |

Rules:
- An empty or unknown hash shows the Funds results.
- Old links starting `#/results` are rewritten to `#/currentalts` (Should).
- The browser tab title is set per page, for example "QNZIX · AQR Trend Total Return Fund Class I · Fund Research", "All potential alts · Likely · Fund Research", "Current Alts (216) · Fund Research".
- **Scroll keeping (Must):** when only a page's query changes (same path, same page number), keep the scroll position while the page re-renders: hold the body's height, restore the position for up to 1.5 s, and give up as soon as the user scrolls, clicks or types. A different path or a new page number goes to the top.
- On window resize (debounced 150 ms) and on a theme change, re-render the current route.

### 4.3 Top bar and menus

Left to right:
- **Brand**: a 28px logo (a rising line chart over a baseline, in the accent blue) and "Fund Research" in 17px semibold. Click: Funds. Ctrl+click (Cmd+click on Mac): jump to the editing tool (see 19.4).
- **Main menu** (13px, muted text, hover tint, current item has an accent underline of 2px):
  1. **Funds** → results.
  2. **Charts ▾**: every chart that is not a Viz chart (see 8), each as a numbered row with a 128×72 thumbnail, title and one-line description.
  3. **Viz ▾**: 360° families, 360° by holding, Beat calendar, Top families heat table, Dot matrix, 50 largest.
  4. **Top charts ▾**: vs S&P 500, Compare, 3D.
  5. **Alts ▾** with a count in brackets: All potential alts (count at the remembered strictness), EDGAR finds (count), Original 216, and two Things to know sections.
  6. **IPOs**.
  7. **Tools ▾**: "All tools (4)" then the four tools.
  8. **Things to know**.
  9. **Project ▾**: Growth, How it's built, The whole alt space, Notes and todo, Management progress, Data quality, Advisor view.
- **Settings gear** (30px square icon button) opening a small panel: Theme (Auto / Light / Dark) and Fund-family logos (Short square icon / Long wordmark toggles; "With one ticked, a family that lacks that logo shows the other").

Dropdowns: 380px wide (Alts and similar 360px), max height 78vh, numbered rows on zebra stripes, close on outside click and Escape. A group button is marked current when the current page belongs to it.

Menu counts load after the first page renders, so they never delay it.

### 4.4 Second-line submenu (Must)

Clicking a group button (Charts, Viz, Top charts, Alts, Tools, Project) shows that group's options on a line under the header instead of only a dropdown:
- The line is always shown: the group of the current page (vs S&P 500 and 50 largest count as Charts), else the last group opened (remembered), else Charts.
- Options are taken from the group's dropdown items (title only; hover shows the description). The current one has the accent underline.
- The group name sits in the left gutter in small uppercase; the options line up under the first main-menu item (Funds). Wrapped options line up the same way.
- The line wraps on narrow screens rather than scrolling.
- Full-height pages (Review) re-measure when the line appears or goes.

### 4.5 Compare tray

When one or more funds are picked for comparison (and the Compare page is not showing), a bar is pinned to the bottom of the window:
- "Compare" label; one chip per pick with its slot colour swatch, ticker and a remove ×; dashed "Add a fund" placeholders for the free slots (5 in all);
- on the right: "n of 5", **Clear**, and a primary **Compare n** button (disabled with a hint under 2 picks) that opens `#/compare/snapshot?tickers=…`.

Picks persist in browser storage. They are made from: checkboxes in the results table, ticks on the top-15 chart, a toggle on the fund page header, Shift+click on scatter dots, and the add-ticker box on the Compare page.

### 4.6 Tooltips, hover boxes and side panels

- **Tooltip**: one shared fixed element, max 340px wide, 12px text, fades in over 0.16 s; it holds logos, bold values and small colour swatches.
- **Hint**: text with a dotted underline; hover or focus shows a 340px box below it.
- **Hover box above a cell** (list pages): shows the full content of a truncated cell just above it, or below if there is no room.
- **Explain side panel**: a right-hand panel, `min(520px, 92vw)` wide, over a 25% black scrim, with a title, a close ×, and prose about data sources. Closes on the scrim, × or Escape.

---

## 5. Data acquisition pipeline

### 5.1 Overview and run order

All scripts write under the project folder: `data/` (what the dashboard reads), `edgar/` (SEC-derived lists, and `edgar/raw/` for downloads, about 3.8 GB, deletable), `logos/`, `img/`.

Recommended full order (each step is resumable):

1. `scrape.py`: the 216 funds from the provider (about 40 minutes).
2. `build.py`: CSVs, flat files and Lipper ranks.
3. `tools_data.py`: the tools data file.
4. `edgar_alts.py all`: SEC downloads, Morningstar labels, features, model and candidates (about 10 minutes plus a 460 MB download).
5. `alt_universe.py`: the six-source list (fetches the series/class list, N-CEN, Form D and Form ADV data on first run).
6. `holdings_index.py`: full holdings of the 216 (also rebuilds the search index).
7. `ipos.py`: IPOs.
8. Logos: `logos.py`, `logos_process.py`, `logos_more.py`, `holdings_logo_lookup.py`, `holdings_logos.py`, `ipo_logos.py`.

Short CLI examples:

    python3 scrape.py                    # full scrape, skips files on disk
    python3 scrape.py --compare QQQ,SPY  # extra tickers for Compare
    python3 edgar_alts.py all --quarter 2026q3
    python3 alt_universe.py --model-cut 0.1

### 5.2 Fund-data provider scrape (`scrape.py`)

The provider's screener and fund pages are JavaScript apps. Their JSON services need no login, so the script calls them directly. They are undocumented and may change without notice.

**What the app needs from the provider (Must, from this provider or any equivalent fund-data source):**

1. **Screener results**: every fund matching the screen (asset class and categories), with performance, NAV, fees, distributions, risk, Morningstar ratings and rankings, managers and net assets per fund. Fetched a page at a time; the total match count is checked against the rows received.
2. **Fund detail**: per fund (keyed by CUSIP), the full fund-page data (about 80–90 named sections), the page header (NAV, daily info, Morningstar snapshot) and the summary (similar fund picks).
3. **Hypothetical growth of $10,000**: per fund and per benchmark, a dated series for YTD, 1, 3, 5 and 10 years (benchmarks have no YTD).
4. **Analysis documents**: the commentary fragments in the fund detail, plus the PDFs and images they link to on the provider's own site.

This spec deliberately does not document the provider's request formats. They are undocumented and private to the provider; a rebuild should use a licensed or documented data source where one exists, or the provider's terms must allow the access.

The provider's results-tab and column definitions were copied from its front-end config files, so the dashboard's tabs match the source. The compare limit of 5 also comes from the source.

**Behaviour (Must):**
- Retries: 4 tries with exponential back-off (3, 6, 12 s). A permanent 403/404/410 on a binary is not retried.
- Politeness: detail and growth requests are spaced `delay + random(0, delay)` seconds; default delay 0.7 s. A full scrape is about 650 detail and 1,080 growth requests.
- Resumable: existing files are skipped unless `--force`.
- Flags: `--screener-only`, `--docs-only`, `--compare-only`, `--compare T1,T2` (any fund or ETF, stored separately), `--force`, `--delay`, `--asset-class` (default ALT), `--category` (default the seven codes), `--sort-by`, `--sort-order`.

**Outputs:**
- `data/screener.json`: list of screener rows.
- `data/funds/{cusip}/view-all.json`, `header.json`, `summary.json`.
- `data/funds/{cusip}/docs/*` and `docs/manifest.json`: `{originalUrl: localFileName}`. File names are sanitised and made unique with a short hash prefix.
- `data/compare/growth/{TICKER}.json`: `{YTD|1YR|3YR|5YR|10YR: {asOfDate, points: [[YYYY-MM-DD, value]]}, _meta: {asOfDate, cusip, ticker, legal name, internal code}}`.
- `data/compare/benchmarks.json`: `{SP001|RS002|MS032|LB001: {name, 1YR…10YR, _meta}}`.
- `data/compare/extra_funds.json`: screener rows for `--compare` tickers, merged by ticker.
- `data/scrape.log`, `data/compare.log`.

### 5.3 EDGAR alternative-fund finder (`edgar_alts.py`)

EDGAR has no "alternative" label, so each fund is scored on its latest N-PORT filing and its name, and the method is tested against Morningstar categories.

Steps (`fetch`, `labels`, `features`, `score`, or `all`; options `--quarter` default `2026q3`, `--threshold`, `--force`):

1. **fetch**: download to `edgar/raw/`:
   - the SEC's mutual fund ticker list (JSON: CIK, series id, class id, symbol);
   - the SEC's exchange-listed company ticker list (JSON: CIK, name, ticker, exchange);
   - the quarter's N-PORT data set zip, and extract the tables SUBMISSION, REGISTRANT, FUND_REPORTED_INFO, FUND_VAR_INFO, FUND_REPORTED_HOLDING, FUT_FWD_NONFOREIGNCUR_CONTRACT, NONFOREIGN_EXCHANGE_SWAP, SWAPTION_OPTION_WARNT_DERIV, FWD_FOREIGNCUR_CONTRACT_SWAP.
   - Downloads stream to a `.part` file then rename. The SEC asks automated clients to identify themselves: use a generic client name with no personal contact.
2. **labels**: for every all-letter fund ticker in the SEC list, ask the provider's screener (in batches, spaced out) for its Morningstar category, category code, asset class, type, name and family. Resumable: an `_asked` list records tickers already asked. Output `edgar/fidelity_categories.json`: `{TICKER: {cat, catCode, assetClass, type, name, family}, _asked: [...]}`.
3. **features**: for each series, take its latest report in the data set and compute, as % of net assets where relevant: holding count; derivative count by kind (futures, swaps, forwards, options); commodity derivatives; short book %; long %; equity %; debt %; fund-of-funds %; absolute derivative %; notional of futures, swaps and FX forwards (converted to USD with a small fixed FX table); short futures; written and purchased options; whether it uses the derivatives-rule VaR test and its reference index. Output `edgar/features.csv` (one row per series, columns as listed).
4. **score**: binary signals (Must, with these meanings):
   - name says a strong alternative term (managed futures, market neutral, merger, arbitrage, multi-strategy, event driven, risk premia, alternative, global macro, trend…);
   - name says a weak term (long/short, absolute return, hedged, systematic, tactical, relative value);
   - VaR test with no reference index; VaR test with a named index;
   - short ≥ 3% and ≥ 25% of NAV; derivative notional ≥ 100% and ≥ 300%; futures notional ≥ 100%; swap notional ≥ 50%;
   - ≥ 5 commodity derivatives; ≥ 5 and ≥ 20 short futures; ≥ 10 written options;
   - long-only stocks (equity ≥ 80%, short < 3%); long-only bonds; mostly holds other funds.
   - Label: 1 if any of the fund's tickers is in one of the seven target categories. Fit an L2-regularised logistic regression by gradient descent on labelled funds. Report **5-fold cross-validated** probabilities for labelled funds, full-model probabilities for the rest.
   - Reasons: the plain-English text of each firing signal whose learnt weight is over 0.3.
   - Pick the cut-off with the best F1 over 0.1–0.9 unless `--threshold` is given.

Outputs:
- `edgar/report.md`: learnt weights; a precision/recall table per cut-off; flagged-but-other categories; alternatives missed with examples; count of flagged funds not at the provider. (For 2026q3: 13,200 series, 8,826 labelled, 142 alternatives; at ≥ 0.4, 101 flagged, 89 right, 88% precision, 63% recall.)
- `edgar/candidates.json` (for the dashboard): `{quarter, cut, series, testSet, alternatives, cuts: [{cut, flagged, right, precision, recall}], weights: [{signal, weight}], funds: [candidate]}`, candidate = `{series, name, registrant, family, tickers[], assets ($M), prob, reasons[], category, status, reportDate}`, sorted by probability then assets.
- `edgar/alt_candidates.csv` (flagged funds) and `edgar/scored_all.csv` (every series with features, probability, reasons, labels).

### 5.4 The six-source universe (`alt_universe.py`, `adv_private.py`)

Merges six sources into one list of potential alternative funds. Run after `edgar_alts.py all`. Option `--model-cut` (default 0.1).

Downloads (first run, cached in `edgar/raw/`):
- the SEC's investment company series/class list for the year (CSV: series id and name, entity name, CIK, org type, class name and ticker);
- four quarters of N-CEN data sets (SUBMISSION, REGISTRANT, FUND_REPORTED_INFO);
- four quarters of Form D data sets (FORMDSUBMISSION, ISSUERS, OFFERING, RELATEDPERSONS);
- newer N-PORT data sets when the SEC has published them (tried every run; only two small tables kept; a 403/404 means "not yet");
- Form ADV bulk filing data (two zips, about 1.1 GB; see below);
- for funds with no report anywhere, each one's EDGAR company filing history (Atom feed), cached for 30 days, 0.15 s apart.

Sources and rules (Must):
1. **category**: every ticker the provider's screener knows whose Morningstar category maps to a group: the seven alternative categories → "Alternative"; Long-Short Equity, Equity Hedged, Derivative Income (both), Defined Outcome → "Nontraditional equity"; Nontraditional Bond; Commodities (broad and focused) → "Commodities". The 216 always count. ETFs are typed as ETF.
2. **name**: series of open-end or closed-end management companies whose name matches an alternative-strategy pattern and not an exclusion pattern (alternative energy, AMT, municipal, tax-free, currency hedge…).
3. **interval**: N-CEN says it is an interval fund.
4. **closedend**: registered on N-2, its CIK is not exchange-listed, and its name is not municipal/tax-exempt.
5. **holdings**: EDGAR model probability ≥ the model cut; adds up to four model reasons.
6. **privatefund**: Form D offerings of "Pooled Investment Fund" with type Hedge, Private Equity, Venture Capital or Other Investment Fund, latest filing per issuer CIK, excluding cash pools (money market, collateral, securities lending, short-term sweep…). A registered fund that also files Form D gets the source on its own row.

Merging:
- Key: SEC series id; else `C:<CIK>` for closed-end and private funds; else `T:<ticker>` for tickers the SEC list lacks.
- Net assets ($M) and their source: N-PORT (holdings model, features or newer data sets; latest wins) → N-CEN average → the provider (portfolio net assets).
- Share class names per ticker (`classes`) for the one-row-per-ticker view.
- Funds in no N-PORT/N-CEN set: filing history decides **closed** (last periodic report over a year ago) or **lastReport** (recent but outside the sets read).
- Sort by number of sources, then assets.
- **Duplicates**: normalise names by dropping brackets, legal suffixes, vehicle words (feeder, master, offshore, onshore, parallel, blocker, aggregator, TE/TI…) and single letters. In each group keep the row with most sources then biggest assets; mark the rest `dup: <kept name>`.
- **Private fund family** (`adv_private.py`): from Form ADV Schedule D 7.B.1, map each Form D file number (021-…) and each normalised fund name to its adviser (the latest filing listing it wins; names claimed by two advisers are dropped). Match a Form D fund by file number, else exact name, else a leading-words prefix owned (≥ 80%) by one adviser that includes a non-generic brand word. "X, a series of Y" funds take Y's adviser, or Y's own name. Funds whose Form D names a known SPV platform as a related person go to that platform. Output `edgar/raw/adv/advisers.json`: `{through, advisers: [[name, crd]], byFileNum: {fileNum: index}, byName: {name: index}}`. Adviser names typed in capitals are title-cased with a keep-upper list (LP, LLC, II…).

Outputs:
- `edgar/potential_alts.json` (one file, see 16.1).
- `edgar/potential_alts.csv`: name, firm, type, tickers, net_assets_musd, morningstar_category, group, found_by, why, key, adviser.

### 5.5 Full holdings (`holdings_index.py`, `holdings_search.py`)

`holdings_index.py` reads the N-PORT tables (and IDENTIFIERS from the zip) and the ticker lists:
- Map each of the 216 tickers to a series: SEC ticker list, else the series/class list, else a unique exact match of the fund name to an N-PORT series name. (213 of 216 map, to 100 series.)
- Take each series' latest filing. Sum positions of the same issuer + title + CUSIP + asset category. Flag a position short when its short value is at least half its value.
- Each issuer's ticker: the most common ticker in the identifiers table for its holdings.
- Write `data/holdings_full.json` and run `holdings_search.py`.

`holdings_search.py` groups issuers into one entry per company:
- Group key: a cleaned, lower-case issuer name (or the title when the name is missing), merged further by the `same` rules.
- Label: the logo manifest's name, else the most common mixed-case spelling, else title case that keeps tokens like US, ETF, S&P, REIT, LLC upper case.
- Ticker: the most common ticker among stock, preferred and fund issuers in the group.
- Search text: label, key and ticker, lower case.
- Output `data/holdings_search.json` (see 16.1). Re-run after editing aliases or logos.

`data/holdings_aliases.json` is hand-edited: `{_about, alias: {everyday: legal}, same: {short spelling: key}, notHeld: {key: display}}`.

### 5.6 IPOs (`ipos.py`, `ipo_logos.py`)

Finds US IPOs from the last 10 years whose final prospectus (forms 424B4 and 424B1) names the provider's group in one of three roles:
- **investor**: indicated an interest in buying, or named as cornerstone/anchor investor;
- **holder**: its funds owned the company before the IPO (principal-stockholders table, private-round investor);
- **underwriter**: its capital-markets arm was in the syndicate.

Method:
1. Run a fixed set of quoted-phrase queries per role against **EDGAR full-text search** (JSON; parameters: query, forms, custom date range, offset). Collect candidate filings with the roles that found them.
2. Download each prospectus (cached by accession number in `edgar/raw/ipo/`), strip HTML to text.
3. Confirm it is an IPO (phrases in the first 20,000 characters). Parse price, shares, gross proceeds (dropped under $5M), ticker, exchange, SIC (6770 = SPAC).
4. Extract up to 3 short passages per role that mention the group near role words, preferring passages with figures, skipping career biographies. Pull the first dollar amount from investor passages as `fidelityAmount`.
5. Drop filings that are not IPOs or where the name match was some other company (counts kept).
6. One row per company: keep the latest prospectus, merge roles and passages.
7. SEC rate limit: at most 10 requests a second.

Output `data/ipos.json`: `{asOf, from, queries, dropped: {"not IPO", "no Fidelity match"}, ipos: [{company, ticker, exchange, price, shares, gross, date, form, roles[], fidelityAmount, investorText[], holderText[], underwriterText[], sic, spac, url, filingIndex}]}` (115 IPOs at the last run).

`ipo_logos.py` finds each company's website as the most-named `www.` domain in its cached prospectus that is not a regulator, exchange, bank, law firm or printer (a short hand-checked override list and a reject list for parked domains), fetches its square icon, and writes `logos/ipo/<slug>.png` and `logos/ipo/manifest.json`: `{company: {domain, icon, iconPx, iconSource}}`.

### 5.7 Logos

- **Family wordmarks** (`logos.py`): fetch each family's homepage, pick the most logo-like `<img>` or inline `<svg>` in the header, save to `logos/original/<slug>.<ext>`. A hand override list pins direct URLs for hard cases.
- **Processing** (`logos_process.py`): make `logos/transparent/` (background removed: keep real transparency, else flood-fill the border colour from the edges), `logos/black/` and `logos/white/` (every visible pixel one colour; opaque near-white areas inside a coloured logo become knock-outs), and a contact sheet `logos/sheet.png`. Compute `tone` (colour, light, dark) and aspect ratio.
- **More families and square icons** (`logos_more.py`): extend to every family in the alts list; reuse a known family's logos when an alt-list name starts with the same first word. Square icon (`logos/icon/<slug>.png`, 128×128, transparent padding) from the site's app icon or favicon: a public favicon service first, another as fallback, then icons the homepage declares. Candidate homepages from a web search are for hand checking only, never used automatically.
- **Holdings logos** (`holdings_logo_lookup.py`, `holdings_logos.py`): for the largest holdings with no logo, find the official website and logo via Wikipedia (title then search) and Wikidata (official website and logo properties); then fetch a 128px favicon (skip under 32px). Fund wrappers map to their sponsor's site. Output `logos/holdings/<slug>.png`, `logos/holdings/manifest.json` `{groupKey: {name, domain, file, source}}`, `data/holdings_logo_lookup.json` `{groupKey: {label, title, qid, domain, logo}}`. Then rebuild the search index.
- **Service icons**: `logos/services/` holds favicons for Morningstar (and its wordmark), LSEG (used for Lipper), S&P DJI, SEC, Zacks, CFRA, FactSet, Bloomberg, MSCI, Value Line, Kiplinger, U.S. News, with a manifest of sources.

Family manifest `logos/manifest.json`, keyed by slug: `{family, homepage, source, file, png, tone, aspect, icon, iconPx, iconSource, funds, alias?}`. An entry may point to another with `alias`.

### 5.8 Pipeline rules (Must)

- Every downloader is idempotent: existing outputs are kept unless `--force`.
- Partial downloads never leave a half file in place (write `.part`, then rename).
- Failures of one item are logged and skipped; the run continues.
- No personal contact details in any user agent or request.
- Scripts print progress and a one-line summary.

---

## 6. Build step

### 6.1 `build.py`

Reads `data/screener.json` and each fund's three detail files and writes:

| File | One row per | Columns |
|---|---|---|
| `data/funds.csv` | fund | ticker, cusip, name, family, category, inception, status, ntf, perf_as_of, ret_ytd, ret_1y, ret_3y, ret_5y, ret_10y, ret_life, std_dev_3y, sharpe_3y, beta_3y, r2_3y, net_exp, gross_exp, mgmt_fee, net_assets_m (per class), mstar_overall, mstar_3y, turnover, min_initial, manager, manager_tenure, nav, objective, url |
| `data/calendar_returns.csv` | fund × year | ticker, cusip, year, fund, benchmark |
| `data/growth_10k.csv` | fund × series × date | ticker, cusip, series (fund/benchmark/category), date, value |
| `data/holdings.csv` | fund × top-10 holding | ticker, cusip, rank, holding, holding_ticker, pct, as_of |
| `data/allocation.csv` | fund × slice | ticker, cusip, kind (asset/country), name, pct |
| `data/flat/{cusip}.json` | fund | `{screener, view-all, header, summary}`, each a map of dotted paths (`a.b[0].c`) to scalar values, skipping section metadata and document HTML |
| `data/lipper.json` | fund (by CUSIP) | `{group, asOf, rank1, rank5, rank10, count1, count5, count10}` |

Rules:
- Numbers are parsed from strings with commas removed; blanks become null.
- Calendar-year keys in the source (`year1…year10`) are relative; real years come from the growth section's `lastYears` map (Must).
- Prints "N funds (M without detail data)".

### 6.2 `tools_data.py`

Packs what the tools need into `data/tools.json` (about 380 KB):
- `months`: every month end ("YYYY-MM") across all series (Oct 2016 to the latest).
- `idx.sp`, `idx.agg`: S&P 500 and US Aggregate month-end growth of $10,000 from the benchmarks' 10-year series, each as `[firstMonthIndex, values[]]` (gaps carried forward).
- `funds[TICKER]`: `{g0, g` (fund month-end growth), `c0, c` (category average, when present), `fee: {front, sched: [[low, high, range, pct]], cdsc, cdscSched: [[years, pct]], b12, mgmt, net, gross, tf, ntf, redeem, redeemDays, min}`, `asset: {assetClass: pct}}`.

Run after `build.py`.

---

## 7. Funds results page (`#/currentalts`)

### 7.1 Layout

A three-column grid when the holdings panel is on, otherwise two:
- **Criteria sidebar** (about 230px, sticky at the top of the scroller);
- **Main**: heading row, then the table card (or the charts area);
- **Holdings column** (400px, sticky; only with "Show holdings on hover").

Below 1250px the columns narrow (about 210 / flexible / 280px).

### 7.2 Criteria sidebar

A card titled "Criteria" with groups:
1. **Asset Class**: a fixed square pill "Alternative".
2. **Morningstar Category** (with a small Morningstar icon): one toggle per category present, with a coloured category dot and the count of funds; a "Clear" link when any is on. Changing one resets to page 1.
3. **Search within results**: matches ticker, name or family (case-insensitive substring). Typing re-routes after 250 ms with history replace, and focus and caret are kept.
4. **Holds**: a holding search box (see 11.3 for suggestions). Picking a holding filters to funds whose latest SEC report holds it (`hold=<group key>`). The pick shows as a chip with logo, label and ticker, and an × to clear. The first use loads the holdings index and shows "Loading holdings…".
5. **Display**: toggle "Show holdings on hover" (remembered, off by default).

### 7.3 Heading row

- "Current Alts (N)" (or the chart title in charts view) with N bold;
- total assets under management of the matching funds, each portfolio counted once across its classes (hint explains this);
- "first–last of N" in the table view;
- **Download CSV** button: the current tab's columns for all matching rows, sorted as shown, plus Ticker and CUSIP first, HTML stripped. File `alt-funds-<tab>.csv`.

### 7.4 View tabs and columns (Must)

Seven tabs mirror the provider's own results tabs. Each tab is a list of column groups; a group with a label gets a spanning header row above its columns.

| Tab id | Label | Columns (group label in brackets) |
|---|---|---|
| overview | Overview | Name, Category, YTD (Daily); [Average Annual Total Returns (Monthly)] 1 Yr, 3 Yr, 5 Yr, 10 Yr, Life of Fund; [Expense Ratio] Net, Gross; [Morningstar Rating] Overall |
| risk | Risk | Name, Category, Morningstar Category Risk; [Volatility (3 Year)] Standard Deviation, 3-Year Sharpe Ratio, Beta, R² |
| management-fees | Management & Fees | Name, Manager Tenure, Inception Date, Assets (Millions), Turnover Rates, Minimum Investment, Load (Y/N); [Expense Ratio] Net, Gross; NTF |
| morningstar-rankings | Morningstar Rankings | Name, Category; [% Rank in Category] 1-, 3-, 5-, 10-year Rank ("x% of n"); [Morningstar Rating] Overall |
| income-characteristics | Income Characteristics | Name, Category, Average Maturity, Average Duration, Minimum Investment, 7-Day Yield, 30-Day Yield, Last Dividend (amount and ex-date) |
| short-term-perf | Short Term Performance | Name, Category, YTD (Daily); [Cumulative Total Returns (Monthly)] 1 Month, 3 Month, YTD; [Morningstar Rating] Overall |
| daily-pricing-yields | Daily Pricing / Yields | Name, Category, NAV ($), NAV Change ($), NAV Change (%), 30-Day Yield (%), 7-Day Yield (%), Minimum Investment, Last Dividend; [Morningstar Rating] Overall |

Each column maps to one screener field path (for example 3 Yr = `bestAvailableMonthlyPerformance.averageAnnualReturns.year3`; Net = `expensesAndFees.netXpnsRatio`; Assets = `totalNetAssets.portfolioNetAssetAmountInMillions`; Category Risk = `mstarCatgAvgRiskRatings.avgRiskRatingOverall` shown as Low … High).

Formatters: signed percent with up/down colour; plain percent; two decimals; years; $ millions; whole dollars; Y/N; stars (★ in text colour, empty stars muted, with the rated-fund count on hover).

### 7.5 Table behaviour (Must)

- Columns: a muted row number (#), a compare checkbox, a logo column before Name, then the tab's columns. Name cell: the fund name as a link to its fund page, with the ticker (and "· NTF" when no transaction fee) below in small muted type.
- The Category cell is filled with the category's colour, with black or white text by contrast. The 216 have seven categories; each has a fixed colour (see 18.3).
- Sorting: click a header. A new column starts descending for numbers and ascending for text; clicking again flips. Blanks always sort last. Default sort 3 Yr descending. If the sort column is not on the new tab, fall back to 3 Yr or Name.
- 100 rows a page; numbered page buttons plus ‹ and › in a footer that sticks to the bottom of the table card. The footer also says "Monthly returns as of … · daily data as of …". A page change scrolls to the top.
- Wide tables: the table's own horizontal scrollbar is hidden and a synced horizontal scrollbar is pinned above the pager.
- Empty result: "No funds match these criteria."

### 7.6 Holdings hover panel

With "Show holdings on hover" on:
- Hovering a row highlights it (fading 0.2 s) and fills the right column with that fund's holdings (the first row is shown on load).
- Panel content: the fund's logo (36px) on the same line as its name; ticker, category and net assets under the name; the holdings count in the column heading; a borderless download icon; the top 25 holdings by absolute weight, each with a small logo or a monogram tile coloured by asset type, name, ticker, weight and a weight bar; a "show all" link to the fund's Holdings tab.
- **Cascade toggle** (remembered): weight bars either start at zero or cascade, each starting where the previous ended. Short positions use the down colour.
- **Download all N (CSV)**: every holding with issuer, ticker, CUSIP, type, short flag, weight %, value; file `<TICKER>-holdings-<date>.csv`.
- A fund with no SEC report says so.

---

## 8. Charts and Viz

### 8.1 Charts view (Must)

`#/currentalts/overview?view=charts&at=<id>` shows **one chart at a time**, full width, computed over the funds that match the current criteria (category, search, holding). With no `at`, it shows Summary tiles and writes `at=tiles` into the URL. The criteria sidebar stays, so filters apply to every chart.

Chart list (id, title, description). The Charts menu shows the non-Viz ones; the Viz menu shows the rest. Each menu row has a 384×216 thumbnail at `img/charts/<id>.png` (re-take with the screenshot tool when a chart changes).

| id | Title | Menu |
|---|---|---|
| tiles | Summary tiles | Charts |
| riskret | Risk vs. return | Charts |
| retcost | Return vs. cost | Charts |
| bycat | Return by category | Charts |
| top15 | Top 15 funds | Charts |
| starcard | Morningstar stars | Charts |
| lippercard | Lipper ranks | Charts |
| vssp | vs S&P 500 | Charts (and Top charts) |
| famcard | Fund families | Charts |
| beatcal | Beat calendar | Viz |
| radial | 360° families | Viz |
| holding | 360° by holding (its own page) | Viz |
| heattab | Top families heat table | Viz |
| matrix | Dot matrix | Viz |
| bubbles | 50 largest | Viz |

Shared tooltip for a fund: family logo, ticker and name, category, 3Y return, standard deviation, net expense, assets, Morningstar stars, Lipper 1Y rank when known.

### 8.2 The charts

- **Summary tiles**: four tiles: Funds; Median 3-year return; Median net expense ratio; Total net assets (share classes, using the per-class figure so nothing double-counts).
- **Risk vs. return** scatter: x = 3-year standard deviation, y = 3-year return. All 216 drawn; funds in the criteria in the accent colour, others muted. Click a dot opens the fund; Shift+click toggles it in compare (ringed when picked).
- **Return vs. cost** scatter: x = net expense ratio, y = 3-year return. Same interactions.
- **Median 3-year return by category**: horizontal bars over all funds, sorted, coloured by category; click a bar to filter to that category (click again to clear); the active bar is highlighted.
- **Top 15 by 3-year return**: horizontal bars within the criteria, labelled "TICKER · Name" with family logos; click opens the fund; a tick box per bar adds to compare.
- **Morningstar stars card**: one row per overall rating (5★ to 1★ and not rated): fund count bar (gold), median 3Y return, median expense ratio, median standard deviation.
- **Lipper ranks card**: a 1Y / 5Y / 10Y switch. Each fund's Lipper total-return rank divided by its peer-group size, grouped into fifths; a cross-check against Morningstar 4–5 star funds. Data from `data/lipper.json`.
- **vs S&P 500**: a diverging row per calendar year (2017–2025): on the left, the share of funds that lagged the S&P 500 (amber gradient bar); in the middle, the year; on the right, the share that beat it (green gradient bar); then each year's top and bottom fund with stars. S&P years come from the year-end points of its 10-year growth series; fund years from `data/calendar_returns.csv`.
- **Beat calendar**: the last 12 months of trading days, each shaded by the share of funds in the criteria whose daily return beat the S&P 500 (five steps from empty to dark green, contribution-graph style). Drawn as an isometric 3D block view plus a flat week grid, with stats on either side (best day, streaks, share of days won). Loads every fund's 1-year growth file.
- **360° families** (dark poster): Morningstar categories as coloured arcs around a ring; one label per family per category with its share-class count; dashed curves join a family's labels across categories; hover traces a family (others fade over 0.3 s). Labels hide below 640px. See 8.3 for options.
- **Top families heat table**: the 20 largest families by net assets; per row rank, logo and name, then the median calendar-year return of their funds (one share class per portfolio) for the last 10 years plus YTD, shaded green (positive) to red (negative), then a grey total-assets bar and fund count. A scale key in the footer.
- **Dot matrix** (paper look, serif type): families as rows grouped into asset tiers A–D; columns are Morningstar category × Lipper peer group, with numbered category brackets above; circle area = share classes. A key of categories below.
- **50 largest** (dark navy poster): the 50 largest funds within the criteria (share classes merged by portfolio), packed as circles with area = total net assets, grouped by family; each family has a scalloped outline in its colour, a coloured marker and a name; each bubble shows the family logo, rank and assets; callouts on #1; a footnote gives the four biggest families' share; the footer links to the reference infographic (`ref/largest-bubbles-reference.jpg`). Click a bubble to open the fund.
- **Fund families grid**: one button per family (logo, fund count, median 3Y return), sorted by count; click searches for that family, click again clears.

### 8.3 360° chart options (Should)

Shared by the Charts-view radial and the holding page. Each is a toggle remembered in browser storage:
- **Show fund logos**: replace each family name with its white wordmark, sized by the image's aspect ratio.
- **Short logos (icon + name)**: with logos on, draw the square icon before the name instead.
- **Left-side labels point outward**: stop flipping the left half's labels (they then read upside down).
- **One label per fund**: label each SEC portfolio instead of each family (no dashed links in this mode); needs the holdings index for the ticker-to-portfolio map.
- **Larger labels when fewer items**: size labels to the gap between neighbours (up to 18px) and widen the label band.
- **Largest weight, largest label** (holding page): scale labels by weight in the holding, up to 24px.
- **Mark short positions** (holding page): a label turns orange and adds "short" when one of its funds is short the holding.

Interaction (Must): drag to spin the ring (mouse and touch; it coasts a little after a flick but not after a pause); the angle is kept across searches. When the funds change, the ring **tweens** from its last layout over 650 ms: families slide to their new angle, arcs resize, entering and leaving items fade, the centre count rolls. No tween under reduced motion. The chart text is not selectable. Label sizes are set as inline styles so a page-wide SVG text size rule cannot override them.

---

## 9. Fund page (`#/fund/{cusip}/{tab}`)

### 9.1 Header card

Two columns:
- Left: family logo (long and/or short per settings); fund name (h1) with a compare toggle on the right; a line "TICKER · Family · Category · CUSIP … · Source page ↗" (opens the provider's page in a new tab); a NAV box: NAV with as-of date and change (signed, coloured, with %), YTD (Daily) with as-of date, Overall Morningstar Rating stars.
- Right: "Morningstar Snapshot" with as-of date: four cells (Returns, Risk, Fees, Category Risk), each a Low…High word and a 5-step scale; the Morningstar category below.

A "‹ Back to results" link above returns to the last results URL.

### 9.2 Tabs (Must)

| Tab | Sections, in order |
|---|---|
| Summary | objective, strategy, hypo10k, averageAnnualReturnsVsBenchmark, details, top10Holdings, assetAllocation, countryDiversification, managerProfiles, portfolioData, similarFundPicks, risk, additionalDisclosures |
| Performance & Risk | averageAnnualReturnsVsBenchmark, quarterEndAverageAnnualReturns, cumulativeTotalReturnsPercentage, hypo10k, historicalYearReturns, historicalPerformanceInfo, mstarRiskAndReturns, volatilityMeasures, yield, taxEquivalentYield, risk |
| Composition | assetAllocation, top10Holdings, top10Issuers, top5Issuers, majorMarketSectors, styleMap, fixBoxStyleMap, geoDistribution, countryDiversification, currencyDiversification, creditQuality, maturity and duration distributions, and every other diversification breakdown the source has |
| Fees & Distributions | expensesFees, loads, deferredLoads, minimums, fundFeatures, shortTermRedemptionNote, pricing, priceHistoryByMonth, dividends, capitalGains, stockCommissions |
| Ratings | mstarRating, mstarRiskAndReturns, lipperRanking, fundPick |
| Holdings | the full SEC N-PORT portfolio (9.4) |
| Analysis | the provider's commentary documents (9.5) |
| All Data | every section from all three files, sorted by key, generic rendering, with the section key and "hidden on source page" where the source hides it |

Rules:
- A section is looked up in view-all, then summary, then header; empty sections are skipped.
- Sections the source hides (`showSection: false`) are skipped except on All Data (and the Morningstar rating, which is always shown).
- Section title: the source's display name (HTML stripped), else the key humanised. Show "as of" when the data has a date.
- Some sections are full width (growth chart, return tables, historical years, managers, risk, disclosures, price history, similar picks, strategy); the rest sit in a two-column grid.
- If a renderer throws, fall back to the generic one. Nothing is ever dropped: **unmapped fields are appended** below each formatted section.
- No detail files: "Detail data not downloaded for this fund. Run scrape.py."

### 9.3 Section renderers (Should)

Custom renderers for: expenses and fees, minimums, fund facts, pricing, portfolio data, fund features, loads (with the front-load sales-charge schedule by investment range), objective (text), style box (3×3 grid with the fund's cell filled), growth of $10k (line chart: fund, benchmark, category), average annual returns vs benchmark and the other period tables (periods in a fixed order: YTD daily, YTD, 1/3/6/9 months, 1/3/5/10 years, life; rows "before taxes", "after taxes on distributions", "after taxes on distributions & sale of shares"), historical year returns (grouped columns fund vs benchmark, real years), historical performance info, volatility measures, Morningstar risk and returns, Morningstar rating, Lipper ranking, details, manager profiles (no personal data beyond what the source shows), price history by month, dividends, capital gains. Breakdown sections (allocation, sectors, countries…) render as labelled bars. Everything else uses a generic key/value or list-table rendering.

### 9.4 Holdings tab

From `data/holdings_full.json`: positions sorted by absolute weight with type, short flag, value, CUSIP and stock ticker; an asset-type mix; a filter box (name, ticker or CUSIP); the first 200 rows, then "Show all". Each holding links to 360° by holding for that issuer. Report date and net assets are shown. A share class with no filing says so.

### 9.5 Analysis tab

The provider's commentary HTML documents (Investment Approach, Portfolio Manager Q&A / Quarterly Commentary, Quarterly Fund Review, Commentary Highlights, then any others), each in a **sandboxed iframe** styled with the page's theme variables, auto-sized to its content height via a posted message. Links to PDFs and images are rewritten to the local copies from `docs/manifest.json`. Only 3 of the 216 have documents; others say there is none.

---

## 10. Compare (`#/compare/{tab}`)

### 10.1 Picking (Must)

- Up to 5 funds (`tickers` in the URL wins and is saved). The add box suggests every known ticker (the 216 plus extra compare funds).
- `mode=3d` with nothing picked fills in the top 5 by 3-year return, one share class per fund.
- Heading: "Compare", "n of 5 funds", the add form (while under 5), "Clear all".

### 10.2 Growth chart

"Hypothetical growth of $10,000" card with:
- a 2D / 3D switch (remembered; 3D has a small flat cube icon);
- a period switch: YTD, 1 Yr, 3 Yr, 5 Yr, 10 Yr;
- benchmark toggles for the four indexes. Benchmarks have no YTD series: on YTD the chart uses their 1-year series and says so.
- Slot colours: funds use series colours 1–5; benchmarks 6–8 and a fourth.
- 2D: a line chart with a hover readout of every series at the date.

**3D ridge view (Should):** a dark (near-black) panel. One glowing line per fund (benchmarks dashed) over a floor grid, a MIN–MAX ladder, and a large readout of the hovered point. Drag to rotate. Camera buttons ease to standard views: Front, Side (time left to right), Top, Iso (45° round, 35° up), Reset, and turn 90° left or right. A size toggle (360px or 720px tall, remembered) and an engine toggle (WebGL or SVG, remembered; WebGL default). Neon palette for funds (blue, green, silver, red, violet) and a separate one for benchmarks.

### 10.3 Comparison table

Tabs: **Snapshot** (category, overall stars, category risk, NTF; average annual returns YTD daily to life; expense ratios) followed by the seven results tabs. Funds are columns, fields are rows, with the group headings. In each row the **best value is bold**: higher is better for returns, yields, Sharpe, assets, tenure; lower is better for expense ratios, standard deviation, minimum, turnover.

---

## 11. 360° by holding (`#/holding`)

### 11.1 Purpose

Type any holding (company, bond, future, swap counterparty, ETF name or CUSIP) and the 360° ring is redrawn with only the funds whose latest SEC N-PORT report holds it.

### 11.2 Layout

The ring on the left and a search panel to its right (above it below 1000px). With nothing typed, the ring shows every fund. Under the ring: a summary (logo, label, ticker, number of portfolios, total value) and a table of each portfolio's matching positions: fund, weight, value, long/short, report date.

The search panel also shows **Most held stocks**: a numbered table (#, stock, number of funds), the current pick highlighted.

### 11.3 Search behaviour (Must)

- Suggestions come from the search file (no need to load the 4 MB index until a holding is shown). Each suggestion is one holding group: logo, label, ticker, number of portfolios.
- Matching: by cleaned name, alias or ticker; an exact ticker ranks first; an exact alias ranks its company first.
- Picking a suggestion filters to exactly that group (`k=`). Pressing Enter on free text matches every holding whose name or title has a word starting with the text (`q=`).
- Names in the `notHeld` list (famous private companies) show as "private · no fund in the list holds it".
- Names filed in capitals are shown in the group's display label.
- Changing the search updates the page in place: the ring tweens (8.3), the summary and table fade in.

Labels on this page show share classes and the family's largest weight in the holding.

---

## 12. Alt lists

### 12.1 The list template (Must)

Every list page (All potential alts, EDGAR finds, Original 216, IPOs, and the template demo) is built the same way:
- The table header row sticks to the top of the scroller.
- **One pager**, sticky at the bottom of the window: "‹ Previous", page 1, two pages either side of the current, the last page, "…" gaps, "Next ›", then "Page N of M". The current page is reverse video. 100 rows a page, `page` in the URL (page 1 = no parameter). Changing a sort or filter goes back to page 1 and to the top.
- **Cells that hold more than they show** (Why, What the prospectus says): hovering shows everything in a box just above the cell (below if no room), max 460px.
- **Icon buttons have no border or background**: just a 16px line icon in muted colour that turns accent on hover.
- **Labels and icons for a column or panel go in one bar at its top**: label left (12px uppercase), icons right.
- **On/off options are toggle switches**, never plain checkboxes.
- Every column sorts when its heading is clicked (`sort`, `dir`); blanks always last; an accent arrow marks the sorted column.
- An "On this page" line above the table names the largest and smallest fund by net assets on the page.
- A CSV helper saves the current rows.
- A demo page `#/list-template` (not in menus) is a complete working list of the 216 funds, meant to be copied to make a new list.

### 12.2 All potential alts (`#/alts`)

Heading: the count at the chosen strictness (duplicates and closed funds left out while hidden), an intro sentence, an **Explain** button, and a fact row (registered funds, private funds, families, counts per source).

Controls:
- **Strictness** button bar (1–4, default 2, remembered). Each button's hover gives its rule:
  - 1 Any sign: everything.
  - 2 Likely: drops unlisted closed-end funds whose names say bond, income, preferred, dividend or plain stock with no alternative word; Form D "other" funds; funds found only by holdings under 40%.
  - 3 Strong: Morningstar category, two or more sources, or holdings model 40%+ (a Form D label alone is not enough).
  - 4 Morningstar: alternative-style category only (registered funds only).
  - Level rule (Must): category → 4; else 2+ sources or probability ≥ 0.4 → 3; else plain closed-end, Form D "other" alone, or holdings-only under 0.4 → 1; else 2.
- **Type** buttons with counts: Mutual fund, ETF, Interval fund, Closed-end fund, Private fund (with a sub-filter by Form D type: hedge, private equity, venture, other).
- **Source** filter (the six tags, each with a hover explanation).
- Search (name, firm, category, tickers).
- **One row per** Ticker (default) / Fund / Family. Ticker view repeats a fund's net assets across its classes and shows the class name after the fund name. Family view groups funds by family (private funds by their adviser; those with none are left out) and sorts by assets.
- Toggles: **Hide duplicates** (on; `dups=show` turns it off; a duplicate row says "duplicate of …"), hide closed funds (on), **Hide likely ordinary closed-end funds** (`plain=hide`), hide funds with no ticker.
- The menu count and the menu link follow the remembered strictness.

Columns: #, logo (fixed widths so columns do not shift between pages), Fund (name; tickers link to their fund page when in the 216, else to a web search), Fund family (hint), Net assets, **Source** (SEC or provider logo plus N-PORT / N-CEN / Form D / provider: where the net assets figure comes from; hint), Morningstar category (colour-tagged cell), **In 216?** (✓ when in the original list), **Found by** (source tags; the Morningstar tag is a white square tag; hover for meanings), **Why** (up to 4 reasons; a row whose reasons match the row above shows a ditto mark 〃; hover shows all).

Default sort: most sources first, biggest first within each. CSV download of the filtered rows.

Private funds show the amount raised and filing date under Why, no ticker and no net assets.

### 12.3 EDGAR finds (`#/edgar`)

The funds `edgar_alts.py` flagged, from `edgar/candidates.json`:
- Heading with count and Explain button; a fact row (series scored, test set, alternatives, cut-off, precision and recall at the cut-off).
- **Status** filter: New (not at the provider: the screen cannot see it), Alternative but outside our screen (mostly ETFs), In our 216, Wrong guess (Morningstar puts it elsewhere), All; each with a colour and count.
- **Strictness** bar: model chance 40%+, 60%+, 80%+, or Morningstar-confirmed alternative; hover shows the tested hit rate for each.
- One row per Fund / Ticker toggle; search.
- Columns: #, logo (matched by family, else by the first family name found in the fund or registrant name), Fund (name, registrant, tickers and status tag), Net assets, Source, **Chance** (the model's probability as %; hint says funds at the cut-off or more are listed), **Why it looks alternative** (reasons; the hint lists the signals and weights; hover shows all), Morningstar category, In 216?.

### 12.4 Original 216 (`#/original`)

The 216 share classes: #, logo, Fund, Ticker (Tickers in fund mode), Morningstar category (colour-tagged), Net assets, Source, 3-year return, Overall rating (stars). Search and sort. **One row per Fund / Ticker**: Fund merges the 216 classes into about 101 funds by family and portfolio assets, showing the best class's 3-year return. Explain button.

### 12.5 IPOs (`#/ipos`)

- Heading "N IPOs Fidelity took part in, YYYY–YYYY" (the provider's group is the subject here), Explain button, and a lead sentence saying this lists IPOs where its part was named, not all it bought.
- Fact row: IPOs shown, count per role, total raised.
- A stacked column chart of IPOs per year by role (each IPO counted once under its first role); click a year to filter, click again to clear.
- Role buttons with counts: All, Bought in the IPO, Owned before the IPO, Underwriter (role colours series 1–3); search company or ticker.
- Columns: #, Date (MM/DD/YYYY), Company (icon or a letter tile, name, SPAC tag, ticker or "no ticker found"), Listed on, IPO price, Raised, role chips, Fidelity interest (amount; * when it is a combined total for several investors; hint explains indications of interest are not binding), What the prospectus says (a disclosure with the passages, key phrases highlighted), Filing (form link and "all" documents link).
- Footer: the source, and how many filings were dropped and why.

---

## 13. Tools (`#/tools`)

### 13.1 Tools home

Four numbered cards (Alt recommender, Advisor wizard, Portfolio allocation, What if I had bought…) and a "What the data has, and what it doesn't" table: rows Which funds, Returns, Holdings, Asset mix, Fees, Taxes; columns Need, Have, Missing or rough. A link to the Things to know section on the tools.

Every tool page:
- loads `data/tools.json` first ("No tools data yet. Run tools_data.py." if missing);
- keeps its inputs in browser storage and redraws only its result area, so typing never re-routes or moves the scroll (Must);
- ends with a collapsible "What this tool can't know" box (orange left rule) listing the relevant limits: only the 216 funds; holdings are one mid-year snapshot; only long positions count as owning a stock; returns are month-end growth after expense ratio, before loads, fees and taxes, back to Oct 2016 at most; fees are today's; no tax figures; "rules of thumb and past numbers, not advice".

Per-fund facts used by the tools (computed once per ticker): screener fields (1/3/5-year return, net expense, Sharpe, stars, minimum, NTF, assets, inception), years of history, **maximum drawdown** from the monthly growth line, **correlation and volatility vs the S&P 500** from up to 60 monthly returns (needs at least 24), calendar 2022 return, fees from tools.json, and the fund a class belongs to (name up to "Fund"/"Portfolio", else with class words trimmed).

### 13.2 Alt recommender

Left panel (300px):
- **Holdings they want**: holding search; chips; toggle "Only funds that hold at least one".
- **Holdings to avoid**: holding search; chips; "Drop funds that hold them" / "Rank them lower".
- **Categories**: per category a three-way switch In / · / Out (In green, Out red); Reset link.
- **Funds they don't want to see**: ticker or family, as chips.
- **Limits**: max expense ratio; amount to invest; NTF only; one share class per fund (the cheapest they can buy at that amount, or up to a $100,000 minimum with no amount); leave out funds whose holdings are unknown.
- **Start over**.

Main: a **Rank by** switch: Balanced (3Y return 25%, Sharpe 30%, cost 20%, stars 10%, diversifier 15%), 3-year return, Risk-adjusted (Sharpe), Lowest cost, Diversifier (least like the S&P 500), Smallest losses.

Scoring (Must): each component is the fund's percentile rank in the remaining list (missing values get 0.3); weighted mean; with wanted holdings, the score is half the rank of total wanted weight and half the quality score; avoided holdings in "rank lower" mode subtract up to 0.5.

Results: fact row (funds that fit, left out, top pick); "Left out: reason n · …"; a table of the top 25 (or all): #, fund, category (tinted cell), 3 Yr, Sharpe, Net exp., Max drop, Min., Why (green/red/neutral reason tags: holds X n%, moves apart from stocks, low cost, under 3 years of history, minimum), Fit bar. Buttons: Show all, Compare top 4, Put the top 5 in the allocation tool (splits the amount evenly).

### 13.3 Advisor wizard

Eight steps with a numbered progress bar (steps after an unanswered one are disabled):
1. Goal (diversify, cushion crashes, steadier returns, add return, inflation protection);
2. What worries the client most;
3. Horizon;
4. Biggest fall they could sit through (5/10/20/30%);
5. Experience with alternative strategies;
6. Share of portfolio in alts (sets how many categories: under 5% → 1; 5–10% → 2; over 10% → 3);
7. Max yearly expense (1, 1.5, 2%, or no limit);
8. Amount, account type (taxable, traditional IRA/401(k), Roth), NTF only.

Each answer adds or removes points for the seven categories (each starts at 1). Some questions show a one-line "why we ask" citing regulator guidance.

Result:
- **Suggested mix**: a stacked bar of the top categories weighted by points, with dollar amounts; buttons Change answers, Open in allocation tool, Open in recommender (pre-filled).
- **Cover these with the client**: flags such as short horizon, over 20% in alts, new to alts, low loss tolerance with a volatile strategy, "alts are not a substitute for stocks", taxable account, 1% fee cap leaves few funds, a category whose typical worst fall exceeds the client's limit.
- Per category: plain-English description; typical correlation, worst fall, 2022 return, 3Y return and cost (medians, one class per fund); top 3 funds ranked by Sharpe 30%, cost 20%, 3Y 15%, smaller worst fall 20%, record length 15%, minus 0.5 per unmet answer; "n of m funds fit every answer".
- Why these categories: score table; the client's answers with edit links; a checklist "Before buying any of these, check"; links to the regulator sources.

### 13.4 Portfolio allocation

Rows of fund + amount (add by ticker or name; Example portfolio; Clear). Results:
- **By fund** and **By category** bars;
- **Asset classes, long and short**, shown apart (leverage and shorts push the provider's split over 100% or below zero);
- **Biggest holdings underneath**: look-through holdings weighted by amounts;
- **Overlap between funds**: pairwise overlap of holdings;
- yearly fee bill;
- **How this mix would have grown since <month>**: buy-and-hold from the first month every fund has data, not rebalanced, against the S&P 500.

### 13.5 What if I had bought…

Rows: fund, bought (month), starting balance, added each month, sold (month or empty), account, bought through (the provider's brokerage, or an adviser/fund company that charges the load). Four example portfolios as buttons; the first loads on a first visit.

Per row (Must):
- Walk month ends from purchase to sale: buy units at month-end values; transaction fee per purchase when bought at the brokerage without NTF; front load per the schedule when bought through an adviser (assumed waived at the brokerage, with a note); deferred sales charge on sale per its schedule when bought through an adviser.
- Track the expense ratio and 12b-1 cost (a twin that never paid the expense ratio gives the gross figure).
- Money-weighted annual return (IRR by bisection on monthly flows).
- The same flows into the S&P 500, the US Aggregate and the category average.
- Notes: data starts later than the purchase; below the fund's minimum; short-term redemption fee; expense ratios over 3% probably include shorting costs; taxable account taxes not taken out.

Results: a table with one row per holding and a total: Fund, Held (years), Put in, Worth, Gain, Return / yr (IRR), One-time fees, Expense ratio cost, Without fees, S&P 500, Bonds, Category avg., a **Value over time** chart (total and the S&P twin), and "How the fee figures work".

---

## 14. Things to know (`#/learn`)

One long explainer page (max width 900px) with a table of contents of square tabs; `#/learn/<section>` scrolls to a section. Sections:
1. What makes a fund an alternative fund (short answer, the usual signs, a quick test, liquid vs private, the Morningstar categories);
2. Telling if a fund is one (evidence ranked by strength, how the EDGAR model combines it, checking a fund by hand);
3. Morningstar (what it is, how the stars work, live counts of rated funds by star);
4. Why it matters;
5. Lipper and LSEG;
6. Competitors (rating and research services, with their icons);
7. SEC EDGAR and its fund filings;
8. Private funds: Form D and ADV;
9. Family vs share class;
10. Share classes;
11. Reading these funds (caveats);
12. The tools.

---

## 15. Project pages

### 15.1 Review (`#/review/{growth|build|space}`)

Three full-window views for periodic reviews, switched by a segmented control. Each sizes itself to the space left in the window (minimum 420px).
- **Growth**: headline numbers (216 at the start, funds on the list now, coverage growth ×); a log-scale step chart of funds on the list over time (216 → registered alts → plus Form D private funds, counted live without duplicates); a numbered lane of features shipped, placed at the creation time of each step's output file.
- **How it's built**: a column diagram: data sources → scripts → data files → pages. Hover a box to trace its data up and down stream; dashed lines are data files read back by a script; click a page box to open it.
- **The whole alt space**: a treemap of every potential alt by kind (mutual funds, ETFs, interval, closed-end, then hedge, private equity, venture and other private funds), area = fund count, duplicates out, true proportions; an outlined inset marks the original screen.

### 15.2 Notes (`#/notes`)

Two cards:
- **What's here**: a numbered list of each part of the project, one line each, linking to its page.
- **To do**: an add box (Enter adds), a numbered list with a toggle per item (done items struck through) and a delete ×. Every change saves the whole list with `PUT /api/todo`; a status line says "Saved to data/todo.json." or "Not saved: <error>".

### 15.3 Programme views (`#/programme/{progress|quality|advisors}`)

Three views of a fund-data onboarding programme. **All numbers are sample data** (the quality view uses a seeded random generator and invented fund names); the page says so. Each has a finding as its headline, a KPI strip, two-column panels, and an **Explain terms** button that opens a searchable plain-English glossary (this view's terms first).
- **Management progress**: funds onboarded vs a linear plan (area and dashed line), match-rate trend vs a 95% target, a field-completeness heat table by asset class, and a "decisions needed" list.
- **Data quality**: scraped vs system-of-record reconciliation: per-field tolerances, an AUM scatter on log axes with a ±1% band, match rate by source with days since scrape, a fund × field status grid (exact, within tolerance, mismatch, missing in scrape, missing in system), a review queue (accept scraped / keep system / investigate; in memory only) and a CSV paste-in (`fund,field,system,scraped,source`).
- **Advisor view**: an alternatives-sleeve slider (0–40%) in a 60/40 portfolio with illustrative return, volatility and correlation assumptions; return and volatility curves; a liquidity ladder; a private-equity J-curve of calls, distributions and net cash; fund tear sheets.

A standalone copy of these three views exists as a separate single HTML file under `ref/alts-views/`.

---

## 16. Data model, persistence and API

There is no database. Everything is files on disk, read by the browser over plain HTTP. Sizes are from the last full run.

### 16.1 Files the dashboard reads

| Path | Size | Shape |
|---|---|---|
| `data/screener.json` | 1.2 MB | list of 216 screener rows: `{<fieldGroup>: {…}}` for the 17 groups. Key fields: `fundInformation {cusip, ticker, legalName (may contain HTML), shortName, fundFamilyName, mstarCategoryName, mstarCategoryCode, mstarAssetClassName, inceptionDate (MM/DD/YYYY), loadIndictor, noTransactionFeeIndicator (Y/N), statusDescription, fundInvestmentTypecd, primaryBmkIndexCd}`; `totalNetAssets {netAssetAmountInMillions (per class), portfolioNetAssetAmountInMillions (shared)}`; numbers arrive as strings. |
| `data/funds/{cusip}/view-all.json` | ~100 MB for all | `{<sectionKey>: {subjectAreaName, subjectAreaData, showSection: bool, sectionDetails {name, code, suppressed, labels {CODE: {name, …}}}}}`, about 83 sections. |
| `data/funds/{cusip}/header.json`, `summary.json` | | same section shape; header adds `dailyInfo`, `mstarSnapshot`, snapshot sections; summary adds `similarFundPicks`. |
| `data/funds/{cusip}/docs/manifest.json` | | `{originalUrl: localFile}`. |
| `data/compare/growth/{TICKER}.json` | 5 MB for all | see 5.2. |
| `data/compare/benchmarks.json`, `extra_funds.json` | | see 5.2. |
| `data/lipper.json` | 32 KB | `{cusip: {group, asOf, rank1, rank5, rank10, count1, count5, count10}}`. |
| `data/calendar_returns.csv` | 68 KB | see 6.1. |
| `data/tools.json` | 376 KB | see 6.2. |
| `data/holdings_full.json` | 4.3 MB | `{source, issuers: [[name, title, cusip, assetCat, ticker]], series: {seriesId: {name, date, net, h: [[issuerIndex, pctOfNav, valueUsd, short0or1]]}}, ticker: {TICKER: seriesId}}`. About 39,700 issuers, 100 series. Holdings sorted by absolute weight. |
| `data/holdings_search.json` | 1.6 MB | `{source, portfolios, holdings, groups: [[key, label, searchText, portfolioCount, assetCat, logoFile, ticker]], gOf: [groupIndex per issuer], alias, notHeld}`. |
| `edgar/potential_alts.json` | 4.7 MB | `{modelCut, total, registered, duplicates, counts {source: n}, privateTypes {type: n}, formdQuarters[], funds: [fund], privateColumns: [cik, name, type, raised, filed, place, dupOf, adviser], advThrough, privateTypeNames {H,P,V,O}, private: [[…8 values]]}`. |
| `edgar/candidates.json` | 72 KB | see 5.3. |
| `data/ipos.json` | 144 KB | see 5.6. |
| `logos/manifest.json`, `logos/holdings/manifest.json`, `logos/ipo/manifest.json`, `logos/services/manifest.json` | | see 5.7. |
| `data/todo.json` | tiny | `[{text: string, done: bool, added: "YYYY-MM-DD"}]`. The only file the dashboard writes. |

`potential_alts.json` fund (registered) fields:
- `key: string`: series id, `C:<cik>` or `T:<ticker>`.
- `name: string`, `firm: string` (registrant), `family: string` (provider family, when known).
- `tickers: string[]`, `classes: {TICKER: className}`.
- `type: "Mutual fund" | "ETF" | "Interval fund" | "Closed-end fund"`.
- `assets: number | null` ($M), `assetsSrc: "N-PORT" | "N-CEN" | "Fidelity"`.
- `category: string`, `group: string` (Alternative, Nontraditional equity, Nontraditional bond, Commodities).
- `sources: string[]` in the order category, holdings, name, interval, closedend, privatefund.
- `why: string[]`, `prob?: number`.
- `dup?: string` (name of the kept row), `closed?: "YYYY-MM-DD"`, `lastReport?: date`, `noReport?: true`.

Private fund rows are compact arrays, `[cik, name, typeCode, raisedUsd, filedDate, place, dupOfName, adviser]`; the client expands them into the same shape as registered funds on load (type "Private fund", sources `["privatefund"]`, why built from type, amount and date) and computes each fund's strictness level once.

Files produced but not read by the dashboard: the CSVs in `data/` (except calendar returns), `data/flat/`, `edgar/features.csv`, `scored_all.csv`, `alt_candidates.csv`, `potential_alts.csv`, `report.md`, `fidelity_categories.json`, logs.

### 16.2 HTTP API

The server serves the project folder as static files. `GET /` (and `/index.html`) returns the dashboard page; the query string is ignored when mapping it (Must; a past bug served a directory listing for `/?v=2`).

Text files (html, json, js, css, svg, csv, txt, md) are gzipped when the browser accepts it, compressed once at level 6 and cached in memory until the file's modification time or size changes. Responses carry `Last-Modified`, `Vary: Accept-Encoding` and `Cache-Control: no-cache`; `If-Modified-Since` gets a 304.

Endpoints:
- `PUT /api/todo` with a JSON array body → writes `data/todo.json` atomically (temp file, then rename) → `204`. A body that is not a list → `400 {message}`.
- `POST /api/cib/focus` → asks the local launcher tool to focus this project's tile in the editing tool (19.4) → `200 {success: true, …}` or `502 {success: false, error}`.
- Any other PUT or POST → `404`.

### 16.3 Browser storage

All preferences live in `localStorage`, read with a fallback so blocked storage only loses preferences (Must).

| Key | Value |
|---|---|
| `fidrea.theme` | `auto` / `light` / `dark`. Applied by a tiny inline script in the head before first paint, to avoid a flash. |
| `fidrea.logoshow` | `{short: bool, long: bool}` (older `fidrea.logomode` is migrated). |
| `fidrea.compare` | JSON array of picked tickers. |
| `fidrea.cmpmode` | `2d` / `3d`. |
| `fidrea.bench` | JSON array of benchmark ids shown on the compare chart (default S&P 500 only). |
| `fidrea.subnav` | last submenu group opened. |
| `fidrea.tools.rec`, `.alloc`, `.whatif`, `.wiz` | each tool's inputs. |
| `resHold`, `holdCascade` | results holdings panel on; cascading bars. |
| `altsLevel`, `altsSrcFacts` | All potential alts strictness; whether its "about the sources" disclosure is open. |
| `c3dBig`, `c3dGL` | 3D chart size and engine. |
| `radialLogos`, `radialIcon`, `radialOut`, `radialByFund`, `radialFit`, `radialWt`, `radialShort` | 360° options (8.3). |

---

## 17. Live updates

None. The page does not poll or subscribe. After a scraper writes new files, reloading the page shows them; no server restart is needed (the gzip cache checks modification times). The todo list is re-read with `cache: no-store` each time the Notes page opens.

---

## 18. Visual design conventions

### 18.1 Principles

- **Square corners everywhere.** Pills, tags, chips, buttons, cards, inputs, tooltips, menus, pagers and scrollbar thumbs are square. Only toggle switches, status and category dots and swatches are round.
- **Numbered lists and zebra rows**: every list and table has a muted, right-aligned, tabular-figure row number; even rows use the zebra colour; hover uses the hover tint.
- **Thumb-only scrollbars**: transparent track and corner; a square thumb in the secondary text colour at 55% (85% on hover), 16px with a 3px transparent border, minimum 40px. Firefox gets the standard thin-colour properties only (Chromium ignores its pseudo-elements once those are set).
- **Every checkbox is a toggle switch** (one global rule): 28×16px track with 8px radius, muted when off and accent when on; a 12px white knob with a small shadow, sliding 12px over 0.15 s; disabled at 40% opacity; a 2px accent focus ring.
- **No decorative icons.** Icons are simple line drawings (2px or 1.8px stroke on a 24-unit grid) in the text colour: the settings gear, download arrow, 3D cube. Icon buttons have no border or background.
- **Labels and icons for a column or panel go in one bar at its top.**
- Calm motion: hover fades 0.15–0.3 s; tooltips fade 0.16 s; panels slide in over 0.28 s; all of it off under reduced motion.
- **Light, dark and auto theme** (auto follows the OS).
- Colours come from a validated data-visualisation palette (eight series colours, separate light and dark values).
- Poster charts (360° radial, 50 largest, dot matrix, 3D) keep their own fixed look in both themes.

### 18.2 Type

- System UI font stack throughout, body 14px.
- H1 22px semibold, letter-spacing −0.02em; H2 15px semibold; H3 13px semibold.
- Muted small text 12px; menu items 13px; submenu 12.5px; tables 12.5px with tabular figures; table headers in muted colour, weight 500, on the second surface.
- Summary tile values 26px; fact-row values 20–22px; NAV values 20px.
- Poster typography: 360° radial title 28px bold with a 44px extra-bold count; 50-largest poster uses a 170px serif numeral and condensed uppercase titles of 56px and 78px; dot matrix uses a serif at 22px.

### 18.3 Colour

**Light tokens:**
- page `#f4f5f6`; surface 1 `#ffffff`; surface 2 `#f9f9f9`;
- text `#191919`; secondary text `#666666`;
- grid `#e7e7e7`; axis `#c2c2c2`; border black at 12%; zebra `#f7f7f7`; hover `#eef4fc`;
- series 1–8: `#257de0` (also the accent), `#f47230`, `#00b894`, `#f2a600`, `#ee7fac`, `#008a17`, `#6a4ce2`, `#ec4647`;
- muted `#c9c9c9`; up `#006c10`; down `#c23334`; accent tint `#cce3fd`.

**Dark tokens:**
- page `#0b0b0b`; surface 1 `#191919`; surface 2 `#1f1f1f`;
- text `#efefef`; secondary `#9c9c9c`;
- grid `#303030`; axis `#474747`; border white at 12%; zebra `#1e1e1e`; hover `#1c2a3d`;
- series: `#338ced`, `#e76624`, `#00a888`, `#d28e05`, `#e24d8b`, `#0aac23`, `#9887ef`, `#eb6263`;
- muted `#4a4a4a`; up `#53c556`; down `#eb6263`; accent `#338ced`; tint `#1757ac`.

**Category colours:** the seven alternative categories, in alphabetical order, take `#1ba1e2`, `#f7a823`, `#e6157f`, `#8cc63f`, `#e2383f`, `#19b5a5`, `#a77bd8`. Other categories (on the alt lists) get a stable pick from a second palette of twelve, chosen by a hash of the name. Category cells pick black or white text by contrast.

**Chart-specific colours:**
- vs S&P 500: lagged bars amber `#f2a600` fading to 35%; beat bars green `#2ea043` from 35%.
- Beat calendar steps (light): `#ebedf0`, `#c6e48b`, `#7bc96f`, `#239a3b`, `#196127`; (dark): `#2d333b`, `#0e4429`, `#006d32`, `#26a641`, `#39d353`.
- Stars and the star-card bars: gold `#d29a00`. The Morningstar rating header uses its wordmark and red stars.
- 360° radial poster: background `#262729`, text `#e9eaec`, muted `#a3a6ab`, rule `#55575b`, negative note `#ff9e6b`.
- 50-largest poster: navy `#1b2940`, text `#eef1f8`, accent blue `#3f7fb5`, a twelve-colour family palette.
- Dot matrix paper: `#eeece7` with ink `#2d2b28` and rules `#d3d0c8`.
- 3D panel: `#0d0d12`.
- Holding monogram tiles by asset type: stocks blue `#3b6fd8`, bonds green `#2f8a5b`, asset-backed orange `#d0812a`, cash-like grey `#6b7380`.
- Tool limits box: a 3px orange (`#d0812a`) left rule on surface 2.
- IPO roles and EDGAR statuses use series colours (EDGAR "wrong guess" uses series 8, "in our 216" uses muted).

**Logos:** colour versions by default; a family whose wordmark is all light switches to the black version in the light theme, and one that is all dark switches to the white version in the dark theme. Families with no logo get a dashed placeholder with the first word of the name.

### 18.4 Components

- **Buttons**: 12px, 1px border, surface 1, padding 5×10px, hover tint; primary uses the accent fill.
- **Segmented control**: a bordered group of buttons (12px, 5×12px); the pressed one is reverse video (text colour fill, surface text). Small variant 3×8px at 11.5px.
- **Cards**: surface 1, 1px border, padding 14×16px. Cards holding tables drop their left and right borders.
- **Tabs**: 13px, 9×14px, a 3px accent bottom border on the current tab, semibold; the strip has an axis-coloured bottom line and scrolls sideways without a visible scrollbar.
- **Tables**: full width, collapsed borders, cells 7×10px (6px sideways on the results table), right-aligned numbers, left-aligned text, top-aligned, no wrapping except names. Group header row centred and semibold above column headers. Sortable headers change colour on hover; the sorted one is semibold.
- **Pager (results)**: 28px minimum buttons, current reverse video, disabled at 40%. **Pager (lists)**: sticky bottom bar on the page colour with a soft top shadow, 30px minimum links, "Page N of M" in muted text.
- **Fact row**: a wrap of small bordered boxes, each a 20–22px bold value over a 12px muted label.
- **Inputs**: 12.5px, 5×9px, 1px border, square; search fields 260px in filter bars.
- **Chips**: square, with a remove ×.
- **Tooltip**: see 4.6.
- **Menus**: see 4.3; rows on zebra stripes with a muted number column, a 3px accent left bar and tint for the current item.

### 18.5 Layout metrics

- Top bar padding 10×24px, gap 16px; main menu starts 108px after the brand.
- Page body padding 16/24/40px, max width 1600px (results and some pages full width).
- Results grid: 230px criteria + flexible + 400px holdings column; criteria and holdings sticky at 12px.
- Tool pages: 300px side panel + flexible; one column under 900px.
- Explain side panel `min(520px, 92vw)`.
- Fund header: two columns 1.4 : 1, gap 24px; logos 44px tall (wordmark up to 240px).
- Charts grid: two columns, 12px gap; tiles in four columns.
- Phone width (≤ 700px): the header menu wraps, cards go to one column, poster charts scale down, vs S&P rows stack. Under 900px the vs S&P "top and bottom fund" column drops under each row.

### 18.6 App mark

`favicon.svg`: on a 64-unit square, a thick rising polyline (three segments up and to the right) in `#257de0` with round caps, a dot at its end, and a baseline under it. Used as the favicon and the header brand mark.

---

## 19. Non-functional requirements

### 19.1 Local only, no auth

- The server binds to 127.0.0.1 only, on one port (the original uses 10576; pick an unused high port and record it in the machine's port registry). No login.
- It must never be exposed beyond localhost: it serves the whole project folder.
- The dashboard must be opened through the server, not as a file. If `data/screener.json` cannot be fetched, the page says: "Could not load data/screener.json (…). Open this page through ./startup-ui.sh rather than as a file."

### 19.2 Launcher convention

The project root has two files:
- **`startup-ui.sh`**, an idempotent launcher that sets the app name, port (default 10576, overridable by `PORT`), the start command (`python3 server.py`) and the log file (`server.log` in the project root), then sources the machine's shared startup helper (path overridable by an environment variable; default `<claude-config-dir>/skills/startup-ui/lib.sh`). The helper provides: no argument (start if down, then open the browser), `--status` (exit 0 when up), `--stop`, `--port`, `-f` (force restart), and `NO_OPEN=1` for headless callers. Do not re-implement these flags.
- **`startup-ui.notes.md`**: the first `PORT: <n>` line is machine-read. It also gives the URL, start/stop/status commands, the logo and its Ctrl+click jump, how the server starts (detached, standard library only, log file), the gzip behaviour, and the note that the page fetches data at runtime so refreshing data is "re-run the scraper, reload the page".

The server is started detached and logs to `server.log` (one line per request). A pid file in the project root is managed by the helper.

### 19.3 Configuration

| Setting | Where | Default |
|---|---|---|
| Server port | `PORT` environment variable | 10576 |
| Launcher helper path | environment variable | the shared helper under `<claude-config-dir>` |
| Launcher tool port (for the editing-tool jump) | `SLICKRUN_PORT` | 16012 |
| Scrape filters, delay, force | `scrape.py` flags | ALT, the seven categories, 0.7 s |
| N-PORT quarter, cut-off | `edgar_alts.py` flags | `2026q3`, best F1 |
| Holdings-model cut for the universe | `alt_universe.py --model-cut` | 0.1 |
| Form D and N-CEN quarters, later N-PORT quarters, Form ADV batch | constants in `alt_universe.py` / `adv_private.py` | four latest quarters; data through 2024-12-31 |

Should: move the hard-coded quarters, the ADV batch name and the project path into one config file.

### 19.4 Claude-in-Browser jump (machine convention)

Ctrl+click (Cmd+click) on the header logo jumps to this project's tile in the local editing tool:
- A capture-phase listener on the window cancels the whole gesture (pointer and mouse down/up, click, auxclick, contextmenu, since macOS turns Ctrl+click into a context menu), so no router or browser default sees it. Plain clicks are untouched. At most one jump per 500 ms.
- It calls `POST /api/cib/focus`; the server reads the launcher tool's token from a file in the user's config folder and asks the launcher tool (on its local port) to focus the tile for this project's folder. If that fails, the page posts directly to the editing tool's local "goto" endpoint with the folder (no-cors, fire and forget).
- The logo's tooltip gains "Ctrl+click: edit this app in Claude in Browser".
- The project folder must be configured, not hard-coded (the original hard-codes an absolute path in two places; use `<projects-root>/…` from config or derive it from the server's own location).

### 19.5 External data sources: risk and terms (Must)

- The provider's screener, fund detail and growth services are **undocumented**, found by reading its public pages' scripts. They can change or disappear without notice, and field names (including misspellings such as `loadIndictor`) may change. Keep all knowledge of them in one module, validate replies, and fail loudly with a clear message.
- Respect the provider's terms of use and robots rules before scraping, keep request rates low (about one request a second with jitter, exponential back-off), identify as a normal browser only if the terms allow automated access, and do not redistribute its data or branding. Its commentary documents are shown only from local copies, in sandboxed frames.
- SEC EDGAR: follow its fair-access policy: at most 10 requests a second, a descriptive user agent with **no personal contact details** in this project (a generic name), bulk data sets preferred over per-filing calls, and caching of everything downloaded.
- Favicon services, Wikipedia and Wikidata: low volume, cached, and their terms respected. Logos are third-party trademarks, shown for identification only.

### 19.6 Robustness

- The first render needs only the screener file; everything else loads lazily and each missing file shows a one-line "run this script" message rather than breaking the page (for example "No IPO data yet. Run python3 ipos.py.").
- Fund pages render even when a section renderer fails (generic fallback, error logged to the console).
- A stale async render never overwrites a newer route (check the current hash after each await).
- Text from sources is always HTML-escaped; legal names have their embedded HTML stripped.
- The todo write is atomic; a failed save is shown in the page.
- Scripts tolerate missing or malformed JSON files by treating them as empty and carrying on.

### 19.7 Performance

- First paint after about 1.5 MB of JSON (gzipped much smaller). Menu counts load 300 ms after the first page.
- The 4.7 MB alts list starts loading at once but is not awaited by other pages.
- The 4 MB holdings index loads only when a holding is actually shown; suggestions use the 1.6 MB search file.
- Lists render 100 rows at a time.
- three.js loads only when the 3D chart opens.
- Re-render on resize is debounced (150 ms).
- Full scrape about 40 minutes; EDGAR steps about 10 minutes plus downloads; `edgar/raw/` about 3.8 GB and can be deleted after a run.

---

## 20. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton, server and launcher.**
- The static server with `/` mapping, gzip cache and the todo endpoint.
- `startup-ui.sh` and notes, detached logging.
- The page shell: top bar, scroller, tooltip, theme switch, hash router, scroll keeping.

Exit: the app starts with the launcher and shows an empty Funds page.

**M2. Provider scrape and results table.**
- `scrape.py` screener and detail calls with resume, delays and retries.
- The results page: criteria, seven view tabs with grouped columns, sort, paging, CSV.

Exit: the 216 funds browse like the source.

**M3. Fund page.**
- Tabs, section lookup, generic and custom renderers, All Data, the header card.
- Analysis documents with local copies.
- `build.py` for CSVs, flat files and Lipper ranks.

**M4. Charts.**
- Tiles, scatters, category bars, top 15, stars, Lipper, families grid, one-chart-per-page routing and the Charts menu with thumbnails.
- vs S&P 500 and the beat calendar (needs growth series, M5 data).

**M5. Compare.**
- Growth series for funds and benchmarks; `--compare`.
- The tray, the Compare page, 2D chart, transposed table with best-value bold.
- Then the 3D ridge view (SVG first, then WebGL).

**M6. Logos.**
- Family wordmarks, processing, icons, the manifest, tone switching and the logo settings.

**M7. EDGAR model and EDGAR finds.**
- `edgar_alts.py` fetch, labels, features, score, report.
- The list template and the EDGAR finds page.

**M8. Six-source universe.**
- `alt_universe.py` and `adv_private.py`, duplicates, closed funds, private families.
- All potential alts with strictness, types, sources, per ticker/fund/family; Original 216; Explain panels.

**M9. Holdings.**
- `holdings_index.py`, `holdings_search.py`, aliases, holdings logos.
- Fund Holdings tab, results "Holds" filter and hover panel, 360° radial and 360° by holding with tweening and spinning.

**M10. Poster charts.** Heat table, dot matrix, 50 largest.

**M11. Tools.** `tools_data.py`, then recommender, allocation, what-if, advisor wizard.

**M12. IPOs.** `ipos.py`, `ipo_logos.py`, the IPOs page.

**M13. Content and project pages.** Things to know, Notes and todo, Review views, the second-line submenu, Programme views (sample data).

---

## 21. Known oddities not to copy

- The server serves the **entire project folder**, including scripts, logs, the pid file and the multi-gigabyte `edgar/raw/` downloads, with directory listings. Serve only the page, its scripts and styles, and the data folders the page reads.
- The project's absolute folder path is hard-coded in the server and in the logo-jump script. Derive it or read it from config.
- `edgar_alts.py --threshold` is declared as an integer, but cut-offs are fractions such as 0.4, so the flag cannot be used as intended. Make it a float.
- Quarters, Form D download roots, later N-PORT quarters and the Form ADV batch name are hard-coded constants, so a new quarter means editing code. Discover the latest published data sets instead.
- Foreign-currency notionals use a small fixed exchange-rate table. Use rates for the report date.
- The Review "Growth" lane uses hard-coded Unix timestamps for when each step's output file was created. Read file times, or record milestones in a data file.
- Private fund rows put the filing's place in the `firm` field when expanded in the client. Keep place and firm separate.
- Some Form D "amount sold" values are implausibly large (hundreds of billions). Flag or cap outliers rather than ranking by them.
- The README says the universe has "five sources" in places and "six" in others; the code has six. Keep one count.
- Several CSS rules are defined twice with different values (for example the fact-row style). Keep one definition per component.
- The page-wide rule that sets SVG text to 11px overrides SVG size attributes, so chart labels have to set sizes inline. Scope the base text size to non-chart text instead.
- Settings are in browser storage under two naming styles (`fidrea.*` and bare keys such as `resHold`, `radialFit`). Use one prefix.
- `tools.js` and several logo scripts are missing from the README's file table. Keep the file list complete.
- Summing `portfolioNetAssetAmountInMillions` over share classes double-counts (it once gave $391B instead of about $113B). Totals must use per-class assets or count each portfolio once.
