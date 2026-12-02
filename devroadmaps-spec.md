# DevRoadmaps: product and functional specification

Version 1. A requirements document for rebuilding the app from scratch. It describes behaviour, screens, data, flows and look. It deliberately contains no source code. Where it names a library, that is a recommendation, not a requirement.

How to read it:
- "Must" marks behaviour the rebuild needs in order to be equivalent.
- "Should" marks polish that matters but can come later.
- Field lists are given as `name: type`, with a short meaning.
- API shapes are given as JSON-like outlines.

---

## 1. Purpose and users

### 1.1 What it is

DevRoadmaps is a local, single-user web app. You paste a rough product idea or spec, and Claude turns it into a full set of planning documents a team can build from:
- constraints and requirements;
- a plain-language overview;
- a roadmap;
- a reference architecture with diagrams;
- a build list of actors, screens, building blocks, journeys and clickable lo-fi UI mockups;
- a design doc, a test plan, a design critique and a verification checklist;
- a business case, metrics, revenue projections, risks and slides;
- a PRD, and issues sliced from the PRD.

It then helps you build the thing. It writes the PRD and issue files into a project folder, and it can:
- start Claude Code sessions to build them, one at a time or several in parallel;
- run the project's tests and show them pass one by one;
- start and stop the built app.

Tagline shown in the sidebar: "Spec in. Blueprint out."

### 1.2 Users

- **The author** is the main user: a technical lead or solo developer planning and building projects for clients. They want a blueprint fast, and want to edit, mark up and present parts of it.
- **Audiences of the documents.** Tabs are grouped by who they are for:
  - executives (business value);
  - project managers (planning, risks);
  - account managers and the client (customer);
  - engineers (engineering, tech docs);
  - builders (PRD and issues).
- **People shown in presentations.** The UI mockups and callouts are used to walk a client through proposed screens.

There are no accounts, no auth and no multi-user features. Everything runs on localhost.

### 1.3 Goals

1. Go from an idea to a reviewable blueprint in one click. Documents should appear progressively as they are written.
2. Every document is structured data validated against a schema, so it can be rendered richly, edited, exported and fed to later steps.
3. Diagrams are drawn by code from that structured data, never written by the model, so they always render.
4. Partial regeneration: rewrite one document, or one document plus its missing inputs, without losing the rest.
5. Hand-tuning that survives regeneration. Owners, statuses, flags, colours, map placement, callouts and the like are stored separately from, or merged into, the generated data.
6. Hand off to building: write PRD and issue files to disk, drive Claude Code to build them, then run the tests.

### 1.4 Non-goals

- Hosting, sharing, accounts, permissions.
- Real-time collaboration (several browser tabs stay in sync, but there is no conflict resolution).
- Being a general diagram editor or design tool.

---

## 2. Concepts and glossary

| Term | Meaning |
|---|---|
| **Project** | One idea being planned. It has a name, an optional logo, a template, a folder on disk, free-text "ideas & concerns" notes, a hidden flag, and everything below. |
| **Spec** | The idea text. It is versioned: each save creates version N+1. Generation always uses the latest version. |
| **Template** | A recipe that chooses which documents a project writes. It also holds the new-project form's labels, whether wireframes are drawn, whether unused tabs are hidden, the tab to open on, extra guidance given to the model, and an icon. Two are built in ("Full blueprint" and "Design document"). Users can edit them or add their own. |
| **Run** | One generation pass for a project: running, done or failed. It records the current stage (the document being written), an error, and the model or provider label. Documents belong to a run. A new run copies forward ("carries") documents it is not rewriting, so the latest run always holds the full current set. |
| **Document (doc)** | One structured JSON object of a known kind (a **DocKey**), stored per run. It also records the time it was last actually written. |
| **DocKey** | One of: constraints, purpose, business, plain, features, roadmap, architecture, metrics, revenue, journeys, customer, watchlist, failures, public_roadmap, build_list, final_design, checklist, rating, slides, design_doc, test_plan, design_review, verification, prd, issues. |
| **Build list** | The manager-level document of what gets built: **actors**, **screens**, **building blocks**, **links** between blocks, and **journeys**. Optional parts are added by hand or by the wireframe pass: **mockups**, **frame**, **mockStyle**, **tables**, **definitions**, **keyMetrics**, **pipelines**. |
| **Actor** | A role that uses screens, such as "Reviewer". It has an icon chosen from a fixed set of 13 and a hand-picked colour. |
| **Screen** | A screen in the app being planned, with ids S1, S2 and so on. It has a category, purpose, details, actors, the blocks it uses and a priority. It also carries hand-set flags: phase1, phase (2 = phase II), questionable, secondary, llm, crud, standard, component, copyOf, model, icon. |
| **Building block** | One of the big systems behind the screens (B1, B2 …), such as "Document reader". It has a size (small, medium, large) and a priority. |
| **Journey** | An actor's goal as 3–6 steps, each step on one screen. It can be flagged **key** (a key customer path). |
| **Phase I** | A hand-picked subset of screens for the first release. Once any screen is marked, the others are greyed out everywhere, and a "Phase I only" filter becomes available. |
| **Phase II** | Screens moved to a separate "maybe later" list. |
| **Mockup** | A per-screen list of layout **blocks** (see section 7) that the renderer draws inside an app **frame**. |
| **Frame** | The mockup app's shell: brand name, address host, signed-in user, footer, **layout** (a wireframe type), **accent** colour, an optional header-menu section list and optional category "folds". |
| **Wireframe type** | The shape of the app shell: Side menu, Top menu, Tabs, Workspace, Desktop app, Phone, Extension. A project may instead have a **custom shell** (section 7.9). |
| **UI mockups / Styled mockups** | Two tabs drawing the same mockups. The first draws grey, lo-fi wireframes. The second draws them dressed in a chosen **look** (style). |
| **Look (style)** | A named design-token set for the styled tab: Private bank, Modern fintech, Ops console, Retail brokerage, Dark dashboard, Amber terminal. |
| **Callout** | A numbered presentation note pinned to an element of a mockup page, with an outline, a number disc, an optional note box and an optional arrow. |
| **Inspiration** | Per-project numbered scraps: notes, quotes, facts, screenshots, links (auto-screenshotted), meeting questions and dropped files. They can be **pinned** by number onto any element of any tab. |
| **Board** | An interactive planning guide (for example "How to build an AI agent"). Each project records its own picks and notes on it. |
| **Provider** | How Claude is called: **socket** (the local `claude` CLI via a local socket service, no API key) or **api** (the Anthropic API with structured outputs). |
| **AFK build** | Several sandboxed Claude agents, each building one ready issue in its own git clone. Their work is merged back automatically. |
| **One-shot build** | One interactive Claude session that builds every open issue in order ("Build all · issues"), or the whole PRD in one go ("Build all · PRD"). |
| **HITL / AFK issue** | An issue type. HITL needs a human decision; AFK can be built unattended. |
| **Project folder** | A directory on disk for the project's issue files, its built code, inspiration files and build state. It defaults to a slug of the project name under a configured projects root. |

---

## 3. Recommended stack and runtime shape

Recommended (this is what the original uses; equivalents are fine):
- **Server:** Node with Express, run through `tsx` so TypeScript runs directly. It is a single process on a single port.
- **Client:** React 18 and TypeScript, built by Vite. In development, Vite runs in **middleware mode inside the Express server**, so the UI and the API share one port and there is no separate dev server. In production mode the server serves the built static files and falls back to index.html.
- **Database:** SQLite through better-sqlite3, with WAL journal mode and foreign keys on. The file lives in a `data/` folder in the app root. Deleting it re-seeds the example project.
- **Schemas:** zod schemas in a `shared/` folder, imported by both client and server. They are the single source of truth for:
  - model output, both its validation and the JSON Schema sent to the model;
  - TypeScript types;
  - UI rendering.
- **Diagrams:** Mermaid 11, rendered in the browser from text the server builds.
- **Terminal:** xterm.js with its fit add-on, for the embedded Claude terminal.
- **Font:** Inter variable, bundled locally (no network fonts).
- **Claude access:** the Anthropic TypeScript SDK for the API provider, and a WebSocket client for the local socket provider.
- **PDF and screenshots:** a locally installed headless Chromium, if present.

Module layout (suggested):
- `shared/`: schemas, templates, the wireframe schema, PRD and issue markdown builders, the architecture-graph helper, the technology-line splitter, slide CSS.
- `server/`: routes, db, generate (pipeline), the Claude socket client, run log, diagrams, export, seed, tests runner, build watcher, AFK scheduler, issue files, slides, TTS proxy, the Claude process list.
- `client/src/`: the app shell, the document views, the build list, the mockup renderer, the right rail and its panels, speech, inspiration.

---

## 4. Information architecture

### 4.1 Overall layout

A full-height grid. The page itself never scrolls; each pane scrolls on its own. Left to right:

1. **Left sidebar**, about 340px wide. It can be collapsed to a 36px rail.
2. **Main area**, flexible width.
3. **Right flyout**, closed by default. When open it defaults to 640px and is resizable.
4. **Right rail**, 64px of stacked icon-plus-label buttons.

Below 800px wide, everything stacks into one column.

### 4.2 URL and navigation model

State lives in the URL hash:
- `#p=<projectId>&tab=<tabKey>`, with an optional `&sec=<section>` for a scrolled-to section.
- Full-page views each have their own hash: `#new` (new project, optionally `&t=<templateId>`), `#templates` (optionally `&t=<id>`), `#wireframes` (optionally `&w=<type>`), `#claude` (Claude instances).

Navigation rules:
- Opening a page pushes a history entry. Switching between two pages replaces it, so a single Back returns to the project.
- Links to tabs add history entries.
- Old tab keys are aliased, for example `architecture` becomes `arch_diagrams`.
- The last tab used in each group is remembered per browser. Clicking a group opens that tab if it still belongs to the group.

### 4.3 Left sidebar

**Header.**
- The app logo: a winding road with milestone circles and a finish flag, in steel blue.
- The title "DevRoadmaps" and a hamburger button that hides the sidebar.
- The tagline "Spec in. Blueprint out."

**Action row.**
- **New project** (primary).
- Three icon toggles that open full-page views: **Edit templates**, **Wireframe types**, **Claude instances**.

**Side mode switch.** Two buttons: **Projects** and **Inspiration** (the latter shows the open project's item count). The choice is remembered.

**Projects mode:**
- A search field (bottom border only, with a magnifier icon).
- A sort select: **Newest**, or **Recently active**. Recently active orders by the latest of creation, last spec save and last run. The choice is remembered.
- An eye toggle that lists hidden projects faintly or leaves them out. The choice is remembered.
- A numbered project list. Rows are fixed-height (about 60px) and two-line:
  - project mark: the logo or the template icon tile, about 36px;
  - name, clamped to 2 lines;
  - "x days" since creation, plus "· edited y ago" if the spec changed;
  - the project id in faint small type;
  - a run-status dot: grey none, amber running, green done, red failed.
- Hover replaces the id with a row action: hide or show the project.
- The active row is tinted and has an accent underline.
- Hidden projects are drawn at 30% opacity, in greyscale.

**Inspiration mode:** the compact inspiration panel for the open project (section 10.1).

**Footer:**
- Status pills: **claude** (socket reachable), **speech** (TTS reachable) and **api key** (a credential is set). Each is green, red or grey.
- A line naming the active provider, such as "Generating through the local Claude socket" or "Generating with the API, <model>".

**Collapsed mode:**
- A 36px rail with the hamburger, the logo and an inspiration star button.
- The star opens a 360px inspiration flyout over the page. It closes on an outside click or Escape.

### 4.4 Full-page views

**New project** (`#new`):
- Template cards as a radio group. Each card shows an icon tile, name and description.
- Name input.
- The idea textarea. Its label and placeholder come from the template.
- **Create** button. It is disabled until there is a name.
- The checkbox "Generate the <template> now", checked by default.
- **Cancel**.

On create with generate checked and a non-empty idea:
1. Start a run.
2. Select the project.
3. Open the template's start tab.

Otherwise the project opens on the Spec tab.

**Templates** (`#templates`): the template editor (section 10.6).

**Wireframe types** (`#wireframes`): the wireframe gallery (section 7.8).

**Claude instances** (`#claude`): a read-only table of every `claude` process on the machine.
- It is polled every 5 seconds.
- Columns: #, Folder (home shown as ~), Project (a link if the folder is inside a project folder), Started by (the terminal host and its mode, "Terminal" if it has a TTY, else the parent process name), Arguments (flags only, or "(interactive)"), Running for, Memory in MB, PID.
- A line says whether the local terminal-host service is up.
- The view never kills a process.

### 4.5 Project view

The header area is fixed (it does not scroll). Below it, only the document area scrolls.

**Title row:**
- **Logo slot.**
  - Click or drop an image to set it. The image is scaled in the browser to a 128px transparent PNG, contained.
  - An × removes the logo.
  - Empty, it shows a dashed "+".
- **Title input.** It saves on blur or Enter; Escape undoes. A rename made elsewhere shows up when the field is not focused.
- **Show inspiration** switch. It shows inspiration pins on every tab and is remembered per browser.
  - Next to it, an **Inspiration (n)** link.
  - When the switch is on, a **Pin** button enters pin mode.
- `#id` (the project number).
- **Model select.** Only shown for the socket provider. Options: Default, Opus, Sonnet, Haiku, plus any other CLI aliases. The choice is remembered per browser.
- **Generate** button. It has a sparkle icon and reads "Generate blueprint" or "Generate <template name>". While a run is going it reads "Working: <stage>".
  - Disabled with no spec, while running, or when the provider is unavailable.
- **Settings** (gear) flyout: "Template: <name> · Latest run <ago>", plus the **folder bar** (section 9.1). It closes on an outside click or Escape.
- **Hide/show** project (eye).
- **Export markdown** (download icon).
- **Delete** (trash). It asks for confirmation in danger style: "This deletes the project and everything in it."

**Document action row.** These buttons are flush, with overlapping borders. Each has its own pale tint.
- **Write PRD.**
  - If the PRD exists, it shows a check and "<ago>", and clicking it opens the PRD tab. A separate refresh icon rewrites it.
  - Otherwise clicking it generates the PRD, opens its tab and opens the console.
- **Create issues (n).** Same pattern. If the PRD is missing, it generates the PRD first, then the issues.
- **AFK build.** Needs issues. Opens the AFK flyout.
- **Build all · issues.** Needs issues. Confirms, then starts a one-shot issue build.
- **Build all · PRD.** Needs the PRD. Confirms, then starts a one-shot whole-product build.
- **Play tests.** Enabled once the project folder has a detectable test runner (checked every 30 s). Opens the Tests flyout and starts a run.
- **App bar** (section 9.6): a **Preview site** button plus a start, stop and restart capsule.

**Banners:**
- "Last run failed: <error>", in red.
- While running: "Writing the <stage> document. This page updates by itself." with a **Show console** button.

**Group bar and tabs:**
- A **group hint** line sits above the group bar. It is always reserved, so nothing moves. It fades in the hovered group's audience description.
- The **group bar** is a segmented bar of the 11 groups. Each group has a line icon and its own colour (filled when active).
- Below it, a darker strip shows the active group's audience sentence and its **sub-tabs**, when the group has more than one.
  - Each sub-tab has a small icon and can have its own colour.
  - Tabs whose document is missing are italic.
  - The Issues tab shows its count.
- Under the strip, the selected tab's one-line definition ("<Label>: <desc>"), when the group has more than one tab.

**Per-document toolbar** (right-aligned, when the tab's document exists):
- "Generated <ago> · <local date time>".
- **Read aloud** (speaker icon). Disabled when the TTS service is down.
- **Regenerate this document** (refresh icon).

**Missing document.** When the tab's document does not exist, show one message:
- "Being written now. This page updates by itself." (while running);
- "This document has not been generated for this project yet." (there is a run, but not this document);
- "Nothing generated yet. Save a spec, then generate." (no run yet).

It is followed by a **Generate this document** button. That button writes the document plus any inputs it depends on that are missing (section 8.5).

**Footer bar** (about 43px): the speech bar (section 10.7).

### 4.6 Groups and tabs

The table lists every tab, its group, the document it shows, and what it is for. Templates with "hide unused tabs" show only the tabs of documents the template writes. Some tabs always stay: Spec, Timeline, Ideas & concerns, Inspiration, PRD, Issues and the Final design tabs. Any document that exists anyway is also shown. Groups left with no tabs are dropped.

| Group (colour) | Audience line | Tabs (doc) |
|---|---|---|
| Planning (blue) | For project managers and the team: background, plan and log. | Spec; Design doc (design_doc); Test plan (test_plan); Design weaknesses (design_review); Purpose (purpose); Overview (plain); Features (features); Roadmap (roadmap); Timeline; Inspiration; Ideas & concerns |
| Build list (violet) | For the team: who uses it, the screens, the building blocks, and wireframes. | Overview; Actors; User journeys; Screen map; Screens; UI mockups; Styled mockups; Building blocks; Pipelines; Table definitions (all build_list; some appear only when that part has data) |
| Final design (cyan) | For the team, before the PRD: settled features, a design brief, decisions, a summary. | Summary; Final features; Design brief; Decisions & questions (final_design) |
| PRD & issues (orange) | For whoever builds it. | PRD (prd); Issues (issues); Verification (verification) |
| Business value (green) | For executives: why it matters and how it makes money. | Business case; Revenue projections; User journeys (journeys); Success metrics |
| Risks (red) | For leadership and PMs. | Watch list; Failed initiatives; Assessment (rating) |
| Customer (pink) | For account managers and the client. | Customer profile (constraints); Customizations (customer); Customer decisions (timeline entries tagged customer-decision) |
| Engineering (teal) | Set out like a system design review. | Requirements; Quality attributes; Constraints (all constraints); Trade-offs (architecture); Build plan (checklist) |
| Show & tell (amber) | For presenting. | Slides; Public roadmap |
| Tech docs (grey) | Reference documentation. | Diagrams; Components; Data model; Workflow; Integrations & APIs (all architecture); Sources |
| Diagrams (indigo) | Interactive build guides, one per project. | One tab per board (section 10.4) |

Tab-specific rules:
- **Spec tab:** a large textarea and a **Save as version N+1** button, enabled only when the text has changed. It shows "N versions saved" when there is more than one.
- **Ideas & concerns tab:** a textarea that autosaves 600 ms after typing stops, and on blur. Status reads "Saving… / Saved / Could not save". A hint explains that these notes go to the model with the spec on the next generation.
- **Final design group:** a **Generate / Regenerate final design** bar sits above the tabs. It says which missing inputs (features, design doc, build list) will be written first.

### 4.7 Right rail and flyouts

The rail buttons are, top to bottom, each with its own colour:

| Button | Colour |
|---|---|
| Process | blue |
| Claude | orange |
| Console | teal; pulses while a run is generating |
| AFK build | violet |
| Tests | green |
| Inspiration | shows a count badge |

How the flyouts behave:
- Only one flyout is open at a time. Clicking the active button closes it.
- The open panel and the width are remembered.
- The flyout header starts with the rail icon and has a close ×.
- It animates its width open and shut (about 0.2 s). While shrinking it stays rendered, so the main area widens smoothly.
- A grip on the left edge resizes it, between 380px and (window − 420px).
- Any part of the app can open a panel through a global event. A "soft" open only opens it if nothing else is open.
- Any run (even one started from another tab or through the API) soft-opens the Console on its Documents tab.

Panels:
- **Process:** the recommended path (section 10.5).
- **Claude:** an embedded terminal running `claude` in the project folder (section 9.4).
- **Console:** tabs **Documents** (the run console, section 8.6) and **Build** (one-shot progress, section 9.3).
- **AFK build:** section 9.5.
- **Tests:** section 9.7.
- **Inspiration:** the compact panel.

---

## 5. Documents: content and views

Every document is a JSON object validated by its schema. The field lists below are what the model must produce. Optional fields marked "hand" are set only by the UI, never generated. All lists in views are numbered and zebra-striped. An empty list reads "None.". Section titles inside a document are numbered "1. …".

### 5.1 constraints ("Project details")

Fields:
- `system_name`, `one_line_purpose`.
- String lists: `functional_requirements` (each phrased "The system must …"), `hard_constraints`, `inputs`, `outputs`, `users`, `required_stack`, `compliance_and_risk`, `non_functional`, `assumptions`, `open_questions`.
- `tenancy` (string).

It is shown in four views:
- **Customer profile:** purpose, users, inputs and outputs.
- **Requirements:** functional requirements.
- **Quality attributes:** non-functional requirements and compliance.
- **Constraints:** hard constraints, stack, tenancy, assumptions and open questions.

Each view has an **Edit project details** form. It edits the name, purpose and tenancy, and every list one item per line. **Save and regenerate everything else** starts a run that uses these constraints as an override and rewrites every other document.

### 5.2 plain ("Overview")

Fields: `what_it_does` (2–3 paragraphs, no jargon), `how_a_request_flows` (steps), `what_could_go_wrong`, `what_it_costs_to_run`, `glossary [{term, meaning}]`.

### 5.3 purpose

Fields: `problem`, `why_now`, `who_benefits[]`, `goals[]`, `non_goals[]`, `if_we_do_nothing`.

### 5.4 business

Fields: `executive_summary` (shown as a callout), `for_executives[]`, `for_the_team[]`, `for_customers[]`, `how_it_makes_money[]`, `costs[]`, `return_on_investment`, `risks_to_the_business[]`.

### 5.5 features

Fields: `intro`, and `features [{name, what, who, why, priority: core|stretch}]` (5–10 of them). Shown as a numbered list with priority tags.

### 5.6 roadmap

Fields:
- `principles[]`.
- `phases [{id P0.., name, goal, ships_a_working_slice, milestones [{id M1.., title, deliverable, exit_criteria[], depends_on[], estimate_weeks: number}], risks[]}]`.
- `first_two_weeks[]`.

View:
1. Principles.
2. A **Gantt** diagram. The caption gives the total weeks.
3. A **milestone dependency graph**.
4. Phases, each with its goal and "Ships: …". Milestones are cards with a weeks pill, the deliverable, exit criteria and depends-on. Phase risks follow.
5. First two weeks.

### 5.7 architecture

Fields:
- `overview`.
- `components [{id, name, kind, technology, docs_url, responsibility, scaling_and_failure, tenant_isolation, optional?: bool}]`.
  - `kind` is one of: frontend, api, compute, workflow, storage, queue, ai, identity, external, observability, network.
  - One component per deployable unit; never group functions together.
- `flows [{from, to, label, trigger}]`: the main path traced step by step, then the error paths.
- `trust_boundaries [{name, component_ids[], note}]`.
- `data_model [{entity, stored_in, key, fields[]}]`.
- `decisions [{title, decision, why, alternatives_rejected[], consequences}]`.
- `infrastructure_layout [{stack, contains[]}]`.
- Optional `workflow {name, description, states[]}`. Each state is `{id, name, type: task|map|parallel|choice|wait|pass|succeed|fail, component_id, detail, parent?, branch?, choices?[{label, next}], catch_to?, optional?}`. States are listed in run order. Map and parallel children name their parent; parallel children also have a branch number.

It is shown in five Tech docs tabs plus Engineering → Trade-offs:
- **Diagrams:**
  1. The overview.
  2. The **component diagram** (Mermaid), grouped by trust boundary. Nodes link to the technology's docs.
  3. The **ArchGrid** (section 5.7.1).
  4. The **sequence diagram**.
- **Components:** a numbered table with two rows per component. The zebra striping alternates per component, not per row.
  - Row 1: name, id, a kind pill, an "optional" pill, responsibility, scaling and failure.
  - Row 2: a technology chip and tenant isolation.
  - Then a flows table.
- **Data model:** entities, then trust boundaries.
- **Workflow:** the workflow state diagram. States link to the component that does the work.
- **Integrations & APIs:**
  - external and AI components with their flows;
  - every metric with a linked live API (name, URL, last value), or a pointer to link one;
  - infrastructure layout.
- **Trade-offs:** each decision with why, rejected alternatives and consequences.

**Technology chip.** The `technology` string is split into a **primary service** plus **features**.
- Splitting happens at the top level only (never inside brackets). It splits on commas, semicolons, "+ ", and connector words: "with", "via", "using", "plus", "behind", "managed by", "running on", "on top of".
- The weak words "on", "and" and "over" split only right after the service.
- A trailing parenthetical on the service becomes the first feature.
- The service renders as a dark, accent-filled chip with a small logo, linked to its docs. The features render as quieter outlined chips.
- Docs link, in order of preference:
  1. the generated `docs_url`, if it is http(s);
  2. a built-in table of official docs pages for well-known services;
  3. a web search for "<technology> documentation".
- The logo comes from a public icon set, matched by name. Cloud services are matched before languages. Unknown names get no logo, and a logo that fails to load is hidden.

#### 5.7.1 ArchGrid (a plain grid version of the component chart)

- All boxes are the same size (about 190×64).
- Column = breadth-first distance from the frontend components. If there are none, start from the components nothing flows into. Unreached components go one column after their neighbours.
- A column taller than about √(1.5·n) spills into the next column.
- Each box goes to the free row nearest the average row of its already-placed neighbours.
- Flows are straight lines from edge to edge. Opposite flows between the same pair are drawn as parallel lines. Line colour follows the source component, from an 8-colour muted palette.
- Box fill and stroke depend on the kind (see section 8.7). Optional components are dashed amber.
- Hovering a box isolates it and its lines. Hovering a line shows "A → B: label (trigger)".

### 5.8 metrics ("Success metrics")

Fields:
- `north_star`.
- `metrics [{id, name, category: business|product|operational|quality, what_it_proves, how_to_measure, target, data_source, suggested_api}]` (6–12 of them).
- `review_cadence`.

View: a north-star callout, then one numbered card per metric.

**Live value linking:**
- Each card has "Link an API for the live value". It takes a GET URL and a dot-path into the JSON reply, such as `data.0.value`.
- The URL may contain `${NAME}` placeholders. The server fills them from its own environment, so secrets never touch the database. If a variable is missing, that is an error.
- **Save and fetch** saves and then fetches straight away. Fetching is server-side, with a 15 s timeout.
- The card then shows the value or the error, "as of … UTC", **Refresh** and **edit API**.

### 5.9 revenue

Fields:
- `currency`.
- `pricing_model`.
- `assumptions[]`.
- `scenarios`: exactly three (Conservative, Expected, Optimistic), each with `years [{label, customers, revenue, cost}]` for 3 years. Values are plain numbers.
- `break_even`.

View:
1. The pricing model.
2. One table per scenario with columns Year, Customers, Revenue, Cost, Profit, Cumulative. Money is formatted in the currency. Negative values are red.
3. Break-even, as a callout.
4. Assumptions.

There is no chart.

### 5.10 journeys ("User journeys", business value)

Fields: `journeys [{persona, goal, steps [{action, value_moment}], friction[]}]` (3–5 of them).

View: for each persona, the goal, then numbered steps with the value moments highlighted, then the friction points.

### 5.11 customer

Fields:
- `summary`.
- `customizations [{area, standard, for_this_customer, why, effort: small|medium|large}]`.
- `settings[]`.
- `decisions_needed[]`.

### 5.12 watchlist

Fields: `items [{id W1.., risk, category: business|legal|security|technical|delivery|customer, likelihood: low|medium|high, impact, early_warning, mitigation, owner}]` (8–15, most serious first).

View: a table with level pills (red, amber and green outlines).

### 5.13 failures ("Failed initiatives")

Fields: `items [{name, kind: "documented case"|"common pattern", what_was_tried, why_it_failed, how_we_avoid_it}]` (4–8 of them).

View: cards marked by kind, with a caution hint.

### 5.14 public_roadmap

Fields: `intro`, `horizons` (exactly three: Now, Next, Later) as `[{when, theme, items[], benefit}]`, and `disclaimer`.

View: horizon cards, then the disclaimer.

### 5.15 checklist ("Build plan")

Fields: `groups [{name, items [{id C1.., text, why, phase_id, component_id, severity: blocker|important|nice}]}]`.

View:
- A progress bar and "x of y done".
- A filter: all / open only / blockers only.
- Groups, each with its done count.
- Each item has a **checkbox** (stored per project, per item id, with an optional note), a severity pill, its id, phase, component and why.
- Done items are struck through.

### 5.16 rating ("Assessment")

Fields:
- `seriousness {score 1–10, reasons[]}`.
- `practicality {score, reasons[]}`.
- `biggest_risk`.
- `recommendation`.

View: two score blocks coloured by score band, then the reasons, the biggest risk and the recommendation.

### 5.17 slides

Fields: `title`, `subtitle`, and `slides [{title (a claim), bullets[] (3–5, short), speaker_notes}]` (5–6 slides).

View:
- Each slide is a 1280×720 frame scaled to the column width.
- A "Show speaker notes" toggle.
- **Download PDF** (section 8.9).
- The look is described in section 12.6.

### 5.18 design_doc

Fields:
- `title`, `summary`, `background`, `problem`.
- `goals[]`, `non_goals[]`.
- `users_and_scenarios [{actor, scenario}]`.
- `functional_requirements[]`, `non_functional_requirements[]`.
- `design_overview`.
- `components [{name, responsibility, technology}]`.
- `data_model [{entity, fields[] ("name: type (notes)"), rules[]}]`.
- `interfaces [{name, purpose, request, response, errors[] ("CODE: when")}]`.
- `key_flows [{name, steps[]}]`.
- `edge_cases [{case, handling}]`.
- `alternatives [{option, pros, cons, verdict}]`.
- `security_and_privacy[]`, `observability[]`, `testing[]`.
- `rollout [{milestone, scope, exit_criteria}]`.
- `risks [{risk, mitigation}]`.
- `open_questions[]`.

View:
- About 20 numbered sections.
- Tables for components, edge cases, alternatives, rollout and risks.
- Entity cards.
- Interface cards with request, response and error codes.
- An optional **UI wireframes** section that draws the build list's mockups inline. It uses bare mode: no controls, simple boxes.

### 5.19 test_plan

Fields:
- `summary`.
- `scope_in[]`, `scope_out[]`, `approach[]`, `environments[]`, `test_data[]`.
- `suites [{name, type: unit|integration|contract|end-to-end|property|load|security|agent|manual, purpose, cases [{id T1.., title, given, when, then, priority: P0|P1|P2}]}]`.
- `acceptance_criteria[]`, `automation_and_ci[]`, `gaps[]`.

View: counts (suites, cases, P0), then one table per suite with columns Id, Case, Given, When, Then, Priority.

### 5.20 design_review ("Design weaknesses")

Fields:
- `verdict`.
- `strengths[]`.
- `weaknesses [{id W1.., title, severity: critical|high|medium|low, area, problem, evidence, impact, recommendation, effort}]` (5–12 of them).
- `quick_wins[]`.
- `questions[]`.

View: the verdict, severity counts, numbered weaknesses (problem, where, impact, fix), quick wins, strengths and questions.

### 5.21 verification

Fields:
- `summary`.
- `items [{id V1.., category, quote, source, check, how, expected, priority: must|should|stretch}]`. `category` is one of: Functional, Validation, Business rules, API contract, Data, Non-functional, Deliverables, Stretch. `quote` is the prompt's exact words.
- `ambiguities[]`.

View:
- A progress line, "verified x of y; musts a of b", with a bar.
- Items grouped by category.
- Each item has a checkbox, stored in the same per-project status store under a `verify:` key prefix.
- The quote from the prompt and its source.
- "How to check": text in backticks is shown as code, each with a copy button, plus a copy-all button.
- "Passes if".
- Ambiguities at the end.

### 5.22 final_design

Fields:
- `summary {one_liner, summary, v1_in[], v1_out[], ready_for_prd: bool, readiness_note}`.
- `features [{id F1.., name, what, priority: v1|later|cut, reason, depends_on[], merged_from[]}]`.
- `design {problem, approach, main_flow[], components [{name, role}]}`.
- `decisions [{decision, alternative, why}]`.
- `open_questions [{question, blocks_prd: bool, suggested_answer}]`.

It is shown in four tabs:
- **Summary:** the one-liner, a ready or not-ready verdict with the number of blocking questions, in v1 and out of v1, and feature counts.
- **Final features:** a table. Cut rows are styled differently.
- **Design brief.**
- **Decisions & questions:** questions that block the PRD carry a "blocks PRD" tag and show their default answer.

### 5.23 prd

Fields:
- `title`, `problem_statement`, `solution`.
- `user_stories [{n, actor, feature, benefit}]`: a long list, 30 or more for a real app.
- `modules [{name, depth: deep|shallow, responsibility, interface, tested: bool}]`.
- `implementation_decisions [{topic, decision}]`.
- `testing_decisions {good_test, modules_tested[], prior_art[]}`.
- `out_of_scope[]`, `further_notes[]`.

View:
- Title, the file name `issues/prd.md` and a copy-as-markdown button.
- Problem and solution.
- Numbered user stories: "As a/an X, I want Y, so that Z".
- A modules table with depth and tested badges.
- Implementation decisions.
- Testing decisions in two columns.
- Out of scope, then further notes.

### 5.24 issues

Fields:
- `summary`.
- `issues [{id "001"…, slug, title, type: AFK|HITL, what_to_build, acceptance_criteria[], blocked_by[] (earlier ids only), user_stories[] (PRD story numbers)}]`.

View:
- Counts: total, AFK, HITL and "can start now".
- Copy all.
- A warning banner listing any PRD user stories that no issue covers.
- One card per issue: id, title, type badge, copy button, file name, what to build and acceptance criteria.
- "Blocked by" chips smooth-scroll to the blocking issue. User-story chips show the story text on hover.

### 5.25 build_list

Fields:
- `summary`.
- `actors [{name, description, icon}]` (2–6). `icon` is one of: advisor, reviewer, engineer, executive, admin, operator, analyst, customer, investor, presenter, team, firm, person.
- `screens [{id, name, category, purpose (≤8 words), what_for, actors[], uses[] (block ids), priority: high|medium|low, + hand flags}]` (5–10).
- `blocks [{id, name, purpose, what_it_does, why_it_matters, size: small|medium|large, priority}]` (4–8).
- `links [{from, to, label}]`, between blocks.
- `journeys [{id, actor, goal, key?, steps [{screen, action}]}]` (3–8).

Hand-set or wireframe-pass fields:
- `mockups {screenId: Block[]}`.
- `mockStyle`.
- `frame {brand, host?, user?, footer?, layout?, accent?, header?: string[], fold?: {category: hostSection}}`.
- `tables [{name, group, source: data_model|added, purpose, screens[], columns [{name, type, key?, notes?}]}]`.
- `definitions [{term, meaning}]`.
- `keyMetrics [{name, meaning?, key?, area?, value?, target?, frequency?, source?, collection?, owner?}]`.
- `pipelines [{id, name, icon?, what_it_does, input, output}]`.

Legacy handling:
- Older priorities "must", "should" and "could" map to high, medium and low.
- A legacy free-text `who` per screen maps to actors.

The build list's views are described in section 6.

---

## 6. Build list views

All per-project "tracking" data for the build list lives in a per-project board record named `build_list` (section 11.1). It is separate from the document, so regenerating does not lose it. It is saved with a 400 ms debounce. It holds:
- owner per screen or block id, and status per id (not started, in progress, blocked, done);
- an icon and a colour per actor name;
- screen map placement: `mapBeside`, `mapBelow`, `mapAlignX`, `mapCut`, `mapExtra`, `mapGroups`, `mapRows`, `mapStripFrom`, `mapRestAlign`;
- actor row breaks and row labels;
- per-actor "facts": a headline figure on the first line, with details on the following lines.

Edits that change the document itself are saved straight into the build list document of the latest run (a PUT of the whole document):
- renaming an actor;
- category, model, flags, phase II, key journeys and key metrics.

Hidden screen copies (`copyOf`) are filtered out of every view except the mockups, and put back on every save.

### 6.1 Overview

- The summary, as a callout.
- **Definitions** (a definition list), if present.
- **Key metrics**, if present. Its heading reads "(k key, n in all)". It is an editable table:
  - Filters: a switch "Key metrics only (k of n)" (remembered), an Area dropdown and a text filter.
  - **Add metric** creates "New metric N", taking the key flag and area from the current filters.
  - Columns: #, Key (checkbox), Metric, Value, Target, Updated (with suggestions: Live, Hourly, Daily, Weekly, Monthly, Quarterly, Each run), Description, more/less, × delete (with confirmation).
  - Cells edit in place and save on blur. Enter (without Shift) commits. An empty name is rejected.
  - The **more** flyout under the row edits Area, "Where the data comes from", "How it is collected" and "Who monitors it". A dot on the "more" button means some details are missing.

### 6.2 Actors

A grid of actor cards, numbered. Each card has:
- A large actor badge: a filled person silhouette in the actor's colour, with the role's glyph knocked out in white on its chest. Clicking it opens an icon-and-colour picker (13 icons, 9 colours: blue, green, dark grey, red, dark red, amber, orange, purple, teal) with a "done" link.
- The name. Click to rename. A rename updates every screen and journey that names the actor, and carries its icon, colour and facts over. A duplicate name is rejected.
- The description. `**text**` renders bold.
- A **figure**: a headline number (click to edit) with a "*" toggle that reveals the details and a link to the Sources tab. Without one, an **Add figure** link.
- "N screens".
- A ↵ or ↑ link that starts a new line of cards here, or joins the line above. A row can carry a label heading.

Icon rule: every actor gets a distinct icon. A hand-picked icon wins. Otherwise the generated icon is used if no earlier actor has it, else the first unused icon. Cards in a row are equalised in height so their figures line up.

### 6.3 User journeys

- Header toggles, remembered: **Hide vertical lines** (on by default), **Hide horizontal lines**, **Key paths only** (shown when any journey is key).
- "Phase I screens only (k of n)", when any screen is marked phase I.
- The journeys list. Key journeys come first under a "Key customer paths" heading, then "Other journeys". Within those, journeys of the same actor sit together, with actors in order of first appearance.
- Each journey row has:
  - a key toggle;
  - its number;
  - the actor badge;
  - the actor name and goal;
  - a horizontal chain of numbered steps. Each step shows the action in bold and the screen name, plus a CRUD mark and a "II" badge for phase II.
- Steps that point at missing screens are marked. Questionable and out-of-phase-I steps are dimmed.

### 6.4 Screen map

Header toggles, remembered per browser:
- Hide Phase II; Hide questionable; Hide secondary; Hide components.
- Show descriptions.
- Hide eval links (on by default); Only links within groups (on by default).
- Phase I only.

The map's purpose is to draw every non-standard screen as a card, with arrows following the journeys.

**Layout:**
- Each category is a column, in order of first appearance. Uncategorised screens go under "Other".
- Categories listed in `mapRows` are laid out instead as a wrapping horizontal strip at the bottom of each band.
- `mapGroups` items are `{label, screens[], ...options}`. Each makes a horizontal band drawn as a dashed, tinted box headed "G1 · Label". The heading shrinks to fit, down to 12px, then wraps to two lines.
- The last band holds the ungrouped screens. A category column takes space in a band only if it has screens there.
- A band can be shifted to line up with a named screen in an earlier band.
- The first band labels the columns across the top. Later bands with different columns get their own small column labels.
- Placement overrides:
  - `beside`: sit to the right of an anchor screen as a sub-column. Chains are allowed.
  - `below`: sit directly under an anchor screen.
  - `alignX`: line up with another screen's left edge.
  - `stripFrom`: where a band's row strip starts.

**Arrows:**
- For each journey, consecutive steps become arrows. Hidden screens are skipped and the arrow joins their neighbours.
- Arrows between the same pair are merged. The colour is the first actor whose journey uses the arrow. Hovering lists the journeys that use it.
- Arrows are removed when they are:
  - in the `mapCut` list ("from>to");
  - to or from "eval" screens (when that toggle is on);
  - leaving their group (when that toggle is on);
  - in groups marked "no links".
- "Chain" groups draw only left-to-right neighbour arrows, in the group tint.
- `mapExtra` adds arrows labelled "Map link (not from a journey)".

**Routing:**
- Orthogonal arrows. Ends are spread along each side of a card.
- Left-to-right arrows leave the right side and enter the left side as an L or Z. The vertical run sits in the gap beside the target, with parallel runs about 6px apart.
- Cards stacked in one column get a short vertical arrow.
- A move straight down into another group enters through the top. If a card is in the way, the arrow detours through the right-hand gap.
- Upward moves within a column enter from the side.

**Cards:**
- A square number badge in a dark shade of the category colour.
- The name, up to 2 lines.
- Optionally the description, up to 3 lines. Cards are 64px tall, or 120px with descriptions.
- Bottom-right badges: CRUD (list-with-pencil), AI (robot), "?", "2" (secondary; the card also gets diagonal stripes), "II".
- Phase II cards and cards in no journey have dashed borders. Phase II cards are faded to 72%.
- Out-of-phase-I cards are grey.
- **System components** (`component` flag) are drawn without a box: a large purple database icon with the name, and the description on hover.

**Hover:** the card and its arrows are highlighted. Other cards fade to 30% and other arrows to 6%.

**Legend:** the actor colours, plus an explanation of the badges and dashed borders.

**Minimap:**
- Shown only when the map overflows. It is pinned bottom-right while the map is on screen, at most 260×300.
- It shows group boxes, cards as coloured rectangles, and the viewport rectangle.
- Click to recentre. Drag to pan: horizontal movement scrolls the map, vertical movement scrolls the page. The map's own horizontal scrollbar is hidden.

Text is measured with the page font and re-wrapped once the web font loads.

### 6.5 Screens

**Standard screens section** (screens flagged `standard`):
- Collapsed by default, with a Show (n) / Hide button. The state is remembered.
- The explanation: "The screens almost every app like this needs: accounts, users and access, and create / read / update / delete for each kind of record."
- When open, a plain screen map of these screens and their table.

**Progress:** "x of y done" (screens plus blocks) and a progress bar.

**Screens table** (fixed layout) and its legend.

Columns:
1. **#**: a reverse-video number cell.
2. **Screen**: the name in bold, a CRUD mark, and flag toggles:
   - **I**: phase I.
   - **?**: questionable.
   - **2**: secondary.
   - **II**: move to the Phase II list. Moving back re-inserts the screen before the first phase II screen.
   - **robot**: uses an LLM.
3. **Category**: an input with a datalist of existing categories. The cell is filled with the category colour, assigned in order of first appearance from an 8-colour palette. Saves on blur or Enter.
4. **Model**: the record type the screen works on. A select of existing models plus "New model…" (prompts for a name). It shows a small icon per model: a document glyph for product-like names, a person glyph for person-like names, else the first letter. "Both" shows every model's icon.
5. **Purpose**: the purpose text with a more/less toggle that reveals `what_for`. The column header has "show all / show less".
6. **Actor**: one or two columns of actor slots (icon plus name). The number of columns depends on the available width. Slot width is measured from the longest actor name, capped at 140px.
7. **Priority**: a High, Med or Low pill.
8. **Owner**: an input with a datalist of known owners.
9. **Status**: a select tinted by status.

Owner and Status are hidden when "Hide owner and status" is on.

**Model legend:** shown in the header when models exist.

**Toggles:** "Phase I only (n)", "Hide owner and status", "Show secondary (n)", "Show questionable (n)", all remembered. Toggling Phase I only keeps the clicked checkbox at the same screen position, so the page does not jump.

Row styling:
- Done rows are muted.
- Questionable and secondary rows are styled differently.
- Out-of-phase-I rows are greyed and desaturated.

A separate **Phase II screens** section ("Features we might build later") uses the same table.

### 6.6 UI mockups and Styled mockups

See section 7.

### 6.7 Building blocks

- A **block chart** (if there are links), with a "Show screens" toggle.
- A table with columns #, Building block, Purpose (more reveals "What it does" and "Why it matters"), Size (S, M or L, with a tooltip), Priority, Owner, Status.
- Footnote: "Size: S = days, M = a few weeks, L = a month or more."

**Block chart:**
- Boxes are about 210×100. Each has a numbered accent square, the size letter, the name (3 lines) and the purpose (2 lines).
- Ordering:
  1. A depth-first search drops links that loop back.
  2. Each block's rank is its longest path from a start.
  3. Unlinked blocks go last.
- Layout is a **snake** of at most 4 columns. Row 1 runs left to right, row 2 right to left, and so on, so most links join neighbours.
- Links:
  - neighbours on a row: a straight arrow with the label above;
  - neighbours in a column: a vertical arrow with the label beside it;
  - anything else: the link drops into the gap between rows and runs in its own lane.
  - Labels wrap to 2 lines and have a halo.
- With "show screens", a row of small grey screen cards sits above ("SCREEN n · PHASE II"). Each screen has its own lane, with square lines ending in dots on the blocks it uses.
- Hover highlights the related links, blocks and screens.

### 6.8 Pipelines

A table with columns #, Pipeline (a 34px line picture chosen by icon: ingest one document, ingest many, classify holdings, classify documents), What it does, Takes in, Produces.

### 6.9 Table definitions

- Heading: "Table definitions (N)".
- An explanation says the tables are proposed for the screens, excluding phase II. It says how many come from the architecture's data model and how many are **New**.
- Tables are grouped by group heading.
- Each table is a numbered, collapsible row: name, a New badge, and the purpose.
- Expanded, it shows a numbered column table (Column, Type, Key, Notes) and a "Used by" line listing the screens.

---

## 7. The mockup renderer

### 7.1 Purpose

The renderer draws each build-list screen as a clickable lo-fi page inside an app frame. Its uses:
- reviewing proposed screens;
- walking a client through them, with numbered callouts;
- comparing visual looks.

Navigation inside the frame works. Most inputs are inert, but some blocks are fully interactive (section 7.4).

### 7.2 Which screens are drawn

Screens that have mockups and are not `component` screens. With "Phase I only" on, only phase I screens are drawn; once any screen is phase I, the others are greyed in the menus. Screen copies (`copyOf`) are drawn; they let one screen appear in two places in the menu.

### 7.3 Two rendering modes

The "Full screen contents" checkbox (remembered) switches between:
- **Simple** (the default): each block is a labelled grey box, or a few input lines.
- **Full**: every block is drawn in full: tables with rows, the chart line, every form field.

Interactive blocks behave the same in both modes.

### 7.4 Block vocabulary

A block is an object with a kind `k` and props. Unknown kinds render nothing.

**7.4.1 Kinds the AI wireframe pass may write** (a closed set, validated by schema):

| k | Props | Behaviour |
|---|---|---|
| action | `items [{label, open?, primary?}]` (the first is primary) | The page's action buttons, placed in the page title row's right-hand slot. `open` is a screen id that opens with the current record. Each button gets a line icon from its label (download, print, upload, add/plus, sparkle for "AI", retry, approve, edit, run, new …). "Download…" buttons are icon-only, with the label as tooltip. |
| kpi | `items ["Label value"]` | Headline tiles. Simple mode: up to 4 boxes; a trailing number ("Late 3", "$48.2k", "97.4%") shows large over its label. Full mode: a placeholder bar over the label, with an icon chosen from label words (queued, in progress, warning, failed, done, money, time, accuracy, documents, people …). Optional `byType`: alternative items when a category filter is on. |
| tabs | `items`, `on?` | A tab row. **Live** if any block on the page has a `tab` prop matching an item: clicking switches which blocks show, remembered per page for the session. Otherwise static. Simple mode draws it only when live. |
| form | `fields[]` | Full: a responsive grid of labels and empty boxes. Simple: up to 4 fields. |
| filters | `items`, optional `select {label, options, expand?, colors?}`, `label` + `joined` | Filter chips. **Live** only if a table, heatmap or record map on the page can be filtered by them (rules below). Otherwise static. `select` is a dropdown whose first option means "no filter"; with `expand` it becomes a segmented button bar with colour swatches. `joined` draws the chips as one segmented bar with a label. |
| steps | `items` | Numbered circles with labels (status stages). Full only. |
| btns | `items` | In-page buttons (the first is primary). Full: all. Simple: the first 2. Inert. |
| chart | `label` | Full: a bordered box, title and a generic rising polyline. Simple: "Chart: label". On the **styled** tab it becomes a real chart (section 7.6). A label containing "diagram" always stays a placeholder. |
| note | `text` | A grey callout with a left rule. Full only. |
| card | `title`, `lines 1–4` | A bordered box with the title and N grey bars. Special case: a card titled "Key facts" on a page opened with a record lists that record's fields. |
| drop | `label` | A dashed file-drop box. |
| items | `cols`, `rows`, `caption?`, `foot?`, `link?` + richer props (below) | The main interactive table. |
| cols | `left[]`, `right[]` | Two equal columns of blocks, recursive. |

Conversion rules from the AI output:
- The first action is marked primary.
- Card lines are clamped to 1–4.
- Rows are padded or trimmed to the column count.
- Every `open` or `link` that names a screen id that does not exist is dropped, so no button ever opens nothing.
- The accent is kept only if it is a valid `#rrggbb`.

**7.4.2 `items` table: full behaviour**

- Rows are always numbered.
- Numeric columns are detected (numbers, money, %, multiples, basis points, K/M/B) and right-aligned.
- Zebra striping.
- **link**: the first column becomes a link that opens that screen with the row as its **opened record**. The record holds:
  - column → value pairs;
  - optional per-row `details`;
  - shared `context` facts;
  - a `_title` from a `title` template like "{Column} for {Other}";
  - an `_id` from a parallel `ids` array.
- **rowLinks** `[{label, link}]`: extra per-row links in a trailing column. Known labels become icon buttons; the rest are text links.
- **Status column**: a column named Status gets an icon and colour per value:
  - Done: check.
  - In progress: clock.
  - Needs review: warning.
  - Failed: ×, and the whole row is tinted red.
  - Not started: dashed circle.
  - "State · step" puts the step on a second line.
- **star**: a star column. Stars are keyed by the first-column value and shared across lists.
- **add** "Add X" with `addFields` and `addRest`:
  - An "Add X" primary button goes in the title slot.
  - It opens an inline form. The first field is required (*). Blank fields become "Not given", and the other columns are filled from `addRest`.
  - Added rows last for the session (in memory) and show on every list with the same link.
  - The footer reads "Showing N of N".
- **preview**: a tiny page thumbnail in the first cell, chosen by the row's kind: text page, report with chart, or table. Hovering shows a large floating preview.
- **from** + **where**: reuse another screen's list, filtered to rows whose `where` column equals the opened record's name, with that column dropped.
- **source**: several blocks for different data sources. If one is picked, only it shows; otherwise each shows under its own caption.
- **tab**: show this block only under the matching live tab.
- **Footer**: `foot`, or "Showing X of Y" when filtered.

**7.4.3 Filtering rules (chips and tables)**

For a table:
- A chip equal to a value in some column keeps rows with that value.
- A chip of the form "<Value> <column> only" keeps rows where that column equals Value.
- Chips on the same column combine with OR. Chips on different columns combine with AND.
- Chip state is remembered per page for the session.

For a heatmap:
- A chip naming a column keeps that column. A chip naming a row tag keeps the tagged rows.
- A range option such as "> 10%", "Below 5%", "5% to 10%" or "10% and above" fades the cells outside the range. The colour scale stays that of the whole table.

A card inside `cols`, titled after the first table row, follows the first remaining row after filtering. If nothing is left it reads "No findings match these filters".

**7.4.4 Richer kinds for hand-written mockups** (generic):

| k | Behaviour |
|---|---|
| table | Legacy grid: `cols` plus a row count. Full mode draws grey bars; simple mode draws a box "List: …". |
| links | A titled list of link-styled labels (inert). |
| summary | One row of headline tiles. Each item has a `label`, plus a `value` or a `field` (a key of the opened record), an optional `sub` or `subField`, and a `tone` (ok, warn or bad) that colours it. |
| starred | For each source screen, "Starred <name> (n)" and its list filtered to starred rows. With none: "Nothing starred yet. Star one from the <screen>." |
| heatmap | `title`, `corner`, `cols`, `rows`, `values` (number or null), `unit`, `digits`, `hue`, `note`, `rowTags`. Cells are shaded from light to dark across the whole table, with white text on dark cells. Null shows "–". Each cell has a "row, col: value" tooltip. A fixed 140px label column keeps stacked heatmaps aligned. Legend: a gradient plus the note. With nothing left after filtering: "Nothing matches these filters". On the styled tab the hue mixes the look's accent. |
| narrow | Child blocks in a centred 300px bordered panel, for example a sign-in box. |
| runner | A mock test runner. Toolbar: Run all, Run failed, Stop, plus the command and folder. Then a summary bar, a test tree grouped by file (✓ ✗ ↓ ◌ ○, ms, error block), and a streaming log. Tests "run" one by one on timers. |
| job | A generic live job (apply fixes, a refactor). Same layout as runner. It can tick items in or out before running, stop on failure, and offer "rerun failed". The wording is configurable. |
| export | A checklist of exportable items, each with a format radio and a per-format size. The button reads "Export N files" / "Pick something to export", and shows "Ready: …" afterwards. |
| docviewer | A paged document viewer: Previous/Next, "Page x of y", a thumbnail strip with dots for the stages citing each page, and pages drawn as grey lines with quoted sentences highlighted in their stage colour. Beside it, a "Citations (n)" table; clicking a row turns to its page and marks the quote. |
| evidence | A details table with a "Where" column (p. N links) beside a docviewer. Clicking a row marks its sentence. |
| stages | Numbered stage cards: status icon, text, an "Open <stage>" link, and a tick box choosing which stages annotate the docviewer. With `tabs`, it is a numbered tab strip that navigates while keeping the opened record. |
| docpreview | The opened record's first page drawn large, with a status badge. |

**7.4.5 Specialised interactive kinds** (generic machinery, each suited to certain kinds of projects):

| k | Behaviour |
|---|---|
| fundmap ("record treemap") | Category boxes subdivided into tiles. Tile area ∝ √size. Colour is the value vs. the median (green above, red below, grey near). A hover bar shows the details. Clicking a tile opens the record's detail screen. Options (remembered): logos on tiles, background, gaps, category colours. It responds to filter chips and range dropdowns. In the original it reads a built-in sample dataset; a rebuild can feed it from `items` rows. |
| trackgrid | A timeline grid: sections across, tracks down. It has a ruler, a playhead with play, pause and seek, mute and solo per track, and an optional lyrics lane. Clicking a cell opens a prompt editor for that track and section. |
| drummachine | A 16-step sequencer: up to 4 pattern slots, tempo (60–180) and swing (0–40%). Each voice has a pad (plays its sound) and a mute. Steps cycle on → soft → off. Sounds are synthesised with the Web Audio API. An upload panel runs a fake analysis that "finds" patterns to load. |
| choreo | A keyframed timeline over a 3D stage: groups of figures that move between formations (line, column, V, circle, diagonal, block, cluster). Audio or video can be loaded with a waveform. It has marks, draggable keyframes, an inspector with a mini top-down plan, orbit, zoom and preset camera views, and keyboard shortcuts (Space, M, Delete, arrows). |

All interactive block state is in memory, except stars and the record-map options (browser storage).

### 7.5 The app frame

**Outer layout.** Up to four parts:
- the **screen list** on the left, 220px;
- the **mockup**;
- the **Explanation** and/or **Callouts** panels on the right.

Under 900px they stack.

**Screen list:**
- Screens grouped by category, under uppercase headings.
- Each row: the number (the id without "S"), the name and a CRUD mark.
- The current screen is drawn inverted. Out-of-phase screens are grey.
- The last-picked screen is remembered.

**Pager** under the frame: Previous · "x of y" · Next.

**Explanation panel:**
- "Screen N · Category", then the name, purpose and what-for.
- "Used by" (actors with icons).
- Building blocks.
- Details: priority, phase I or II, uses an LLM, CRUD, standard.

**Browser chrome** (web platforms):
- Three dots and back, forward and reload icons.
- A pill-shaped URL with a padlock.
- Host: `frame.host`, else `app.<brand-slug>.example`.
- Path: `/<screen-slug>`, plus `/<record-type>/<record-id>/<record-name-slug>` when a record is open.

**Header:**
- Light grey, with a 3px accent bottom rule.
- A **logo placeholder**: a dashed box with "LOGO" on its top edge and the brand name inside.
- Top-menu sections (Top menu type only).
- A search box (not on phone).
- The user button: the name (hidden on phone and extension), an avatar circle and a chevron.
- The account menu: name and a placeholder email, My profile, Help and support, a divider, Sign out. It closes on an outside click.

**Footer:** `frame.footer` or "<brand> mockup" on the left, "Version 0.2" on the right.

**Title row above each page:**
- A breadcrumb. A screen not in the menu shows "Parent / Page". The parent is clickable and named after the open record when it is a detail page.
- The page title:
  - with an open record: the record's name on its detail page, else "<Screen>: <record title>";
  - an optional screen-number prefix, a CRUD mark, and a dashed "Phase II" badge;
  - a star toggle on detail pages.
- A right-hand slot holds the page actions and "Add" buttons.

**Navigation rules:**
- A screen reachable only from another (a sub page) highlights its parent in the menu. Its breadcrumb points back to whichever screen opened it, falling back up to 5 ancestors if a parent is hidden.
- A link to a hidden screen redirects to its shown sub page.

**Accent:** defaults to muted olive green, or `frame.accent`. It colours primary buttons, the header rule, the selected menu item (an inset 3px bar and accent text), active tabs, badges and the role switcher.

### 7.6 Wireframe types (layouts)

Each type has a navigation style, a platform, a label, a description and a 64×44 line-sketch thumbnail.

1. **Side menu** (web): a left rail of collapsible category sections. In generic frames they are all open, with an Expand-all / collapse-all button. Each item has a line icon picked from words in its name and a colour cycled from a 10-colour palette.
2. **Top menu** (web): sections in the header, with the active one accent-underlined. A tab bar under the header lists the active section's screens (hidden if fewer than 2).
3. **Tabs** (web): one tab bar of every screen under the header.
4. **Workspace** (web; shaped like this app itself):
   - No standard header.
   - A left **records sidebar**:
     - the logo;
     - **+ New**, which opens the target of the first list's add/new/create/import/upload action, else that list;
     - a link to the list;
     - "Search <list>";
     - the first 10 rows as numbered items (tile, bold name, grey second column). Clicking one opens its record, and the active one is highlighted.
   - A slim header over the middle: `frame.header` sections as icon links on the left, the avatar on the right.
   - Big section tabs over sub-tabs. These are omitted on pages of header-menu sections.
   - A right tool rail of inert icons: Assistant, Console, Activity, Help.
5. **Desktop app:** a window title bar (dots and brand) instead of a URL bar, then a side menu.
6. **Phone:** a 375px frame with a thick dark bezel and 28px rounded corners. A bottom tab bar of icon-over-label tabs, scrollable sideways. No search box, no user name.
7. **Extension:** a 380px popup with a shadow, under a strip with a puzzle icon, the brand and "extension". Tabs. No user name.

`frame.fold {category: hostSection}`: a folded category gets no tab or menu entry of its own. Its screens are reached from buttons inside the host section.

### 7.7 Control bar (both tabs)

- Heading: "UI mockups (n)" or "Styled mockups (n)", then an intro line:
  - UI mockups: "Lo-fi wireframes of each screen: layout and labels only, no real data. Components are left out."
  - Styled mockups: "The same screens as UI mockups, styled: pick a look under Style above."
- **Layout badge:** "AI recommended" when the project has a frame, else "Customized" (custom shell).
- **Style picker** (Styled tab only): a fold-out "Style: <current>" of radio cards (swatch, name, description). The choice is saved to the project's `mockStyle`. The browser's last pick is only the default.
- **Panels:** a segmented group, Screens / Mockup / Explanation / Callouts. Each shows or hides its panel; the last one on cannot be turned off. Defaults: Screens and Mockup on.
- **Phase I only (n)**, when relevant.
- **Accent** colour input (generic frames only). It applies immediately, saves after a 400 ms debounce, and shows "Not saved: <error>" on failure.
- **Checkboxes:** Show screen numbers in menus; Full screen contents; Show callouts (n); and, on the Styled tab only, Show footer. The footer is a full **site footer** inside the frame: brand mark and links on the left; copyright, legal link rows and a disclaimer link on the right.
- **Wireframe type picker** (generic frames only): a fold-out "Wireframe type: <current>" with a **Details** link to the gallery. It lists the 7 types, numbered, each with its thumbnail and description. Picking one saves `frame.layout`. It is disabled, with a tooltip explaining why, when the change cannot be saved.

**Looks (styles).** Each look is a token set (background, surface, ink, muted, line, header background/ink/rule, nav, rail, accent, link, table header, zebra, radius, shadow, fonts, padding, gap) plus a few overrides:

| Look | Character |
|---|---|
| Private bank | Navy header with a gold rule, warm off-white page, gold accent, serif headings and numbers, 2px corners, no shadows, roomy padding. |
| Modern fintech | All white, one bright indigo accent, rounded cards (about 12px) and controls (about 8px), soft layered shadows, Inter. |
| Ops console | Near-black dark theme, teal accent, dense padding, 6px corners, monospace numbers. |
| Retail brokerage | Green header bar over a white menu bar, warm off-white page, large light-weight headings, pill buttons, underlined blue links, a search box and a round chat button in the header, simplified unboxed tables. |
| Dark dashboard | Charcoal panels with hairline borders, soft green accent, sky-blue links, a geometric sans, 6px corners, pill filter chips. |
| Amber terminal | Retro mission control: orange monospace in all caps on black, square corners, boxed panels, amber-filled selection, a faint text glow. |

**Charts on the styled tab.** Real charts with axes and seeded fake data, shaped by the label:
- "by …" categories → horizontal bars;
- quarter, month, week or day words → bar charts with matching x labels;
- "24 hours" → an hourly line;
- anything else → a 12-month line with an area fill.

Units are inferred from words: % for accuracy or score, money for revenue or value, ms for response time, k for tokens. Hovering shows a crosshair and a value tooltip. The chart is redrawn at its real pixel width.

### 7.8 Wireframe gallery page (`#wireframes`)

- Lists every wireframe type, numbered, with its thumbnail and description.
- The picked one is drawn live in bare mode: simple boxes, no controls.
- By default it uses a built-in **sample app**: a small 6-screen field-service app with jobs, a schedule, customers, invoices and reports. The sample exercises most block kinds.
- A "Sample app | <project>" toggle switches to the open project's screens.
- It is read-only; the project's type is changed on its UI mockups tab.
- It has a Close button.

### 7.9 Custom shells (capability)

A project whose build list has no `frame` is drawn in a **custom shell**: a hand-built app frame with its own header, menus, views and record flyouts, coded specifically for that project. The type picker is hidden for such projects. A rebuild should support a pluggable custom shell. It must offer these generic capabilities:
- **Role-based subsites.** Several internal views and several external views, each with its own menu. A segmented "view as" switcher with a sliding highlight moves between them, and each subsite remembers its last page.
- **A secondary bar of "areas"** for internal views. Each area has its own menu, with headings, dividers, cross-area links, collapsible sub-lists that filter a screen by a category, and favourites.
- **Screen search:** find by name or number; Enter opens the first hit.
- **An environment bar** (dev, test, prod), coloured per environment. Prod has a read-only lock and a warning banner. The bar can be minimised to a thin strip.
- **"Act as" another user,** with a short "Reloading data…" toast.
- **A privacy-masking switch** that hides names and sensitive fields.
- **A "selected record" bar** over the page, with a picker and Unselect.
- **Docked record flyouts** (for example details, holdings and notes, with notes that can be added and edited).
- A per-page **Ask** chat panel with canned suggestions.
- Unread badges, and an always-open "General" menu section.
- **A printable multi-page report view** for a record. Its developer-only **markup** mode lets you select text and attach correction notes. The notes are highlighted in place with numbered badges and listed beside the report, and they also show as an "errors" table on a designated page.

Custom-shell state is kept in browser storage.

### 7.10 Callouts

**Data model.** One callout is:
- `id`, `screen` id, `site` (the role or subsite, or "any");
- `path`: tag:nth-of-type steps from the frame root;
- `tag`, `label`: the element's own text, first 80 characters, used as a fallback locator;
- `text`, `side` (below, right, above or left), creation time;
- an optional `look` override.

**Look options:**
- colour: 9 hues (orange, red, pink, purple, blue, teal, green, yellow, grey);
- shade: light (with dark text), medium or dark;
- number size: 16–96px;
- arrow on or off;
- arrow target: the item, the number, "level" (stops at the window edge, level with the number) or "straight";
- bend: elbow (rounded right angles), sharp or direct;
- placement: beside the item, outside the window on the left, or outside on the right;
- number repeated in the note;
- square corners;
- highlight padding 0–24px; highlight as outline or underline; highlight width 1–12px;
- global only: alternate colours (one colour; each callout a different colour, cycling hues then shades; or every other one in a second colour).

There is one global look, and per-callout overrides win.

**Placing:**
1. In the Callouts panel, **+ Add callout** enters picking mode.
2. The element under the pointer is outlined. A click lands on the nearest meaningful control (button, link, label, input, cell, list item, heading, tab, image or whole SVG). The app's own click handler is blocked. Escape cancels.
3. A "New callout" form opens: "On '<label>' · <screen>", a textarea (Ctrl/Cmd+Enter saves), the note side, a collapsed "Override the look for this one", and "Every role" (otherwise the current role only). Save / Cancel.

**Rendering:**
- An overlay inside the frame, re-measured every 250 ms and on scroll or resize.
- Each callout draws:
  - an outline ring;
  - a numbered disc on the item's top-left corner;
  - an optional note box (about 240px), offset to its side and clamped inside the frame;
  - an optional SVG arrow.
- Outside placement reserves a gutter beside the frame. Notes are stacked level with their items without overlapping. Arrows route along the gutter.
- Layer order, bottom to top: outlines, arrows, notes, numbers.

**Numbering:** a callout's position among the callouts on the same screen.

**Panel:**
- "Callouts (n)", a "Show on the mockup" toggle, and a collapsible global look editor.
- Callouts grouped by screen and role.
- Each row has:
  - a coloured number;
  - the text (click to go there: switch role and screen, show callouts, focus this one);
  - edit (text, side, override, role);
  - up/down reorder;
  - remove (with confirmation).
- Hovering a row focuses its callout on the mockup.

**Visibility:** only the current screen's callouts, for the current role or "any".

**Storage:** the original keeps callouts in browser storage only, keyed by screen id. A rebuild **should** store them per project on the server instead, for example in the board store.

### 7.11 Persistence summary for mockups

**Server (inside the build_list document):** `mockups`, `frame` (layout and accent saved from the UI, the rest by hand) and `mockStyle`.

**Browser storage:** UI preferences. These are last screen, full mode, panels, numbers, the footer toggle, the fold-outs, stars, callouts and record-map options.

**Memory only:** added rows, live tab and filter choices, opened records, and the internal state of interactive blocks.

---

## 8. Generation pipeline

### 8.1 Providers

**Socket (the default when no API key is set):**
- A local WebSocket service on 127.0.0.1 (default port 8787) runs the `claude` CLI headless on the machine's Claude Code login. No API key is needed.
- The protocol:
  - The client sends `{prompt, sessionId, resume:false, model?, partial:true}`.
  - The service replies with frames: `accepted`; `queued {position}`; `system init {model}`; `stream_event` text deltas (when partial streaming is on); `assistant {message.content[]}`; `result {is_error, result}`; `error {reason, code?, signal?, stderr?}`.
- The service runs one job at a time and queues the rest.
- The model is a CLI alias: Default (none), opus, sonnet, haiku or another alias. It is picked in the header and remembered per browser.
- If the service is down, the server tries once to auto-start it with its ensure script (detached), then rechecks the port.
- Per-job timeout: 10 minutes, counted from when the job leaves the queue, not while queued.
- Errors are typed: socket-down, claude-error, job-failed (with exit code, signal and the stderr tail), timeout.

**API (the default when an Anthropic credential is set):**
- The Anthropic SDK with **structured outputs**: the zod schema is converted to an output format.
- High effort, max tokens 64k, streaming.
- The model is configurable by environment variable.
- Stop reasons: "refusal" gives "The model declined this request."; "max_tokens" gives "The model ran out of room. Shorten the spec and try again."

Either provider can be forced with an environment variable.

### 8.2 How a document is asked for

**System prompt intent** (in my words, not copied):
- You are a principal engineer writing a blueprint from a non-engineer's spec.
- Produce only the requested document.
- Be concrete and name exact services and libraries where the stack allows.
- Never invent requirements; state assumptions.
- Prefer the simplest design.
- Every roadmap phase ships something a user can touch.
- Write for a reader who did not see the spec, in short sentences.
- In documents for non-technical readers, avoid acronyms, product names and slang.

**Socket framing.** The CLI has no structured output mode, so:
1. The prompt adds: "this is not a coding session; ignore the working directory; do not use tools; reply with ONE JSON object only, no prose, no fence". It then embeds the JSON Schema of the document and the task.
2. The reply is parsed. If it is fenced, take the inside of the fence. Then take the outermost `{…}`.
3. It is validated with zod.
4. On failure it is sent back **once** with the first validation issues and the previous reply (truncated), asking for a corrected object. A second failure fails the job with a message.

**User message shape.** Each document's prompt is:
- the spec, in a `<spec>` tag;
- the project's ideas & concerns, if any, in a tag explaining these are the team's own notes to weigh;
- the template guidance, if any, in a tag saying to follow it in every document;
- the extracted constraints, in a `<constraints>` tag;
- the earlier documents it reads, each in its own tag;
- the task instructions (intent summarised per document below).

### 8.3 Order and inputs

The run takes a list of documents to write ("only"). Without one, it uses the project template's list. Documents not being rewritten are read from the previous run, so later steps still have their inputs. Every finished document is **saved immediately**, so the UI can show progress. `stage` is updated as each job starts.

1. **constraints**: from the spec. If constraints were supplied (the edit form), save them instead and skip the model.
   - Intent: extract functional requirements, non-functional requirements and hard constraints first, then the rest; list assumptions and open questions honestly.
2. **Batch 1, in parallel** (they read only the spec and constraints):
   - **plain**: for a non-engineer; plain words; every technical term goes in the glossary.
   - **roadmap**: tracer-bullet phases. The first slice runs end to end; each later phase deepens one part. Exit criteria a reviewer can check.
   - **architecture**: short lowercase ids; one component per function or worker; trace the main path step by step; flows must reference real ids; every component in exactly one trust boundary; fill the workflow states if the system is orchestrated; record the arguable decisions.
   - **purpose**: problem, why now, who benefits, goals and non-goals, the cost of doing nothing; do not restate the architecture.
   - **business**: explained three ways (executives, the team, customers); how it makes money and what it costs; honest ranges with stated assumptions.
   - **design_doc**: a senior engineer's review-ready design. Expand an idea into a complete buildable design. Ground it in the spec's real entities and rules. Define interfaces precisely, with every error code. Give state transitions and invariants. Cover the edge cases (partial operations, duplicates, concurrency, invalid transitions, money that must balance). The first rollout milestone is the smallest end-to-end slice.
3. **Batch 2, in parallel** (reads batch 1):
   - **metrics** (reads purpose, business, architecture): tie each metric to a goal or revenue mechanism; name where its data lives and a query or API call for it.
   - **revenue** (reads business): 3 scenarios × 3 years; plain numbers; every assumption stated.
   - **journeys** (reads purpose, business): one per main user type; mark value moments and friction.
   - **customer** (spec only): how it is adapted for the customer named or implied, or for a typical first customer.
   - **watchlist** (reads business, roadmap, architecture): pull in the risks already named and add the missing ones; early warning and owner for each.
   - **failures** (reads purpose, business): "documented case" only for widely reported examples it is confident about; never invent a company; otherwise "common pattern".
   - **public_roadmap** (reads roadmap): Now, Next, Later; customer-visible only; no internal detail or dates.
   - **features** (reads design_doc if present): 5–10, one per real capability; core vs stretch from the spec.
   - **build_list** (reads purpose and design_doc if present): manager-level. Actors, screens with shared categories, building blocks a manager would recognise (never modules or services). Plain words only. `uses` ids. 3–8 journeys covering every actor. Links between blocks so they form one connected chart. Word limits: purpose 8 words, other descriptions 20.
   - **test_plan** (only if design_doc exists): every interface, transition, invariant and edge case covered; concrete values; exact expected results; negative cases for money rules; concurrency and retry cases; P0 only for what must pass to ship.
   - **design_review** (only if design_doc exists): a skeptical principal engineer. Real flaws, each tied to the exact section, entity, endpoint or rule, with a concrete failure and a fix. No generic advice. Blunt.
   - **verification** (reads the spec and design_doc): line by line through the prompt; every explicit requirement becomes at least one item with a verbatim quote; a concrete "how"; never add requirements the prompt does not state or imply.
4. **final_design**: waits for batch 2. Reads purpose, features, design_doc, the build list (actors, screens, blocks, journeys only), architecture and roadmap.
   - Intent: merge everything into one settled scope; dedupe features and list what was merged; v1, later or cut, with reasons (cut items are kept so they are not argued again); keep v1 small; a design brief; arguable decisions with alternatives; open questions with defaults, flagged if they block the PRD; summary last; do not add features.
5. **prd**: waits for batch 2. Reads final_design, purpose, design_doc, architecture, the build list (actors, screens, journeys) and roadmap.
   - It also includes the user's own **PRD skill** text, if a skill file exists in the user's Claude skills folder. That text is wrapped with instructions: you are not interactive, do not ask questions, do not explore a repo, do not write files; put the content in the JSON.
   - Intent: build from final_design's v1 (later and cut go out of scope); use the domain words; a long user-story list (30+ for a real app); look for deep, testable modules.
6. **issues**: only if a PRD exists. Reads the PRD plus the user's **issue-slicing skill** text, wrapped the same way.
   - Intent: thin vertical slices, each demoable; the first is the thinnest end-to-end path; prefer AFK; every user story covered; blocked_by only names earlier ids.
7. **wireframes**: only if the template asks for wireframes and the build list was written in this run. Reads design_doc and the build list (actors, screens, journeys).
   - Intent: a lo-fi wireframe for every screen as 3–7 blocks; realistic, consistent sample data in this domain; buttons and table links open screens following the journeys; show rules, error codes and states on the screen that enforces them; use cols to put a form beside a table; no login, settings or help screens.
   - It also picks the frame: brand, a made-up host, a placeholder user, a wireframe type and an accent colour.
   - The output is converted (section 7.4.1) and merged into the build list as `mockups` and `frame`. The build list is then re-saved.
8. **checklist** (reads roadmap, architecture): one verifiable action per item, linked to phase and component ids or "all"; groups for tenant isolation, security, infrastructure as code, testing, observability, cost and launch; blockers marked honestly.
9. **rating** (reads architecture, roadmap): blunt scores.
10. **slides** (reads purpose, business, roadmap, metrics, rating): 5–6 content slides for a mixed audience; headlines are claims; no acronyms on the slides.

When everything succeeds the run is marked **done**. Any thrown error marks the run **failed**, records the message (API errors include their status), and keeps every document already saved.

### 8.4 Templates

| Template | Documents | Wireframes | Hide unused tabs | Opens on |
|---|---|---|---|---|
| Full blueprint (default) | every document except the four design-doc ones (design_doc, test_plan, design_review, verification) and the two on-demand ones (prd, issues) | no | no | Overview |
| Design document | constraints, features, design_doc, test_plan, design_review, verification, build_list, final_design | yes | yes | Design doc |

The template list is the built-ins, overridden by any saved edits (by id), plus user templates.

Validation:
- At least one document is required, and constraints is always added.
- Wireframes are only allowed when build_list is included.
- Text fields are capped at 8000 characters.
- The id is a slug of the name, made unique.

### 8.5 Regeneration rules

- **Generate** (header): writes the template's documents.
- **Regenerate this document** (refresh icon): writes exactly that document.
- **Generate this document** (a missing document) and Process-panel buttons: write the document plus any of its inputs that are missing. The input map:

| Document | Inputs |
|---|---|
| metrics | purpose, business, architecture |
| revenue | business |
| journeys | purpose, business |
| watchlist | business, roadmap, architecture |
| failures | purpose, business |
| public_roadmap | roadmap |
| test_plan | design_doc |
| design_review | design_doc |
| issues | prd |
| final_design | features, design_doc, build_list |
| checklist | roadmap, architecture |
| rating | roadmap, architecture |
| slides | purpose, business, roadmap, metrics, rating |

- **Edit constraints → Save and regenerate everything else**: constraints override, plus every other document.
- Only one run per project at a time. Starting a second returns 409.
- After a run that wrote the PRD or the issues, the files are written to the project folder automatically (section 9.1).
- Hand edits to a document (a PUT of the whole JSON) overwrite it in the latest run.

### 8.6 Streaming progress: run log and console

**Server side:**
- An in-memory log per run, keeping the last 10 runs and at most 4000 events per run. It is not persisted.
- Event: `{id, seq, t, job, kind, text}`. `kind` is one of: start, queued, accepted, init, text, delta, retry, done, error, stage.
- Consecutive deltas from the same job merge into one event (up to about 2000 characters). Merging bumps `seq` and `t`, so polling by `seq` picks up the longer text.
- Logged moments: each job's start ("Writing <doc> (Nk characters of input)"); queue position; accepted; model init; streamed text; validation retries; done ("Done in Ns"); errors.

**Endpoint:** `GET /api/runs/:id/log?after=<seq>` → `{seq, events[], known}`.

**Client console (Documents tab):**
- Polls every 1 s while running, 5 s otherwise. Failed polls are ignored.
- Groups events into one block per job. A new "start" after an ended block begins a new block.
- Each block shows:
  - the job name and status (working, queued, done, failed);
  - "last output Ns ago", which turns stale after 60 s;
  - elapsed time;
  - the status lines;
  - the **reply box**.
- The reply box parses the streaming JSON **partially** and renders it as a document while it grows:
  - keys become humanised headings;
  - primitives become paragraphs;
  - arrays of primitives become bullets; arrays of objects become numbered items, with short fields inline.
  - A Raw JSON / Formatted toggle.
  - It sticks to the bottom unless the user has scrolled up.
- Partial parse rule: close any open string and open brackets, drop a trailing comma, and try to parse. If that fails, back off to the latest cut point (after a complete value, or just inside a bracket), up to 8 tries.
- Empty states: "Press Generate, Rewrite PRD or Rewrite issues…"; "no console for this run" (when the run predates a server restart); "Starting…"; "Claude is writing the reply…" with animated dots.

The project state is also re-fetched every 2 s while a run is running, so documents appear as they are saved.

### 8.7 Diagrams (server-built Mermaid)

All diagrams are text built in code from the documents. They are returned with the project state as `diagrams {architecture, sequence, workflow, gantt, milestones}`. Labels are escaped, and node ids are sanitised with a prefix.

**Component flowchart** (left to right):
- First, collapse the workflow steps. When there is a workflow and a workflow-kind orchestrator, hide the step components (compute components whose technology suggests a function, worker, container or job). Redirect their flows to the orchestrator, drop self-loops, and merge duplicate edges into one labelled "(+N more)". Managed services the steps call stay on the chart.
- Shapes by kind: frontend stadium; api, compute, observability and network rectangle; workflow hexagon; storage cylinder; queue subroutine; ai rounded; identity parallelogram; external asymmetric flag.
- Node label: the primary service in italics, the name, then the features in small text. The orchestrator adds "runs N steps, see the workflow chart".
- Trust boundaries become subgraphs. External components are never boxed, and a boundary with fewer than 2 members gets no box. Nodes are declared in boundary order, to keep the layout stable.
- Edge colour follows the source component's index, from an 8-colour muted palette: steel blue, green, rust, purple, teal, ochre, plum, olive.
- Classes: storage beige; ai pale blue; workflow pale green; identity pale red; external grey dashed; optional amber with a thick dashed border (this wins over the kind).

**Sequence diagram** (auto-numbered):
- Participants in order of first appearance.
- One message per flow. Error-looking flows (fail, error, retry, dead letter, timeout) use dashed arrows.
- A note with the first plain-description step, cut to 80 characters.

**Workflow state chart** (top to bottom, in the style of a state-machine console):
- Start and End circles.
- Node label: the service in italics, "type · name", and the detail in small text.
- Consecutive siblings are linked.
- Map and parallel parents become borderless boxes holding their branches, linked parent → each branch's first state, and each branch's last state → whatever follows.
- Choice states link to their labelled targets. `catch_to` adds a dashed "Catch" edge. Succeed and fail link to End.
- Colours: start/end pale yellow; task white with a blue stroke; map/parallel pale blue; choice amber; wait/pass beige; succeed green; fail red; optional amber dashed.

**Gantt:**
- One section per phase. Milestones last their weeks (minimum 1).
- A milestone with dependencies starts after them; otherwise it starts at a running cursor.
- The axis reads "wk N", one tick per week.
- The start date should be configurable (the original hard-codes one).

**Milestone graph** (top to bottom): one subgraph per phase, with dependency arrows.

**Client rendering:**
- Mermaid is initialised once. Its theme follows the OS light/dark preference, security is strict, and flowchart curves are linear.
- After rendering:
  - The italic technology text in linked nodes is replaced by real **chips** with logos, linked to the docs.
  - Flowcharts get **orthogonal edge re-routing**. Every edge becomes a Z: out along the flow axis, one jog across, straight in.
    - Ports are spread evenly across each side, 12px from the corners and sorted by where the far end is. They keep clear of the chip that hangs on a node's top-left.
    - Arrowheads stop 4px short of the outline.
    - Edges whose jogs run between the same two node rows share a band, with offsets up to 22px. A second pass nudges jogs that overlap.
    - If a Z would cross a node, try a 4-bend corridor along the layout's waypoints; otherwise fall back to an orthogonalised version of the original route.
    - Labels move onto their jog and are staggered.
    - If routing throws, keep the original edges.
- The **figure caption bar** has:
  - zoom − / +, stepping through 25, 33, 50, 67, 80, 100, 125, 150, 200, 250, 300, 400%;
  - 100%;
  - **Fit** (the default; fits the width up to 100% and refits on resize);
  - **Full screen** (Escape closes; page scroll is locked);
  - **PDF**;
  - "mermaid source", which toggles the text.
- Ctrl+wheel zooms around the cursor (10–400%). Dragging pans. The viewport is capped at 70% of the window height.
- **Diagram PDF:** the client posts `{svg (with routed edges), css (all page rules), title, width, height}` to `POST /api/diagram.pdf`. The server prints a one-page vector PDF sized to the diagram (24px margin plus a title line) with headless Chromium. The file name is a slug of the caption's first clause. It returns 501 if no Chromium is found.

### 8.8 Markdown export

`GET /api/projects/:id/export.md` downloads `<project-slug>-blueprint.md`. Structure:

1. H1 "<name> blueprint".
2. Spec.
3. Ideas and concerns (if any).
4. One H2 per existing document, in a fixed order: project details, design doc, test plan, verification, design weaknesses, final design, PRD (headings demoted), issues (each issue file demoted), purpose, business needs, plain description, roadmap (with fenced Mermaid Gantt and milestone graph), reference architecture (with fenced component, sequence and workflow diagrams and the tables), metrics, checklist (as task boxes), rating, revenue (one table per scenario, with profit), user journeys, watch list, failed initiatives, customer, features, public roadmap, build list (actors, screens table, blocks table, journeys as "screen (action) → …", a Mermaid flowchart of the blocks, table definitions), slides.

Rules:
- Table cells escape pipes and turn newlines into spaces, in every table.
- Do not interleave the journeys inside the blocks table (a bug in the original).

### 8.9 Slides PDF

`GET /api/projects/:id/slides.pdf` returns a 16:9 PDF, one slide per page, at 1280×720. It uses the same markup and CSS as the on-screen Slides tab. The font and logo are inlined, so it needs no network. It returns 404 with "No slides yet" if there are none.

### 8.10 Seed example

On first start, when there are no projects, insert one hand-written example called "<topic> (example)". It is a multi-tenant document-review pipeline: clients upload a legal document, a serverless workflow extracts text, checks citations and writes summary, analysis and rating PDFs.
- It has one spec version (the spec text comes from a markdown file shipped with the app) and one run whose model is "hand-written example".
- It fills nearly every blueprint document, including the architecture with workflow states and a build list with journeys.
- If that example still exists unchanged, re-save its documents on every start, so schema additions reach it.
- It is validated against the same schemas.

---

## 9. Building: folder, files, Claude sessions, tests, app

### 9.1 Project folder and issue files

**Folder:**
- Each project has a folder. The default is `<projects root>/<slug of name>`. The projects root is configurable, for example a dev folder under the user's home.
- A custom folder must resolve inside the root. Symlinks are resolved on the nearest existing ancestor, so a link cannot escape. Otherwise it fails with: "The folder must be a subfolder of <root>."
- Empty input resets to the default. `~` is expanded, and relative paths are taken under the root.

**Folder bar** (settings flyout):
- A one-line folder input (Enter saves) and a save icon that writes the files now.

**Writing files:**
- Files go to `<folder>/issues/`.
- `prd.md`:
  - H1 title.
  - H2 sections: Problem Statement, Solution, User Stories (numbered "As a/an …, I want …, so that …"), Implementation Decisions (module bullets "**name** (deep module, tested): responsibility. Interface: …", then topic bullets), Testing Decisions (good test, Modules tested, Prior art), Out of Scope, Further Notes.
- One file per issue, `NNN-<slug>.md`:
  - H1 title, then a line "Type: AFK|HITL".
  - H2 Parent PRD (the path in code style).
  - What to build.
  - Acceptance criteria, as unchecked task boxes.
  - Blocked by: bullets "Blocked by `issues/NNN-slug.md`", or "None - can start immediately".
  - User stories addressed: "User story N".
- Issues already moved to `issues/done/` are never rewritten.
- A manifest in the folder records which files the app wrote. Files it wrote before and no longer produces are deleted. Nothing else is touched.

**Triggers:** automatically after any run that wrote the PRD or issues, before one-shot builds, and via `POST /api/projects/:id/issue-files`.

### 9.2 One-shot builds

Two modes, both started from the project header. Each asks for confirmation:
- "Build all issues now?": a new session builds every open issue in order. Progress shows in Console → Build.
- "Build the whole product from the PRD?": the same, but from the PRD and design doc, ignoring the issues.

Server preparation (`POST /api/projects/:id/oneshot {mode?: "whole"}`):
1. Write the issue files.
2. Refuse if an AFK build is active, or if there is no issues folder (issues mode) or no `prd.md` (whole mode).
3. Make the folder a git repo if it is not one. Use a main branch, exclude `.afk/`, commit `issues/`, and make an empty initial commit if needed.
4. Write a prompt file in `.afk/`:
   - **Issues mode:** read the PRD and every open issue in build order (with HITL and dependency notes). For each issue: build end to end test-first, run the tests and type checker until green, commit, then `git mv` the issue to `issues/done/` and commit. Do not stop to ask. For HITL issues, do the parts that need no decision and note what a person must decide. Keep `.afk/progress.md`: a checklist line per issue, ticked when done, plus a "## Log" line per commit. Make sure the app has a `startup-ui.sh` and a notes file with a `PORT:` line. Finish with a summary. Never push.
   - **Whole mode:** also write the whole blueprint as markdown to `.afk/blueprint.md`. Plan the whole system first; build every user story with tests alongside; turn every test-plan case into an automated test named after its case id (for example "T12 …"), with Given/When/Then in a comment; give every user story a test; the suite runs with one command and is discoverable; progress sections for User stories, Test cases and Log; a README; never push.
5. Record `.afk/build.json`: the mode, start time, base commit and prompt file.
6. Return the one line to type: "Read <file> and do what it says."

The client then sends that line to a fresh Claude session in the background (section 9.4) and shows Console → Build.

### 9.3 Build progress (Console → Build)

`GET /api/projects/:id/build`, polled every 2.5 s, returns:
- the build info;
- **state**: starting (no transcript found yet), working, idle (the last reply ended its turn more than 20 s ago), or quiet (nothing for 10 minutes);
- the last activity time;
- **progress**, parsed from `.afk/progress.md`: checklist items with their section, plus the last 30 log lines;
- **commits** since the base (hash, time, subject; up to 50);
- **activity**: the last 80 events from the session's Claude Code transcript (assistant text, tool calls summarised as "$ command", "Edit file", "Read file" and so on, tool errors, and user prompts).

The transcript is found among Claude Code's per-folder transcript files: one modified since the build started whose opening prompt names the prompt file.

UI:
- A state lamp; the mode ("Build all · issues" / "Build all · PRD"); "started X ago · last activity Y ago".
- A percentage progress bar and per-section counts plus commit count.
- Collapsible boxes per section (✓ / ○) and for commits.
- A "What claude is doing" feed, coloured by kind, sticking to the bottom.

### 9.4 Claude terminal flyout

An xterm terminal attached over WebSocket to a **local terminal-host service**. That service keeps sessions alive across app restarts and can "park" them.

**Session handling:**
- It opens `claude` in the project folder (the server creates the folder if needed).
- The session id is remembered per project, so a reload reattaches.
- The header shows the project name and the folder (home as ~), plus **New session** (the old one keeps running) and **End** (kill).
- Leaving the view or hiding the page parks the session.
- If the host is down, the panel explains and offers **Start**. That calls the server, which launches the host's own idempotent startup script detached, then reloads the panel after about 4 s.

**Terminal:**
- Monospace 13px, blinking cursor, 5000 lines of scrollback, dark background, accent cursor.
- Messages: output, exit (with code), session (with id), cwd (with a "fell back" flag when the folder was missing), title; and from the client, input and resize.
- It refits on resize and again after fonts load.
- Status strip: "Connecting…", "Folder not found", "Exited (code N)", "Opened in another view", "Disconnected", "not reachable". Bad states get a **Reconnect** button.

**Auto-typing a queued line:**
- Every 500 ms, check that the socket is open, the session is alive and output has been quiet for at least 1.5 s.
- Read the visible screen:
  - if it shows the folder-trust question, raise "blocked" once and bring the panel forward for the person;
  - if it shows Claude's input prompt, type the line and press Enter about 300 ms later.
- While a queued line exists, the panel stays mounted (hidden if it was sent in the background).

### 9.5 AFK build (parallel agents)

Purpose: several sandboxed Claude agents build ready issues at once, each in its own clone, merged back automatically.

**Requirements:**
- The terminal-host service is running, and it supports an "afk" session mode. That mode runs Claude in a loop inside a filesystem sandbox that can write only to the agent's folder, for a given number of iterations.
- Issue files exist.

**Tables:**
- `afk_runs (project_id PK, folder, agents 1–8, passes 1–10, active, started_at)`.
- `afk_jobs (id, project_id, issue_id, issue_file, title, sid, clone, base, status: running|merged|failed|conflict|stopped, note, started_at, ended_at)`.

**Reading issues from disk:**
- Parse `issues/NNN-*.md` and `issues/done/NNN-*.md`.
- Title from the H1, type from the "Type:" line, blockers from the issue ids in the "Blocked by" section. Files in done/ are done.

**Scheduler:**
- Ticks every 5 s for each project with an active run or running jobs.
- Runs survive app restarts, because jobs are in the database and sessions are in the terminal host.

For each running job:
- If its session has ended, **finish** it:
  - The clone is missing → failed.
  - No commits since base → failed, "The agent made no commits".
  - The issue is not in the clone's done/ → failed, with the commit count and "see its Progress note".
  - The project tree has uncommitted tracked changes → conflict, "commit or stash them, then retry".
  - Otherwise fetch the clone's HEAD into a branch `afk/<id>-<slug>` and merge it with no fast-forward ("Merge AFK slice <id>: <title>"). If the merge conflicts, abort and mark conflict. If it succeeds, delete the clone and mark merged.
- If the session lost its viewer, re-park it.

Then, if the run is active, launch ready issues up to the free slots. A ready issue is AFK type, not done, not already taken, with every blocker done. **Launch** means:
1. `git clone` the project folder into `.afk/<id>-<slug>`.
2. Copy the git identity into the clone.
3. Write an untracked per-issue prompt for the sandbox loop. The prompt says:
   - you are one of several agents; work ONLY on this issue file; blockers are already merged;
   - read the PRD; explore first; build test-first, end to end;
   - run the tests and type checker before committing; commit on the current branch with decisions and notes; never push;
   - when every acceptance criterion passes, `git mv` the issue to done/, commit, and output a completion marker;
   - otherwise add a "## Progress" note and commit.
4. Record the base commit.
5. Open an afk session in the clone with the passes count, park it, and store its id.

When nothing is running and nothing is ready, deactivate the run.

**Endpoints:** state; start `{agents, passes}`; stop (kills running sessions and marks them stopped); retry a job (deletes its clone and record so the issue can be picked again). Deleting a project forgets its AFK records but leaves its folders alone.

**UI (AFK flyout):**
- Polled every 3 s.
- "Agents at once" (1–8, default 3) and "Tries per issue" (1–10, default 3), both remembered and both locked during a run.
- **Start AFK build** (needs a ready issue), **Stop all** (confirm, danger; unmerged work is kept), **Build all at once** (the one-shot alternative).
- A summary of counts: done, building, ready, blocked, needs a person, needs attention.
- A numbered issue list with id, title (hover shows the note or the blockers) and a state pill: Done, Ready, Blocked, Needs a person, Building, Merged, Failed, Needs attention, Stopped.
- **View** on building rows. **Retry** on failed, conflict and stopped rows.
- A live terminal on the selected agent (default: the first building one).

### 9.6 The project's own app (App bar)

A project's app is "ready" when its folder has the launcher script `startup-ui.sh` and a notes file whose first `PORT: <n>` line gives its port (the same convention as section 13).

- **Status:** `GET /api/projects/:id/app` returns `{hasScript, port, up, url, dir}`. It is polled every 15 s.
  - Preferably it is answered by the terminal-host service, which starts apps outside this server's process tree.
  - Otherwise it reads the notes file and probes the URL.
- **Actions:** `POST /api/projects/:id/app/(start|stop|restart)`, delegated to the host. It returns 503 with an explanation when the host is down. "Jump to the existing browser tab" is optional and host-provided.

**UI:**
- **Preview site** opens the URL in a new tab, starting the app first if it is down. It is disabled with a reason when the app is not ready ("no script" or "no PORT line").
- When ready, a dark capsule shows:
  - a pill with a lamp (red down, green up, pulsing amber busy) and ":port";
  - ▶ Start, ■ Stop, ⟳ Restart, each dimmed when not applicable;
  - an optional jump-to-tab button.
- After an action, poll every 1.5 s until the wanted state: stop waits up to 30 s; restart waits for down (25 s) then up; start waits up to 120 s. Errors appear in an alert dialog.

### 9.7 Tests (Play tests)

**Runner detection** (in the project folder):
1. **pytest**, if there are `test_*.py` or `*_test.py` files in `tests/` or `test/`, `test_*.py` at the root, a `pytest.ini` or a `conftest.py`. Python is the project's virtualenv, else uv run, else python3. Run it verbose, without colour, with a summary of failures and errors and the cache disabled.
2. Otherwise **vitest** (run mode, verbose reporter) or **jest** (verbose), if listed in package.json.
3. Otherwise `npm test`, if a real test script exists (not the placeholder).
4. Otherwise no runner.

**Running:**
- One run per project; the latest is kept in memory.
- It is spawned detached in its own process group, with CI=1, colour off, Python unbuffered, and the PORT variable removed.
- Output is ANSI-stripped and kept to about 6000 lines (the command line is always kept).
- Hard timeout 15 minutes. Stop sends a signal to the process group.
- Status: passed (exit 0); failed (tests parsed, or exit 1); error; stopped.

**Parsing:**
- pytest: "file::name STATUS" lines. PASSED, XFAIL and XPASS count as pass; SKIPPED is skip; ERROR is error; anything else is fail.
- vitest and jest: check, cross and skip glyph lines, with optional "N ms". "file > suite > name" is split. "PASS/FAIL <file>" sets the current file.
- Totals from "collected N items" or "Tests N".
- Per test: `{id "file::name", status, ms, at}`. A missing duration is estimated from the time since the previous test.

**Endpoints:**
- `GET tests?from=<offset>`: runner, run and the log slice.
- `POST tests/run`, `POST tests/stop`.
- `GET tests/source?file&name`: the test's source, found by leaf name. For Python, the function plus its decorators to the end of the indented block; for JS/TS, to the matching brace. Up to 200 lines, only inside the folder. It also returns the failure text: pytest's banner section for that test, else about 40 lines from the first mention.

**UI (Tests flyout):**
- Polled every 0.7 s while running, 5 s otherwise.
- **▶ Play tests / Play again**, **■ Stop**.
- **Fix with Claude** (after failures): sends Claude a prompt naming the runner and up to 12 failing ids, with the rules: fix the code, not the tests (unless a test contradicts the PRD); re-run until green; commit.
- **Output** toggles the raw log.
- A summary: "Playing… / All passing / N failing / Stopped / Could not run", with counts and duration.
- A progress bar: indeterminate until the total is known, red on any failure.
- The list is grouped by file with passed/total. Each row has a status icon, a **test-plan case badge** (when the name contains an id like T12), a humanised name (drop the path and "test_", underscores to spaces, capitalise) and the duration.
- **Detail pane:**
  - It follows the newest test while playing; afterwards it shows the first non-passing test.
  - Clicking a row pins it; **Follow** resumes auto-follow.
  - It shows the matching case's Given/When/Then and priority, the failure output, and the source.

---

## 10. Other features

### 10.1 Inspiration

**Items:**
- Numbered per project. The number is the id people type.
- Kinds: note, quote, fact, screenshot, url (link), question (meeting question), file.
- Fields: title, body, url, image (blob plus mime), screenshot status and time, file path and size.

**Adding:**
- A form on the tab: Kind, Title, Text, Link, Image. Ctrl+Enter submits.
  - A URL typed while Kind is Note switches it to Link. An image picked while Kind is Note switches it to Screenshot.
  - At least one of text, link or image is required.
- **Ctrl+V anywhere** on the Inspiration tab or panel (not inside a text field, unless pasting an image):
  - an image becomes a Screenshot;
  - a lone http(s) link becomes a Link;
  - other text becomes a Note.
  - A flash reads "Added #N".
- **Quick-add box** in the panel: Enter adds, Shift+Enter makes a new line, and pasting an image attaches it. The kind is Auto by default. If the text has several lines and the first is 80 characters or less, the first line becomes the title.
- **Drop OS files:**
  - Each file is uploaded raw (`POST …/inspiration/file?name=`, any type, up to about 200 MB; the real type goes in a header).
  - It is saved into `<project folder>/inspiration/`. A name clash gets " (2)", " (3)" and so on; files are never overwritten.
  - A File item is created; images also get a preview.
- **Image handling:** images up to about 4 MB in common formats are kept as-is. Anything else is re-encoded in the browser as JPEG, 1920px wide, quality 0.88. The server accepts PNG, JPEG, WebP and GIF up to 8 MB.
- **Link screenshots:** a link added without an image is screenshotted in the background by headless Chromium (1280×800, a throwaway profile, 45 s timeout).
  - Status: pending, done or failed.
  - **Retake screenshot** is offered on http links.
  - Every open page is told when it lands.

**Item card:**
- Number badge, kind chip, title.
- Body (styled as a quote for quotes).
- The saved file link with its size, the URL, and the image (click for full size).
- Screenshot status.
- "Added <date> · Page screenshot <date>".
- Edit (tab only) and Delete (with confirmation; deletes the item's pins too).

**Views:**
- **Tab:** hint, add form, kind filter buttons with counts, and the list newest first, with inline editing.
- **Panel:** project name, **Open tab**, quick-add, a search (number, title, body, URL, kind) and the list.

**Pins:**
- With "Show inspiration" on, numbered **black circles** appear on every tab where items are pinned. Hovering a pin shows the item card with **Unpin**.
- To pin, either turn on Pin mode and click, or **Alt+click** anywhere. A number picker opens at the click point: it defaults to the newest item, offers a list, shows a preview or "No item with that number", Enter or Pin saves, Escape cancels.
- A pin stores the tab, a structural path from the tab's content root to the clicked element, a text snippet (up to 80 characters for display, 120 stored) and the relative x/y inside the element (clamped 0–1).
- Pins are repositioned on layout changes, mutations, any scroll, resize, and every 1.5 s.

### 10.2 Timeline and Customer decisions

**Entry:** `{id, at "YYYY-MM-DDTHH:MM" local, who, what, tags[]}`.
- Tags are lower-cased and de-duplicated. `what` is required: "Say what happened".

**Form:**
- "Who" suggests known people and remembers the last value.
- Tag input: Enter or comma adds, Backspace on empty removes the last, known tags are suggested.
- Ctrl+Enter saves.

**Filters:** text search, a person dropdown ("Everyone"), tag chips with counts (AND), clear, and "N of M entries".

**List:**
- Grouped by day under long-date headings, newest first.
- Each entry: the time; a who button (click filters to that person); edit; delete (with confirmation); the text; tag chips (click to filter).
- A vertical line with accent dots.

**Customer decisions tab:** the same view pinned to the tag `customer-decision`. New entries get that tag automatically. An intro explains that these also appear on the Timeline.

### 10.3 Sources

A table of where each outside figure came from, stored in the board store under the id "sources".

**Fields:** Question it answers, Figure, Used on, Source title, Link, Date (stored as YYYY-MM-DD, shown as MM/DD/YY), Note ("what it does and does not count"), tags.

**Layout:**
- Rows grouped by question, with a heading row.
- Zebra striping; rows keep their original numbers.
- A thumbnail placeholder column.
- The title links when the URL is http(s).
- Edit and remove icons per row.

**Controls:**
- Tag filter chips, most-used first, with counts (AND), plus "show all (x of y shown)".
- "Hide 'Used on' column" (remembered).
- An inline add/edit form; a title or a link is required.

Actor figures on the build list link here.

### 10.4 Boards (Diagrams group)

A **board** is a reusable interactive planning guide, defined in client code as data. It can contain:
- a **flow**: lanes of numbered clickable nodes with labelled arrows (dashed or bold), each node with alternative options;
- **steps** of pickable chips, each chip with a guiding-question tooltip. Step options:
  - *single*: pick at most one, like a maturity scale;
  - *score*: shows "picked/total";
  - *custom*: the project can add its own items;
  - *outcome*: a footer line.
  - Steps can be drawn as a left-to-right arrow pipeline or a descending staircase, with an optional footer banner.
- a **stack**: numbered layers top to bottom, with optional cross-cutting pillars and "what passes between" labels;
- a **shortlist table** of platforms, grouped, with checkboxes.

**Per project:** picks, notes per picked item, the platform shortlist and custom items, saved with a 500 ms debounce (`GET/PUT /api/projects/:id/boards/:board`).

**Toolbar:**
- "X of Y parts picked".
- "Show only picked".
- **Copy as Markdown**: a checklist of picks with notes, plus the shortlist.
- **clear all** (with confirmation).
- Saving / Saved.

**"Your build" section:** a note box for each pick. Flow nodes also get alternative chips you can click to fill.

**Boards shipped** (generic content):
1. GenAI project framework: a staircase from opportunity to feasibility, a maturity stage (pick one), and governance as a scored checklist.
2. How to build an AI agent: eight steps (purpose and scope, system prompt, model choice, tools, memory, …), plus a shortlist of agent products and frameworks.
3. Agent system layers: a five-layer stack (app → orchestration of specialised agents → retrieval → data → models), with an example industry. Projects can add agents.
4. GenAI layers: five layers from data to application, plus cross-cutting pillars.
5. Customer-facing GenAI: a three-lane flow (the live request path with throttling, input filtering, model, output checks and return or escalate to a person; the services around the models; design-time work).
6. Event-driven pipeline: a two-lane serverless flow (scheduled ingestion writes a file; an event triggers a second service), with alternatives per node and a steps section of concerns.
7. AI in data pipelines: stages (ingest, transform, validate, …), with where AI helps and a review question for each.
8. Pilot to production (regulated): six steps from data preparation to scale-up, each with an outcome, plus a footer banner.

Each board is one tab; its tab definition is the first sentence of its intro.

### 10.5 Process panel

Header: "Process: From idea to shipped app". The legend reads: green check = done, highlighted = next, green border = document already written. Every 15 s it polls the app status (ready?) and the test status (runner?). "Next" is the first non-side step that is not done.

1. **Describe it** (done when constraints exist): Spec · Ideas & concerns · Generate (the whole template) · Features · Screens · Concerns.
2. **Shape the build list** (done when the build list exists): Screens · UI mockups · User journeys · Second version (confirm, then regenerate the build list).
3. **PRD and test plan** (done when both exist): PRD · Test plan (writes the design doc first if needed) · Issues.
4. **Build, see it, prove it** (never marked done):
   - Build all (needs issues; confirm);
   - AFK build;
   - Preview (opens or starts the app);
   - Screenshots & guide (sends Claude a fixed prompt to start the app, screenshot every screen and write a user guide);
   - Run tests (needs a runner).
5. **Tell people** (a side step): Features · Public roadmap · Teasers & ads (sends Claude a fixed prompt for a tagline, teasers, a blurb and social posts, with no hype words) · Slides · Business case · Revenue · Design doc · Architecture.

**Document buttons:**
- They open the tab if the document exists; otherwise they write the document plus its missing inputs.
- They have a green border when written. When missing, they are disabled while a run is going, and the tooltip reads "Not written yet: click to write it".

### 10.6 Template editor (`#templates`)

- The selected template id is in the hash.
- Left: a numbered list of templates with icon tiles and a "built-in" tag, plus **+ New template**.

**Form:**
- Name.
- Icon: 12 coloured tiles (blueprint, design, document, launch, experiment, platform, conversation, business, feature, quick, media, security).
- Description (shown on the New project card).
- Label above the idea box; idea box placeholder.
- **Documents it writes**: checkboxes in canonical order. Constraints is always on and disabled.
- "Draw UI wireframes for every screen" (needs the build list).
- "Drop unused tabs".
- "Opens on" (a start tab chosen from the selected documents).
- Guidance for the model (free text).

**Buttons:**
- Create template / Save.
- Duplicate (includes unsaved edits; adds "(copy)").
- Reset to default (built-ins only; confirm).
- Delete (custom templates only; confirm; projects that used it fall back to the default).
- New project from this template.
- Done.

### 10.7 Read aloud

**Segments.** Each document type has a function that turns it into spoken segments:
- headings are spoken (with a full stop added) and carry a locator label;
- prose is split into sentences;
- list items are prefixed "1.", "2." and so on;
- structured rows become sentences (for example "W1, high likelihood, medium impact. Early warning: …");
- revenue reads only the Expected scenario; slides read their speaker notes.

**Engine:**
- A global store holding voice, speed, queue, index, paused, error and title.
- Starting a read stops any previous one. Markdown marks are stripped.
- Each sentence is fetched from the server's speak endpoint (which proxies a **local TTS service**). Audio is always rendered at 1× and sped up in the browser with pitch preserved, so one cached clip serves every speed.
- The next sentence is preloaded. A token discards stale callbacks.
- Errors: "No speech server"; "Click the page once to allow sound".
- Voice and speed (0.5–2.5×) are remembered.

**Highlight:**
- Find the spoken text in the page's visible text: lower-case, normalise quotes and dashes, strip whitespace, and map each character back to its text node.
- Search from a moving cursor, so repeated phrases resolve in order. Try the whole sentence, then without the final punctuation, then the heading label, then each clause.
- Mark with the CSS Custom Highlight API: current = bright yellow; already read = grey.
- Scroll the current sentence to the centre when it nears the top or bottom edge.

**Click to jump:** while reading, clicking a sentence jumps there and re-marks everything before it as read.

**Speech bar** (main footer):
- Back, Play/Pause, Next, Stop.
- A voice dropdown (loaded only when the TTS service is up; "no speech server" otherwise; the server default is used when nothing is chosen).
- A speed slider, "Speed 1.0x".
- "Title · i of n" and the current sentence.
- An error banner.

**Server proxy:**
- `GET /api/speak?text&voice&speed`: text capped at 800 characters, speed clamped 0.5–2.5; audio is cached publicly for a day.
- `GET /api/voices`: voices cached for 5 minutes, plus the default voice.
- 503 with code `tts-down` when the service is unreachable.

### 10.8 Dialogs

- `ask(title, {body, ok, cancel, danger})` resolves to true or false. `tell(title, body)` resolves when dismissed.
- One host shows queued requests one at a time as a modal: at most 440px wide, a dim backdrop and a soft shadow.
- OK is autofocused. Enter submits; Escape or Cancel resolves false. Danger makes OK a filled red button.
- If no host is mounted, fall back to the native dialogs.
- Never use the browser's native confirm or alert otherwise.

---

## 11. Data model, persistence and API

### 11.1 SQLite tables

Schema changes are made by additive migrations at startup ("add column if missing").

| Table | Columns | Notes |
|---|---|---|
| projects | id PK, name, created_at, notes TEXT default '', hidden INT default 0, template TEXT null, folder TEXT null | A null template means the default. A null folder means the default folder. |
| specs | id PK, project_id FK cascade, version INT, text, created_at | Version increments per project. |
| runs | id PK, project_id FK, spec_id FK, status running/done/failed, stage, error, model (label such as "claude socket:opus" or "api:<model>"), started_at, finished_at | |
| documents | run_id FK, key, json TEXT, written_at; PK (run_id, key) | Carried copies keep their original written_at. |
| checklist_status | project_id, item_id, done INT, note; PK (project_id, item_id) | Also used for verification items, with a `verify:` prefix. |
| metric_sources | project_id, metric_id, url, json_path, last_value, last_error, fetched_at; PK | |
| timeline | id PK, project_id, at, who, what, tags (JSON array), created_at | |
| boards | project_id, board (slug of 1–40 [a-z0-9_]), data JSON (≤ 200 KB), updated_at; PK | Holds the guides, `build_list` tracking and `sources`. |
| templates | id PK, json, position, updated_at | Edits and user templates. |
| project_logos | project_id PK, mime, data BLOB (≤ 2 MB), updated_at | |
| inspiration | project_id, num, kind, title, body, url, image_mime, image BLOB, shot_at, shot_status, file_path, file_size, created_at, updated_at; PK (project_id, num) | The next num is max+1, computed in a transaction. |
| inspiration_pins | id PK, project_id, num, tab, anchor, snippet, x, y, created_at | |
| afk_runs, afk_jobs | see section 9.5 | |

Timestamps are UTC from SQLite's now. The UI shows "x ago" and the local date and time.

### 11.2 HTTP API

All endpoints are JSON unless noted. Errors are `{error}` with a 4xx or 5xx status.

**Health and live updates:**
- `GET /api/health` → `{ok, pages (number of connected tabs), provider, apiModel, apiCredentials, models {key: {alias, label}}, socket {up, url}, tts {up, url}}`.
- `GET /api/events` → a Server-Sent Events stream:
  - `hello {boot}` on connect;
  - `changed {from: pageIds[]}` after saves;
  - `reload` on demand;
  - a keep-alive comment every 25 s.
- `POST /api/reload` → tells every open tab to reload; returns `{reloaded: n}`.

**Templates:** `GET /api/templates`; `POST` (create); `PUT /:id`; `DELETE /:id` (resets a built-in or deletes a user template).

**Projects:**
- `GET /api/projects` → list rows, plus `spec_count`, `last_run_status`, `logo_at`, `last_edited`, `last_active`.
- `POST /api/projects {name, spec?, template?}`. This inserts spec v1 if a spec is given.
- `PATCH /api/projects/:id {name}`.
- `PUT …/hidden {hidden}`.
- `PUT …/notes {notes}`.
- `DELETE /api/projects/:id`.
- `GET …/state` → `{project (+logo_at), specs (newest first), runs, run (latest), docs, written {key: time}, diagrams, status {itemId: {done, note}}, metricSources, inspiration {items, pins}}`. This is the one call that loads a project.
- `GET/PUT/DELETE …/logo`. PUT takes `{dataUrl}`: PNG, JPEG, WebP, GIF or SVG, at most 2 MB. GET is cached as immutable; the client busts the cache with logo_at.
- `GET/PUT …/folder` → `{folder, effective, root}`.
- `POST …/issue-files` → `{dir, files}`.
- `POST …/specs {text}` → the new spec row.

**Runs:**
- `POST /api/projects/:id/runs {only?: DocKey[], constraints?, provider?, model?}` → the run row. Error statuses:
  - 409: a run is already going, or provider "api" was chosen without a credential;
  - 503: the socket is down and could not be started;
  - 400: no spec yet.
- `GET /api/runs/:id` → `{run, docs, diagrams}`.
- `GET /api/runs/:id/log?after=`.
- `PUT /api/runs/:id/docs/:key` with the whole document as the body.

**Checklist, metrics, timeline, boards:**
- `PUT …/checklist/:itemId {done, note}`.
- `PUT …/metrics/:metricId/source {url, json_path}`; `POST …/metrics/:metricId/fetch`.
- `GET/POST …/timeline`; `PUT/DELETE …/timeline/:entryId`.
- `GET/PUT …/boards/:board`.

**Inspiration:**
- `POST …/inspiration {kind, title, body, url, image?: dataUrl}` → `{num}`.
- `POST …/inspiration/file?name=` with the raw body.
- `PUT …/inspiration/:num` (including `image: null` to clear it).
- `DELETE …/inspiration/:num`.
- `POST …/inspiration/:num/shot`.
- `GET …/inspiration/:num/image`; `GET …/inspiration/:num/file`.
- `POST …/inspiration-pins {num, tab, anchor, snippet, x, y}`; `DELETE …/inspiration-pins/:pinId`.

**Export and PDFs:**
- `GET …/export.md`.
- `GET …/slides.pdf`.
- `POST /api/diagram.pdf`.

**Speech:** `GET /api/speak`, `GET /api/voices`.

**Build and automation:**
- `GET …/claude` → `{dir, ws, http, up}`.
- `GET /api/claude-instances`.
- `POST /api/terminal-host/start` (starts the terminal host).
- `POST /api/terminal-host/:sid/(park|kill)`.
- `GET …/afk`; `POST …/afk/start {agents, passes}`; `POST …/afk/stop`; `POST /api/afk/jobs/:job/retry`.
- `POST …/oneshot {mode?}`; `GET …/build`.
- `GET …/tests?from=`; `POST …/tests/run`; `POST …/tests/stop`; `GET …/tests/source?file&name`.
- `GET …/app`; `POST …/app/(start|stop|restart)`; `POST …/app-tab`.

Request size limits: JSON bodies up to 20 MB; raw uploads up to about 200 MB.

### 11.3 Live updates between tabs

- Every client tab has a random **page id**, sent as a header on every write.
- After any successful non-GET `/api/` request, the server collects the page ids and, 300 ms after the last one, broadcasts `changed {from}`. Quiet routes are excluded: reload, diagram PDF, terminal-host actions, AFK and app control.
- A tab that receives `changed` not from itself re-fetches the project state and the project list in place. If the user is typing in a field, it waits until focus leaves the field.
- Work that finishes after its request (screenshots, file drops) broadcasts `changed` to everyone.
- **Restart reload:** each tab remembers the server's boot id from `hello`. When it reconnects and the boot id differs, it reloads itself.
- **Scroll keeping:** before any reload, save the scroll positions of the main pane and each diagram viewport for the current URL, and restore them after reload as content grows back (for up to 6 s).
- The launcher skips opening a new browser window when `/api/health` reports pages > 0, because the open tabs reload themselves.

---

## 12. Visual design conventions

### 12.1 Principles

- **Square corners everywhere.** Only status dots, timeline dots, toggle switches, slider thumbs, count badges and the dark app capsule are round.
- **Numbered lists and zebra rows** for every list and table. Numbers are muted, right-aligned and in tabular figures, in their own column.
- **Thumb-only scrollbars**: a transparent track, a square thumb in the line colour, about 12px wide, and a stable gutter. (In Firefox, use thin scrollbars; in Chromium-family browsers, use the webkit pseudo-elements.)
- **No decorative emoji or flat icons.** Use simple 2px-stroke line icons (24-unit grid) in the text colour, sized 14–18px.
- **Toggle switches** for page options (a pill track about 28×16px that turns accent when on, a 12px white knob, a 0.15 s slide). Real form checkboxes stay checkboxes in tables and checklists.
- Calm motion: hover and selection fade over 0.15–0.25 s. All motion stops under prefers-reduced-motion.
- **Dark mode**, automatic from the OS preference, with no toggle.

### 12.2 Type

- Inter variable, with the single-storey "a" and flat-topped "1" alternates. Falls back to Helvetica-like system fonts.
- Body 15px with line height 1.5. H1 and H2 20px; H3 16px.
- Small text 13px; navigation, project list and header controls 12px; tables 14px; console 12px monospace.
- Diagrams use the same family, with an embedded free Helvetica clone as a fallback for measuring.

### 12.3 Colour

**Tokens (light):**
- background: very light cool grey;
- panel: white;
- ink: near-black;
- muted: mid grey;
- lines: light blue-grey;
- accent: **steel blue**, which is also the logo colour;
- zebra: pale grey-blue;
- ok green, bad dark red, warn amber.

**Dark mode:** a near-black background, dark grey panels, light ink, and a lighter steel-blue accent with dark text on it.

**Group colours:** Planning blue, Build list violet, Final design cyan, PRD & issues orange, Business value green, Risks red, Customer pink, Engineering teal, Show & tell amber, Tech docs grey, Diagrams indigo. Inactive groups get a 10% tint on hover; the active group is filled with white text.

**Tinted header action buttons:** pale 14% tints that go to 24% on hover. PRD, issues and AFK use three blues; the one-shot builds use orange; tests use green.

**Banners:** zebra fill; the error variant is pink with dark red text.

### 12.4 Components

- **Buttons:**
  - Primary: accent fill, white text, padding about 7×12px.
  - Secondary: panel fill with a line border.
  - Danger: red text; a filled red button in confirm dialogs.
  - Small: 4×8px at 13px.
  - Icon buttons: square, 36px in the header.
  - Disabled: half opacity.
- **Header action rows:** buttons are flush, with their 1px borders overlapping. The hovered button is raised above its neighbours.
- **Pills:** 12px text with a 1px border. Severity variants: blocker red, important amber, optional amber.
- **Status pills:** a 7px dot. **Status dots:** 9px.
- **Level tags:** outlined in red, amber or green.
- **Tables:** full width with collapsed borders and 8×10px cells, top-aligned with a bottom line. In build-list tables the number column is reverse video (dark), the category cell is filled with its colour, and excluded rows are greyed and desaturated.
- **Documents** sit on a white sheet with a 1px border and about 18×22px padding. Sections have about 32px above them and an underlined head.
- **Inputs:** square, 1px border. The search field has only a bottom border.
- **Diagram figures:** framed, with a caption bar and zoom controls. Edge labels are frosted (70% panel colour with a blur).
- **The app capsule:** dark, rounded, monospace, with a glowing lamp.

### 12.5 Layout metrics

- Sidebar 340px; collapsed rail 36px.
- Right rail 64px; flyout 640px by default, 380px minimum.
- Main padding about 15/28/20px.
- Header row height about 62px, so the app title, project title and flyout titles line up.
- Footer bar 43px.
- One column under 800px.

### 12.6 Slides look

- 1280×720 slides.
- **Title slide:** dark navy background with white text; a 64px title; a pale blue-grey subtitle; the logo top right in a white square; a lighter blue left bar.
- **Content slides:** white, a 14px steel-blue bar down the left edge, a bold navy heading of about 46px, bullets of about 30px with small square steel-blue markers.
- **Footer:** the project name on the left and "n / total" on the right, in small grey type.

### 12.7 Mockup frame look (UI mockups tab)

- Greys only: frame border mid grey; header and footer light grey; placeholder bars light grey at varied widths (cycling 40–90%) so rows do not look stamped out; table headers and zebra in very light greys.
- Square corners, except avatars, step numbers, status dots, the browser-bar top and the URL pill.
- 12px text in the frame, 11px labels and headers. Uppercase small headings in rails.
- Dashed borders mean placeholders: the logo, drop zones, the Phase II badge, empty photo slots.
- Notes have a 3px left rule.
- Selected links are shown by colour, underline or background, never by bold.

---

## 13. Non-functional requirements

### 13.1 Local only, no auth

- The app binds to localhost on one port (the original uses 13540; pick an unused high port and record it). It has no login and is single-user.
- Secrets never go in the database:
  - the Anthropic key is read from the environment;
  - metric URLs use `${NAME}` placeholders filled from the environment.
- External processes the server may start: headless Chromium (for PDFs and screenshots), `git`, the project's test runner, the Claude socket service's ensure script, and the terminal host's launcher. All run detached where they must outlive a request.
- The app must never kill processes it did not start. It identifies its own children by process group or recorded id, and never by name.

### 13.2 Launcher convention

The app root has two files:
- **`startup-ui.sh`**, an idempotent launcher:
  - no argument: start the server if it is not up, then open the browser;
  - `--status`: exit 0 if up;
  - `--stop`;
  - `--port`: print the port;
  - `-f`: force a restart;
  - `NO_OPEN=1`: headless.

  Before opening a browser it asks `/api/health` how many tabs are connected. If more than 0, it does not open another window, because those tabs reload themselves. The script should source a shared helper library rather than re-implement these flags, if one exists on the machine.
- **`startup-ui.notes.md`**:
  - its first `PORT: <n>` line is machine-read by tooling;
  - it also covers the URL, how to start, stop and check status, the health path, the log file, the companion services and their ports, environment overrides, and gotchas (for example "delete the SQLite file to re-seed").

The server is started **detached** (for example with setsid and nohup) and logs to `server.log` in the app root. Startup failures land there, not in the terminal.

Projects that the app builds follow the same convention, which is how the App bar starts them.

### 13.3 Configuration (environment)

| Variable | Purpose |
|---|---|
| PORT | The app port. |
| ANTHROPIC_API_KEY (or an auth token) | Enables the API provider. |
| model id variable | The API model. Default: the newest Opus model. |
| provider variable | Force socket or api. |
| socket host, port, URL, folder, timeout | The Claude socket service. Default 127.0.0.1:8787, 10-minute jobs. |
| TTS host, port or URL, timeout | The local speech service. Default 127.0.0.1:4006, 30 s. |
| projects root | Where project folders live. |
| terminal host URL or port | Read from that tool's own notes file if present. |

### 13.4 Robustness

- Every document save is independent, so a failed run keeps what it finished.
- Model output is always schema-validated before it is saved.
- Links in generated mockups to non-existent screens are dropped.
- Client storage access is always wrapped, so blocked storage only loses preferences.
- Polling tolerates server restarts silently.
- Long-running jobs (generation, tests, AFK) survive a closed browser tab. AFK also survives a server restart.

### 13.5 Performance

- The project state endpoint returns everything in one call. Documents are typically a few hundred KB of JSON.
- Mermaid renders on demand per tab.
- The run log is in memory and bounded.

---

## 14. Suggested build order (milestones)

Each milestone ends with something usable.

**M1. Skeleton and launcher.**
- Express plus Vite middleware on one port.
- SQLite with projects, specs, runs and documents.
- The health endpoint.
- `startup-ui.sh` and the notes file, with detached server logging.
- The SSE live-reload channel.
- The sidebar project list, New project, the Spec tab with versions.

Exit: you can create, rename, hide, delete and search projects, and save spec versions; a restart reloads open tabs.

**M2. Schemas and the generation core.**
- Shared zod schemas for all documents.
- The socket provider (JSON-schema prompt, extract, validate, retry once) and the API provider.
- The run lifecycle: stage, done or failed, saving each document as it lands.
- Generate constraints, plain and roadmap first.
- The in-memory run log and the Console flyout with partial-JSON rendering.

Exit: Generate writes three documents with live progress, and failures show a banner.

**M3. The full pipeline and templates.**
- Every remaining document and prompt intent, in batch order.
- "Only" lists, carrying documents forward, the missing-inputs map, the regenerate buttons.
- Constraints editing with "regenerate everything else".
- Templates (the two built-ins, the editor, hide-unused-tabs, guidance).
- The seeded example.

Exit: both templates produce complete projects, and single-document regeneration works.

**M4. Document views and navigation.**
- Groups, tabs, colours and icons; the hash routing; the last tab remembered per group.
- Every document view; checklist and verification checkboxes.
- Metrics API linking.
- Ideas & concerns autosave.
- Markdown export.

Exit: every tab renders its document, and the export opens cleanly in a markdown viewer.

**M5. Diagrams.**
- Server-side Mermaid builders: components, sequence, workflow, Gantt, milestones, block flowchart.
- The client renderer with chips, orthogonal routing, zoom, fit, full screen, PDF.
- ArchGrid.
- The slides view and slides PDF.

Exit: the architecture and roadmap tabs show correct diagrams, and diagram and slide PDFs download.

**M6. Build list.**
- Overview, Actors, User journeys, Screens, Building blocks and block chart, Pipelines, Table definitions.
- The tracking board (owner, status, icons, colours, facts).
- Flags: phase I, phase II, questionable, secondary, LLM, CRUD, standard, component.
- Categories and models.

Exit: a generated build list can be hand-tuned, and the tuning survives regeneration.

**M7. Screen map.** Columns, bands and groups, placement overrides, journey arrows with orthogonal routing, the hide toggles, hover, the minimap.

**M8. Mockup renderer.**
- The wireframe generation pass.
- The frame, all 7 wireframe types, simple and full modes.
- The generic block kinds (the AI set, then the richer set).
- The control bar, the Explanation panel, the gallery page with the sample app.
- The Styled mockups tab with the six looks and real charts.

Exit: every screen is clickable end to end, and switching type, accent and look saves to the project.

**M9. Callouts.** Picking, placement, looks, the outside-window gutter, the panel, per-role visibility. Stored per project.

**M10. Folder, PRD, issues, terminal.**
- Folder validation.
- Writing issue files with a manifest.
- The terminal-host integration: the Claude flyout, auto-typing a queued line.
- One-shot builds with the Console → Build progress.

**M11. AFK build and tests.**
- The AFK scheduler with clones, merges and retry.
- The test runner detection, parsing and streaming, the Tests flyout, "Fix with Claude".
- The App bar.
- The Process panel.
- The Claude instances page.

**M12. Collaboration extras.**
- Inspiration: items, paste, drop, link screenshots, pins.
- Timeline and Customer decisions; Sources; the boards.
- Read aloud with highlighting.
- Logos.

**M13 (optional). Custom shell.** A pluggable per-project shell with the capabilities in section 7.9, and the specialised interactive blocks (record treemap, track grid, sequencer, choreography timeline).

---

## 15. Known oddities not to copy

- The original keeps callouts, stars and markups in browser storage keyed only by screen id, so projects whose screens share ids share them. Store them per project.
- The Gantt start date is hard-coded. Make it configurable, or base it on the project's creation date.
- In the markdown export, the build list's journeys and block diagram are written in the middle of the blocks table.
- Pipe-escaping in exported tables is applied to only some tables. Apply it to all.
- There is no revenue chart. One would be a reasonable addition, not a requirement.
