# Pipeline Inspector (VisualInspectorPipeline): product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

Pipeline Inspector is a local, single-user web dashboard that shows a multi-stage data pipeline working in real time. Records arrive from a few sources, pass through a chain of stages (ingest, parse, validate, dedupe, enrich, classify, embed, index, publish), and at each stage some of them are dropped for a named reason. The app makes that visible two ways:

- **Flow view** (`/`): a dark "terminal dashboard" poster. Four big cards (Source, Process, Store, Analyze) are joined by a glowing wire along which particles stream at a rate proportional to real throughput. Particles that get dropped turn amber and fall away. Under the cards sit four panels: recent events, a sample record, clickable "quick commands", and a per-phase health readout.
- **Bars view** (`/bars.html`): an editorial infographic. Each row is one stage (or one past run), drawn as a **diverging bar**: percent dropped grows leftwards in amber, percent passed grows rightwards in green. A side panel drills into the selected stage or run: counts, latency, drop reasons and sample dropped record ids.

Both views read the same live snapshot stream from the server. Both can also drive the pipeline: pause, resume, single-step, change speed, inject a fault into a stage, disconnect a source, reset.

In this version the pipeline is **simulated** by a server module. The design intent is that the simulator is a swappable adapter: anything that produces the same snapshot shape (section 6) can feed both views unchanged.

### 1.2 Users

- **The author / demo presenter.** Uses it to show, at a glance, where records leak out of a pipeline and how a fault in one stage ripples downstream. They poke at it live (inject a fault, drop a source) while talking.
- **Engineers building a real pipeline.** The target user once a real adapter replaces the simulator: they watch pass and drop rates, latency and drop reasons per stage.

There are no accounts, no auth and no multi-user features. Everything runs on localhost. Several browser tabs may be open at once; they all show the same server state.

### 1.3 Goals

1. Answer "how many records survive the pipeline, and where do the rest go?" in one look.
2. Make throughput *feel* live: motion on the flow view is driven by actual per-tick numbers, not a canned loop.
3. Let the presenter cause trouble on demand (faults, source outages) and watch it show up in every panel within one tick.
4. Keep the data source pluggable: one snapshot shape, one push channel, one control endpoint.
5. Zero dependencies and zero setup: one Node process, plain static files.

### 1.4 Non-goals

- Persistence. Nothing survives a server restart; history is in memory.
- Monitoring a real system out of the box. The real adapter is future work.
- Alerting, authentication, multi-pipeline support, configuration UI for stages.
- Mobile layouts beyond a single-column fallback.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Pipeline** | An ordered chain of **stages**. A record moves at most one stage per tick. |
| **Stage** | One step of the pipeline, such as Parse or Classify. It has an id, display name, **group**, a base pass rate, a base latency and a list of **drop reasons**. Counts: in, passed, dropped. |
| **Group (phase)** | The bucket a stage belongs to for the flow view: `source`, `process`, `store` or `analyze`. The flow view draws one card per group. |
| **Source** | Something that feeds the first stage: API, CSV, LOGS. Each has a share of arriving traffic, a running "in" count, a **status** and a short text **preview** of the latest thing it read. |
| **Source status** | CONNECTED (api), READY (csv) or TAILING (logs) while flowing; IDLE once the run stops accepting new records; RETRYING while disconnected. |
| **Tick** | One simulation step. At speed 1 a tick is 700 ms. The server pushes one snapshot per tick. |
| **Speed** | Multiplier on tick rate, clamped 0.25 to 8. Tick length = 700 ms ÷ speed. |
| **Run** | One batch of 90 ticks. New records are accepted for the first 81 ticks (90 minus the number of stages), then the pipeline drains. At tick 90 the run is summarised into **history** and a new run starts. |
| **Drop reason** | Why a record was dropped at a stage, such as "missing field" or "near dup". Counted per stage per run. While a fault is active, most drops are labelled "injected fault". |
| **Sample (dropped record)** | A record id plus reason, kept for roughly 15% of drops, newest first, at most 12 per stage. |
| **Fault** | An injected failure on one stage, lasting 18 ticks. Its pass rate falls to 25–50% of normal and its latency rises 2–4×. |
| **Source drop** | An injected outage on one source, lasting 14 ticks. It sends nothing and shows RETRYING. |
| **Series** | One point per tick (last 60 ticks): records arrived, records dropped, latency p50 and a 5–95% band, and per-phase flow counts. Drives rates and the sparkline. |
| **History** | One summary per completed run (last 30): ingested, delivered, dropped, duration and the **leakiest stage** (highest drop ratio). |
| **Yield** | delivered ÷ ingested for a run. |
| **Event** | A log line `{t, level, msg}` with level INFO or WARN. Last 40 kept. |
| **Snapshot** | The full state object pushed to clients (section 6). |
| **Adapter** | The module that produces snapshots. Here, the simulator. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** plain Node (ES modules) with the built-in `http` module. No npm dependencies at all. `package.json` only declares `"type": "module"` and a `start` script.
- **Client:** two static HTML pages with hand-written vanilla JavaScript and CSS. No framework, no build step.
- **Live updates:** Server-Sent Events (one unnamed `data:` message per snapshot).
- **Drawing:** HTML/CSS for cards and bars; inline SVG for icons, the sparkline and small charts; one `<canvas>` for the particle wire on the flow view.
- **Fonts:** JetBrains Mono everywhere as the mono face; Space Mono for flow-view display headings; Barlow Condensed for the bars view. The original loads these from a public web-font CDN; a rebuild should bundle them locally (section 14).

File layout (suggested; matches the original):
- `server.js`: HTTP server, SSE fan-out, control endpoint, static files, Claude-in-Browser jump.
- `src/sim.js`: the simulator, exporting one factory `createSim(emit)` that returns `{snapshot(), control(cmd)}`.
- `public/index.html`, `public/flow.js`, `public/flow.css`: flow view.
- `public/bars.html`, `public/app.js`, `public/style.css`: bars view.
- `public/favicon.svg`: the logo.
- `reference/`: two design reference images the views were styled after (not served, not used at runtime).
- `startup-ui.sh`, `startup-ui.notes.md`: launcher convention (section 14.2).

Runtime shape:
- One process on one port. On start it creates the simulator, pre-runs 12 runs instantly to seed history, then ticks on a timer.
- Every tick: step the simulation, build a snapshot, write it to every connected SSE client.
- A control request changes simulation state, reschedules the timer, and immediately pushes a fresh snapshot.

---

## 4. Information architecture

### 4.1 Pages

| URL | Page | Purpose |
|---|---|---|
| `/` | Flow view | Poster-style live flow: four phase cards, particle wire, bottom panels. |
| `/bars.html` | Bars view | Diverging bar chart by stage or by run, with a detail panel. |

Each page links to the other in its header: the flow view has a `[ bars view ]` link; the bars view has `[ flow view ]`. Both use the same favicon. Both have the `.brand` logo link at top left, which goes to `/` on plain click and jumps to Claude in Browser on Ctrl+click (section 11).

There is no client-side routing, no hash state and no stored preferences. Reloading a page loses only the bars view's selected stage/run and By stage/By run choice.

### 4.2 Shared behaviour

- Each page opens an `EventSource` on `/api/events` and re-renders everything on each message. The first message arrives immediately on connect (the current snapshot), so pages are never blank for long.
- Controls post to `/api/control` and do not wait for or use the response; the resulting state change comes back through the stream.
- Both pages must tolerate a snapshot before any data (zero counts, empty series) without errors.

---

## 5. The simulated pipeline

This section defines the simulator well enough to reproduce its numbers' behaviour. A real adapter would replace all of it but keep section 6.

### 5.1 Stages

Must have these nine stages, in this order:

| # | id | Name | Group | Base pass rate | Base latency (ms) | Drop reasons (in order of likelihood) |
|---|---|---|---|---|---|---|
| 1 | ingest | Ingest | source | 0.985 | 4 | unreadable, timeout |
| 2 | parse | Parse | process | 0.93 | 11 | bad encoding, truncated, unknown format |
| 3 | validate | Validate | process | 0.82 | 3 | missing field, type mismatch, out of range |
| 4 | dedupe | Dedupe | process | 0.71 | 6 | exact dup, near dup |
| 5 | enrich | Enrich | process | 0.95 | 38 | lookup miss, rate limited, timeout |
| 6 | classify | Classify | process | 0.64 | 52 | off-topic, low confidence, language |
| 7 | embed | Embed | store | 0.99 | 27 | too long, model error |
| 8 | index | Index | store | 0.997 | 9 | write conflict |
| 9 | publish | Publish | analyze | 0.992 | 5 | ack timeout, rejected |

So end-to-end yield is low (roughly a quarter), with Dedupe and Classify as the obvious leaks. That is the story the demo tells.

### 5.2 Sources

| id | Name | Share of arrivals | Flowing status | Preview format |
|---|---|---|---|---|
| api | API | 0.5 | CONNECTED | Two lines of a JSON object: `{ "event": "<event>",` / `  "value": <n> }` |
| csv | CSV | 0.2 | READY | A header line `id,product,amount` and two data rows |
| logs | LOGS | 0.3 | TAILING | A local timestamp line, then `INFO  <message>` |

Generated record fields (used for previews and the sample panel): `id: number` (a counter starting at 2001), `event: string` (one of purchase, view, signup, refund, search, add_to_cart), `value: number` (1–120, 2 decimals), `user_id: string` ("u_" plus 4 digits), `product: string` (book, pen, lamp, mug, cable, desk), `ts: string` (local time "YYYY-MM-DD HH:MM:SS"). Log messages are picked from: User login, Item viewed, Cart updated, Checkout start, Search query, Session end.

### 5.3 Per-run setup

When a run starts:
- Increment the run id. Record `tick = 0`, `ticks = 90`, `startedAt = now`.
- For each stage, draw this run's **base pass rate** as the table value ± up to 0.06 (uniform), clamped to [0.05, 0.999]. Reset counts, reasons, latency samples and dropped-record samples.
- Empty the inter-stage queues. Reset each source's "in" count.
- Log INFO "Run <id> started".

### 5.4 One tick

1. Advance the tick. The run is **open** while tick ≤ 90 − 9 = 81.
2. **Arrivals.** For each source: if open and not disconnected, it sends round(uniform(60,140) × share) records; else 0. Add to its "in" count. Set its status (RETRYING if disconnected, else IDLE if the run is closed, else its flowing status). If it sent records, with 50% chance refresh its preview from a fresh generated record. All arrivals join the first stage's queue.
3. **Stage processing, back to front.** Walk stages from last to first, so a record moves exactly one stage per tick. For each stage with n queued records:
   - Pass probability: with a fault, base × uniform(0.25, 0.5); otherwise base ± up to 0.05, clamped [0.05, 0.999].
   - passed = round(n × p), dropped = n − passed. Add to the stage's in/passed/dropped.
   - For each dropped record, pick a reason. With a fault, 70% are "injected fault". Otherwise pick from the stage's list with a bias toward earlier entries (index = floor(r^1.6 × count), r uniform in [0,1)). Count it. With 15% chance, also add a sample `{id, reason, t}` to the front of the stage's samples, where id is "rec-" plus a 6-character base-36 number. Keep at most 12 samples.
   - Latency: the stage's base latency, times uniform(2,4) if faulted. Add 6 samples of that × uniform(0.6, 1.9) to the stage's latency list (keep the newest 400) and to this tick's latency pool.
   - Passed records join the next stage's queue (or leave the pipeline after the last stage).
4. **Expire injections.** Each active fault and source drop counts down one tick. When a fault ends, log INFO "<stage id> recovered"; when a source drop ends, log INFO "<source id> source reconnected".
5. **Narrative events.**
   - Every 6th tick with arrivals: INFO "Ingested <n> records from <random source id>".
   - Every 7th tick when Index passed records: INFO "Wrote <n> rows to warehouse".
   - With 4% chance per tick: WARN "retrying batch (<1–3>/3)".
   - When Publish passed records this tick, generate a new **sample** record (the "just made it through" record).
6. **Series point.** Append `{t, in: arrivals, drop: drops this tick, p50, lo (5th percentile), hi (95th percentile) of this tick's latency pool, flow: {source: Ingest passed, process: Classify passed, store: Index passed}}`. Keep the last 60.
7. **End of run.** At tick 90, append a history entry: ingested = Ingest's in; delivered = Publish's passed; dropped = ingested − delivered; durationMs = tick × 700 ÷ current speed; worst = the name of the stage with the highest dropped ÷ in. Keep the last 30. Log INFO "Run <id> complete · <delivered> delivered". Start a new run.

Percentiles: sort values ascending and take the element at floor(q × length), capped at the last; 0 for an empty list.

### 5.5 Start-up seeding

On creation the simulator starts run 1 and immediately executes 12 × 90 ticks without waiting, so history holds 12 finished runs and run 13 is live at tick 0. It then clears the series and keeps only the last 6 events, so the UI does not open on a wall of seed noise. Then the timer starts.

### 5.6 Timer

A single self-rescheduling timeout of 700 ÷ speed ms. Each firing steps, emits a snapshot, and reschedules. When paused the timer is not rescheduled. Every control call clears and reschedules it.

### 5.7 Controls

| action | Parameters | Effect | Event logged |
|---|---|---|---|
| pause | – | Stop ticking. | INFO "Pipeline paused" |
| resume | – | Resume ticking. | INFO "Pipeline resumed" |
| speed | value: number | Set speed, clamped 0.25–8; non-numbers become 1. | – |
| step | – | Run exactly one tick now (works while paused). | – |
| fault | stage?: stage id | Fault that stage (random if omitted) for 18 ticks; re-faulting restarts the count. | WARN "fault injected in <id>" |
| drop_source | source?: source id | Disconnect that source (random if omitted) for 14 ticks. | WARN "<id> source disconnected, retrying" |
| reset | – | Clear history and series, set the run counter to 0 and start run 1. Events and the sample are kept. | INFO "Run 1 started" |

After any control, reschedule the timer and push a snapshot to all clients immediately. Unknown actions do nothing except that push.

---

## 6. The snapshot (adapter contract)

The one data shape both views consume. A real adapter Must produce exactly this; extra fields are ignored.

Snapshot:
- `running: boolean`: false when paused.
- `speed: number`: current multiplier.
- `tickMs: number`: current tick length in ms (700 ÷ speed). Used to turn per-tick counts into per-second rates.
- `now: number`: server time, epoch ms.
- `run: {id: number, tick: number, ticks: number, startedAt: number}`.
- `stages: Stage[]`, in pipeline order.
- `sources: Source[]`.
- `series: SeriesPoint[]`: oldest first, at most 60.
- `history: RunSummary[]`: oldest first, at most 30.
- `events: Event[]`: oldest first, at most 40.
- `sample: object | null`: one record that just reached the end, shown as JSON. Any flat object of strings and numbers.

Stage:
- `id: string`, `name: string`, `group: "source" | "process" | "store" | "analyze"`.
- `in: number`, `passed: number`, `dropped: number`: counts for the current run.
- `p50: number`, `p95: number`: latency in ms over the stage's recent samples.
- `reasons: {[reason: string]: number}`: drop counts for the current run.
- `samples: [{id: string, reason: string, t: number}]`: newest first.
- `fault: boolean`: a fault is active.

Source:
- `id: string`, `name: string`, `in: number`, `status: string`, `preview: string[]` (lines).

SeriesPoint:
- `t: number`, `in: number`, `drop: number`, `p50: number`, `lo: number`, `hi: number`.
- `flow: {source: number, process: number, store: number}`: records that passed a representative stage of each phase this tick (Ingest, Classify, Index; see 5.4 step 6).

RunSummary:
- `id: number`, `ingested: number`, `delivered: number`, `dropped: number`, `durationMs: number`, `worst: string` (stage name).

Event:
- `t: number`, `level: "INFO" | "WARN"`, `msg: string`.

Rules the views rely on:
- Stages within one group are contiguous, and each of the four groups has at least one stage.
- The first stage's `in` is "records ingested"; the last stage's `passed` is "records delivered".
- The flow view draws one source card per source and has icons for ids `api`, `csv`, `logs` (others fall back to the API icon).

---

## 7. Flow view (`/`)

### 7.1 Layout

A single framed page, max 1680px wide, centred with a 10px margin, with a 1px border; at least the window height minus 20px. Top to bottom:

1. **Top bar** (one line).
2. **Hero** (title block).
3. **Flow row**: four cards with three connectors between them, and the particle canvas laid over the whole row.
4. **Bottom panels**: four columns.
5. **Status bar** (one line).

### 7.2 Top bar

Left to right, letter-spaced 0.08em, 13px:
- Brand: the 28px logo and "PipeInsp" in cyan, linking to `/`.
- A dim "::" then "DATA PIPELINE v0.1.0".
- `[ bars view ]` link (muted, cyan on hover).
- Spacer.
- A clock: local "YYYY-MM-DD HH:MM:SS", updated every second, in tabular figures.
- A vertical 1px separator.
- System status: "SYS:ONLINE" in green, or "SYS:DEGRADED" in amber when any stage is faulted or any source is RETRYING.

### 7.3 Hero

A three-column grid (flexible, 230px, 300px):
- **Headline** "WHEN DATA STARTS MOVING" in the display face, bold, white, size clamp(34px, 4.1vw, 66px), letter-spaced 0.07em, with a faint cyan offset shadow. Below it: "A live view of how data flows from input to insight."
- **Motto**: "DATA IN MOTION / BUILDS A BRIGHTER / TOMORROW." on three lines, 13px, with a short 18×2px cyan dash under it.
- **Mark**: separated by a left border; "Pipeline Inspector" in 28px display type, and a live line "Run NN · tick t/90", plus " · PAUSED" when paused. The run number is zero-padded to two digits.

### 7.4 Cards

Each card: a number ("01"–"04", cyan, extra bold, 19px), a title (display face, clamp(20px, 1.9vw, 30px)), and a small right-hand tagline in muted 11px capitals on several lines. A card is marked **degraded** (amber border and faint amber inner glow) when its group has a faulted stage; the Source card is also degraded when any source is RETRYING.

**01 SOURCE** ("BRING IN / THE WORLD"):
- One sub-card per source, stacked, each 88% of the card width, at least 108px tall: a 58px line icon (API: a browser window; CSV: a document with ruled lines; LOGS: a document with shorter last line), the source name, its preview lines (pre-formatted, 12px, clipped), and a status line with a glowing dot (green when flowing, amber when RETRYING, grey and no glow when IDLE).
- The source's cumulative "in" count sits in the top-right corner of its sub-card, muted 11px.

**02 PROCESS** ("CLEAN / TRANSFORM / VALIDATE"):
- A dashed-border icon box with two interlocking gears that rotate (6 s and 4 s per turn, the second reversed). The gears stop when paused.
- **Stage chips**: one small chip per process stage: "<id> <pass%>" with the percentage in cyan (or "--" before any input). A faulted stage's chip is amber. Each chip links to `/bars.html`, and its tooltip reads "<Name>: <in> in, <dropped> dropped".
- Decorative command lines: `$ run_etl`, `$ validate`, `$ transform --schema v2`.
- **Status box** (aligned key/value lines):
  - Status: RUNNING (green), DEGRADED (amber, when a process stage is faulted) or PAUSED (grey).
  - Records In: the first process stage's in.
  - Records Out: the last process stage's passed.
  - Errors: the sum of dropped across process stages.
  - Duration: tick × tickMs as HH:MM:SS.
- **Note line**:
  - with a fault: an amber "!" badge, "WARN: fault in <stage name lowercased>", and under it "<n>% dropped at this stage";
  - otherwise, if the event log holds any WARN: the badge, "WARN: <latest WARN message>" and its timestamp;
  - otherwise a green dot and "OK: all checks passing".

**03 STORE** ("PERSIST / FOR WHAT'S / NEXT"):
- A dashed icon box with a database cylinder. A translucent fill inside the cylinder rises with the store phase's delivered count: height min(70, 70 × out ÷ 4500) in a 70-unit-tall vessel, animated over 0.6 s.
- Command lines: `$ ingest --source api`, `$ INSERT INTO warehouse ...`.
- Status box:
  - Status: WRITING (green, when the store flow this tick is non-zero), IDLE (grey) or DEGRADED (amber, store stage faulted).
  - Table: "events" (fixed).
  - Batch: this tick's store flow, "<n> rows".
  - Latency: the sum of the store stages' p50 × 8, in ms (a display scaling, see section 16).
  - Last: the snapshot time.
- Note: green dot "OK: commit complete", or amber dot "WARN: write errors in <stage>"; under it a JSON-ish line `{"rows": <store out>, "status": "ok"|"retry"}`.

**04 ANALYZE** ("TURN DATA / INTO INSIGHT"):
- A solid-border icon box drawing a window with three title-bar dots and up to six bars: the yields of the last 5 finished runs plus the current run's yield so far (Publish passed ÷ Ingest in). Bars are scaled to the largest value, at least 4 units tall, and animate over 0.6 s.
- Command lines: `$ export_report`, `$ SELECT * FROM events;`, `$ analyze --last 24h`.
- Status box: Status QUERY READY (green) or STALE (amber when faulted); Rows Scanned = analyze out; Insights = floor(out ÷ 260); Duration = p50 ÷ 4 shown as seconds with one decimal; Last Run = snapshot time.
- Note: green dot "SYNCED" (amber "LAGGING" when faulted), a mini bar chart of the same six yields (4px-wide cyan bars, height max(3, yield × 55) px), and "<n> insights generated".

The status boxes and notes are partly theatre. A rebuild should keep the labels and layout but may compute more honest numbers (section 16).

### 7.5 Connectors

Between cards, a 92px column with a label, a "→" arrow and a live rate:
- after Source: "DATA IN", rate from the series `in`;
- after Process: "TRANSFORMED", rate from `flow.process`;
- after Store: "STORED", rate from `flow.store`.

Rate = average of the last 4 series points × 1000 ÷ tickMs, shown as "<n> evt/s"; values of 1000 or more show as "<x.x>K evt/s". Before data: "-- evt/s".

The label block is positioned vertically so that it sits just above the wire (its top is the wire's y minus 82px, relative to the connector, not less than 0). It is recomputed every animation frame.

### 7.6 The particle wire (canvas)

A canvas covers the whole flow row, above the cards' backgrounds but under the icon boxes and connector labels, and ignores the pointer. It is sized to the row in device pixels and redrawn every animation frame.

**Geometry**, measured every frame from the live layout:
- The wire's y is the vertical centre of the Process icon box.
- The merge point M is 4px right of the Source card's right edge, at that y.
- One cubic Bézier from the right-centre of each source sub-card to M, with control points at 55% and 45% of the horizontal distance (so each curve leaves and arrives horizontally).
- Segment A: straight from M to the Process icon's left edge.
- Segment B: Process icon's right edge to the Store icon's left-centre.
- Segment C: Store icon's right edge to the Analyze icon's left-centre.

**Static wire:** every path is drawn as a dotted track (3px squares every ~9px) plus a thin 1.2px line, in cyan (#48f0d2) at about 38% alpha (line at about 21%), with a 6px cyan glow.

**Particles:**
- Spawn rate per path is proportional to throughput: each frame adds dt × (average records per tick on that path, from the last 4 series points) × (1000 ÷ tickMs) ÷ 18 to an accumulator, and a particle is emitted for each whole unit. Source particles use the `in` series; B uses `flow.process`; C uses `flow.store`.
- A source particle picks a random source that is flowing (not RETRYING or IDLE) and travels its Bézier then segment A. B and C particles travel only their segment.
- Each particle moves at 170–230 px/s. dt is capped at 50 ms per frame.
- Source particles are marked as **dropped** with probability 0.6 × (process phase dropped ÷ in). A dropped particle, once past 55% of its final segment, turns amber (#f2a531, 4px), fades out linearly to the end and sinks up to ~13px.
- Normal particles are 5px pale-cyan squares with a 12px cyan glow.
- At most 600 particles; the oldest are discarded.
- When paused nothing spawns and all particles freeze in place.

Below 1250px wide the canvas is hidden and not measured (section 7.9).

### 7.7 Bottom panels

Four columns (1.3fr, 1fr, 1.15fr, 1.1fr), separated by vertical lines, each with an underlined 13px heading letter-spaced 0.1em. All lists are zebra-striped with a very faint cyan tint on odd rows.

**RECENT EVENTS (LIVE)** (with a cyan "+" before it): the last 6 events, oldest first. Columns: timestamp (150px), level (44px; WARN in amber), message (ellipsised). Rows newer than the newest one already shown flash with a cyan tint fading over 1.2 s.

**SAMPLE DATA**: the snapshot's sample record pretty-printed as JSON, two-space indent. Keys in near-white, strings in pale cyan, numbers in cyan. Stays at its last value when a snapshot has no sample.

**QUICK COMMANDS · click to run**: six clickable lines, each "command" on the left and a muted "# comment" on the right. Clicking one sends its control and flashes the line (0.8 s).

| Line | Comment | Control |
|---|---|---|
| `$ pause` (when running) or `$ run_etl` (when paused) | "# hold the pipeline" / "# resume the pipeline" | pause / resume |
| `$ step` | "# advance one tick" | step |
| `$ inject_fault --stage <id>` | "# break a stage" | fault on that stage |
| `$ disconnect --source api` | "# drop a source" | drop_source api |
| `$ speed <next>x` | "# now <current>x" | speed to next in 1 → 2 → 4 → 8 → 1 |
| `$ reset` | "# clear run history" | reset |

The fault target starts at `classify`; after each fault click it moves three stages forward through the stage list (wrapping), so repeated clicks break different stages. If the current speed is not in the cycle (for example 0.5 set from the bars view), the next speed is 1. The list is only re-rendered when its text changes, so the flash is not cut short.

**PIPELINE STATUS**: four rows, one per phase. Columns: name (74px), an ASCII bar `[||||||||  ]` of 10 cells, the percentage, and a status with a dot.

| Row | Percentage | Status |
|---|---|---|
| SOURCE | share of sources not RETRYING | CONNECTED or RETRYING |
| PROCESS | with a fault: the faulted stage's pass %; else 98–100 (cycles with the tick) | RUNNING, DEGRADED or PAUSED |
| STORE | with a fault: the faulted stage's pass %; else 100 | the Store card's status |
| ANALYZE | 60 when faulted, else 100 | QUERY READY or STALE |

Below 90% a row's bar and status turn amber. PAUSED and IDLE statuses are grey with an unlit dot; otherwise green.

### 7.8 Status bar

"MOVE DATA. CREATE OPPORTUNITY." on the left (muted, letter-spaced 0.12em). On the right a second clock, a separator, and the **overall status** in bold:
- "DEGRADED: <stage id> fault" or "DEGRADED: <source id> source down" (amber), when anything is faulted or down (a stage fault is named first);
- otherwise "ALL SYSTEMS OPERATIONAL" (green), or "PIPELINE PAUSED" (grey) when paused.

### 7.9 Narrow screens

Below 1250px: the flow row becomes one column with 26px gaps; connectors lay out horizontally and centred; the canvas is hidden; the bottom panels become two columns; the hero becomes one column.

---

## 8. Bars view (`/bars.html`)

### 8.1 Layout

A page max 1320px wide, centred, padded 18px top and 28px sides, at least full height. Top to bottom: header, controls row, body (chart plus detail panel), footer band. The page background is a faint 54px grid with small dots at the intersections.

### 8.2 Header

A two-column grid (flexible, 400px):
- **Brand** across both columns: the logo and "PIPELINE INSPECTOR" (muted, uppercase, 15px, letter-spaced), then a `[ flow view ]` link.
- **Headline**, two lines: "How Many Records" (light weight, 52px) and, indented 52px, "Survive the Pipeline?" (bold, 76px). Line height 0.95.
- **Sparkline** figure (right column, bottom-aligned), section 8.5, with a legend underneath: a green swatch "records in / tick", an amber swatch "dropped / tick", a grey block "latency band".

### 8.3 Controls row

16px, wrapping, left to right:
- **By stage / By run** segmented toggle. Default By stage.
- **Pause / Resume** button (label follows `running`).
- **Step** button.
- **Speed** select: 0.5, 1 (default), 2, 4, 8. Sends `speed` on change.
- **Fault** select: "random stage", then every stage name (filled once, from the first snapshot).
- **Inject fault** button (amber text and border): faults the selected stage, or a random one.
- **Reset** button.
- Right-aligned **run info**: "Run <id> · tick <t>/<ticks>" and a 120×4px progress track whose green fill is tick ÷ ticks (0.3 s transition).

### 8.4 The diverging bar chart

**Column heads:** a full-bleed row with "% Dropped" (amber, right-aligned) and "% Passed" (green), 38px, split by a 2px vertical divider that drops 10px below the head's bottom rule.

**Rows:** each row is a three-column grid (flexible, 160px label, flexible), 50px tall, with rounded 6px corners. Even rows have a faint white tint; hover tints more; the selected row has a stronger tint and a 1px outline.

Each side holds a 32px-tall bar:
- **Left bar** grows from the centre leftwards; width = dropped %. Gradient from amber at the outer end through a darker amber to near-black at the centre. **Hot** rows use a yellow ("amber-hot") gradient instead.
- **Right bar** grows from the centre rightwards; width = passed %. Gradient from near-black at the centre to green at the outer end.
- Each bar has a minimum width of 64px so its label always fits, and carries a **pill** at its outer end: the whole-number percentage, bold 25px, dark text on the bar's solid colour.
- Widths animate over 0.55 s with a soft ease-out curve.

**Label column:** centred, 26px, ellipsised. Stage rows prefix a muted two-digit number ("01"). Under the label, a small monospace sub-line, with an optional yellow tag.

**By stage** (one row per stage, in order):
- dropped % = dropped ÷ in; passed % = 100 − dropped %, or 0 when in is 0.
- Sub-line: "<in> in", or "idle" before input.
- Hot when the stage is faulted or dropped ≥ 50%. Tag "FAULT" when faulted.

**By run** (up to 14 rows): the most recent finished runs, plus a live row for the current run once it has input. Live row: ingested = Ingest in, delivered = Publish passed.
- Label "Run NN". dropped % = (ingested − delivered) ÷ ingested.
- Sub-line: "<delivered> out", or "in flight" for the live row with tag "LIVE".
- Hot when dropped ≥ 85%.

Rendering rule: rows are rebuilt only when the set of row keys changes. A rebuilt row starts at zero width and grows to its value on the next frame; otherwise existing bars animate from their previous widths. Clicking a row selects it (stage rows always; run rows only for finished runs).

**Footnote** under the chart (17px, light, muted, max 620px):
- By stage: "Live run <id>: <ingested> records ingested, <delivered> delivered so far. Each row is one stage's drop vs pass rate on the records that reached it. Simulated data from `src/sim.js`."
- By run: "Each row is one full run: share of ingested records that never reached Publish, vs end-to-end yield. Simulated data from `src/sim.js`."

A rebuild with a real adapter should make the "Simulated data" clause reflect the actual source.

### 8.5 Sparkline

An SVG, 380×150 units stretched to the figure width, 150px tall, overflow visible:
- The x axis has max(points, 24) slots, right-aligned, so a short series grows in from the right.
- **Latency candles** (own scale, max = largest `hi`): for each point a 1px grey wick from `lo` to `hi` and a 4×12 grey body centred on `p50`.
- **Records in** (green, 1.8 stroke) and **dropped** (amber, 1.8 stroke) polylines on a shared scale whose max is at least 160. Each ends in a small arrowhead of its colour.
- Top-right text: "<in> in · <drop> dropped" for the last point, 12px mono, muted.
- Fewer than 2 points: draw nothing.

### 8.6 Detail panel

A 360px column with a left border. It always shows something: if nothing is selected it selects the first stage (By stage) or the latest finished run (By run).

**Stage detail:**
- Title: stage name (34px).
- Sub-line: "Run <id> · stage <i> of <n>", plus " · fault active" in yellow.
- **KPI strip**: three cells in a bordered 8px-rounded box with 1px gaps: In, Passed (green), Dropped (amber). Numbers 26px tabular, labels uppercase 13px.
- **Latency**: "p50 <x.x> ms" and "p95 <x.x> ms".
- **Drop reasons**: numbered, zebra list sorted by count descending. Each item shows the reason, a 6px amber bar whose width is relative to the top reason (0.5 s transition), and the count. Empty: italic "No drops yet".
- **Recent dropped records**: up to 8 samples in monospace: record id and reason in amber. Empty: "None sampled".
- **Inject fault here** button (amber outline).

**Run detail:**
- Title: "Run NN". Sub-line: "<seconds with 1 decimal> s run time".
- KPI strip: Ingested, Delivered (green), Dropped (amber).
- **Yield**: "this run <x.x>%", "avg <x.x>%" (mean yield over all history), and the difference in points with a sign, green if at or above average, amber if below.
- **Leakiest stage**: the worst stage name at 22px.
- **Recent runs**: the last 8 runs, newest first, numbered: "Run NN" and its yield %.
- With no history: "No completed runs yet".

Section headings inside the panel are 15px uppercase, letter-spaced 0.1em, muted.

### 8.7 Footer band

A full-bleed green band (#3f9f7e), white bold 18px: the logo (forced white) and "Pipeline Inspector" at 22px, a thin divider, "Where records tell the story", and on the right a dark translucent rounded pill showing the stream state: "connecting" at load, "live · sim" once the stream opens, "reconnecting" on any stream error.

### 8.8 Narrow screens

Below 1100px: the header becomes one column and the sparkline is hidden; the body becomes one column and the detail panel loses its left border and indent; the bold headline line shrinks to 56px with no indent.

---

## 9. Interaction summary

| Action | Flow view | Bars view | Server effect |
|---|---|---|---|
| Pause / resume | Quick command line 1 | Pause/Resume button | pause / resume |
| Single step | `$ step` | Step | step |
| Speed | `$ speed Nx` (cycles 1, 2, 4, 8) | Speed select (0.5–8) | speed |
| Fault a stage | `$ inject_fault --stage <id>` (rotating target) | Fault select + Inject fault; or Inject fault here in stage detail | fault |
| Drop a source | `$ disconnect --source api` | – | drop_source |
| Reset | `$ reset` | Reset | reset |
| Drill into a stage | Click a process chip (goes to the bars view) | Click a row | – |
| Switch view | `[ bars view ]` | `[ flow view ]` | – |

Every control's effect is visible in all open tabs within one push, because the server broadcasts a snapshot right after handling it.

---

## 10. Server, persistence and HTTP API

### 10.1 Persistence

None. All state lives in the simulator's memory and is rebuilt (with fresh seeded history) on every start. There is no database, no config file and no browser storage.

Files the app writes at runtime are only those of the launcher convention: `server.log` (server stdout/stderr) and a pidfile kept by the shared launcher library.

### 10.2 HTTP API

All JSON endpoints answer `content-type: application/json`. There is no auth and no CORS handling.

**Live stream:**
- `GET /api/events` → `text/event-stream`, `cache-control: no-cache`, `connection: keep-alive`.
  - On connect, immediately send one message with the current snapshot.
  - Then one message per tick and one after every control call.
  - Messages are unnamed: `data: <snapshot JSON>` followed by a blank line.
  - The client is dropped from the broadcast set when its connection closes.

**Snapshot:**
- `GET /api/snapshot` → the snapshot (section 6). Also the launcher's health-check path.

**Control:**
- `POST /api/control` with body:
  ```
  { action: "pause" | "resume" | "speed" | "step" | "fault" | "drop_source" | "reset",
    value?: number,       // speed
    stage?: string,       // fault target stage id
    source?: string }     // drop_source target source id
  ```
  → `{ ok: true }` always (an unparseable body is treated as `{}`). Effects per section 5.7.

**Claude-in-Browser jump** (section 11):
- `POST /api/cib/focus` → `{ success: true, ... }` (whatever the launcher service returned) or `502 { success: false, error }`.

**Static files:**
- Any other path serves a file from `public/`; `/` maps to `index.html`.
- Content types: `.html` (utf-8), `.js`, `.css`, `.svg`; anything else `application/octet-stream`.
- The normalised path must stay inside `public/`, else 403. Missing files: 404 with body "not found".
- No caching headers.

### 10.3 Swapping in a real pipeline

The adapter boundary Must stay this narrow:
- a factory that takes an `emit(snapshot)` callback and returns `snapshot()` and `control(cmd)`;
- the server only fans out what `emit` gives it and forwards control bodies unchanged.

A real adapter may ignore controls it cannot honour (fault injection makes no sense against production), but Should still answer `{ok: true}` and push a snapshot, and the UI Should hide or disable controls the adapter does not support. That last part is not in the original: a rebuild that intends real use should add an optional `capabilities` list to the snapshot.

---

## 11. Claude-in-Browser jump (optional machine integration)

A convenience for the author's machine, not a core feature. Ctrl+click (Cmd+click on macOS) on the `.brand` logo link in either view jumps to this project's tile in a separate local tool, "Claude in Browser", where the app is edited.

Client behaviour (identical on both pages):
- The brand's tooltip gains "Ctrl+click: edit this app in Claude in Browser" (re-applied on hover in case the element was re-rendered).
- In the capture phase, every pointer, mouse, click, auxclick and contextmenu event that has Ctrl or Meta held, the primary button (or is a contextmenu event) and a target inside `.brand` is cancelled completely (default and propagation), so the plain link does not navigate. Only `click` and `contextmenu` trigger the jump.
- At most one jump per 500 ms.
- The jump first calls `POST /api/cib/focus`. If that fails or answers without `success`, it falls back to a fire-and-forget `POST` straight to the Claude in Browser tool's own `/goto?dir=<project dir>` endpoint (a fixed local port) in no-cors mode.

Server behaviour of `/api/cib/focus`:
- Read a launcher token from the user's config folder (`<config-dir>/slickrun/token`).
- `POST` to the local launcher service at `http://localhost:<SLICKRUN_PORT>/api/cib/goto?dir=<project dir>` (default port 16012) with the token in an `X-SlickRun-Token` header and a 20 s timeout.
- Non-2xx, or a body with `success: false`, becomes `502 {success: false, error}`; the error text is the service's error or "SlickRun answered <status>".

The project directory is hard-coded in both the server and the two pages (section 16). Plain clicks are untouched.

---

## 12. Live updates

- **Transport:** one SSE stream per open page. No named events, no keep-alive comments, no event ids, no replay.
- **Cadence:** one message per tick (700 ms at speed 1, about 88 ms at speed 8) plus one per control. Each message is the full snapshot (a few KB: nine stages with up to 12 samples each, 60 series points, 30 history rows, 40 events).
- **Client handling:** replace the whole local snapshot and re-render the page. Rendering must be cheap enough for 11+ updates a second at speed 8. Guards that matter:
  - the bars view rebuilds row DOM only when row keys change, otherwise only updates widths and text;
  - the quick-command list re-renders only when its HTML changes;
  - the flow canvas runs on its own animation-frame loop and only reads the latest snapshot.
- **Reconnects:** rely on the browser's automatic `EventSource` reconnect. On reconnect the server sends a fresh snapshot, so no catch-up is needed. The bars view shows "reconnecting" in its footer pill; the flow view shows nothing (a rebuild Should show a stale indicator there too).
- **Multiple tabs:** all tabs see the same state; there is no per-tab state on the server. A control in one tab updates all of them.
- **Server restart:** a restarted server seeds new history, so open tabs jump to new run numbers after reconnecting. Nothing else is needed.

---

## 13. Visual design conventions

The two views deliberately look different. Each was styled after a reference image kept in `reference/`:
- the flow view after a dark, cyan "terminal dashboard" poster of a four-stage data pipeline;
- the bars view after an editorial diverging-bar infographic (amber versus green bars around a centre label column, on a dark grid).

Both reference images are third-party design inspiration. Copy the visual language, not their text or branding.

### 13.1 Shared principles

- **Dark only.** No light theme and no OS-preference switching.
- **Thumb-only scrollbars**: transparent track, 8px wide, a 4px-rounded thumb (flow #2b5a55, bars #4a4a52); thin scrollbars in Firefox.
- **Tabular figures** for every changing number, so values do not jitter.
- **Numbered, zebra-striped lists** in the bars detail panel (two-digit counters, muted mono); faint zebra in the flow view's event and command lists.
- **Motion carries data.** Particles, bar widths, gears, fills and flashes all respond to live state; nothing loops for decoration only, except the gears (which stop when paused).
- **Line icons**, inline SVG, stroked in the text or accent colour. No emoji, no icon fonts.
- **Logo** (`favicon.svg`, 64×64 view box): three rows of rounded bars, each split at a centre gap: amber bars (#e0962e) to the left, green (#14b382) to the right, of varying lengths. It is a miniature of the diverging-bar chart. Used as the favicon, the 28px header brand mark in both views, and (forced white) in the bars footer.

### 13.2 Flow view: type and colour

Type:
- Base: JetBrains Mono, 13px. Display headings: Space Mono bold.
- Headline clamp(34px, 4.1vw, 66px), letter-spacing 0.07em, line height 1.
- Subtitle clamp(14px, 1.3vw, 21px). Card titles clamp(20px, 1.9vw, 30px). Card numbers 19px weight 800. Taglines 11px, 0.1em spacing.
- Panels and status boxes 12.5–13.5px. Most labels letter-spaced 0.04–0.12em, uppercase.

Colour tokens:

| Token | Value | Use |
|---|---|---|
| bg | #050f11 | Page |
| panel | rgba(8,26,28,.72) | Card fill |
| edge | #1f4744 | Frame, separators, chips |
| edge-hi | #2f6a65 | Card and box borders |
| cyan | #48f0d2 | Accent, numbers, wire, icons |
| cyan-dim | #2aa893 | Dashed icon borders, chip hover |
| ink | #d5ece7 | Body text |
| mute | #74958f | Secondary text |
| ok | #34e07a | Healthy status and dots |
| warn | #f2a531 | Degraded, WARN, dropped particles |
| bad | #ff5d5d | Reserved (unused) |

Background: the bg colour, a soft teal radial glow centred on the flow row (60% × 40% ellipse, 10% alpha) and very faint horizontal scanlines (1px every 3px at about 1% white).

Headings in cards and the hero are near-white (#f3fffc, #f2fffb, #fff). Status dots are 9px circles with an 8px glow of their colour; idle dots are grey with no glow. The WARN badge is a 17px amber square (2px radius) with a dark "!".

### 13.3 Flow view: components and metrics

- Frame: max 1680px, 1px edge border, 10px outer margin.
- Top bar and status bar: 6px × 20px padding, bottom/top border.
- Hero: grid 1fr / 230px / 300px, gap 24px, padding 18px 22px 8px. Mark column has a left border and 28px left padding, min height 110px.
- Flow row: grid `card | 92px | card | 92px | card | 92px | card` with card widths 1fr, 0.9fr, 0.9fr, 0.98fr; padding 14px 16px 20px; cards stretch to equal height.
- Card: padding 12px 14px 14px, 10px gap between parts, header min height 64px.
- Source sub-card: grid 64px icon + text, 12px gap, 10px 12px padding, min height 108px, 88% width, near-black fill (rgba(5,15,17,.85)).
- Icon box: 70% of card width (max 172px; Analyze 78%, max 200px), 132px tall, fill #061416, dashed 2px cyan-dim border (Analyze: solid 1px edge-hi). The SVG inside has a 6px cyan drop-shadow glow.
- Stage chip: 11px, 1px border, 1px × 6px padding, 4px gaps, centred wrap.
- Status box: 1px edge-hi border, very dark fill, 9px × 14px padding, 13.5px, line height 1.6, pre-formatted alignment.
- Bottom panels: grid 1.3fr / 1fr / 1.15fr / 1.1fr, padding 12px 18px 14px, vertical separators. Event rows: grid 150px / 44px / 1fr, line height 1.75. Command rows: grid 1fr / auto, line height 1.75. Health rows: grid 74px / auto / 46px / 1fr, line height 1.95.
- Square corners everywhere except dots.
- Transitions: chart bars and database fill 0.6 s; event flash 1.2 s; command flash 0.8 s.

### 13.4 Bars view: type and colour

Type:
- Base: Barlow Condensed (fallbacks Roboto Condensed, Arial Narrow). Mono details: JetBrains Mono.
- Headline 52px light + 76px bold. Column heads 38px. Row labels 26px. Pills 25px bold. Detail title 34px. KPI numbers 26px semibold. Controls and detail body 16px. Footnote 17px light. Small mono sub-lines 12px.

Colour tokens:

| Token | Value | Use |
|---|---|---|
| bg | #1c1c1f | Page |
| grid | rgba(255,255,255,.045) | Background grid lines |
| ink | #f2f2f2 | Text |
| mute | #9a9aa2 | Secondary text |
| amber | #e0962e | Dropped |
| amber-hot | #e6c42a | Hot rows, FAULT/LIVE tags |
| green | #14b382 | Passed, progress |
| line | #3a3a40 | Borders |
| band | #3f9f7e | Footer band |

Controls: fill #26262b, 1px line border, 6px radius, 4px × 12px padding; hover border #5a5a62. Active segment #34343b with white text. Warning buttons: amber text with a #6b4a1c border. KPI cells #222226.

Background: a 54px square grid of faint lines, with a small bright dot at each intersection.

### 13.5 Bars view: components and metrics

- Page max 1320px, padding 18px 28px 0.
- Header grid 1fr / 400px, column gap 24px. Sparkline 150px tall.
- Controls row: margin 18px top, 6px bottom, gap 10px.
- Body grid 1fr / 360px, gap 28px.
- Row: grid 1fr / 160px / 1fr, height 50px, radius 6px. Bars 32px tall, min width 64px, radius 6px. Pills 32px line height, 6px radius, 2px solid border in the bar colour.
- Bar gradients: dropped from amber (outer) via #c27f26 (45%) to rgba(40,32,22,.9) (centre); hot from amber-hot via #c9a02a (40%) to rgba(40,34,22,.9); passed from rgba(18,44,36,.9) (centre) via #0f8a64 (55%) to green (outer).
- Bar width transition 0.55 s, cubic-bezier(.3,.7,.2,1); background 0.4 s.
- Detail panel: left border, padding 6px 0 20px 24px. KPI box 8px radius. List rows: grid 26px / 1fr / auto, padding 5px 8px, 4px radius, odd rows rgba(255,255,255,.035). Reason bars 6px tall, 3px radius.
- Footer band: full bleed, padding 12px 28px, gap 18px; connection pill 12px mono, 12px radius, rgba(0,0,0,.25) fill.

---

## 14. Non-functional requirements

### 14.1 Local only, no auth

- The server listens on one port (the original uses 19028; pick an unused high port and record it in the machine's port registry). The original does not pass a host to `listen`, so it binds all interfaces; a rebuild Should bind `127.0.0.1`.
- No login, single user, no secrets in the app. The only credential touched is the launcher token for the Claude-in-Browser jump, read from the user's config folder per request and never sent to the page.
- No outbound network calls from the server except the optional launcher service on localhost.
- The app never starts or kills other processes.
- Must work with no dependencies installed (`node server.js` on a current Node with global `fetch` and `AbortSignal.timeout`).
- Fonts Should be bundled locally so the app works offline (the original fetches them from a web-font CDN and falls back to system monospace/condensed faces offline).

### 14.2 Launcher convention

The app root has two files:
- **`startup-ui.sh`**, an idempotent launcher that sources the machine's shared startup-ui helper library (overridable with `STARTUP_UI_LIB`) rather than re-implementing flags. It sets: name `pipeline-inspector`, `PORT` default 19028, start command `node server.js`, health path `/api/snapshot`, log file `server.log` in the app root. Flags provided by the library:
  - no argument: start if not up, then open the browser;
  - `-f`: force a restart;
  - `--stop`;
  - `--status`: exit 0 if up;
  - `--port`: print the port;
  - `PORT=<n>`: another port;
  - `NO_OPEN=1`: headless.
  The server is started detached and logs to `server.log`; startup errors land there. The library stops only a process whose working directory is this project.
- **`startup-ui.notes.md`**: its first `PORT: <n>` line is machine-read by tooling. It also gives the URL, start/stop/status commands, the logo file and the Ctrl+click jump, how it starts, the SSE and control endpoints, the "data is simulated until an adapter replaces the simulator" gotcha, and the two pages with their source files and reference images.

On start the server prints one line: "pipeline inspector on http://localhost:<port>/".

### 14.3 Configuration (environment)

| Variable | Purpose | Default |
|---|---|---|
| PORT | Server port | 19028 |
| SLICKRUN_PORT | Local launcher service for the Claude-in-Browser jump | 16012 |
| STARTUP_UI_LIB | Shared launcher library (read by `startup-ui.sh`) | the machine default |
| NO_OPEN | Launcher: do not open a browser | unset |

Simulation constants (tick 700 ms, 90 ticks per run, 12 seed runs, history 30, series 60, events 40, fault 18 ticks, source drop 14 ticks) are code constants. A rebuild Should make at least tick length and run length configurable.

### 14.4 Robustness

- An unparseable control body is treated as empty and does nothing harmful.
- Path traversal outside `public/` is refused (403).
- A client that disconnects is removed from the broadcast set on `close`; writes never target it again.
- Views tolerate zero counts everywhere (divide-by-zero guards: "--" percentages, "idle" labels, minimum bar widths, `|| 1` denominators).
- The flow canvas re-measures every frame, so window resizes, font loading and layout shifts never leave the wire misaligned.
- The Claude-in-Browser jump never breaks the page: all failures are swallowed after the fallback.

### 14.5 Performance

- Simulation work per tick is trivial (nine stages, a few hundred random draws). Latency percentiles sort at most 400 values per stage per snapshot.
- Seeding 1,080 ticks at start-up takes well under a second.
- Snapshots are a few KB; at speed 8 that is roughly 11 messages a second per tab, which is fine on localhost.
- The flow view's canvas is capped at 600 particles and scales to the device pixel ratio. It should hold 60 fps on an ordinary laptop.
- Bars view DOM is rebuilt only when rows are added or removed.

---

## 15. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton and launcher.**
- Dependency-free Node server: static files with the path guard, `GET /api/snapshot`, the SSE endpoint with an initial message.
- `startup-ui.sh` and `startup-ui.notes.md`; detached start, `server.log`.
- The logo.

Exit: the launcher starts the server, opens a blank page, and `--status`/`--stop` work.

**M2. Simulator and controls.**
- Stages, sources, queues, per-tick processing, reasons, samples, latency percentiles, series, history, events, start-up seeding, the timer.
- `POST /api/control` with all seven actions and an immediate broadcast.

Exit: `curl` on `/api/snapshot` shows counts changing between calls, and a fault visibly drops the faulted stage's pass rate.

**M3. Bars view.**
- Header, controls, diverging rows By stage with animated widths and pills, the detail panel, footnote, footer pill.
- By run rows with the live row and run detail.
- The sparkline.

Exit: every control works from this page and the chart tells the leakage story.

**M4. Flow view, static.**
- Top bar, hero, four cards with all status boxes and notes, connectors with rates, bottom panels with events, sample, quick commands, health, status bar, clocks, degraded states.

Exit: every number on the poster updates live, and quick commands drive the pipeline.

**M5. Flow view, motion.**
- The canvas wire: geometry from layout, dotted glowing tracks, throughput-driven particles, drops turning amber and falling, freeze on pause.
- Gears, database fill, analyze bars, flashes.

Exit: injecting a fault visibly thins the downstream stream and shows amber drop-outs.

**M6. Polish and integration.**
- Narrow-screen layouts for both views.
- Locally bundled fonts.
- The Claude-in-Browser jump (optional).

**M7 (optional). Real adapter.**
- A second adapter that reads a real pipeline's metrics and emits the same snapshot.
- Capability flags so the UI hides controls the adapter cannot honour.
- An adapter switch by environment variable.

---

## 16. Known oddities not to copy

- **Hard-coded machine paths.** The Claude-in-Browser project directory is an absolute path written into the server and into both pages' scripts, and it does not even match this project's folder name (it names a differently-named sibling directory), so the jump probably targets the wrong tile. The fallback Claude in Browser port is also hard-coded. Read both from configuration or derive the directory from the server's own location and expose it via an endpoint.
- **Duplicated client code.** The jump handler and small helpers (formatting, escaping, the control call) are copied into both page scripts. Share one module.
- **Web fonts from a CDN** in an otherwise local-only, dependency-free app. Bundle them.
- **Binds all interfaces.** `listen(PORT)` without a host exposes the control endpoint on the network. Bind loopback.
- **Theatre numbers on the flow view.** Several values are fabricated from unrelated quantities: store latency = summed p50 × 8; analyze duration = p50 ÷ 4 seconds; insights = rows ÷ 260; PROCESS health = 98–100% cycling with the tick when no fault is active; ANALYZE health fixed at 60 or 100; the database fill assumes 4,500 rows is "full"; the table name is always "events". Either label them as illustrative or derive them from real metrics.
- **Stale WARN on the Process card.** When no fault is active the note shows the latest WARN anywhere in the 40-event log, however old, so "OK: all checks passing" is rarely seen. Only show WARNs from the last few ticks.
- **Run duration uses the current speed**, not elapsed time: changing speed mid-run makes the recorded duration wrong. Record start and end times. Similarly the Process "Duration" is tick × current tick length.
- **Dropped-record ids are invented** (a counter offset rendered in base 36) and do not match any generated record. A real adapter must give real ids; the simulator should at least use the ids of the records it generated.
- **Speed control mismatch.** The bars view's speed select always starts at 1 and never reflects the server's speed; its options include 0.5 but not 0.25 (which the server allows); the flow view cycles 1/2/4/8 and jumps to 1 from 0.5. Show the real speed in both views and use one list.
- **Reset is partial.** It clears history and series but keeps events, the last sample and any active faults or source drops. Decide what reset means and clear it consistently (or name it "clear history").
- **The fault select fills once** from the first snapshot and never updates; a stage list that changes (real adapter) would not appear.
- **"By run" live row is not selectable**, and the run detail never shows the in-flight run. Allow it, with an "in flight" note.
- **No SSE keep-alive.** Some proxies drop idle streams; while paused nothing is sent. Send a comment every 15–30 s.
- **No connection state on the flow view.** If the server dies the poster keeps showing its last frame with "ALL SYSTEMS OPERATIONAL". Show a stale/disconnected state after a missed tick or two.
- **The "Simulated data from src/sim.js" footnote** is hard-coded text; drive it from the adapter name.
- **Every control returns `{ok: true}`** even for unknown actions or unknown stage ids (an unknown stage id is faulted silently and never matches anything). Validate and answer 400.
- **Unused colour token** (`bad`) and a `run.startedAt` field nothing reads. Drop or use them.
