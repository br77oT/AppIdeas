# Alternatives Matching Platform: Product and Functional Specification (Proof of Concept)

Status: rebuild specification. Requirements only: screens, navigation, roles, data, behaviour, rules and look. It contains no code, and no implementation should be copied from anywhere; build it fresh from this document.

How to read it:

- "The platform" means the Alternatives Matching Platform described here.
- Screens are numbered `S1` to `S149`. The numbers are stable identifiers used in menus, links and journeys. Some numbers are unused (there is no S13, and the range S114 to S120 is empty). Do not renumber, and never assign S13.
- **MUST** / **SHOULD** / **MAY** carry their usual meaning. "Phase I" marks the screens of the first delivery slice (section 5.8).
- All names of firms, funds, investors and people in this document are placeholders. All numbers are illustrative.

---

## Table of contents

1. Purpose and scope
2. Users, roles and permissions
3. Glossary
4. Feature areas
5. Application shell and navigation model
6. Screen inventory
7. Screen details
8. User journeys
9. Data model
10. Document ingestion and extraction
11. Matching engine
12. AI components (requirements level)
13. Evaluation, metrics and scorekeeping
14. Synthetic data generator
15. Architecture recommendation
16. Non-functional requirements, constraints and compliance
17. Roadmap and milestones
18. Visual design guidance
19. Sample (placeholder) data set
20. Assumptions, open questions and out-of-scope tooling

---

## 1. Purpose and scope

### 1.1 The problem

Advisory firms place alternative investments (private equity, private credit, real estate, infrastructure, hedge funds, secondaries, co-investments) with institutional investors (pensions, endowments, foundations, family offices, insurers, fund-of-funds). Information about each product arrives as long, inconsistent documents: private placement memoranda, quarterly reports, holdings schedules, filings, capital account statements, due diligence questionnaires. Investor needs arrive the same way: investment policy statements, questionnaires, emails. Matching the two is slow, manual and hard to audit.

### 1.2 What the platform does

The platform reads briefs on alternative investment products and the mandates of investor funds, then suggests which investors fit which products, and explains every suggestion with citations to the source documents so a human advisor makes the final call.

It has four core parts:

1. **Synthetic data generator** (a tool of its own): realistic, deliberately messy documents with known correct answers.
2. **Ingestion pipeline for products**: documents in, a structured, versioned, sourced Investment Profile out, with a human review queue.
3. **Ingestion pipeline for investors**: the same pattern, producing a versioned Investor Mandate split into hard constraints and soft preferences.
4. **Matching engine**: hard filters, then scoring, then an AI re-rank with cited explanations and advisor open questions; ranked both ways (products per investor, investors per product), re-run when data changes, with a "what moved" report.

Around the core sit the user-facing application (advisor, fund manager and internal staff views), evaluation against ground truth, governance (guardrails, audit, PII checks, cost), outreach (IR referrals, subscriptions), syndication (tearsheets, weekly digest) and operations (builds, status, alerts).

### 1.3 Who it is for

- **Internal team and leadership**: see the idea working end to end and judge whether it pays off.
- **Advisors** (investment or relationship staff, future users): review matches for an investor. The system supports their decision; it never makes it.
- **Engineers**: learn which extraction, matching and data problems are hard before committing to a production design.

### 1.4 Proof-of-concept framing

- Synthetic data only. No real client, investor or fund data may enter the POC.
- Runs locally as a demo with one command; a thin cloud deployment shows how it would run online and can be removed with one command.
- A separate future "production design" will cover the real system; this POC exists to learn what that design needs and ends with a written list of what production must solve differently.

### 1.5 Success criteria

| Criterion | Target |
|---|---|
| End-to-end demo | 50 products with 4 quarters each, 20 investors, demoed in under 10 minutes |
| Extraction accuracy | At least 90% of key fields correct against ground truth |
| Sourcing | 100% of extracted fields carry a source (file, page, quote) |
| Match quality | The planted correct match is in the top 5 for at least 80% of investors |
| Safety | Zero hard-rule violations in match output |
| Change | A quarterly update visibly changes the affected matches |
| Offline | The full demo runs with no network (mock replay mode) |
| Learning | A written list of what the production design must do differently |

### 1.6 In scope and out of scope

In scope: everything in sections 5 to 17, with the Phase I slice built first.

Out of scope for the POC:

- Real data sources, data rooms, CRM integrations.
- KYC / AML, retail suitability rules, regulatory sign-off.
- Multi-tenant security, single sign-on, fine-grained entitlements (the screens for users, roles and teams are designed, but the POC only needs "logged in" in the cloud and no login locally).
- Executing commitments or any transaction. "Subscribe" records intent and forwards it; it moves no money.

---

## 2. Users, roles and permissions

### 2.1 Actors

| Actor | Who they are | What they do on the platform |
|---|---|---|
| Financial Advisor | Investment or relationship staff at the advisory firm | Select a client, run matching (Robo-Advisor), read explanations, explore alternatives, use tearsheets, record notes and contact history, refer to IR specialists, record subscription intent |
| Institutional Investor | Pension, endowment, foundation or family office with investable assets over a threshold (illustratively 2 million) | Add their own documents, check what was read, set preferences, see their matches and why, tell the fund they are ready to join (client-facing future use) |
| Alternative Fund (fund firm) | Private equity, credit or real-asset manager offering a product | Upload fund documents, keep onboarding documents current, see their funds' pages and which investors they are introduced to. The firm's own products may be given preference when the firm is also the platform operator |
| Fund Manager (person) | Person running an alternative fund | Sends the PPM, quarterly reports and holdings |
| Compliance | Team member who checks and corrects details read from documents | Review queue, classification evals, advice guardrails, PII checks, match audit, compliance sign-off pipeline |
| Test Engineer | Loads test documents and checks matching works | Generators, uploads, evals, accuracy scorecard |
| Engineer | Builds the system and studies where it struggles | Everything internal: pipelines, settings, evals, builds |
| Analyst | Data staff working on alternative records | Alt Data view screens (alternatives list, queue, features, errors, tearsheet template) |
| LLMOps | Runs the AI day to day: uptime, cost, timing, drift | Usage, token guardrails, status, alerts, activity |
| DevOps | Runs the data pipelines and tests the matching | ETL jobs, documents, users and sessions, status |
| The Firm | The advisory firm that runs the matching and owns client relationships | Revenue tracking, contracts |
| Executive | Leadership watching the demonstration | Accuracy scorecard, match changes, usage, business value, revenue |

### 2.2 The five views ("sites")

The application is one product with five views. A header switcher (section 5.1) moves between them; each has its own product sub-name, menu and remembered current page.

| View | Audience | Label under the switcher | Menu |
|---|---|---|---|
| Advisor | Financial advisors (and, later, investors) | Client facing | Left rail: General + Matching Engine, Explore, Personalization, Outreach, Learning |
| Manager | Fund firms and fund managers | Client facing | Left rail: "Manager portal" |
| Staff | Internal admin, governance, ops | Internal only | Area bar: Governance, Tests, Revenue, Builds, Status, Alerts, Users, ACL |
| Data | Internal document and data team | Internal only | Area bar: Documents, Pipelines, Datalake, Data sources, Viz, Evals |
| Alt Data | Internal alternatives-record team | Internal only | Area bar: Alternatives, Pipelines, Datalake, Syndication, Viz, Dashboard, Evals |

Rules:

- Only internal (staff) users see the view switcher. A client-facing user (advisor, investor, fund manager) sees only their own view.
- Staff can "alias as" a specific user to see exactly what that user sees (section 5.1). While aliasing, the view switcher and environment bar are hidden.
- Each view remembers its own last page (per browser). Switching view opens that view's remembered page, or its first page the first time; never the previous view's page.

### 2.3 Permission model

- **POC**: local demo has no login. Cloud demo requires login; being logged in is enough (no roles enforced). Admin-created demo users only, self sign-up off.
- **Designed for later** (screens S45 to S52 exist): roles with permission sets, users with one or more roles, teams within firms, investor data visible only within a team, sessions listing and termination, account approval by an admin.
- Suggested default role-to-view mapping for when roles are enforced:

| Role | Advisor | Manager | Staff | Data | Alt Data |
|---|---|---|---|---|---|
| Advisor | yes | no | no | no | no |
| Investor (future) | own data only | no | no | no | no |
| Fund manager | no | own funds only | no | no | no |
| Compliance | read | read | Governance, Users, ACL | read + review | read + review, compliance pipeline |
| Engineer / Test engineer | yes | yes | yes | yes | yes |
| Analyst | no | no | no | read | yes |
| LLMOps / DevOps | read | no | Status, Alerts, Governance, Builds | yes | yes |
| Executive | read | no | Governance, Revenue, Viz | Viz | Viz, Dashboard |

- The header shows a small "dev team" badge on the signed-in user's avatar when that user may switch views.

---

## 3. Glossary

| Term | Meaning |
|---|---|
| Alternative / product | An alternative investment offered to investors (a private fund, co-investment, or a liquid alternative mutual fund). Used interchangeably with "fund" on fund-manager pages |
| Client / investor | An institutional investor the advisor serves. Advisor-facing screens say "client"; data screens say "investor" |
| Manager (firm) | The firm that runs an alternative |
| PPM | Private Placement Memorandum: the legal offering document of a private fund (strategy, terms, fees, risks, people). The primary source document for each alternative |
| GP report | The general partner's quarterly report to investors: NAV, returns, portfolio, commentary |
| Holdings | Schedule of investments at quarter end: positions with cost, fair value, sector |
| Filing | A regulatory filing about the fund or manager (for example a private-offering notice or adviser registration form) |
| Capital account | Statement of one investor's position in a fund: commitment, contributions, distributions, balance |
| External document | Third-party material: due diligence questionnaire (DDQ), consultant report, news |
| Reference feed | A structured third-party data feed of performance series, benchmarks and peer quartiles (named "reference-data feed" throughout) |
| Prospectus | A registered (liquid alternative) fund's summary prospectus: objective, fees by share class, risks, managers |
| Investment Profile | The structured, versioned record of a product extracted from its documents |
| Investor Mandate | The structured, versioned record of an investor's needs: hard constraints and soft preferences |
| Hard rule / constraint | A must-pass rule (minimum ticket, liquidity and lock-up, exclusions, geography, eligibility, jurisdiction). A product failing any hard rule is never a match |
| Soft preference | A wish that affects ranking only (sectors, regions, risk appetite) |
| Allocation gap | Target allocation minus current allocation for an asset class |
| Why not | The recorded reason a product was excluded for an investor, naming the rule and both values |
| Feature | A named, typed field extracted from a document type (for example "Net IRR since inception") |
| Feature store | The cleaned, consistent set of features per alternative or investor that matching reads |
| Claim | A stated fact in a document tied to an entity, a date and its source sentence |
| Resolution | Matching names in a document (fund, manager, share class, feeder) to existing records |
| Enrichment | Information added from outside the document (reference feed, public filings, earlier reports) |
| Citation / evidence | File, page and verbatim quote that support a value or an explanation sentence |
| Confidence | Model confidence and final (post-validation) confidence for a field, 0 to 1 |
| Review queue | Fields a person must accept or correct: low confidence, invalid, no source, or contradiction |
| Match run | One execution of the matching engine over a scope, with its settings, versions used and results |
| Match change | How a pair moved between runs: new, removed, moved, unchanged |
| Ground truth | The generator's correct answers: true field values and planted pairs. Kept in an isolated store |
| Planted pair | A generator-recorded "should match" or "must not match" investor-product pair |
| Eval / eval set | A scored run of extraction, classification or matching against expected answers |
| Top-5 hit rate | Share of investors whose planted should-match product ranks in their top 5 |
| Tearsheet | A one-page (printable, multi-page in full) factsheet summary of an alternative |
| Syndication | Getting alternatives out: tearsheet generation and the weekly subscriber digest |
| IR specialist | A fund's investor relations specialist who answers investor questions |
| Subscription request | A recorded intent for an investor to subscribe to an alternative, forwarded to the fund |
| Robo-Advisor | The advisor screen that runs matching for the selected client (a name only; outputs are decision support, not advice) |
| Mock mode | Offline mode in which recorded model responses are replayed |
| IRR, TVPI, DPI, NAV, vintage, hurdle, carry, lock-up, capital call, unfunded commitment | Standard private-markets terms, used with their usual meanings |
| UHNW | Ultra-high-net-worth |

---

## 4. Feature areas

The platform is built from twelve building blocks. Each screen lists which blocks it uses.

| Id | Block | Purpose | What it does | Size | Priority |
|---|---|---|---|---|---|
| B1 | Test data maker | Realistic test data with known answers | Creates messy synthetic alternatives, investors and matching cases, each with the correct answer recorded | Large | Must |
| B2 | Document reading and ETL pipeline | Documents (and websites) to features | Takes in briefs, investor documents and websites each quarter, adds outside information, extracts key details | Large | Must |
| B3 | Checking and review queue | Send doubtful details to a person | Checks extracted details for sense; doubtful ones go to a person to confirm or fix | Medium | Must |
| B4 | Alternative and investor records | Keep every version of every record | Stores alternatives, managers, investor profiles and documents with full version history | Medium | Must |
| B5 | Matching engine | Pair investors with suitable alternatives | Removes rule breakers, ranks the rest by settings and preferences, explains each pick | Large | Must |
| B6 | Evals and scorekeeping | Measure accuracy against known answers | Runs eval sets, scores them, shows how results move | Medium | Must |
| B7 | Guardrails and data protection | Keep output safe, private and affordable | Caps token use, blocks advice-like wording, finds and masks personal details | Medium | Must |
| B8 | Audit and activity log | Record who did what and why | Records every suggestion, change, session and sign-in | Medium | Must |
| B9 | Accounts and access control | Who can sign in and see what | Sign-in, sign-up, resets, users, teams, roles | Medium | Must |
| B10 | Outreach and subscriptions | Move interested investors toward a fund | Notifications, contact history, IR referrals, subscription requests | Medium | Should |
| B11 | Usage, cost and health monitoring | Cost, speed, uptime | Estimates AI cost and timing, watches services, weighs cost against value | Small | Should |
| B12 | Hosting and cloud showcase | Run online cheaply, removable in one step | Same system online with login and settings; one-step teardown | Medium | Should |

Flows between blocks:

- B1 supplies test documents to B2 and correct answers to B6.
- B2 sends details to check to B3; B3 saves approved details to B4; B4 provides alternatives and investors to B5.
- B5 sends results to B6 for scoring, hands matches to advisors through B10, and logs every suggestion to B8.
- B7 limits what B5 may say and masks personal details in B2.
- B10 logs referrals and subscriptions to B8; B9 logs sign-ins and sessions to B8.
- B2 and B5 report AI use to B11. B12 runs login online for B9.

---

## 5. Application shell and navigation model

The shell is a full-width web application frame: header, optional environment bar, optional area bar, a left menu, the page, optional right-hand client panels, and a footer.

### 5.1 Header

From left to right:

1. **Logo and product name.** A logo slot followed by the product wordmark. The wordmark changes with the view so users always know where they are: the plain product name in the Advisor view; "<Product> Connect" in the Manager view; "<Product> Dashboard" (admin) in the Staff view; "<Product> Data" in the Data view; "<Product> Alt Data" in the Alt Data view. The product name itself is the client's choice.
2. **Hide PII** checkbox (staff and advisor views). When on, client names show only their first word, and client countries, addresses, contacts, allocations, photos and similar facts are blanked everywhere (lists, flyouts, selected-client bar). Hidden text keeps roughly its real width so columns do not jump.
3. **View switcher** (staff only). A segmented control in two labelled groups with a divider between them:
   - "Internal only": **Data**, **Alt Data**, **Staff**.
   - "Client facing": **Financial Advisor** (shortens to "Advisor" when narrow), **Fund Manager** ("Manager").
   - A view with no screens (for example in Phase I mode) is disabled with a tooltip ("No screens here in Phase I"), except Staff, which stays clickable and shows an empty state.
   - The selected segment is highlighted with a sliding thumb.
4. **Alias as** button (icon only until used). Opens a menu "Act as this user to see what they see": a small table of users with photo, name, role and firm (placeholders: Advisor 1, Advisor 2, Fund Manager 1). Picking one:
   - switches to that user's view (advisor view for an advisor, manager portal for a fund manager);
   - shows "As <name>" on the button and the aliased person's picture as the header avatar, with the real user's name struck through beside the aliased name;
   - shows a "Reloading data for <name>…" toast for about two seconds;
   - hides the view switcher and the environment bar.
   A "Stop acting as" item ends the alias and returns to the staff view.
5. **Search** box ("Search", or in the retail look "How can we help?"), plus a round **Chat** button beside it.
6. **Help** button ("?"), which opens Help and support (S64) and is highlighted while that page is open.
7. **Account menu**: user name and avatar (with the dev-team badge for staff). Menu items: My profile (S48), Notification settings, Help and support (S64), a divider, Sign out (goes to S45).

Open menus close when the user clicks the dimmed scrim behind them.

### 5.2 Environment bar (staff only)

A thin bar under the header, shown to staff on every view, never to client-facing users or while aliasing.

- **Environment selector**: Dev, Test, Prod (icons: code brackets, a flask, a rocket). Each environment has its own bar colour so they cannot be confused (for example neutral for Dev, amber for Test, red for Prod).
- **Production lock**: choosing Prod locks it by default. A badge shows "Locked: read only" or "Unlocked: changes allowed", with a "Click to unlock" / "Click to lock" button. While Prod is shown, a banner at the top of every page repeats the state: "Production is locked. Unlock it to make changes." or a warning "Production is unlocked. Changes are live for real users and real client data." with the same button.
- **Quick links** (Staff view only) on the far right: Subscriptions (S59), Contracts (S78), Forms (S77), a divider, People (S49). A link with no screen yet shows a "No screen yet" tooltip.
- **Minimize**: collapses the bar to a thin strip in the environment's colour with a restore button naming the environment. Remembered per browser.

### 5.3 Area bar (Staff, Data and Alt Data views)

A horizontal bar of "areas", each with a line icon and label. Picking an area replaces the left menu with that area's screens. Areas can share screens.

| View | Areas, in order (dividers after the marked ones; "right" ones pushed to the far right) |
|---|---|
| Data | Documents, Pipelines, Datalake, Data sources ‖ Viz, Evals (right) |
| Alt Data | Alternatives ‖ Pipelines, Datalake, Syndication, Viz, Dashboard (right), Evals |
| Staff | Governance, Tests ‖ Revenue, Builds (right), Status, Alerts ‖ Users, ACL |

- Area icons may carry their own colour (for example documents gold, pipelines silver, datalake bronze, viz purple).
- When the bar is too narrow for one line it folds into two lines (the group from Revenue onwards moves to the first line). Folding is computed from fixed button widths so it never flickers.
- An area with no visible screens is disabled with "No screens here".
- A screen opened from somewhere else switches to an area (and, if needed, a view) that contains it. A sub page stays in the area of the screen it was opened from.

Area contents (screen numbers):

| Area | Screens |
|---|---|
| Documents (Data) | S84 All documents, S97 Favorites, S2, S7, S57; plus a "Document types" link list (All documents, PPM, Prospectus, GP reports, Holdings, Filings, Capital accounts, External, Reference feed), each opening S84 filtered to that type |
| Pipelines (Data) | S85 Document pipeline, S3, S43, S44, S32, S33; plus a "Pipelines" link list, one per document type, each opening S85 for that type ("GP reports pipeline") |
| Datalake (Data) | S87, S88 (reached through a "Storage buckets" link list: raw, processed, curated, reference), S102, S34, S35, S4, S8, S53, S54, S55, S56, S58, S59, S77, S78, S60, S63 |
| Data sources (Data) | S99, reached through a "Providers" link list: Provider A (private-fund database), Provider B (listed market prices), Provider C (credit ratings), Master record |
| Viz (Data) | S96, S74, S18, S21, S27 |
| Evals (Data) | S98, S5, S9, S14, S18, S56 |
| Alternatives (Alt Data) | S101 Alternatives list, S110 Upload, a rule, S147 Pipeline (jumps to Alt Data › Pipelines), S103 Queue, S106 Features, S104 Evals, S105 Tests, a rule, S89 Audit, S108 Errors |
| Pipelines (Alt Data) | S147, S148 |
| Datalake (Alt Data) | S121 to S137 (Alt Data's own copies of the Datalake screens) |
| Syndication (Alt Data) | S109 Tearsheet template; heading "Pipelines": S112 Generate tearsheets, S113 Weekly subscription |
| Viz (Alt Data) | S138 Heatmaps, S149 Fund Map, S139, S140, S141, S142 |
| Dashboard (Alt Data) | S107 |
| Evals (Alt Data) | S143, S144, S145, S146, S140, S131 |
| Governance (Staff) | S17, S19, S20, S21, S22, S23, S31, S27, S41, S42, S61 |
| Tests (Staff) | S1, S6, S36 |
| Revenue (Staff) | S75, S27, S41 |
| Builds (Staff) | S73, S62 |
| Status (Staff) | S76, S20, S19, S22, S61 |
| Alerts (Staff) | S79, S76 |
| Users (Staff) | S49, S51, S52 |
| ACL (Staff) | S50 |

Copies: the Alt Data view has its own copies of several Data and Viz screens (S121 to S146, each "copy of" an original). A copy starts identical to its original and behaves like it wherever behaviour is screen-specific (pipeline tabs, detail pages), but it is a separate page so the two can diverge later. Shorter menu labels apply inside an area (for example "Queue" for "Alternatives queue", "Upload" for "Upload a document").

### 5.4 Left menus

**Advisor menu (left rail).**

- A "General" section that never collapses: Alternatives (S10), Clients (S67), Starred (S68), Inbox (S69, with an unread count badge).
- Collapsible sections, in this order: **Matching Engine** (Robo-Advisor S38, AI search S15), **Explore** (Hypothetical investment strategies S16, Visualizations = S74), **Personalization** (Matching settings S37, Advisor preferences S28), **Outreach** (Client notification list S25, Client feedback/contact history S39), **Learning** (Alternatives guide S30). Matching Engine and Explore always stay open.
- Account screens are not in the rail; they live in the account menu.
- An "Expand all / Collapse all" control at the top.
- Each item has a line icon chosen from words in its name and its own accent colour, assigned in turn so neighbours differ.
- Optional: show screen numbers beside items (a staff/demo setting).

**Manager portal menu.** Heading "Manager portal". Funds (S80), Documents (S82), Document upload (S2), Alternative page (S11), Match explanation (S70), Client notification list (S25). After a visible gap: Electronic onboarding (S111). Sub pages whose parent is in the menu (S81, S83, S26) and the tearsheet (S71) are not listed but can be opened.

**Staff/Data/Alt Data menus.** Each starts with a **Search screens** box that finds any screen by name or number (Enter opens the first hit, Escape clears; results show the area each screen is in, or "No screen matches"). Then the area's heading (icon and name) and its screens. Documents and Pipelines areas also have a **Favorites** group at the top: document types the user starred (per browser), with the hint "Star one below to pin it here" when empty. The type link lists ("Document types", "Pipelines", "Storage buckets", "Providers") sit below the screens and fold away. When no area is chosen, a full "Dev team" menu of all internal sections is shown, with Expand/Collapse all.

**Highlighting.** The menu item for the current screen is highlighted. A sub page highlights the nearest ancestor that is in the menu (for example Match explanation highlights Robo-Advisor).

### 5.5 Selected client (Advisor view)

The advisor works for one client at a time, chosen once and kept for the session.

- **Selected-client bar**: a bar above the page (between the menu and the right panels). With a client selected it shows "Selected client", the client's photo, name, nickname in quotes, type and country flag, a chevron that opens the client picker, and an "Unselect" button. With none selected it shows "No client selected" and a primary "Select client" button. On the Clients list page with no selection the bar keeps its height but is empty.
- **Client picker**: menu "Select a client – Kept until you change it" listing clients with flag, name, nickname and type; the current one is checked; "Unselect client" at the end.
- **Right rail of panel tabs**: Client, Portfolio, Notes. Always visible; faded and disabled until a client is selected. Each opens its own docked panel; several can be open side by side.
  - **Client panel**: name, photo slot (click to add or change), nickname (add or edit inline), all client facts (type, jurisdiction, allocation gap, best match, address, contact; masked when Hide PII is on), buttons Hard rules, Preferences, Open client page (S12) and primary Robo-Advisor (S38).
  - **Portfolio panel**: "Current portfolio · <as-of date>", holdings list (holding, asset class, percentage with a proportional bar), then "Allocation gap: <class, %>". "No holdings on file yet" when empty.
  - **Notes panel**: buttons "We met today" (adds a dated Meeting note and opens it for editing) and "Add note"; a reverse-chronological list of notes (kind, date, author, text). The advisor's own notes can be edited; an empty unsaved note is discarded on cancel.
- Screens that need a client (Robo-Advisor, Customize tearsheet, Print recommendation) use the selected client automatically; a form field named "Client" shows the selected client instead of an empty input. A match list for the selected client is empty until one is picked.
- The client page (S12) shows "Selected client" if it is the current client, otherwise a "Select this client" button.

### 5.6 Page anatomy

Every page follows the same skeleton:

1. **Breadcrumb row** with the page's action buttons at its right. Top-level advisor pages (Alternatives, Clients, Robo-Advisor, Alternatives guide) show a one-item breadcrumb (their own name). Sub pages show the path from their parent (for example "Robo-Advisor › Sample Credit Fund IV for Client A").
2. **Title**: the screen name, or the record name for a detail page (the alternative's name, the client's name, the document's title). Detail pages (S11, S12, S81, S83, S86, S89) have a star toggle beside the title. List pages may show a count ("PPM (1)", "Fund Map (37)"). Later-phase screens show a "Phase II" badge. Sub pages of a detail page are titled "<screen>: <record>".
3. **Identity block** on the client and alternative pages: a large photo or logo slot (click to add) and, for clients, the nickname.
4. **Tabs** where the page has them; a tab row that owns blocks below it switches which blocks show.
5. **Content blocks** in the order the screen defines: filter chips, KPI tiles, forms, buttons, tables, charts, cards, two-column layouts, notes.

Primary actions are visually primary (filled); "Download" and "Print" may be icon-only with the label as tooltip. A list's "Add …" button is drawn at the top right of the page.

Address scheme (for deep links): `/<screen-name-slug>` plus `/<record-slug>` when a record is open; a numbered document shows its pipeline type and number, for example `/audit-pipeline/gp-report/doc-1002/q3-2026-gp-report`. Staff URLs carry the environment; client-facing users are always on production.

### 5.7 Sub pages (reached only from another screen)

These are not in any menu. Each has a usual parent, which stays highlighted:

| Sub page | Parent |
|---|---|
| S11 Alternative page | S10 Alternatives |
| S71 Alternative tearsheet | S11 Alternative page (also from the Tearsheet row link on S10) |
| S72 Customize tearsheet | S71 |
| S12 Client page | S67 Clients |
| S29 Client preferences | S12 |
| S70 Match explanation | S38 Robo-Advisor (also from S15 AI search) |
| S24 Print recommendation | S38 (also from S15, S70) |
| S26 Subscribe | S70 |
| S40 Talk to IR specialist | S70 |
| S81 Fund page | S80 Funds |
| S83 Document page | S82 Documents |
| S86 Document processing | S85 Document pipeline (also from S84, S87) |
| S89 Audit pipeline | S86 (also a row link on S84, S85; and in Alt Data › Alternatives) |
| S90 to S93, S95 (stage pages) | S89 |
| S94 Features to extract | S84 (opened from a type's page, it shows only that type) |
| S100 Pipeline steps | S84 ("View pipeline") |

If a parent is hidden (for example by Phase I mode), the breadcrumb falls back to the parent's parent so it never leads to a missing page. A link to a hidden screen opens its shown sub page instead (in Phase I the Alternative page is hidden, so an alternative opens straight to its tearsheet).

### 5.8 Phase I mode

Some screens are flagged Phase I (column "Phase I" in section 6). A "Phase I only" switch (a demo/admin setting):

- When off: all screens show; once any screen is flagged, non-Phase I items are greyed (still clickable) in menus.
- When on: only Phase I screens exist. Views with none are disabled; Staff shows an empty state: "No Staff screens in Phase I. This site's screens are planned for a later phase. Turn off Phase I only to preview them."

Phase I scope: the advisor's Alternatives list, Clients list, Client page, Robo-Advisor, Alternatives guide, Alternative tearsheet; the full Manager portal (Funds, Fund page, Documents, Document page, Electronic onboarding); the Data view document pipeline (S84 to S100, S102); the Alt Data view (S101, S103 to S113, S121 to S123, S138, S143, S147 to S149).

Later-phase ("Phase II") screens: S24, S25, S26, S27, S28, S29, S39, S142. They carry a "Phase II" badge.

### 5.9 Footer, toasts and empty states

- App footer: product name ("<Product> POC") on the left, version ("Version 0.2") on the right.
- Optional full site footer (styled look): brand with company links on the left (Careers, News, About, International); copyright line and legal links on the right (Terms of Use, Privacy, Security, Site Map, Accessibility, Contact Us, Disclosures, Cookie settings) and a jurisdiction notice.
- Toast: short status messages (for example after switching alias) fade after about two seconds.
- Empty states are explicit: "No holdings on file yet", "No notes yet", "Star one below to pin it here", "No screen matches …".

### 5.10 Shared components and their behaviour

**Tables ("item lists").**

- A "#" row-number column first.
- Optional star column: starring a row (by its first column's value) is shared across every list and appears on Starred (S68) or Favorites (S97).
- Avatar column for rows that are clients or alternatives: the photo or logo if set, otherwise an empty slot with a person or building outline; clicking lets the user set a picture. For alternatives without a picture, the firm's initials badge may be used.
- The alternatives list shows the name in bold with a short fund code beneath and the manager on a second line (the Manager column folds into it); the asset class as a tinted tag with the sub-strategy on a second line; the latest quarter with the period in darker grey.
- Each asset class has its own tag colour (private credit, private equity, infrastructure, real estate, venture, secondaries, hedge funds, and the liquid-alternative strategy categories).
- Numeric columns (numbers, money, percentages, multiples, basis points) are right-aligned.
- Status column: an icon and colour per state (Done/Read = ok, Needs review = warning, Failed = error, In progress = busy, Queued, Not started = idle). A status may carry the pipeline step after a dot ("Failed · Classify"); the step goes on a second line.
- "Type" cells for documents link to that document type's page (S84 filtered); on fund-manager pages the type links to that type's pipeline (S85 for the type).
- Row links: extra per-row links (for example "Tearsheet" on alternatives, "Processing" and "Audit" on documents) can be drawn as icons with tooltips.
- Document rows show a small thumbnail of the first page drawn by kind (text page for a PPM, chart for a report, table for holdings); hovering enlarges it.
- The first column opens the row's detail page, passing the row as the opened record.
- Lists can have an "Add <thing>" action that opens a small form for the leading columns; the rest are filled with defaults (for example "Not matched yet").
- A footer line: "Showing 3 of 3", "6 documents, oldest first", "Ranked by score".
- The header stays pinned while the table fits; wider tables scroll sideways inside the page.

**Filter chips.**

- A row of chips; a chip that matches a value in a table column filters it. Chips on the same column combine as OR, different columns as AND.
- A chip may be a range dropdown ("Net IRR: All / > 0% / > 10%"); on heatmaps a range fades cells outside it rather than removing them.
- Chips may be shown as a joined button bar with a label (for example "Strategy"), each with an icon and optionally a colour.
- A page title count reflects the filtered rows.

**KPI tiles.** A row of headline numbers. A label ending in a number ("Classification 97.4%") shows the number large over its label. Status tiles on pipeline pages carry live counts ("Queued (0)", "Failed (1)") computed from the page's lists, for the selected document type when one is chosen. KPI tiles can hold per-type values that replace the totals when a type is picked.

**Charts.** Line or bar charts with axes and labels. Labels imply the x-axis ("by quarter" = quarters, "per day, last 30 days" = 30 days, "over time" = 12 months) and units.

**Heatmap table.** Rows by columns with cells shaded light (low) to dark (high) on one hue over the whole table, with a legend of the range; dark cells use white text; missing cells are striped with a note ("Striped: no report read for that quarter"). Fixed-width label column so stacked heatmaps line up. Column chips keep columns; row-tag chips keep tagged rows.

**Treemap ("Fund Map").** One box per category, one tile per fund sized by assets (square-root scaled so small funds still show), coloured by YTD return against the median of all funds: green above, red below, grey near it, with muted ends. Hover/focus shows the fund in a bar above the map; clicking a tile opens the fund. Options panel (folds away, remembered): logos on tiles (off / above the code / corner), background (none, dark green, charcoal), gaps (thin or normal), strategy colours on/off.

**Steps strip.** A horizontal sequence of step names showing the current step (for example Classify → Ingestion → Claims and resolution → Feature extraction → Enrichment → Done).

**Stage cards.** One card per pipeline stage: title, status, a one-line summary (including tokens used), a checkbox to show its citations on the document, and a link to the stage page. On stage pages the same stages appear as a tab strip with the current one marked.

**Document viewer.** The document page by page: Previous/Next, a scrollable strip of page thumbnails (a coloured dot per stage that quotes that page; scroll arrows only when needed), and the current page drawn as text lines with quoted sentences written out and highlighted in their stage's colour. A sentence quoted by several stages is drawn once, tinted by the first, with a dot per stage. Citations are listed beside the page; clicking one turns to its page and outlines it.

**Evidence block.** A stage's details table on the left (each row optionally citing a page and sentence) and the document viewer on the right. Clicking a row turns to its page and marks its sentence. Rows with an outside source show "Outside source".

**Summary row.** A row of headline facts about the opened record, each with label, value, optional sub-line, and tone (ok, warning, bad).

**Ask panel.** A chat panel beside a page about the fund on it. Opens from an "Ask" action; starts with "Ask me anything about <fund>" and suggested questions ("How has it performed this year?", "What are the key risks?", "What are the fees and minimum?", "Is it a fit for my selected client?"). Answers come only from the fund's documents, with sources. The conversation restarts per fund and closes when the page changes.

**Callout of decision support.** Any screen that shows matches or explanations carries the note "For an advisor to decide. This is not investment advice."

---

## 6. Screen inventory

141 screens. Columns: **Id**; **Name**; **Category** (functional grouping); **Where** (view and menu area, or the parent it is reached from; "copy of" marks Alt Data's own copies); **Phase I** ("Yes" = Phase I, "II" = later phase); **Priority** (must / should / high / medium / low); **Purpose**.

S65 and S66 are components (the unified feature stores that matching reads), not pages; they have no screen of their own but their contents are browsable through the feature lists.

| Id | Name | Category | Where | Phase I | Priority | Purpose |
|---|---|---|---|---|---|---|
| S1 | Test data maker: alternatives | Test data | Staff › Tests |  | must | Choose size and messiness, create made-up investment alternative briefs, and see the correct answers. |
| S2 | Document upload: alternatives | Intake | Data › Documents; Manager portal |  | must | Add investment alternative briefs and watch each one move through reading, checking and matching. |
| S3 | Website alternative importer | Intake | Data › Pipelines |  | low | Point it at the company's website, collect the alternatives it lists, and send them to be read and checked. |
| S4 | Review and correct: alternatives | Intake | Data › Datalake |  | must | Check doubtful details beside the original page, then accept or fix them. |
| S5 | Eval: alternative classification | Governance | Data › Evals |  | low | Team members and compliance see how new alternatives are classified and test the classification settings against known answers. |
| S6 | Test data maker: clients | Test data | Staff › Tests |  | must | Choose size and messiness, create made-up investor fund documents, and see the correct answers. |
| S7 | Document upload: clients | Intake | Data › Documents |  | must | Add investor fund documents and watch each one move through reading, checking and matching. |
| S8 | Review and correct: clients | Intake | Data › Datalake |  | must | Check doubtful details beside the original page, then accept or fix them. |
| S9 | Eval: profile classification | Governance | Data › Evals |  | low | Team members and compliance see how new investors are classified and test the classification settings against known answers. |
| S10 | Alternatives | Matching | Advisor › General | Yes | low | See every investment alternative in one list and filter by basic details, such as asset type, minimum investment or lock-up period, to find alternative investments. |
| S11 | Alternative page | Matching | Sub page of S10 (Alternatives) |  | must | See an alternative's details by quarter and what changed since the last quarter. |
| S12 | Client page | Matching | Sub page of S67 (Clients) | Yes | must | See an investor's rules, preferences, allocation gaps and their ranked list of suitable alternatives. |
| S14 | Eval: match details | Governance | Data › Evals |  | low | Run evaluations on match details to check that suggestions and their explanations are correct and consistent. |
| S15 | AI search | Matching | Advisor › Matching |  | low | Search alternatives and investors by hand, adjusting the search settings to explore matches the system did not suggest. |
| S16 | Hypothetical investment strategies | Matching | Advisor › Explore |  | low | Describe a hypothetical investment strategy and see which alternatives would fit it and why. |
| S17 | Match changes since last update | Governance | Staff › Governance |  | should | See which matches rose, fell, appeared or disappeared after an update or rule change. |
| S18 | Accuracy scorecard | Governance | Data › Viz; Data › Evals |  | must | Compare the system's reading and matching against the correct answers. |
| S19 | Usage and timing estimates | Governance | Staff › Governance; Staff › Status |  | low | Estimate AI token usage per alternative and per investor profile, and see average times to take in data and to run matches. |
| S20 | Service status board | Governance | Staff › Governance; Staff › Status |  | low | See the uptime of every service, database response sizes, and how close each part is to its bandwidth limits. |
| S21 | Visitor activity | Governance | Staff › Governance; Data › Viz |  | low | See what each user did, grouped by user and by session, on a timeline, with a mark wherever an investor subscribed through this tool. |
| S22 | Guardrails: token usage | Governance | Staff › Governance; Staff › Status |  | medium | Set and review the maximum AI token usage per request, per job and per day, see how close each one is to its cap, and what happens when a cap is hit. |
| S23 | Match audit | Governance | Staff › Governance |  | medium | Explicitly store every match the system makes, with its inputs, explanation and outcome, so any match can be looked up and checked later. |
| S24 | Print recommendation | Matching | Sub page of S38 (Robo-Advisor) | II | low | Turn a match list from Robo-Advisor or AI search, with its explanations, into a clean printable page an advisor can hand over or file. Opened from a match list only. |
| S25 | Client notification list | Outreach | Advisor › Outreach; Manager portal | II | low | Keep a list of investors and fund managers, and send introductions so fund managers can reach out about new alternatives investors may like, based on known portfolio allocations. |
| S26 | Subscribe | Outreach | Sub page of S70 (Match explanation) | II | low | An advisor records that an investor is ready to subscribe to an alternative and it is forwarded to the fund, so the team can track how useful the tool is. Opened from a match page only. |
| S27 | Business value | Governance | Staff › Governance; Data › Viz; Staff › Revenue | II | low | Estimate how much commission revenue was generated as a result of this tool, from matches, introductions and subscriptions. |
| S28 | Advisor preferences | Matching | Advisor › Personalization | II | low | An advisor marks the types of investments they never want recommended and the ones they prefer, and matching follows those choices. |
| S29 | Client preferences | Matching | Sub page of S12 (Client page) | II | low | An advisor records an investor's wishes, such as locations or industries, so matching finds alternatives that meet them. Opened from an investor's page only. |
| S30 | Alternatives guide | Learning | Advisor › Learning | Yes | low | A panel in the app that defines terms and sets expectations, so advisors understand the risks and opportunities alternatives offer their clients. FAQs are pregenerated for each alternative: when a new alternative is read and checked, the system drafts answers to a standard set of questions (what it is, how it makes money, main risks, fees, lock-up and liquidity, who it suits, how it compares to similar alternatives) using only facts from its documents; compliance reviews each FAQ before advisors see it, and FAQs are redrafted when the alternative's documents change. |
| S31 | Data protection and PII checks | Governance | Staff › Governance |  | high | See checks showing no proprietary alternative details or investor personal details were sent to the AI, that PII (names, account numbers, tax ids, contact details) is found and masked in documents and logs, and that no secrets are exposed by the app or the code repository. |
| S32 | ETL jobs: alternatives | Intake | Data › Pipelines |  | high | Start and monitor the scheduled jobs that take in each quarter's alternative briefs, add outside information, and save the extracted features to the alternatives database. |
| S33 | ETL jobs: clients | Intake | Data › Pipelines |  | high | Start and monitor the scheduled jobs that take in investor profiles, add outside information, and save the extracted features to the investor database. |
| S34 | Ingested alternatives list | Intake | Data › Datalake |  | must | Browse the alternatives that have been read in, with their extracted fields and status, before checking doubtful details. |
| S35 | Ingested clients list | Intake | Data › Datalake |  | must | Browse the investor profiles that have been read in, with their extracted fields and status, before checking doubtful details. |
| S36 | Test data maker: matching | Test data | Staff › Tests |  | must | Let test engineers make matched sets of fake alternatives and investors, with the matches they should produce, to test the matching algorithm. |
| S37 | Matching settings | Matching | Advisor › Personalization |  | must | Set the matching algorithm's weights, hard rules and cut-offs, and save each version so eval results can be compared between settings. |
| S38 | Robo-Advisor | Matching | Advisor › Matching | Yes | must | Run the matching algorithm with the chosen settings for the investor the advisor picked for the session, and see the ranked alternatives with their scores. |
| S39 | Client feedback/contact history | Outreach | Advisor › Outreach | II | must | Record each call, email and meeting with an investor and what they said about the alternatives shown, so the next conversation starts from the full history. |
| S40 | Talk to IR specialist | Outreach | Sub page of S70 (Match explanation) |  | should | When an investor has questions about an alternative before subscribing, the advisor books time with the fund's investor relations specialist and sends the questions ahead. Opened from a match page only. |
| S41 | Subscriptions and IR referrals | Governance | Staff › Governance; Staff › Revenue |  | should | See every subscription and every referral to an IR specialist made through the tool, with who made it, for which investor and alternative, and what happened next. |
| S42 | Guardrails: investment advice | Governance | Staff › Governance |  | high | Set and review the rules that keep matches and explanations to suitability information rather than personal investment advice: required disclaimers, banned phrasing such as recommendations to buy, caps on how much can be suggested to certain types of investors, and a log of outputs the rules blocked or changed. |
| S43 | Alt ETL process | Intake | Data › Pipelines |  | must | Explains how the transform step turns each alternative brief into stored features: what is read, how outside information is added, how each field is extracted and checked. Shows and edits its settings, such as which fields to extract, confidence thresholds and the model used. |
| S44 | Client profile ETL process | Intake | Data › Pipelines |  | must | Explains how the transform step turns each investor document into a stored profile: what is read, how outside information is added, how rules and preferences are extracted and checked. Shows and edits its settings, such as which fields to extract, confidence thresholds and the model used. |
| S45 | Sign in | Account | Header / account (public pages) |  | must | Sign in with email and password (or single sign-on), with a lockout after repeated failed tries. |
| S46 | Sign up | Account | Header / account (public pages) |  | must | Request or accept an invitation to an account; new accounts wait for an admin to approve and give them a role. |
| S47 | Forgot password | Account | Header / account (public pages) |  | must | Ask for a reset link by email, then set a new password; the link expires and can be used once. |
| S48 | My account | Account | Header / account (public pages); Header › account menu |  | must | Change your name, password and two-step sign-in, and see your recent sign-ins. |
| S49 | Users | Users | Staff › Users; Env bar link |  | must | Add people, change their details and role, suspend or remove them, and resend invitations. |
| S50 | Roles and permissions | ACL | Staff › ACL |  | must | Set what each role (advisor, compliance, engineer, and so on) can see and change, including which investor data it can open. |
| S51 | User sessions | Users | Staff › Users |  | must | List every session with who, when, where from and what they did; end a session or all of a user's sessions. |
| S52 | Teams and firms | Users | Staff › Users |  | should | Group users into teams or firms so investors, matches and referrals can be shared within a team and kept apart from others. |
| S53 | Alternatives and managers | Records | Data › Datalake |  | must | Manage each alternative with its fund manager: add one by hand, correct its details, archive it, and see every past version. |
| S54 | Client profiles | Records | Data › Datalake |  | must | Manage each investor profile: add one by hand, correct rules and preferences, archive it, and see every past version. |
| S55 | Matches | Records | Data › Datalake |  | must | Keep every match run and its results so they can be compared and reused in later testing; label, archive or delete runs. |
| S56 | Evals | Records | Data › Datalake; Data › Evals |  | must | Create and edit eval sets with their expected answers, start runs, and keep or delete past results. |
| S57 | Documents | Records | Data › Documents |  | must | List every uploaded brief and investor document with its status; replace, re-run or delete a document and what was read from it. |
| S58 | IR referrals | Outreach records | Data › Datalake |  | should | Create, view, update and close each referral of an investor to an IR specialist, with its questions and outcome. |
| S59 | Subscription requests | Outreach records | Data › Datalake; Env bar link |  | should | Create, view, update and cancel each request for an investor to subscribe to an alternative, and track its status with the fund. |
| S60 | Notifications and email templates | Outreach records | Data › Datalake |  | should | Edit the emails and in-app notices the app sends (invites, resets, referrals, subscription updates) and see what was sent. |
| S61 | Audit log | System | Staff › Governance; Staff › Status |  | must | A read-only, searchable record of who created, changed or deleted what and when, for every kind of record. |
| S62 | App settings | System | Staff › Builds |  | must | Set AI model and API keys, integrations, data retention periods and other app-wide settings, with every change logged. |
| S63 | Import and export | System | Data › Datalake |  | should | Import records from CSV or spreadsheets and export any list, with a preview and a log of what was imported. |
| S64 | Help and support | System | Header › Help |  | should | Short how-to guides for each screen and a form to report a problem, with the page and session attached. |
| S65 | Unified alternatives feature store | Intake | Component (no page) |  | must | Browse the cleaned, consistent features of every ingested alternative, whichever document or job they came from, as the matching algorithm will see them. |
| S66 | Unified client feature store | Intake | Component (no page) |  | must | Browse the cleaned, consistent features of every ingested investor profile, whichever document or job they came from, as the matching algorithm will see them. |
| S67 | Clients | Matching | Advisor › General | Yes | low | See every investor in one list, filter by type or jurisdiction, and open an investor's page. |
| S68 | Starred | Matching | Advisor › General |  | low | Keep a short list of the alternatives and investors you are following, and open any of them in one click. |
| S69 | Inbox | Outreach | Advisor › General |  | low | See answers from program managers and investor relations to the questions you asked, plus updates on starred alternatives and investors, in one place. |
| S70 | Match explanation | Matching | Sub page of S38 (Robo-Advisor) |  | must | See why an alternative fits, the score breakdown, sources, open questions, and why others were excluded. Opened from a match list (Robo-Advisor or AI search) only. |
| S71 | Alternative tearsheet | Matching | Sub page of S11 (Alternative page) | Yes | medium | A one-page summary of an alternative: objective and strategy, terms, performance, manager, portfolio, risks and disclosures. Opened from the alternatives list or the alternative page. |
| S72 | Customize tearsheet | Matching | Sub page of S71 (Alternative tearsheet) |  | medium | The advisor picks a client, chooses what to stress and the tone, and AI rewrites the tearsheet for that client. They review the preview, then save or download it. |
| S73 | Builds and deploys | Builds | Staff › Builds |  | medium | Lists each build with its branch, environment, status and who started it. Engineers start a build, read its log, and promote it from Dev to Test to Prod or roll it back. |
| S74 | Charts and dashboards | Viz | Advisor › Explore; Data › Viz |  | low | Pick a dataset (alternatives, investors, matches, evals, usage), a chart type and a grouping to explore the data, and pin charts to a shared dashboard. |
| S75 | Revenue tracking | Revenue | Staff › Revenue |  | medium | Shows revenue as it comes in: commissions on subscriptions, IR referral fees and paid subscriptions, by month, source, alternative and advisor firm. Each entry links to the subscription or referral that earned it. |
| S76 | System health | Status | Staff › Status; Staff › Alerts |  | medium | One view of Dev, Test and Prod: the build each runs, uptime, error rate, job queues, AI model latency and spend against limits, and open incidents. Each alert links to the screen that explains it. |
| S77 | Forms | Outreach records | Data › Datalake; Env bar link |  | should | Create, view, update and retire each form an investor completes to invest, such as subscription agreements and investor questionnaires, and see which investors have filled in which version. |
| S78 | Contracts | Outreach records | Data › Datalake; Env bar link |  | should | Create, view, update and end each agreement the firm signs, such as placement agreements with funds and service agreements with advisor firms, with its commission terms, dates and signed copy. |
| S79 | Alerts | Status | Staff › Alerts |  | medium | Lists alerts firing now and recently in Dev, Test and Prod (failed jobs, error spikes, AI spend or latency over limit), who acknowledged each, and the rules that raise them. Each alert links to the screen that explains it. |
| S80 | Funds | Funds | Manager portal | Yes | must | Lists each fund the manager runs on the platform, with its asset class, strategy, vintage, how many documents it has and when one was last uploaded. Opens a fund's own page. |
| S81 | Fund page | Funds | Sub page of S80 (Funds) | Yes | must | Shows a fund's key facts and every document uploaded for it (PPM, quarterly reports, holdings), with each document's status, and lets the manager upload more. |
| S82 | Documents | Funds | Manager portal | Yes | must | One list of every document uploaded for every fund, filterable by fund, type and quarter, with its reading status, so the manager can spot what is missing or failed. |
| S83 | Document page | Funds | Sub page of S82 (Documents) | Yes | must | Shows a preview of the document, its fund, type, quarter and reading status, what went wrong if reading failed, and the details read from it. The manager can retry reading, review the details, replace the file or download it. |
| S84 | All documents | Intake | Data › Documents | Yes | must | One list of every document taken in (PPMs, GP reports, filings, capital accounts, external files and reference-data feeds), with its fund, type, current pipeline step and status. Opens the document pipeline, and each document's processing page. |
| S85 | Document pipeline | Intake | Data › Pipelines | Yes | must | Describes the document type and why it matters, lists the features extracted from it, the stages it goes through (the five shared ones plus any for its type) and what each does to the document, with totals. Shows every document moving through the steps: what step it is on, how long it has been there and whether it is stuck or failed. Each document opens its processing page. |
| S86 | Document processing | Intake | Sub page of S85 (Document pipeline) | Yes | must | Shows a preview of the document, each pipeline step with its status and time taken, the log, what was read so far and what went wrong. Staff can retry a step, send it to review or open it in the pipeline. |
| S87 | Unified search | Intake | Data › Datalake | Yes | must | One search across every ingested document and lake file, whatever its type, fund or bucket: by words in the text, fund, type, bucket or date. Each result opens the document's processing page. |
| S88 | Storage bucket | Intake | Data › Datalake | Yes | high | Lists the objects in one of the lake's storage buckets with their path, type, size and last change, so staff can check what landed where. |
| S89 | Audit pipeline | Intake | Sub page of S86 (Document processing); Alt Data › Alternatives | Yes | must | Shows the document next to the five stages every document goes through (classification, ingestion, claims and resolution, features extracted, enrichments), each with its status, tokens used and a summary, and opens each stage's own page to check exactly what happened. |
| S90 | Ingestion details | Intake | Sub page of S89 (Audit pipeline) | Yes | must | Where the file came from, when it arrived, its size, pages and fingerprint, where it is stored, and the checks run on arrival (format, virus scan, duplicates). |
| S91 | Claims and resolution | Intake | Sub page of S89 (Audit pipeline) | Yes | must | Which fund, manager and share class the document was resolved to, from which names in the text, with how sure the match is; staff can change or approve a match. |
| S92 | Features extracted | Intake | Sub page of S89 (Audit pipeline) | Yes | must | Every feature extracted from the document with its value, the page it came from and how sure the reading is; staff can correct a value or re-extract. |
| S93 | Enrichments | Intake | Sub page of S89 (Audit pipeline) | Yes | must | The information added to the document's features from other sources (the reference-data feed, external data, earlier documents), with its source and when it was added. |
| S94 | Features to extract | Intake | Sub page of S84 (All documents) | Yes | must | Lists every feature the pipeline extracts for each document type (PPM, GP report, holdings, filing, capital account, external, reference feed, prospectus) with its definition, format and whether it is required, so staff know what each document should yield and how to check it. |
| S95 | Classification | Intake | Sub page of S89 (Audit pipeline) | Yes | must | The first job on every document: decides its type (PPM, GP report, holdings, filing, capital account, external, reference feed or prospectus), which sets the features to extract. Shows the type chosen, how sure, the other types considered and the signals used; staff can change the type, which re-runs the later stages. |
| S96 | Heatmaps | Intake | Data › Viz | Yes | high | Two heatmap tables built from the features extracted from documents: net IRR by fund for each quarter, and median net IRR by region and asset class, so staff can spot outliers, gaps in the data and changes over time. |
| S97 | Favorites | Intake | Data › Documents | Yes | high | A short list of the documents you starred from their pages, with their type and status, to get back to them quickly. |
| S98 | Document evals | Governance | Data › Evals | Yes | must | A basic dashboard of the document pipeline's evals: accuracy of classification, claims and resolution and feature extraction against hand-checked documents, by document type, with the latest eval runs and failures to look at. |
| S99 | Data source | Intake | Data › Data sources | Yes | high | Lists the rows received from one data provider (a private-fund database, a listed-market price feed, a credit-rating feed) as they arrived, or the master record that merges them into one row per fund and manager, so staff can check what each source says. |
| S100 | Pipeline steps | Intake | Sub page of S84 (All documents) | Yes | high | Lays out the steps a document goes through, in order: what each step does, what it takes in and hands on, the model it uses, and its typical time, tokens and failure rate, so staff can see the whole pipeline at once. |
| S101 | Alternatives list | Intake | Alt Data › Alternatives | Yes | high | Lists each alternative the pipeline has built, with its manager, asset class, how many documents feed it and how complete its record is. |
| S102 | Ingested Documents | Intake | Data › Datalake | Yes | high | Lists the raw files received for alternatives, as they arrived, before any processing. |
| S103 | Alternatives queue | Intake | Alt Data › Alternatives | Yes | high | Shows the documents still being processed or waiting for review, oldest first. |
| S104 | Alternative evals | Intake | Alt Data › Alternatives | Yes | high | Shows eval results for the alternative records: accuracy per field and per run. |
| S105 | Alternative tests | Intake | Alt Data › Alternatives | Yes | high | Lists the test sets with known answers and their last results. |
| S106 | Alternative features | Intake | Alt Data › Alternatives | Yes | high | Lists each field of an alternative record, where it comes from and how often it is filled. |
| S107 | Alternatives dashboard | Intake | Alt Data › Dashboard | Yes | high | Headline numbers and trends: alternatives built, documents processed, accuracy and errors. |
| S108 | Alternative errors | Intake | Alt Data › Alternatives | Yes | high | Lists every failed step with its document, the error and whether it was retried. |
| S109 | Tearsheet template | Intake | Alt Data › Syndication | Yes | high | Edits the sections, their order and the fields shown on the standard alternative tearsheet. |
| S110 | Upload a document | Intake | Alt Data › Alternatives | Yes | high | Lets a user drop in a file and watch it classified: its document type, the fund it belongs to, the confidence, and the pipeline it will go through. |
| S111 | Electronic onboarding | Onboarding | Manager portal | Yes | must | A fund manager uploads the firm documents the platform needs before their funds can be listed, sees which required documents are still missing or expiring, and keeps them current. |
| S112 | Generate tearsheets pipeline | Syndication | Alt Data › Syndication | Yes | high | Fills the tearsheet template for each new or changed alternative, renders the PDF and holds it for review before it is published. |
| S113 | Weekly subscription pipeline | Syndication | Alt Data › Syndication | Yes | high | Each week collects the tearsheets published since the last send, matches them to subscribers and sends the digest. |
| S121 | Unified search | Alt Data | Alt Data › Datalake; copy of S87 | Yes | must | One search across every ingested document and lake file, whatever its type, fund or bucket: by words in the text, fund, type, bucket or date. Each result opens the document's processing page. |
| S122 | Storage bucket | Alt Data | Alt Data › Datalake; copy of S88 | Yes | high | Lists the objects in one of the lake's storage buckets with their path, type, size and last change, so staff can check what landed where. |
| S123 | Raw documents: alternatives | Alt Data | Alt Data › Datalake; copy of S102 | Yes | high | Lists the raw files received for alternatives, as they arrived, before any processing. |
| S124 | Ingested alternatives list | Alt Data | Alt Data › Datalake; copy of S34 |  | must | Browse the alternatives that have been read in, with their extracted fields and status, before checking doubtful details. |
| S125 | Ingested clients list | Alt Data | Alt Data › Datalake; copy of S35 |  | must | Browse the investor profiles that have been read in, with their extracted fields and status, before checking doubtful details. |
| S126 | Review and correct: alternatives | Alt Data | Alt Data › Datalake; copy of S4 |  | must | Check doubtful details beside the original page, then accept or fix them. |
| S127 | Review and correct: clients | Alt Data | Alt Data › Datalake; copy of S8 |  | must | Check doubtful details beside the original page, then accept or fix them. |
| S128 | Alternatives and managers | Alt Data | Alt Data › Datalake; copy of S53 |  | must | Manage each alternative with its fund manager: add one by hand, correct its details, archive it, and see every past version. |
| S129 | Client profiles | Alt Data | Alt Data › Datalake; copy of S54 |  | must | Manage each investor profile: add one by hand, correct rules and preferences, archive it, and see every past version. |
| S130 | Matches | Alt Data | Alt Data › Datalake; copy of S55 |  | must | Keep every match run and its results so they can be compared and reused in later testing; label, archive or delete runs. |
| S131 | Evals | Alt Data | Alt Data › Datalake; Alt Data › Evals; copy of S56 |  | must | Create and edit eval sets with their expected answers, start runs, and keep or delete past results. |
| S132 | IR referrals | Alt Data | Alt Data › Datalake; copy of S58 |  | should | Create, view, update and close each referral of an investor to an IR specialist, with its questions and outcome. |
| S133 | Subscription requests | Alt Data | Alt Data › Datalake; copy of S59 |  | should | Create, view, update and cancel each request for an investor to subscribe to an alternative, and track its status with the fund. |
| S134 | Forms | Alt Data | Alt Data › Datalake; copy of S77 |  | should | Create, view, update and retire each form an investor completes to invest, such as subscription agreements and investor questionnaires, and see which investors have filled in which version. |
| S135 | Contracts | Alt Data | Alt Data › Datalake; copy of S78 |  | should | Create, view, update and end each agreement the firm signs, such as placement agreements with funds and service agreements with advisor firms, with its commission terms, dates and signed copy. |
| S136 | Notifications and email templates | Alt Data | Alt Data › Datalake; copy of S60 |  | should | Edit the emails and in-app notices the app sends (invites, resets, referrals, subscription updates) and see what was sent. |
| S137 | Import and export | Alt Data | Alt Data › Datalake; copy of S63 |  | should | Import records from CSV or spreadsheets and export any list, with a preview and a log of what was imported. |
| S138 | Heatmaps | Alt Data | Alt Data › Viz; copy of S96 | Yes | high | Two heatmap tables built from the features extracted from documents: net IRR by fund for each quarter, and median net IRR by region and asset class, so staff can spot outliers, gaps in the data and changes over time. |
| S139 | Charts and dashboards | Alt Data | Alt Data › Viz; copy of S74 |  | low | Pick a dataset (alternatives, investors, matches, evals, usage), a chart type and a grouping to explore the data, and pin charts to a shared dashboard. |
| S140 | Accuracy scorecard | Alt Data | Alt Data › Viz; Alt Data › Evals; copy of S18 |  | must | Compare the system's reading and matching against the correct answers. |
| S141 | Visitor activity | Alt Data | Alt Data › Viz; copy of S21 |  | low | See what each user did, grouped by user and by session, on a timeline, with a mark wherever an investor subscribed through this tool. |
| S142 | Business value | Alt Data | Alt Data › Viz; copy of S27 | II | low | Estimate how much commission revenue was generated as a result of this tool, from matches, introductions and subscriptions. |
| S143 | Document evals | Alt Data | Alt Data › Evals; copy of S98 | Yes | must | A basic dashboard of the document pipeline's evals: accuracy of classification, claims and resolution and feature extraction against hand-checked documents, by document type, with the latest eval runs and failures to look at. |
| S144 | Eval: alternative classification | Alt Data | Alt Data › Evals; copy of S5 |  | low | Team members and compliance see how new alternatives are classified and test the classification settings against known answers. |
| S145 | Eval: profile classification | Alt Data | Alt Data › Evals; copy of S9 |  | low | Team members and compliance see how new investors are classified and test the classification settings against known answers. |
| S146 | Eval: match details | Alt Data | Alt Data › Evals; copy of S14 |  | low | Run evaluations on match details to check that suggestions and their explanations are correct and consistent. |
| S147 | Generate alternatives pipeline | Intake | Alt Data › Alternatives; Alt Data › Pipelines | Yes | high | Runs each new document through classification, feature extraction and claim resolution, then creates or updates its alternative and holds it for review before it is published. |
| S148 | Compliance review pipeline | Intake | Alt Data › Pipelines | Yes | high | Runs each new or changed alternative and its tearsheet through the compliance checks: required disclosures, performance presentation rules, restricted lists and suitability flags, then holds it for a compliance officer to sign off before it is published. |
| S149 | Fund Map | Alt Data | Alt Data › Viz | Yes | high | A treemap of the auto-added funds: one box per category, one tile per fund sized by its assets and coloured by its YTD return against the median, so staff can see which strategies and funds lead or lag this year. |

---

## 7. Screen details

Each entry lists the layout blocks top to bottom (left/right where the page splits in two columns), the fields and columns, the actions and where links go. Sample values are illustrative placeholders (section 19). Screens not detailed here follow the generic patterns in 7.8 and their row in section 6.

### 7.1 Advisor view

#### S10 Alternatives (Phase I)

Purpose: every alternative in one list, filtered by basic details.

- Breadcrumb "Alternatives"; actions: Export.
- Search box "Search alternatives".
- Filter chips: Asset class, Sub-strategy, Manager; plus an "Auto added" chip that keeps only the funds added from the sample list of public alternative funds.
- Table (starrable, avatar column): Alternative (name, fund code, manager), Asset class (tag + sub-strategy), Latest quarter. Performance columns as a fund screener shows them: YTD, 1 Yr, 5 Yr (annualised), Gross expense ratio, Rating (a five-star third-party rating with the number of funds rated; private funds show "Not rated"). Missing values show "–". Negative returns are red, positive green.
- Rows: the private alternatives from the data set, followed by liquid alternative mutual funds loaded from a sample list of public alternative funds (category as asset class, share class as sub-strategy, month of the figures as latest quarter).
- Row click opens S11 Alternative page (in Phase I mode: S71 tearsheet). Row link "Tearsheet" opens S71.
- Footer "Showing n of m".

#### S67 Clients (Phase I)

- Search box "Search clients"; chips: Client type, Jurisdiction, Allocation gap.
- Table (starrable, avatar): Client, Client type, Jurisdiction (with flag), Allocation gap ("Private credit, 10%"), Best match (alternative name).
- "Add client" action: form with Client, Client type, Jurisdiction, Allocation gap; Best match defaults to "Not matched yet".
- Row click opens S12 Client page. Picking a client from this list also offers to make it the selected client.
- Each client record also carries address, contact, a dated portfolio (holdings with asset class and percentage) and notes; these feed the flyouts.
- Sample rows: Client A (family office, United States, private credit gap 10%, best match Sample Credit Fund IV); Client B (pension plan, Canada, infrastructure gap 8%, best match Sample Infrastructure Fund II); Client C (foundation, United Kingdom, real estate gap 6%, best match Sample Real Estate Value Fund I).

#### S12 Client page (Phase I)

Purpose: an investor's rules, preferences, allocation gaps and ranked suitable alternatives.

- Title: client name, star, "Selected client" marker or "Select this client" button. Identity block with photo and nickname.
- Tabs: Needs and rules, Best matches, History, Documents.
- Left column: card Key facts (type, jurisdiction, eligibility, AUM, ticket range, return target); card Hard rules (minimum ticket, liquidity and lock-up limits, ESG and sector exclusions, geography limits, eligibility, jurisdiction); card Preferences (sectors, regions, risk appetite); action "Edit client preferences" opens S29.
- Right column: "Have a question about this client?" with link "Ask client relations".
- Below: the client's ranked match list, the same list as S38 for this client (Alternative, Rank, Score, Gap fit, Risk fit), each row opening S70.
- History tab: mandate versions with date, who or what created them (pipeline or reviewer), and field-level diff.
- Documents tab: the client's source documents with status.

#### S11 Alternative page

Purpose: an alternative's details by quarter and what changed since the last quarter.

- Title: alternative name, star; identity block with logo slot.
- Tabs: Overview, History, Matched clients, Sources.
- Action: Tearsheet (opens S71).
- Left: card Key facts (manager, asset class, sub-strategy, vintage, fund size, target net return, minimum commitment, fees, lock-up, term); chart "Changes by quarter" with a quarter selector.
- Right: "Have a question about this alternative?" links "Ask the program manager" and "Ask client relations" (these create inbox threads, S69); card "What changed since last quarter" (field, old value, new value, source); table Best-fit client, Score (top 3).
- History tab: profile versions by quarter with diffs. Sources tab: every field with file, page, quote and confidence.

#### S71 Alternative tearsheet (Phase I)

A printable fund factsheet, drawn as white "printed" sheets on the page.

- Breadcrumb row actions: primary "Customize with AI" (S72), Ask (opens the Ask panel), Download PDF, Print (the last three icon-only).
- Title: fund name with its fund code; "As of <latest quarter>".
- Page 1: left column Key facts; Objective and strategy; Hypothetical growth of 10,000 (monthly line for the fund, a comparison index and the peer category over the last four years or since inception); Performance table (rows per series, rank in category, quarter-end row); Calendar year returns (last five years). Right column: a third-party rating snapshot, Details (fund company, inception, net assets, minimum to invest, expense ratios gross and net, management fee, incentive fee, hurdle rate, liquidity, lock-up, latest quarter), a style box (size by style, current cell marked), Fund manager(s) with tenure.
- Page 2: Asset allocation bar and breakdown; Fund overview (Objective, Strategy, Risk); Volatility measures (standard deviation, Sharpe ratio); rating history.
- Page 3: Glossary of terms; Important information and additional disclosures.
- Every sheet carries a brand band at the top and a page number at the foot. A listing card (document icon, title, last updated, audience, item code) describes it as a library document.
- Figures for private funds are illustrative and stable per fund (seeded from the fund's name); for funds from the public sample list, real figures from that list are used where present and only the YTD is shown for calendar returns.
- The tearsheet sections, order and fields come from the template (S109).
- Dev-only "markups": internal users can pin notes to tearsheet text; open markups appear as errors on the Alt Data pipeline page (S147).

#### S72 Customize tearsheet

- Form: Client (the selected client), Emphasis (what to stress), Tone.
- Left: card "Sections to include" (checkboxes); card "AI suggestions for this client"; action "Regenerate with AI".
- Right: "Preview: tearsheet for this client".
- Actions: primary "Save for client" (back to S71), Download PDF, Send to client.
- Rule: the rewrite may only use facts from the fund's documents and must keep required disclosures; it is checked by the advice guardrail (S42).

#### S38 Robo-Advisor (Phase I)

Purpose: run matching with the chosen settings for the session's client and see ranked alternatives.

- Form: Client (the selected client), Settings (a saved matching settings version, S37).
- Buttons: "Robo-Advisor" (run), "Change settings" (S37).
- KPI tiles: Considered, Excluded by rules, Ranked.
- Ranked list titled "<Alternative> for <Client>": Alternative, Rank, Score (0 to 100), Gap fit, Risk fit (Strong / Good / Fair / Weak). Empty until a client is selected. Footer "Ranked by score".
- Row click opens S70 Match explanation. Action "Print recommendation" opens S24.
- Illustrative ranking for Client A: Sample Credit Fund IV 92; Sample Infrastructure Fund II 84; Sample Real Estate Value Fund I 71; Sample Secondaries Fund VI 66; Sample Growth Fund III 58. Each client has its own ranking.

#### S70 Match explanation

Purpose: why an alternative fits, the score breakdown, sources, open questions and why others were excluded. Opened from a match list only (S38, S15, S12).

- Left: card Key facts (the pair: client and alternative, run, settings, versions used); card "Why this was suggested" (the model's short explanation, each claim with a citation marker); card "Open questions" (what the advisor should check).
- Right: "Have a question about this match?" links Ask the program manager, Ask client relations; table Cited fact, Value, Source (file, page, quote, linked to the document viewer); note "For an advisor to decide. This is not investment advice."
- Score breakdown: allocation-gap fit, return and risk fit, strategy similarity, concentration penalty, each with its weight and the total (which must recompute exactly from the parts).
- "Why not" section: products excluded for this client with the rule, the client's value and the product's value.
- Actions: Talk to IR specialist (S40), Subscribe (S26), Print recommendation (S24).

#### S15 AI search

- Form "Describe what you are looking for"; chips Asset class, Sub-strategy, Minimum fit; button Search.
- Results captioned 'Results for "<query>"': Alternative, Score, Why (one line). Example query "Private credit with quarterly income, under 5-year lock-up". Rows open S70. Action Print recommendation (S24).
- Search respects the selected client's hard rules when a client is selected.

#### S16 Hypothetical investment strategies

- Left: form Strategy name, Asset mix, Risk level, Return target; buttons "Try this strategy", Save.
- Right: table Alternative, Score, Why.
- Saved strategies are kept per user with their latest run.

#### S24 Print recommendation (Phase II)

- Card Recommendation summary; two columns Client needs and Suggested alternatives; note "For an advisor to decide. This is not investment advice."; buttons Print, Download PDF.

#### S26 Subscribe (Phase II)

- Card "Alternative and client"; form Amount, Currency, Notes; buttons "Send to the fund", Cancel; note "The fund receives this request and follows up."
- Creates a subscription request (status submitted) and logs it to the audit trail. No money moves.

#### S40 Talk to IR specialist

- Card "Alternative and client"; form Question, Best way to reach you; buttons "Send to IR specialist", Cancel; table of earlier questions: Asked, Specialist, Status.
- Creates an IR referral; replies arrive in the Inbox (S69).

#### S29 Client preferences (Phase II)

- Left: card Client; form Sectors to favour, Regions to favour, Risk appetite; buttons Save, "See new matches".
- Right: table Alternative, Old rank, New rank (preview of the effect).
- Saving creates a new mandate version and triggers a rematch for this client.

#### S28 Advisor preferences (Phase II)

- Left: form Investment or asset class, Always avoid or prefer, Reason; button Add rule.
- Right: table Investment, Rule, Reason, Added by. Matching follows these rules for the advisor's clients ("avoid" acts as an exclusion, "prefer" as a soft boost).

#### S37 Matching settings

- Left: form Gap fit weight, Return and risk weight, Strategy similarity weight, Concentration penalty (plus cut-offs and which hard rules are on); buttons Save settings, Reset.
- Right: card "Preview: how the top matches would move".
- Every save is a new settings version so eval results can be compared between settings.

#### S68 Starred

Starred rows from Alternatives (S10) and Clients (S67), one list per source, each opening its record in one click.

#### S69 Inbox

- Chips: All, Unread, Replies, Updates.
- Table From, Subject, About (alternative or client), Received. Example rows: Client relations "Re: Minimum investment for Sample Infrastructure Fund II"; Program manager "Re: Q3 drawdown schedule"; the platform "New quarter's details are in". Footer "2 unread". Unread count badge on the menu item.

#### S30 Alternatives guide (Phase I)

- Search; left: list of topics; right: Selected topic, Risks, Opportunities.
- Pregenerated FAQs per alternative: when an alternative is read and checked, the system drafts answers to a standard question set (what it is, how it makes money, main risks, fees, lock-up and liquidity, who it suits, how it compares to similar alternatives) using only facts from its documents. Compliance reviews each FAQ before advisors see it. FAQs are redrafted when documents change.

#### S25 Client notification list (Phase II)

- Chips Alternative, Fit, Status; table Client, Best fit, Score, Last contact, Status; button "Prepare introductions" (introductions so fund managers can reach out to likely investors, based on known allocations).

#### S39 Client feedback/contact history (Phase II)

- Left: card Client; form Contact type, Notes; button Log contact. Right: table Date, Type, Who, Summary.

#### S74 Charts and dashboards ("Visualizations")

- Form Dataset (alternatives, investors, matches, evals, usage), Chart type, Group by; actions primary "Pin to dashboard", Download PNG.
- Example charts: Alternatives by asset class; Matches by week; Eval accuracy over time; Token usage by day.

### 7.2 Manager portal

#### S80 Funds (Phase I)

- Search "Search funds"; chips Asset class, Status.
- Table: Fund, Asset class, Strategy, Vintage, Documents (count), Last upload. Each fund also carries Manager, Fund size, Target net return, Minimum commitment, Status (Open; Closed, investing).
- Sample rows (all Manager A): Sample Credit Fund IV (private credit, direct lending, 2024, 4 docs); Sample Credit Fund III (2021, 3 docs, closed, investing); Sample Opportunistic Credit Fund I (special situations, 2023, 2 docs).
- Row opens S81.

#### S81 Fund page (Phase I)

- Action primary "Upload document".
- Left: card Key facts. Right: the fund's documents (the S82 list filtered to this fund), each with status.

#### S82 Documents (Phase I)

- Drop zone "Drop fund documents here, or browse".
- Chips Search, Fund, Type, Quarter, Status.
- Table with thumbnails: Document, Fund, Type (links to that type's pipeline), Quarter, Uploaded, Status (Read, Needs review, Failed, In progress). Footer "Showing 9 of 9". Row opens S83.

#### S83 Document page (Phase I)

- Actions: primary "Retry reading", Review details, Replace file, Download.
- Left: large preview of the first page with status. Right: card Key facts (fund, type, quarter, status); card "What went wrong"; card "Details read from the document"; table Step, Status, Time taken.

#### S111 Electronic onboarding (Phase I)

- Action primary "Upload document". KPIs: Required, Uploaded, Approved, Missing or expiring.
- Left: "Documents to upload to be current": Document, Why it is needed, Due, Status. Examples: adviser registration and disclosures (Missing), tax identification form (Missing), certificate of good standing (Expiring), audited financial statements (Not yet due), AML/KYC policy (Missing).
- Right: drop zone; "Documents you have uploaded": Document, Uploaded, Expires, Status (Approved, In review).
- Note: "Your funds are listed for advisors once every required document is approved."

#### S2 Document upload: alternatives (also S7 for clients)

- Drop zone "Drop alternative briefs here, or browse".
- KPIs Uploaded, In progress, Needs review, Failed.
- Chips Search, Status, Quarter.
- Table File, Kind, Quarter, Current step, Status, Time taken. Each row shows its step in the pipeline live.

### 7.3 Data view (document pipeline)

#### S84 All documents (Phase I)

- Actions: primary "Queue" (S85), "Raw document search" (S87), "Features" (S94), "View pipeline" (S100).
- Chips Search, Type, Fund, Status.
- Table with thumbnails: Document, Fund, Type, Ingested, Status (with step). Row links: Processing (S86), Audit (S89). Each document has a number (DOC-1001…) used in addresses.
- With a document type chosen from the menu, the title shows the type and count ("PPM (1)") and only that type's rows.

#### S85 Document pipeline (Phase I)

One page per document type (or all types), with tabs List, Features (n), Steps, Tearsheet, Edit, Evals. Tabs reset to List when another type or screen is picked.

- **List** tab: KPIs Queued, In progress, Needs review, Failed, Tokens today. Steps strip (Classify, Ingestion, Claims and resolution, Feature extraction, Enrichment, Done). Table "About this document": Type, What it is, Why it is useful (for each of the eight types, section 10.1). Table "Totals": Type, In pipeline now, Processed this month, Features to extract, Required, Stages, Avg tokens per document, Tokens this month. Table "Work in progress": Document, Type, Time in step, Tokens so far, Status (row opens S86; row links Processing, Audit). Table "Recently finished": Document, Type, Finished, Time taken, Tokens.
- **Features** tab: Feature, Type, Definition, Format, Required (section 10.3).
- **Steps** tab: "Stages every document goes through" (Stage, What it does, Adds to the record, Model tier) and "Additional stages" (Stage, Type, Runs after, What it does), section 10.2.
- **Tearsheet** tab (a one-page summary of the pipeline itself): actions Download PDF, Print. "Pipeline at a glance": Type, Owner, Version, Stages, Features, Required, Accuracy (last eval), Avg time per document, Avg tokens, Cost per document. "What it produces": Type, Produces, Used by. "This month": Type, Processed, Passed first time, Sent to review, Failed, Tokens.
- **Edit** tab: actions primary "Save changes", Discard changes, "Test on a sample document". Form Owner, Model for feature extraction, Send to review below confidence, Retries per step. Table "Steps in order": Step, Model, On failure (Retry then send to review; Retry then fail; Send to review; Skip and flag), Enabled. Table "Features": Feature, Type, Format, Required, Min confidence. Footnote: "Saving makes a new version; documents already in the pipeline finish on the version they started with."
- **Evals** tab: actions Run evals, Add test document. KPIs Field accuracy, Required found, Citations correct, Test documents (per type when a type is chosen). Table "Accuracy by feature": Feature, Type, Test documents, Correct, Accuracy, Change since last run. Table "Eval runs": Run, Type, Pipeline version, Test documents, Accuracy, Run on, Status.

#### S86 Document processing (Phase I)

- Actions: primary "Retry step", Audit pipeline (S89), Send to review, Open pipeline (S85), Download.
- Steps strip with the current step.
- Table "Tokens by step": Step (e.g. "Classify: document type", "Ingestion: text and layout", "Ingestion: page classification", "Claims and resolution: entity matching", "Feature extraction: read pages", "Feature extraction: check facts", "Enrichment"), Model tier (or "No model (OCR)"), Status, Time taken, Input tokens, Output tokens, Total. Footer totals.
- Left: document preview. Right: cards Current step, What went wrong, Details read so far, Log.

#### S89 Audit pipeline (Phase I)

The audit view of one document.

- Actions: Document page (S86), primary "Re-run pipeline", "Download audit log".
- Summary row: Document ID; Ingested (date-time, "3 hours ago"); Processing time ("42 min so far; feature extraction running"); Errors ("0", "2 warnings: features below threshold", tone ok); Confidence ("94%", "lowest stage: features, 88%").
- Five stage cards, each opening its page: Classification (S95) "Classified as a GP report, 97% sure… 3,180 tokens"; Ingestion details (S90) "18 pages, PDF. No duplicates; virus scan clean"; Claims and resolution (S91) "Resolved to Sample Credit Fund IV (Manager A), 98% sure"; Features extracted (S92) "24 features read; 2 below the confidence threshold" (Needs review); Enrichments (S93) "Waits for the features to be reviewed" (Not started). Each card has a checkbox that shows or hides its citations in the viewer.
- Document viewer with every stage's citations (section 5.10).
- Bottom: card Key facts; table When, Stage, Event, By.

#### S90 to S95 Stage pages (Phase I)

All share the stage tab strip (Classification, Ingestion details, Claims and resolution, Features extracted, Enrichments) and an evidence block (details left, document right).

- **S95 Classification**: actions Approve, Change type (re-runs the later stages), Features to extract (S94). Details: Document type, Period, Fund named, signals used (letter to investors, performance tables, portfolio section), Confidence, each with its cited sentence. Table "Types considered": Type, Confidence, Signals. Table "Tokens": Model, Input, Output, Total.
- **S90 Ingestion details**: actions Re-ingest, Download original. Details: Source (manager upload), File and size, Pages (with/without text layer), Cover page, Scanned page (read with OCR), Signature page, Stored at (bucket path). Table "Checks on arrival": File format, Virus scan, Duplicate, Password or encryption (Check, Result, Status).
- **S91 Claims and resolution**: actions Approve, Change match. Table: Name or claim in document, Resolved to, Entity (Fund, Manager, Share class, Feeder fund, Claim), Confidence, Status (e.g. a feeder fund at 72% needs review; the claim "no defaults in the quarter" checked against the loan schedule). Cards "How it was matched" and "Other candidates".
- **S92 Features extracted**: actions Approve all, Re-extract, Edit feature. Chips Search features, Group, Confidence, Status. Table Feature, Value, Confidence, Status, each citing page and sentence (e.g. Net IRR 11.2% at 97%; Average loan to value 52% at 68%, Needs review). Footer "Showing 8 of 24".
- **S93 Enrichments**: actions Run enrichments, Add source. Table Enrichment, Value, Source, Status: manager AUM (reference feed), peer quartile (reference benchmarks), prior-quarter change (previous GP report, cited), regulatory filings on file (public filings), ESG rating (external). Footer "5 enrichments; they run after the features are reviewed".

#### S94 Features to extract (Phase I)

Actions Add feature, Export definitions; chips Search features, Type, Format, Required; table Feature, Type, Definition, Format, Required. Opened from a type's page, it shows only that type.

#### S100 Pipeline steps (Phase I)

Steps strip; table Step, What it does, Input, Output, Model tier, Avg time, Avg tokens, Fails. Example: Classify (decides type and fund; 4 s; ~1,200 tokens; 0.8% fails); Ingestion (pages and passages to the lake; 18 s; no model); Claims and resolution (facts tied to fund, date, sentence; 46 s; ~21,000 tokens); Feature extraction (fills features from claims; 32 s; ~14,500 tokens); Enrichment (benchmarks and peer quartiles; 6 s); Done (publishes to curated bucket and search; 1 s).

#### S87 Unified search (Phase I)

Chips "Search all documents", Type, Fund, Bucket, Date. Results: Document, Type, Fund, Bucket, Match (the matching snippet, e.g. '"net IRR 11.2%" on page 4'). Rows open S86.

#### S88 Storage bucket (Phase I)

Opened from the "Storage buckets" links (raw, processed, curated, reference). Chips Search objects, Prefix, Type. Table Object (path such as raw/<year>/<quarter>/<fund>/ppm.pdf), Bucket, Type, Size, Last modified. Footer counts objects in that bucket only.

#### S99 Data source (Phase I)

Opened from the "Providers" links; with a provider picked only its table shows, otherwise each table appears under its provider name.

- Provider A (private-fund database): Fund, Manager, Strategy, Vintage, Fund size, Updated.
- Provider B (listed market prices, for listed managers and indices): Code, Name, Last, Change, Volume, As of.
- Provider C (credit ratings): Issuer, Rating, Outlook, Action, Date.
- Master record: Entity, Type (Manager or Fund), one column per provider (Matched, code or rating, or "–"), Conflicts (e.g. "Fund size: Provider A 2.4B, filing 2.2B"; "Name: Provider B lists a different entity").

#### S96 Heatmaps (Phase I, copy S138)

Action Export. Chips: quarters, asset classes, and a "Net IRR" range select. Two heatmaps: "By fund: net IRR since inception, by quarter" (funds by four quarters; striped where no report was read) and "By region: median net IRR, by asset class" (North America, Europe, Asia-Pacific, Latin America, Middle East and Africa by private credit, infrastructure, real estate, private equity; striped where too few funds).

#### S97 Favorites (Phase I)

Documents starred from their pages, with type and status.

#### S98 Document evals (Phase I, copy S143)

Actions Run evals, Add test document. Chips Eval set (e.g. "Q3 2026 gold set"), Model, Document type, Since. KPIs Classification, Claims and resolution, Feature extraction, Unsupported values (values with no supporting citation). Heatmap "Accuracy by document type and stage". Table "Latest eval runs": Run, Eval set, Model, Documents, Accuracy, Change, Status. Table "Worst misses in run n": Document, Type, Stage, Feature, Expected, Got.

#### S4 / S8 Review and correct (alternatives / clients)

- KPIs Waiting, Low confidence, Contradictions, Done today.
- Left: queue table Fact, Reason (low_confidence, invalid, no_source, contradiction), Confidence.
- Right: card "Source page: alternative brief" (the source page with the quote highlighted); form Value read, Corrected value; buttons Accept, Save correction, Skip.
- Accept or correct creates a new profile or mandate version, records who and when, and triggers a rematch for the affected scope.

#### S34 / S35 Ingested alternatives / clients list

KPIs Total, Added this quarter, Needs review; chips Search, Manager or Client type, Asset class or Jurisdiction, Quarter; table Name, Manager or Client type, Asset class or Jurisdiction, Quarter, Version, Status; Export.

#### S43 / S44 Alt ETL process / Client profile ETL process

Steps strip Read document, Extract facts, Check facts, Review, Save version. Left: card "What this step does"; form Model, Confidence threshold, Fields to extract. Right: cards Sample input, Sample output (alternative profile or client mandate). Buttons Save settings, Test on a sample.

#### S32 / S33 ETL jobs (alternatives / clients)

KPIs Last load, Documents, Failed, Next load; buttons Run now, Change schedule; steps Queued, Reading, Checking, Saving, Done; table Load, Quarter, Trigger (schedule or manual), Status, Documents, Failed, Finished.

#### S3 Website alternative importer (low; questionable)

Form Company website address, Pages to include; buttons Import, Preview pages; table Website, Pages found, Status, Last pulled, Error. Captured pages become documents and go through the same pipeline.

#### S5 / S9 / S14 Evals (classification and match)

KPIs Overall accuracy, Fields covered, Source coverage, Last run (S14: Top 5 hit rate, Hard rule violations, Must-not-match violations, Last run). Left chart "Score over time"; right card "Worst results". Chips Eval set, Model, Date. Table Document or Pair, Expected, Actual, Correct, Confidence. Buttons Run eval, Compare runs.

### 7.4 Alt Data view

#### S101 Alternatives list (Phase I)

Action Export. KPIs Alternatives, Added this quarter, Needs review, Complete. Chips Search alternatives, Manager, Asset class, Completeness. Table Alternative, Manager, Asset class, Sub-strategy, Documents, Complete (percentage of fields filled), Last updated. Row opens S11.

#### S110 Upload a document (Phase I)

- Drop zone "Drop a file here, or click to choose one (PDF, Word, Excel)".
- Steps Uploaded, Classify, Matched to a fund, Ready for the pipeline.
- Summary row: Document type (e.g. PPM, "Private placement memorandum"), Confidence (97%), Fund ("Matched to an existing record"), Pipeline ("PPM pipeline, 7 stages, 10 features").
- Table "Why it was categorised this way": Clue, Found on, Points to (cover title, fee and risk sections, subscription instructions, fund legal name).
- Table "Other types it could be": Type, Confidence.
- Actions primary "Send to pipeline", Change type, Upload another.

#### S147 Generate alternatives pipeline (Phase I)

Actions primary Run now, Queue (S103). KPIs Queued, Built this week, Needs review, Failed. Steps Classify, Extract features, Resolve claims, Build alternative, Review, Publish. Table "Runs": Document, Alternative, Step, Started, Status. Open tearsheet markups appear as errors under the KPIs for internal users.

#### S103 Alternatives queue (Phase I)

KPIs Queued, In progress, Needs review, Failed. Table Document, Alternative, Type, Step, Waiting, Status; oldest first.

#### S104 Alternative evals (Phase I)

Actions Run evals, Compare runs. KPIs Record accuracy, Fields filled, Matched to right fund, Test alternatives. Table "Accuracy by field": Field, Test alternatives, Correct, Accuracy, Change since last run. Table "Eval runs": Run, Test alternatives, Accuracy, Run on, Status.

#### S105 Alternative tests (Phase I)

Actions Run all tests, Add test set. Table Test set, Documents, Checks, Passed, Last run, Status. Example sets: Clean PPMs; Scanned and skewed pages; Two funds in one document; Wrong file type; Password-protected PDFs.

#### S106 Alternative features (Phase I)

Actions Add field, Export. Table Field, From (e.g. "PPM: fund name", "Classify", "GP report", "Reference feed"), Format, Required, Filled (%). Footer "11 fields, 6 required".

#### S107 Alternatives dashboard (Phase I)

KPIs Alternatives, Documents this month, Accuracy, Errors this week. Charts "Documents processed per day, last 30 days" and "Record accuracy by eval run". Table "By asset class": Asset class, Alternatives, Documents, Complete.

#### S108 Alternative errors (Phase I)

KPIs Errors this week, Retried, Still failing. Chips Search errors, Step, Type, Since. Table Document, Step, Error, When, Retried, Status. Example errors: "Confidence 41%, below the 60% needed to pick a type"; "Total fair value does not match the sum of positions"; "Issuer matches two funds"; "PDF is password protected".

#### S109 Tearsheet template (Phase I)

Actions primary Save template, Preview (S71). Table "Sections, in order": Section, Column (Left/Right), Fields shown, Shown. Default sections: Key facts; Objective and strategy; Performance since inception; Terms; Manager and team; Portfolio breakdown; Key risks; Disclosures. Form Logo, Footer text, Date format, Page size.

#### S112 Generate tearsheets pipeline (Phase I)

Actions Run now, Template (S109). KPIs Queued, Generated this week, Needs review, Failed. Steps Pick alternatives, Fill template, Render PDF, Review, Publish. Table Runs: Alternative, Step, Started, Status.

#### S113 Weekly subscription pipeline (Phase I)

Actions Send now, Preview email. KPIs Subscribers, Next send (e.g. Monday 7:00), Last sent, Bounced. Steps Collect new tearsheets, Match subscribers, Build email, Send, Track opens. Table Sends: Week, Tearsheets, Recipients, Opened, Status.

#### S148 Compliance review pipeline (Phase I)

Actions Run now, Tearsheet template. KPIs Waiting, Signed off this week, Flagged, Rejected. Steps Pick item, Check disclosures, Check performance rules, Screen restricted lists, Flag issues, Sign-off, Release. Table Reviews: Item (Tearsheet or Alternative record), Alternative, Check, Reviewer, Status (e.g. "Needs review · Missing fee disclosure", "Failed · Restricted list match"). Nothing is published without a compliance officer's sign-off.

#### S149 Fund Map (Phase I)

Action Export. Joined chip bar "Strategy": Equity Market Neutral, Event Driven, Macro Trading, Multi-Asset Overlay, Multistrategy, Relative Value Arbitrage, Systematic Trend. Expanded range buttons "YTD": All, > 0%, > 10%. Treemap "Auto-added funds by category: YTD return" (section 5.10). Title shows the number of funds drawn.

### 7.5 Staff view

#### Tests: S1, S6, S36 Test data makers

- S1 (alternatives) and S6 (clients): form Random seed, How many, Mess level, Share of bad documents; buttons Generate test data, Download answer key; table Batch, Documents, Mess level, Status, Created.
- S36 (matching): form Random seed, Alternatives, Clients, Should-match pairs, Must-not-match pairs; buttons Generate matching test, Download answer key; table Batch, Clients, Alternatives, Planted pairs, Status.
- The answer key (ground truth) is shown only through evaluator-owned views (section 13).

#### Governance

- **S17 Match changes since last update**: KPIs New, Removed, Moved, Unchanged; chips Run, Client, Change type; table Client, Alternative, Old rank, New rank, Score change, Cause (the version or edit that caused it).
- **S18 Accuracy scorecard**: KPIs Field accuracy, Source coverage, Top 5 hit rate, Rule violations; chart Accuracy over time; table Field, Accuracy.
- **S19 Usage and timing estimates**: form Documents per quarter, Clients, Alternatives; KPIs Estimated cost, Tokens, Load time, Match time; table Step, Model, Calls, Tokens, Cost, Time.
- **S20 Service status board**: KPIs Services up, Degraded, Down, Limits near; table Service, Status, Response time, Last checked, Limit used.
- **S21 Visitor activity**: chips User, Session, Action, Date; table Time, User, Screen, Action; chart Actions per day; a marker wherever an investor subscribed through the tool.
- **S22 Guardrails: token usage**: KPIs Used today, Used this month, Limit, Blocked calls; form Daily limit, Monthly limit, At the limit (warn or block); Save limits; table Time, Guardrail, Action, Run.
- **S23 Match audit**: chips Run, Client, Alternative, Date; table Time, Run, Client, Alternative, Score, Settings; Export record. Every match ever shown can be looked up with its inputs, explanation and outcome.
- **S31 Data protection and PII checks**: KPIs Files scanned, Findings, Masked, Open; table Document, Kind (name, account number, tax id, contact, secret), Location, Status (masked, cleared, open), Found; buttons Scan now, Export proof. Also shows that no proprietary alternative details or investor personal details were sent to the AI, and that no secrets are exposed by the app or the code repository.
- **S41 Subscriptions and IR referrals**: KPIs Subscriptions, IR referrals, Open, Closed; tabs Subscriptions, IR referrals; chips Client, Alternative, Status; table Date, Client, Alternative, Amount, Status.
- **S42 Guardrails: investment advice**: KPIs Checked, Rewritten, Blocked; form Banned wording, Required disclaimer; buttons Save rules, Test wording; table Time, Rule, Action, Excerpt. Rules keep outputs to suitability information: required disclaimers, banned phrasing such as recommendations to buy, caps on what can be suggested to certain investor types, and a log of blocked or changed outputs.
- **S27 Business value (Phase II)**: KPIs Subscriptions, Commission, Running cost, Net value; form Commission rate, Average subscription; chart Value by quarter.
- **S61 Audit log**: chips User, Table, Action, Date; table Time, User, Action, Record, Before, After; Export. Read-only.

#### Revenue: S75 Revenue tracking

KPIs Revenue this month, Commissions, Referral fees, Subscriptions; chips Period, Source, Alternative, Advisor firm; chart Revenue by month; chart Revenue by source; card Top earning alternatives; table Date, Source, Alternative, Client, Advisor, Amount, Status (each linking to the subscription or referral that earned it); Export CSV, Download PDF.

#### Builds: S73 Builds and deploys, S62 App settings

- S73: KPIs Last build, Pass rate, Deploys this week, Rollbacks; actions New build, Promote to Test, Promote to Prod, Roll back; chips Environment, Branch, Status; table Build, Branch, Environment, Status, Started, By; card Build log.
- S62: tabs General, Models, Notifications, Limits; settings form; Save. Every change logged. Secrets are never displayed after entry.

#### Status and Alerts: S76 System health, S79 Alerts

- S76: KPIs Uptime (30 days), Error rate, Open incidents, AI spend vs limit; table Environment, Build, Status, Uptime, Errors, Last deploy (Dev, Test, Prod); chart Response time (24 h); cards Job queues (ETL, matching, email), Open incidents, AI models (latency and errors), Alerts; actions Open status board (S20), Declare incident.
- S79: chips Environment, Severity, Status; buttons Acknowledge, Edit rules; table Alert, Environment, Severity, Started, Acknowledged by, Status. Each alert links to the screen that explains it.

#### Users and ACL: S49, S50, S51, S52

- S49 Users: chips Search, Status; Add user, Export; table Name, Email, Team, Role, Active, Actions (edit, suspend, remove, resend invitation).
- S50 Roles and permissions: left table Role, Users and Add role; right "Permissions for this role" (checklist, including which investor data the role can open) and Save.
- S51 User sessions: chips User, Date; table User, Started, Last seen, IP address, Status, Actions (end session, end all of a user's sessions).
- S52 Teams and firms: left Firm, Teams (+ Add firm); right Team, Members (+ Add team).

### 7.6 Account and help

- **S45 Sign in**: narrow centred form Email, Password; buttons Sign in, Forgot password. Lockout after repeated failures. (Single sign-on is a later option.)
- **S46 Sign up**: Name, Email, Password, Firm; Create account, Back to sign in. New accounts wait for admin approval and a role.
- **S47 Forgot password**: Email; Send reset link, Back to sign in. Link expires and works once.
- **S48 My account**: tabs Profile, Security, Sessions; Profile form Name, Email, Team (Save); Security form Current password, New password (Change password), two-step sign-in; recent sign-ins.
- **S64 Help and support**: search "Search help and known issues"; left: table Known issue, Status, Updated; list of help topics. Right: "Ask the team" form Topic, Your question, Screen it happened on, Attach a screenshot; Send question, Cancel; table My questions, Status. The current page and session are attached automatically.

### 7.7 Records (CRUD) screens

S53 Alternatives and managers, S54 Client profiles, S55 Matches, S56 Evals, S57 Documents, S58 IR referrals, S59 Subscription requests, S77 Forms, S78 Contracts, S60 Notifications and email templates, S63 Import and export (and their Alt Data copies S128 to S137) share one pattern:

- Chips Search, Status (plus Kind or Counterparty where relevant).
- Buttons "Add <record>", Export.
- Table of key columns plus an Actions column (view, edit, archive or delete; for versioned records "see every past version").
- Columns: S53 Alternative, Manager, Asset class, Sub-strategy, Quarter. S54 Client, Type, Jurisdiction, Eligibility, Version. S55 Run, Client, Alternative, Score, Rank (label, archive or delete runs). S56 Eval set, Kind, Dataset, Last score, Last run. S57 File, Kind, Quarter, Status, Uploaded (replace, re-run, delete a document and what was read from it). S58 Client, Alternative, Specialist, Status, Created. S59 Client, Alternative, Amount, Status, Created. S77 Form, Kind, Version, Used by, Updated. S78 Contract, Counterparty, Commission, Starts, Ends, Status. S60: left Event, Active (+ Add template); right Subject, Body (Save, Send test). S63: left Import (Record type, File), right Export (Record type, Date range), table Direction, Record type, Rows, Status, Created; imports show a preview first.
- Edits to versioned records (profiles, mandates) create a new version; nothing is overwritten. Every create, change and delete is written to the audit log.

---

## 8. User journeys

### 8.1 Navigation model in one paragraph

Lists open detail pages; detail pages open their sub pages; nothing important is more than three clicks from a menu. The advisor's spine is **Clients (S67) → Client page (S12) or Robo-Advisor (S38) → Match explanation (S70) → Talk to IR specialist (S40) / Subscribe (S26) / Print (S24)**, with **Alternatives (S10) → Alternative page (S11) → Tearsheet (S71) → Customize (S72)** beside it. The data team's spine is **All documents (S84) → Document pipeline (S85) → Document processing (S86) → Audit pipeline (S89) → stage pages (S90 to S95)**, with review (S4, S8) feeding versions and rematches. The evaluation spine is **Test data makers (S1, S6, S36) → uploads (S2, S7) → evals (S5, S9, S14, S98) → Accuracy scorecard (S18)**.

### 8.2 Journey catalogue

"Key" journeys are the ones the demo must show.

| Id | Actor | Goal | Key | Steps (screen: action) |
|---|---|---|---|---|
| J1 | Financial Advisors | Find the right alternatives for an investor |  | S12 Client page: Open the investor → S12 Client page: See gaps and top matches → S70 Match explanation: Read why each fits → S11 Alternative page: Check the alternative's history → S24 Print recommendation: Print the recommendation → S26 Subscribe: Send the subscription |
| J2 | Financial Advisors | Explore alternatives by hand |  | S10 Alternatives: Filter the alternative list → S15 AI search: Adjust search settings → S16 Hypothetical investment strategies: Try a made-up strategy → S70 Match explanation: Compare the suggested matches |
| J3 | Financial Advisors | Introduce a fund to likely investors |  | S11 Alternative page: Open the fund → S25 Client notification list: See likely investors → S12 Client page: Check each investor's fit → S26 Subscribe: Pass on their interest → S39 Client feedback/contact history: Log the investor's response |
| J4 | Test Engineer | Load this quarter's alternative briefs |  | S2 Document upload: alternatives: Upload the briefs → S43 Alt ETL process: Transform and extract features → S34 Ingested alternatives list: See the ingested alternatives → S4 Review and correct: alternatives: Fix doubtful facts → S5 Eval: alternative classification: Test the classification → S11 Alternative page: Confirm the alternative page |
| J5 | Test Engineer | Load investor documents |  | S7 Document upload: clients: Upload investor documents → S44 Client profile ETL process: Transform and extract the profile → S35 Ingested clients list: See the ingested investors → S8 Review and correct: clients: Fix doubtful facts → S9 Eval: profile classification: Test the classification → S12 Client page: Confirm the investor page |
| J6 | Engineer | Test with made-up alternatives |  | S1 Test data maker: alternatives: Make test alternatives → S2 Document upload: alternatives: Load the test briefs → S43 Alt ETL process: Transform and extract features → S34 Ingested alternatives list: See the ingested alternatives → S4 Review and correct: alternatives: Fix doubtful facts → S5 Eval: alternative classification: Check the classification → S18 Accuracy scorecard: Read the scorecard |
| J7 | LLMOps | Keep it running |  | S20 Service status board: Check service status → S21 Visitor activity: Review visitor activity → S17 Match changes since last update: See how matches changed this quarter → S19 Usage and timing estimates: Check running costs → S19 Usage and timing estimates: Check timings |
| J8 | Executive | Decide whether it pays off | yes | S18 Accuracy scorecard: See how accurate it is → S17 Match changes since last update: See how matches changed this quarter → S19 Usage and timing estimates: Check running costs → S41 Subscriptions and IR referrals: See subscriptions and IR referrals → S27 Business value: Estimate business value |
| J9 | Test Engineer | Load documents and test the matching |  | S2 Document upload: alternatives: Upload alternative briefs → S43 Alt ETL process: Transform and extract features → S34 Ingested alternatives list: See the ingested alternatives → S4 Review and correct: alternatives: Check the alternative facts → S7 Document upload: clients: Upload investor documents → S44 Client profile ETL process: Transform and extract the profile → S35 Ingested clients list: See the ingested investors → S8 Review and correct: clients: Check the investor facts → S14 Eval: match details: Run the match evals → S18 Accuracy scorecard: Compare with known answers |
| J10 | Compliance | Check the classification and matching |  | S5 Eval: alternative classification: Test how alternatives are classified → S9 Eval: profile classification: Test how investors are classified → S70 Match explanation: Check why each one matched → S14 Eval: match details: Run the match evals → S23 Match audit: Audit past suggestions → S42 Guardrails: investment advice: Confirm the advice guardrails held |
| J11 | Compliance | Estimate running costs |  | S19 Usage and timing estimates: Count documents per quarter → S19 Usage and timing estimates: Estimate AI cost and timing → S22 Guardrails: token usage: Set the token caps → S20 Service status board: Check the system limits → S27 Business value: Weigh cost against value |
| J12 | Compliance | Keep private data and secrets private |  | S31 Data protection and PII checks: Check what is sent to the AI → S31 Data protection and PII checks: No alternative data sent → S31 Data protection and PII checks: No investor details sent → S31 Data protection and PII checks: No secrets in app or code → S31 Data protection and PII checks: PII masked in documents and logs → S21 Visitor activity: Review who saw investor data → S23 Match audit: Spot-check past suggestions |
| J13 | Engineer | Test with made-up investors |  | S6 Test data maker: clients: Make test investors → S7 Document upload: clients: Load the test documents → S44 Client profile ETL process: Transform and extract the profile → S35 Ingested clients list: See the ingested investors → S8 Review and correct: clients: Fix doubtful facts → S9 Eval: profile classification: Check the classification → S18 Accuracy scorecard: Read the scorecard |
| J14 | Financial Advisors | Add an investor and find matches | yes | S7 Document upload: clients: Add investor details → S44 Client profile ETL process: Transform and extract the profile → S35 Ingested clients list: See the ingested investors → S8 Review and correct: clients: Check what was read → S29 Client preferences: Set their preferences → S12 Client page: See their best matches → S70 Match explanation: Read why each fits |
| J15 | DevOps | Load this quarter's alternatives | yes | S32 ETL jobs: alternatives: Run the quarterly load → S32 ETL jobs: alternatives: Add outside information → S32 ETL jobs: alternatives: Extract features to the database → S43 Alt ETL process: Transform and extract features → S34 Ingested alternatives list: See the ingested alternatives → S4 Review and correct: alternatives: Fix doubtful facts → S11 Alternative page: Confirm the stored features |
| J16 | DevOps | Load investor profiles | yes | S33 ETL jobs: clients: Run the profile load → S33 ETL jobs: clients: Add outside information → S33 ETL jobs: clients: Extract features to the database → S44 Client profile ETL process: Transform and extract the profile → S35 Ingested clients list: See the ingested investors → S8 Review and correct: clients: Fix doubtful facts → S12 Client page: Confirm the stored features |
| J17 | DevOps | Test the matching and its explanations | yes | S14 Eval: match details: Run the match evals → S70 Match explanation: Check each explanation → S23 Match audit: Audit past explanations → S18 Accuracy scorecard: Read the scores |
| J18 | Test Engineer | Test the matching with made-up data |  | S36 Test data maker: matching: Make fake alternatives and investors → S37 Matching settings: Set the matching weights and rules → S38 Robo-Advisor: Run the matching → S14 Eval: match details: Run the match evals → S70 Match explanation: Read why each match fits → S18 Accuracy scorecard: Compare with the expected matches |
| J19 | Financial Advisors | Answer an investor's questions before they subscribe |  | S11 Alternative page: Look at the alternative together → S40 Talk to IR specialist: Book a call with the IR specialist → S26 Subscribe: Subscribe once questions are answered |
| J20 | Alternative Funds | Reach an advisor, get matched and win subscriptions |  | S2 Document upload: alternatives: Send the new alternative brief to the advisor → S11 Alternative page: Advisor checks the alternative details → S25 Client notification list: See the investors it is introduced to → S70 Match explanation: Read why each investor fits → S26 Subscribe: Investor subscribes to the new alternative |
| J21 | Institutional Investors | Add our details and find matches |  | S7 Document upload: clients: Add our fund documents → S8 Review and correct: clients: Check what was read → S29 Client preferences: Set our preferences → S12 Client page: See our best matches → S70 Match explanation: Read why each fits |
| J22 | Institutional Investors | Find the right alternatives for our mandate |  | S12 Client page: See our needs and matches → S70 Match explanation: Read why each fits → S11 Alternative page: Study the alternative → S26 Subscribe: Tell the fund we are ready to join |
| J23 | Institutional Investors | Explore alternatives by hand |  | S10 Alternatives: Browse the alternatives → S15 AI search: Search by adjusting settings → S16 Hypothetical investment strategies: Try a made-up strategy → S70 Match explanation: Read why each fits |

### 8.3 The demo walkthrough (under 10 minutes)

1. Staff › Tests › S36: generate a seeded matching dataset (50 products × 4 quarters, 20 investors, default mess level). Show the planted pairs count.
2. Data › Documents › S84 and Data › Pipelines › S85: watch documents flow through the stages (mock mode, so it is fast and offline).
3. Data › Datalake › S4: accept one low-confidence field and correct another beside its source page; note that a new version is created.
4. Advisor › Clients › S67: select Client A; the selected-client bar and flyouts fill in.
5. Advisor › Robo-Advisor › S38: see the ranked list; open S70 for the top match; show the score breakdown, cited explanation, open questions, and the "why not" list.
6. Advisor › Alternatives › S10 → S71: open the tearsheet; ask one question in the Ask panel.
7. Drop the next quarter's update for one product (with a planted term change); show S17 Match changes: the affected match moved.
8. Staff › Governance › S18: show field accuracy ≥ 90%, 100% sourced, top-5 hit rate ≥ 80%, 0 violations.

---

## 9. Data model

Types: uuid, text, integer, bigint, numeric(p,s), boolean, timestamptz, date, jsonb (structured), text[] / uuid[] (lists), vector(n) (embedding). "PK" = key, "FK → x" = reference, "UK" = unique. All tables are append-friendly; versioned entities are never updated in place.

### 9.1 Investors and alternatives

**investor** – an institutional investor (client).
- investor_id uuid PK; name text; investor_type text (pension, endowment, foundation, family office, insurer, fund-of-funds); jurisdiction text; eligibility text (accredited, qualified purchaser); current_mandate_version_id uuid FK → mandate_version.
- Display-only extras for the advisor view: nickname, photo, address, contact, portfolio snapshot (holding, asset class, percent, as-of date), allocation gap summary, best match. Nickname and photo are per advisor.

**mandate_version** – one dated version of an investor's needs.
- version_id uuid PK; investor_id FK → investor; version_no integer; constraints_json jsonb (hard rules); preferences_json jsonb (soft wishes); aum numeric(18,2); target_allocation jsonb (asset class → %); current_allocation jsonb; existing_managers text[]; source_document_ids text[]; diff_from_previous_json jsonb; created_by text (pipeline or reviewer); created_at timestamptz.
- Hard constraints cover: ticket size range (minimum and maximum commitment), liquidity needs and maximum lock-up, maximum term, ESG and sector exclusions, geography limits, eligibility type, jurisdiction, manager concentration limits. Preferences cover: return target, risk tolerance, sectors and regions to favour, strategy description text.

**fund_manager** – the firm that runs alternatives.
- manager_id uuid PK; name text UK; website text; created_at timestamptz. (Optional: onboarding status, logo.)

**product** – an alternative investment.
- product_id uuid PK; manager_id FK → fund_manager; name text; asset_class text; sub_strategy text; current_version_id FK → profile_version. (Optional: fund code, vintage, status Open / Closed, investing; is_auto_added for funds from the public sample list.)

**profile_version** – one dated version of an alternative's facts.
- version_id uuid PK; product_id FK → product; version_no integer; as_of_quarter char(7) (e.g. 2026-Q3); source_document_id FK → document; profile_json jsonb; diff_from_previous_json jsonb; created_by text; created_at timestamptz. Unique (product_id, as_of_quarter, source_document_id). Versions are ordered by as-of quarter, not arrival time.
- The Investment Profile covers: manager, strategy, sector and geography focus, vintage, fund size (target and actual), target net IRR or yield, fees (management fee and basis, carried interest, hurdle), minimum commitment, lock-up and liquidity terms, term length and extensions, ESG policy, key risks (categorised), prior-fund track record, key person clause; plus quarterly figures: NAV, capital called, distributions, DPI, TVPI, net and gross IRR, portfolio commentary, changes to terms or team.

**embedding** – the search vector for one version.
- entity_type text + version_id uuid (PK); model_id text; text_hash char(64); vector vector(1024).

### 9.2 Documents and ingestion

**dataset** – one generated batch of test documents.
- dataset_id uuid PK; seed bigint; size_settings jsonb; mess_level text; expected_document_count integer; manifest_key text; status text; created_at.

**document** – a source file and its progress.
- document_id char(64) PK (SHA-256 of content, so duplicates are detected); display number (DOC-1001…); dataset_id FK → dataset (null for real uploads); storage_key text; kind text (product_brief, quarterly_update, investor_doc; in the full design also the eight document types of section 10.1); format text (pdf, md, xlsx, docx); entity_ref text; fund (resolved); as_of_quarter char(7); status text (Queued, In progress, Needs review, Failed, Done); current_step text; error text; step_timings jsonb; tokens by step; starred-by (per user).

**website_import** – a pull of alternatives from a company website: import_id, url, status, document_id (captured page), fetched_at, error.

**etl_run** – one scheduled or manual load: etl_run_id; pipeline (alternatives or investors); as_of_quarter; trigger (schedule or manual); status; documents_total; documents_failed; started_by FK → app_user (null when scheduled); started_at; finished_at.

**etl_step_config** – settings per transform step: pipeline + step (PK); config jsonb (model, confidence threshold, fields to extract, retries, on-failure action, enabled); updated_by; updated_at. Saving creates a new pipeline version; in-flight documents finish on their starting version.

**extracted_field** – one fact read from a document, with its source.
- field_id uuid PK; version_id uuid (profile_version or mandate_version, per entity_type); field_path text (unique per version); entity_type text (product or investor); raw_value text; normalised_value jsonb; unit text; currency char(3); source_file text; page integer; quote text; model_confidence numeric(4,3); final_confidence numeric(4,3); status text (ok, needs_review, accepted, corrected).

**review_item** – a doubtful fact waiting for a person.
- review_id uuid PK; field_id FK → extracted_field; reason text (low_confidence, invalid, no_source, contradiction); status text; corrected_value jsonb; resolved_by FK → app_user; resolved_at; resulting_version_id (the version the correction created).

**Additional pipeline entities** (implied by the Data and Alt Data screens):
- document_type: name, description, why useful, owner, pipeline version, stages, features.
- feature_definition: feature, document type, definition, format (Text, Category, Money, Percent, Multiple, Years, Date, Number, Series), required, min confidence.
- pipeline_stage_run: document, stage, status, model tier, time taken, input and output tokens, summary, log lines.
- claim_resolution: document, name or claim in text, resolved entity and entity type (fund, manager, share class, feeder fund, claim), confidence, status, citation.
- enrichment: document or product, enrichment name, value, source (reference feed, public filings, earlier report, external), added_at, status.
- storage_object: bucket (raw, processed, curated, reference), path, type, size, last modified.
- provider_row: provider, entity, fields as received, received_at; master_record: entity, type, per-provider match, conflicts.

**model_call** – every AI call, for replay, cost and timing.
- request_hash char(64) PK (hash of model id, prompt version, prompt and parameters); purpose text (classify, extract, resolve, rerank, embed, search, rewrite, ask, faq); model_id; request_json; response_json; input_tokens; output_tokens; latency_ms; document_id (extraction calls); run_id (matching calls); created_at.

### 9.3 Feature stores

- **alternative_features**: product_id PK; version_id (the version these came from); as_of_quarter; features jsonb; feature_schema_version; refreshed_at. The single set of alternative features matching reads, whichever document or job they came from.
- **investor_features**: investor_id PK; version_id; hard_rules jsonb; features jsonb; feature_schema_version; refreshed_at.

### 9.4 Matching

**matching_settings** – settings_id; name; weights_json (gap fit, return and risk, strategy similarity, concentration penalty; cut-offs; enabled hard rules); is_current; created_by; created_at. Each save is a new row.

**match_run** – run_id; trigger (bulk, document, review, mandate_edit, schedule, manual); scope jsonb (investors and/or products); prior_run_id; is_current; settings_id; weights_json (copy used); model_ids jsonb; status; started_at; finished_at.

**match_result** – one investor-product pair, scored and explained. Key (run_id, investor_id, product_id).
- product_version_id; mandate_version_id; gap_fit, return_risk_fit, strategy_similarity, concentration_penalty, stage2_score (numeric 0 to 1); rerank_position; rank_for_investor; rank_for_product; explanation text; cited_field_ids uuid[]; open_questions jsonb; decision_support_label text.

**exclusion** – a pair removed by a hard rule. Key (run_id, investor_id, product_id, rule). investor_field_id and product_field_id (FK → extracted_field); investor_value; product_value; message.

**match_change** – how a pair moved since the previous run. Key (run_id, investor_id, product_id). old_rank; new_rank; score_delta; change_type (new, removed, moved, unchanged); cause_version_id.

**hypothetical_strategy** – strategy_id; name; strategy_json (asset mix, risk level, return target, description); run_id (latest try); created_by; created_at.

**advisor_preference** – advisor, investment or asset class, rule (avoid or prefer), reason, added_by.

### 9.5 Evals and ground truth (isolated store)

Ground truth lives in a separate schema that the pipeline and API cannot read; only the generator and evaluator can.

- **truth.document_value**: document_id + field_path (PK); true_value jsonb (a value or a range for vague prose); unit; is_key_field; mess_applied (what mess was applied).
- **truth.planted_pair**: dataset_id + investor_id + product_id (PK); kind (should_match, must_not_match); reason (for must-not-match, the hard rule it breaks).
- **truth.expected_change**: planted term changes and the match moves they should cause.
- **eval_set**: eval_set_id; name; kind (classification, extraction, matching, document stage); dataset_id; created_by; created_at.
- **evaluation_report**: eval_id; dataset_id; eval_set_id; run_id; field_accuracy_overall; field_accuracy_by_field jsonb; source_coverage; top5_hit_rate; hard_rule_violations; must_not_match_violations; per-type and per-stage accuracies; unsupported values share; created_at.
- **test_set** (Alt Data tests): name, documents, checks, passed, last run, status.

### 9.6 Accounts and access

- **firm** (firm_id, name UK, created_at); **team** (team_id, firm_id, name, created_at).
- **app_user** (user_id, email UK case-insensitive, password_hash, display_name, team_id, is_active, created_at, last_sign_in_at).
- **password_reset** (token_hash PK, user_id, expires_at, used_at) – single use.
- **role** (role_id, name UK, description); **role_permission** (role_id + permission); **user_role** (user_id + role_id).
- **user_session** (session_id, user_id, started_at, last_seen_at, ended_at, ip_address).

### 9.7 Governance and monitoring

- **audit_log** (audit_id, user_id, action, table_name, record_id, before_json, after_json, created_at) – append-only.
- **activity_event** (event_id, session_id, user_id, action, screen, created_at).
- **token_budget** (budget_id, scope e.g. system or pipeline, period day or month, token_limit, on_limit warn or block, updated_by, updated_at).
- **guardrail_event** (event_id, guardrail token_cap or investment_advice, rule, action warned / blocked / rewritten, excerpt, run_id, created_at).
- **pii_finding** (finding_id, document_id, kind e.g. name, email, account number, tax id, secret, location, status masked / cleared / open, found_at, resolved_by).
- **service_check** (service + checked_at PK, status up / degraded / down, latency_ms, detail).
- Also: build (branch, environment, status, started, by, log), alert (rule, environment, severity, started, acknowledged_by, status), incident.

### 9.8 Outreach, syndication and revenue

- **ir_referral** (referral_id, investor_id, product_id, question, best way to reach, specialist, status, created_by, created_at, outcome).
- **subscription_request** (request_id, investor_id, product_id, amount numeric(18,2), currency char(3), notes, status, created_by, created_at).
- **contact_log** (investor, date, type call / email / meeting / note, who, summary) – also the Notes panel.
- **inbox_message** (from, subject, about alternative or client, received, read, thread).
- **notification_template** (template_id, event UK, subject, body, is_active, updated_by, updated_at) and a sent-message log.
- **form** (name, kind, version, used by, updated, status) and **contract** (name, counterparty, commission terms, starts, ends, status, signed copy).
- **onboarding_document** (manager, document kind, why needed, due, uploaded, expires, status Missing / Expiring / In review / Approved / Not yet due).
- **tearsheet_template** (sections with column, fields shown, shown flag; logo, footer text, date format, page size) and **tearsheet** (product, version, client-customized flag, status, PDF key, published_at); **tearsheet_markup** (dev-only notes on tearsheet text).
- **digest_send** (week, tearsheets, recipients, opened, status) and **subscriber**.
- **revenue_entry** (date, source commission / referral fee / subscription, product, client, advisor firm, amount, status, link to the subscription or referral).
- **star** (user, record key) and **faq** (product, question, draft answer, citations, review status).

### 9.9 Relationships (summary)

- fund_manager 1–n product; product 1–n profile_version; profile_version 1–n extracted_field; profile_version n–1 document (source).
- investor 1–n mandate_version; mandate_version 1–n extracted_field; mandate_version n–n document (sources).
- extracted_field 0–1 review_item (open); review_item → resulting version.
- match_run 1–n match_result, exclusion, match_change; match_result → the exact product and mandate versions used; match_result.cited_field_ids → extracted_field.
- dataset 1–n document; dataset 1–n truth.planted_pair; document 1–n truth.document_value.
- firm 1–n team 1–n app_user; app_user n–n role.

---

## 10. Document ingestion and extraction

### 10.1 Document types

| Type | What it is | Why it is useful | Produces | Used by |
|---|---|---|---|---|
| PPM | Offering document for a private fund: strategy, terms, fees, risks | Source of truth for a fund's terms; every fund record starts here | Fund record: terms, fees, strategy, risks | Fund page, matching, peer comparison |
| GP report | Quarterly report to investors: NAV, returns, portfolio, commentary | Main ongoing performance data | Quarterly performance: NAV, IRR, TVPI, DPI | Monitoring, alerts, client reports |
| Holdings | Schedule of investments at quarter end | What the fund actually owns | Positions with cost, fair value, sector | Exposure and overlap checks |
| Filing | Regulatory filing (private offering notice, adviser registration) | Independent public check on what the manager says | Amounts raised, investor counts, disclosures | Due diligence |
| Capital account | One investor's position in a fund | What a client holds and still owes | Commitment, calls, distributions, balance | Client reporting, unfunded planning |
| External | DDQs, consultant reports, news | Outside view of the manager | Team, AUM, compliance incidents | Due diligence |
| Reference feed | Structured feed of performance series and benchmarks | Comparable numbers across funds | Benchmarks and peer quartiles | Enrichment of every fund |
| Prospectus | A registered liquid-alternative fund's summary prospectus | Fees and risks in a standard form, comparable with private terms | Objective, fees by share class, risks, managers | Fund page, matching, fee comparison |

Investor-side documents (POC core): investment policy statements, questionnaires and emails, producing the Investor Mandate.

### 10.2 Stages

Every document goes through five shared stages, then type-specific additional stages.

| Stage | What it does | Adds to the record | Model tier |
|---|---|---|---|
| 1 Classify | Reads the first pages and labels the document type (which picks its pipeline) and the fund | Type, fund, confidence, signals | Small, fast model |
| 2 Ingestion | Virus and duplicate scan, text and layout (OCR for pages with no text layer), page split and page labels (cover, letter, financials, schedules), stores pages and passages | Page text, page labels, file hash | OCR + small model |
| 3 Claims and resolution | Finds stated facts and named entities (fund, manager, share class, feeder) and matches each to existing records, tied to date and source sentence | Links to fund and manager; claims with citations | Small model |
| 4 Feature extraction | Reads pages for every feature defined for the type, keeps quote and page, checks each value, flags those below threshold | Feature values, citations, confidence | Larger model |
| 5 Enrichment | Adds outside information: reference feed, public filings, earlier reports | Enrichment values with source | Small model or none |
| Done | Publishes the record to the curated store and search | Searchable record | – |

Additional stages:

| Stage | Type | Runs after | What it does |
|---|---|---|---|
| Terms normalisation | PPM | Feature extraction | Converts fees, hurdle and term to standard units ("1.5% on committed capital" → 1.5%, basis commitments) |
| Risk factor summary | PPM | Feature extraction | Sorts the risk factors into standard categories, each with its quote |
| Prior-quarter comparison | GP report | Feature extraction | Compares each figure with last quarter; flags jumps over a threshold |
| Holdings classification | GP report | Feature extraction | Sorts the schedule of investments into consistent sectors and asset types |
| Public filing cross-check | Filing | Ingestion | Fetches the public copy and confirms the document matches |
| Client link and masking | Capital account | Claims and resolution | Attaches the statement to the client and masks account numbers before any model reads it |
| Reconcile with GP report | Capital account | Feature extraction | Checks contributions and balance against the same quarter's GP report; differences go to review |
| Source rating | External | Classify | Rates the source (manager-written, consultant, press), which sets how much weight its facts get |
| Schema mapping | Reference feed | Classify | Maps feed fields to ours in place of OCR |
| Benchmark refresh | Reference feed | Enrichment | Updates benchmarks and peer quartiles for every fund covered |
| Position matching | Holdings | Feature extraction | Matches positions across funds and to the master record so overlap can be counted |
| Fee table parsing | Prospectus | Feature extraction | Reads the fee table share class by share class |

Each step has an on-failure policy: Classify (retry, then send to review; a type confidence below 60% fails), Ingestion (retry, then fail), Claims and resolution (send to review), Feature extraction (send to review), Enrichment (skip and flag). Enrichment waits until features are reviewed.

### 10.3 Features by document type

Min confidence: 0.90 for required features, 0.80 for optional ones (editable per feature on S85 › Edit).

| Type | Feature | Format | Required |
|---|---|---|---|
| PPM | Fund name (legal name on the cover) | Text | Yes |
| PPM | Manager | Text | Yes |
| PPM | Strategy | Category | Yes |
| PPM | Target size | Money | Yes |
| PPM | Management fee (on commitments or invested capital) | Percent | Yes |
| PPM | Carried interest | Percent | Yes |
| PPM | Hurdle rate | Percent | No |
| PPM | Fund term (with extensions) | Years | Yes |
| PPM | Minimum commitment | Money | Yes |
| PPM | Key person clause | Text | No |
| GP report | NAV | Money | Yes |
| GP report | Net IRR since inception | Percent | Yes |
| GP report | Gross IRR since inception | Percent | Yes |
| GP report | TVPI | Multiple | Yes |
| GP report | DPI | Multiple | Yes |
| GP report | Called capital | Percent | Yes |
| GP report | Average loan to value | Percent | No |
| GP report | Non-accrual loans | Percent | No |
| Filing | Issuer name | Text | Yes |
| Filing | Filing type | Category | Yes |
| Filing | Filing date | Date | Yes |
| Filing | Amount sold | Money | No |
| Filing | Number of investors | Number | No |
| Capital account | Investor | Text | Yes |
| Capital account | Commitment | Money | Yes |
| Capital account | Contributions to date | Money | Yes |
| Capital account | Distributions to date | Money | Yes |
| Capital account | Ending balance | Money | Yes |
| Capital account | Unfunded commitment | Money | Yes |
| External | Source (who produced it) | Text | Yes |
| External | Assets under management | Money | No |
| External | Team size | Number | No |
| External | Compliance incidents | Text | No |
| Reference feed | Fund identifier | Text | Yes |
| Reference feed | Reporting date | Date | Yes |
| Reference feed | Performance series | Series | Yes |
| Reference feed | Benchmark | Text | No |
| Reference feed | Peer quartile | Category | No |
| Holdings | Positions | Number | Yes |
| Holdings | Total fair value | Money | Yes |
| Holdings | Total cost | Money | Yes |
| Holdings | Top 10 concentration | Percent | Yes |
| Holdings | Largest sector | Text | No |
| Holdings | Non-accrual positions | Number | No |
| Prospectus | Fund name | Text | Yes |
| Prospectus | Share classes and their trading symbols | Text | Yes |
| Prospectus | Investment objective | Text | Yes |
| Prospectus | Investment manager | Text | Yes |
| Prospectus | Management fee | Percent | Yes |
| Prospectus | Net expense ratio (per share class) | Percent | Yes |
| Prospectus | Minimum initial investment | Money | No |
| Prospectus | Portfolio managers (with start dates) | Text | No |

The POC's minimal first schema (Phase P0) is about 8 product fields (manager, strategy, asset class, geography, fund size, target return, minimum commitment, lock-up) and about 6 mandate fields.

### 10.4 Extraction rules

- Extraction MUST be schema-bound: the model must return a structured result that matches the schema for the document kind; a reply that breaks the schema is retried once with the validation error, then the step fails.
- Every field carries: value, unit, currency, page, verbatim quote, model confidence.
- A quote MUST appear on the cited page (exact match for text documents; fuzzy match at 90% or better for OCR pages). If not, confidence is capped and the field goes to review.
- Values without a source are never trusted and never used by matching.

### 10.5 Validation and normalisation

- Units: basis points to percent; thousands, millions, billions to units.
- Currencies: normalised to a base currency (USD) with a fixed rate table that ships with the generator (no live rates).
- Ranges: for example management fee between 0 and 5%; IRR within plausible bounds; percentages between 0 and 100.
- Cross-document checks: contributions and balances against the GP report; total fair value against the sum of positions; cumulative distributions may not fall between quarters.
- A review item is created for every field that is below the confidence threshold (default 0.8 for the POC), invalid, unsourced, or contradicts an earlier quarter.

### 10.6 Review queue behaviour

- Shows the field beside the highlighted source (S4, S8, S92).
- Accept: status accepted. Correct: stores the corrected value and who/when. Skip: leaves it in the queue.
- Accept or correct creates a new profile or mandate version (never edits in place) and triggers a scoped rematch.
- A hard-rule field still under review counts as a failure in matching (fail closed).

### 10.7 Versioning and quarterly refresh

- Each quarterly update creates a new profile version linked to its quarter, with a field-level diff from the previous version.
- The product view has a quarter selector and a "what changed" list with the source of each new value.
- Contradictions across quarters (beyond tolerance) are flagged for review. (Policy to confirm: flag for review, latest wins, or both.)
- Mandates change less often; every edit is a new version.
- The quarterly refresh re-processes pending updates and re-runs matching. It fetches no outside data in the POC.

### 10.8 Triggering

- A new file in the watched folder (local) or raw bucket (cloud) starts processing automatically; no manual step.
- Duplicates (same content hash) are skipped.
- Bulk loads: documents from a generated dataset defer matching until the dataset's ingested count reaches the manifest's expected count; the last document starts one full match. If one fails, the UI shows it and offers "Match now".

---

## 11. Matching engine

### 11.1 Stage 1: hard filters (deterministic, never the model)

For each investor-product pair in scope, apply:

| Rule | Fails when |
|---|---|
| Minimum ticket | The product's minimum commitment exceeds the investor's maximum ticket, or the investor's minimum ticket is below what the product accepts |
| Liquidity and lock-up | The product's lock-up or redemption terms exceed the investor's liquidity limits |
| Term | The product's term (with extensions) exceeds the investor's maximum |
| Exclusions | The product's sector, strategy or ESG profile is on the investor's exclusion list, or on the advisor's "avoid" list |
| Geography | The product's geography focus is outside the investor's allowed regions |
| Eligibility | The investor's type (accredited, qualified purchaser) does not meet the product's requirement |
| Jurisdiction | The product cannot be offered in the investor's jurisdiction |
| Concentration (optional hard) | Adding the manager would breach the investor's manager concentration limit |

- A hard-rule field that is missing, unsourced or under review counts as a failure (fail closed).
- Each failure writes a "why not" row naming the rule, both values and both source fields.
- Hard rules are modelled filters, not legal determinations.

### 11.2 Stage 2: scoring

Only pairs that passed Stage 1 are scored. Components (each 0 to 1):

- **Allocation-gap fit**: how well the product's asset class fills the investor's gap (target minus current allocation) at a ticket the investor can make.
- **Return and risk fit**: the product's target return and risk profile against the investor's return target and risk tolerance.
- **Strategy similarity**: cosine similarity between embeddings of the product's strategy text and the investor's preference text.
- **Concentration penalty**: existing exposure to the same manager.
- Soft preferences (sectors, regions, advisor "prefer") adjust the score.

Total = weighted sum with fixed weights from the current matching settings (S37). The breakdown is stored and must recompute exactly. Displayed as 0 to 100 and as bands (Strong, Good, Fair, Weak).

### 11.3 Stage 3: AI re-rank and explanation

- For each investor, the top 10 Stage 2 candidates with their field ids and values are sent to the model.
- The model returns: a new order, a short explanation per candidate, cited field ids, and open questions for the advisor.
- Mechanical checks:
  - The output must be a reordering of the input candidates; anything else is rejected.
  - Citations to field ids that were not sent are removed; any claim left with no citation causes a retry.
  - Wording passes the investment-advice guardrail (S42): no recommendations to buy; required disclaimer present.
- If explanations still fail, a templated explanation is used and counted (or the run fails and the previous run stays current, per setting).
- Explanations are generated per investor; the product-side ranking reuses them for the same pair. Investors outside a pair's top 10 show the score breakdown without a model explanation.

### 11.4 Outputs

- Ranked products per investor (S38, S12) and ranked investors per product (S11 "Matched clients", S25).
- A publish step re-asserts that no published pair has a Stage 1 failure and aborts if one does. Publishing is atomic: a run is fully current or not current.
- Every published match is stored with its explanation, citations, open questions, score parts, settings and the exact versions it used (S23 Match audit).

### 11.5 Rematching and change reports

- Triggers: a new profile version (quarterly update), an accepted review correction, a mandate edit or preference change (rematch that investor only), the quarterly schedule (full scope), or "Match now".
- Each run is compared with the previous current run: rank change, score change, new, removed, unchanged, with the cause version (S17). A threshold for what counts as "moved" is a setting; default to rank and status changes.
- Zero hard-rule violations must still hold after every rematch.

### 11.6 Decision support labelling

Every screen and printout showing matches carries "Decision support for advisor review, not investment advice" (shown in the UI as "For an advisor to decide. This is not investment advice.").

---

## 12. AI components (requirements level)

| Component | Where | Input | Output | Guardrails |
|---|---|---|---|---|
| Document classification | Stage 1, S95, S110 | First pages | Type, fund, confidence, signals, alternatives considered | Below 60% confidence fails to review; staff can change type and re-run |
| Page labelling | Ingestion | Page text | Page labels | – |
| Claims and resolution | Stage 3, S91 | Passages | Entities and claims with citations, confidence | Below threshold to review |
| Feature extraction | Stage 4, S92 | Page text | Schema-bound fields with quote, page, confidence | Quote must exist on page; validation; review queue |
| Mandate extraction | Investor pipeline | IPS, questionnaires, emails | Hard constraints and soft preferences, sourced | Same as features |
| Embeddings | Versions | Strategy and preference text | Vectors | Skipped when the text hash is unchanged |
| Re-rank and explain | Matching stage 3, S70 | Top 10 candidates with field ids | Order, explanation, citations, open questions | Reorder-only; citations checked; advice guardrail |
| AI search | S15 | Free-text query + filters | Ranked alternatives with a one-line "why" | Hard rules still apply for a selected client |
| Hypothetical strategy | S16 | Strategy description | Fitting alternatives and why | Labelled hypothetical |
| Tearsheet customisation | S72 | Tearsheet + client + emphasis + tone | Rewritten tearsheet preview | Facts only from documents; disclosures kept; advice guardrail |
| Ask panel | S71 | Question about one fund | Answer with sources | Answers only from the fund's documents |
| FAQ drafting | S30 | Product documents | Standard Q&A per product | Compliance reviews before advisors see them |
| Compliance checks | S148 | Alternative record, tearsheet | Flags (missing disclosure, performance rules, restricted list) | Human sign-off required |

Cross-cutting requirements:

- **Record and replay**: every model call is logged with a request hash (model id, prompt version, prompt, parameters). Mock mode replays recorded responses; a missing recording is a hard error naming the hash, never a silent fallback. Prompts are versioned files, and the prompt version is part of the key.
- **Model tiers**: a small fast model for classification, page labels, resolution and enrichment; a larger model for feature extraction and re-ranking. Model ids are settings (S62, S85 › Edit).
- **Token caps** (S22): per request, per job and per day/month; at the cap either warn or block, logged as guardrail events.
- **PII** (S31): names, account numbers, tax ids, contacts and secrets are detected and masked in documents and logs; capital account numbers are masked before any model reads them.
- **Data flow**: sending synthetic documents to a hosted model is acceptable for the POC; this flow is on the production-design list.
- **The model never decides a hard rule.**

---

## 13. Evaluation, metrics and scorekeeping

### 13.1 Evaluator

- The only reader of ground truth besides the generator.
- Compares current extracted key fields with true values, with tolerance per type (numbers with tolerance and unit handling; ranges accept any value inside; text normalised).
- Reports: field accuracy overall and by field, by format and by mess level; accuracy before and after review corrections (separately); source coverage; top-5 hit rate for planted should-match pairs; violations (any published must-not-match pair or hard-rule failure).
- Document-stage evals (S98): accuracy of classification, claims and resolution, feature extraction and enrichment per document type, against hand-checked "gold" documents; share of unsupported values; worst misses; run history with change since last run.
- Continuous check: evaluation runs on a fixed seed in mock mode and fails the build if accuracy drops by more than 2 points or any violation appears.
- Held-out mess templates (written by someone other than the extractor's author) are reported separately to avoid overfitting to the generator.

### 13.2 Product and business metrics

| Metric | Key | Meaning | Source | Owner | Frequency |
|---|---|---|---|---|---|
| Number of subscriptions | yes | Subscriptions that came through a match | Subscription requests (S26, S41) | Executive | Daily |
| Share of UHNW investors holding alternatives | yes | Whether matching widens adoption | Investor profiles (S54) joined to holdings | Advisors lead | Daily |
| Documents indexed | yes | PPMs and manager documents read, checked and searchable | Documents store (S57), ETL history (S32, S33) | LLMOps | Each run |
| Participating funds | yes | Funds with at least one indexed PPM and matching on | Funds (S80) | Fund relationships lead | Weekly |
| Alternative searches per day | yes | Daily use | Activity log: AI search (S15), Alternatives list (S10) | Executive | Daily |
| Commission revenue | yes | Commission on subscriptions placed through the platform | Revenue tracking (S75), contracts (S78) | The Firm (finance) | Monthly |
| Documents classified (P1 pipeline) | no | Pipeline throughput | Pipeline run log, ETL jobs (S32) | LLMOps | Each run |
| Classification rejections | no | Labels a reviewer rejected or corrected; should fall | Review (S4) | Compliance | Daily |

---

## 14. Synthetic data generator

A tool of its own (command line plus the Test data screens S1, S6, S36), because real data will be poor or unavailable at first.

### 14.1 Settings

- Random seed; dataset size (number of products, quarters per product, number of investors); mess level (0 = clean to 3 = heavy); share of bad documents; number of should-match and must-not-match pairs.
- Output is deterministic for a given seed and settings (byte-identical; verified by hashing every output).

### 14.2 What it produces

- **Products** across private equity (buyout, growth, venture), private credit, real estate, infrastructure, hedge funds, fund-of-funds and co-investments (and secondaries).
- **A brief per product** in Markdown and PDF, some with tables or as Excel, covering: manager, strategy, sector and geography focus, vintage, fund size, target net IRR or yield, fee terms (management fee, carry, hurdle), minimum commitment, lock-up and liquidity terms, term length, ESG policy, key risks, prior-fund track record.
- **Quarterly updates** per product for at least 4 quarters: NAV, capital called, distributions, DPI/TVPI, portfolio commentary, changes to terms or team. At least 10% of products carry a planted term change that should change a match outcome.
- **Investor profiles** for pensions, endowments, foundations, family offices, insurers and fund-of-funds: AUM, target and current allocation by asset class (so gaps exist), ticket size range, liquidity needs, risk tolerance, return target, ESG exclusions, geography limits, jurisdiction, eligibility type, existing manager relationships.
- **Investor documents**: investment policy statements, questionnaires, emails.
- **A manifest** listing every document and its expected count, written with the documents.

### 14.3 Mess controls

Missing fields; inconsistent units and currencies; numbers that contradict across quarters; vague prose instead of numbers ("mid-teens net"); scanned-style PDFs (rasterised with noise, skew); two funds in one document; wrong file type; password-protected files. At mess level 0 nothing is missing or vague; at level 3 each mess type appears in at least 10% of documents, reported in a mess manifest.

### 14.4 Ground truth

- True structured values are generated first; mess is applied afterwards, so mess degrades documents but not answers.
- Recorded per document and field (with key-field flag and the mess applied); vague prose is stored as a range.
- Planted pairs: every investor has at least one should-match and at least two must-not-match pairs, each must-not-match tagged with the hard rule it breaks.
- Expected match changes for planted term changes.
- Stored in the isolated truth store; the pipeline cannot read it.
- "Download answer key" is available to engineers from the generator screens.

### 14.5 Rules

- No real names, data or look-alikes of real clients. Generated names follow neutral patterns (Manager A, Sample Credit Fund I, Client A).
- A failed run marks the dataset failed; it can be regenerated with the same seed.

---

## 15. Architecture recommendation

The original design assumed one backend codebase that runs in two places (locally and in a cloud) with adapters at the edges. Generalised:

### 15.1 Components

| Component | Responsibility |
|---|---|
| Web UI | Single-page app for all five views; calls the API over JSON; holds no business logic; labels every match as decision support |
| API | The contract the UI is built against: uploads and status, review accept/correct, product and investor views, match detail, mandate edits, generator and evaluator triggers. Mandate edits and corrections write a new version and request a rematch. Never calls the model; never reads ground truth except through evaluator reports |
| Raw document store | Uploaded and generated originals plus manifests; never edited in place; private |
| Processed store | Per-page text, page images for review, OCR output, raw extraction results, keyed by document hash |
| Event trigger | One pipeline execution per new document (ignores manifests) |
| Scheduler | Quarterly full-scope rematch; can be fired by hand |
| Pipeline orchestrator | Runs steps in order with retries and failure capture; routes between ingest-and-match and rematch-only |
| Steps | Register (hash, dedupe, kind, dataset), Parse (text per page; OCR only for pages without text), Extract (schema-bound model call), Validate (normalise, ranges, quote check, contradictions, review items), Write version (append, diff, current pointer; idempotent), Embed (skip if unchanged), Filter (stage 1), Score (stage 2), Re-rank (stage 3, per investor, limited concurrency), Publish (assert, rankings both ways, change report, make current atomically), Record failure |
| Generator | Seeded synthetic data and ground truth |
| Evaluator | Scores against ground truth; writes reports |
| Database | Relational database with a vector extension: system of record for documents, versions, fields, review queue, embeddings, runs, exclusions, changes, model call log, eval reports; ground truth in a separate schema with separate credentials |
| Model gateway | Language model and embedding model behind one adapter with live, record and replay modes |
| Logs | Structured logs keyed by document id and run id; the audit trail lives in the database, not the logs |

### 15.2 Adapters (same code locally and in the cloud)

DocumentStore (local folder or object storage), JobQueue/Orchestrator (local runner with a database job table, or a managed state machine), LLMClient (hosted model, or replay), Embedder (same model in both modes so results match), OCR (open-source OCR locally, managed OCR in the cloud).

### 15.3 Local demo

One command (container compose) starts: the database with the vector extension, a one-shot schema migration, the API, a pipeline worker (watches the raw folder; up to 8 documents in parallel; rescans on start and skips processed hashes; rematch requests arrive through a database job table), the UI, and bind-mounted folders for raw and processed documents and recorded model responses. No login. Mock mode via a setting.

### 15.4 Cloud showcase (thin but real)

Reference mapping used in the original design (AWS): private S3 buckets (raw, processed) with new-object events to EventBridge; Step Functions with one Lambda per step; Textract for scanned pages; Bedrock (Claude) for extraction and explanations and a Bedrock embedding model; RDS PostgreSQL with pgvector (smallest instance, single zone, encrypted, no final snapshot); a scheduled EventBridge rule for the quarterly refresh; Cognito login (admin-created users) in front of an HTTP API with a token authorizer; static UI behind a CDN from a private bucket; CloudWatch logs (14-day retention); a private network with no internet route and private service endpoints; infrastructure as code (CDK or Terraform) split into network, data, auth, pipeline, API and web stacks; a budget alarm.

Key rules: uploads go straight to storage through pre-signed URLs (API payload limits); the UI hides the two upload paths behind one API call that reports the mode; deploy for demos and tear down with one command (all buckets, the database and log groups set to delete); estimated idle cost documented.

### 15.5 Key decisions

1. One backend language and codebase with adapters (Python was the assumed choice for its PDF, spreadsheet and OCR libraries).
2. One step per function with an orchestrator, for per-step retries, visible history and step status in the UI.
3. Hard rules are code, never the model; unknown counts as fail; publish re-checks.
4. Re-rank output is checked mechanically (reorder only, citations checked, uncited claims retried).
5. Same models in both modes, plus record and replay.
6. Defer matching during bulk loads; one full match at the end.
7. Ground truth isolated by schema and credentials.
8. Explanations per investor; the product view reuses them (about 20 model calls per full run instead of about 70).
9. The API contract (OpenAPI) is agreed with the UI author before pipeline work, with a stub server returning examples.

### 15.6 Workflow (ingest and match)

Route by input (document key or rematch scope) → Register → duplicate? (finish) → Parse → Extract → Validate → Write version → Embed → Decide match scope (bulk still loading: finish; bulk complete: full scope; single document: scoped) → Filter → Score → Re-rank each affected investor (map, at most 5 at a time) → Publish → Finish. Any unrecovered step failure → Record failure (document or run marked failed with step and error; previous current data stays) → execution fails visibly.

---

## 16. Non-functional requirements, constraints and compliance

### 16.1 Hard constraints

- Synthetic data only.
- Local demo starts with one command.
- Cloud infrastructure defined as code; tear-down with one command; low cost.
- Same application code locally and in the cloud, different adapters.
- Matching is decision support for a human advisor, not investment advice; every match is explainable and logged.
- A product breaking any hard rule never appears as a match.
- Small team: the UI author builds the UI; others build pipelines and matching.

### 16.2 Performance and quality

- Full end-to-end demo (50 products × 4 quarters, 20 investors) in under 10 minutes including the walkthrough (mock mode or warm caches).
- Hard filters for 20 × 50 pairs in under a second.
- Extraction ≥ 90% key fields; 100% sourced; top-5 ≥ 80%; zero violations.
- Pipeline is event-driven: a new file triggers processing with no manual step.
- Fully offline in mock mode.

### 16.3 Reliability

- Steps are idempotent (content hash, unique version keys) and safe to retry.
- Model throttling handled by retries with backoff; limited concurrency for model-calling steps.
- A failed run leaves the previous current run in place.

### 16.4 Security and privacy

- Cloud: login required on every API route; buckets private, encrypted; database in a private network.
- Separate database credentials: pipeline and API cannot read ground truth.
- PII detection and masking in documents and logs; account numbers masked before model calls.
- No secrets in the app or the repository (checked, S31). Secrets entered in settings are never shown again.
- Hide PII switch in the UI for demos and screen sharing.
- Audit log of every create, change and delete; activity log of sessions and screens.

### 16.5 Compliance and risk

- Output could be mistaken for investment advice: label as decision support, keep a human in every decision, enforce the advice guardrail (S42).
- Hard-rule violation (ineligible investor, breached exclusion) is the worst error; the bar is zero.
- Model hallucination: explanations must cite real source fields; unsourced values are not trusted.
- Eligibility and jurisdiction are filters, not legal determinations; KYC/AML and regulatory sign-off are out of scope.
- Publishing tearsheets or alternatives requires compliance sign-off (S148): required disclosures, performance presentation rules, restricted lists, suitability flags.

### 16.6 Accessibility and usability

- Keyboard reachable menus and controls; menus close on Escape and on clicking the scrim; icon-only buttons have tooltips and accessible labels; status is conveyed by icon and text, not colour alone; heatmap cells switch to white text on dark fills.
- Layout works at laptop widths; area bars fold to two lines; wide tables scroll inside the page.

---

## 17. Roadmap and milestones

Principles: every phase ends with something a person can touch; tracer bullet first (generate → ingest → extract → match → display on a tiny clean dataset), then deepen one part per phase; local first, cloud second; ground truth drives every change; zero violations is an invariant enforced by tests; no value or claim without a source; mock mode built first and kept green; API contract before pipeline work.

| Phase | Goal | Milestones (estimate in weeks) | Ships |
|---|---|---|---|
| P0 Tracer bullet | Prove every part connects | M1 API contract and skeleton (1); M2 Minimal seeded generator: 5 clean briefs, 3 investors, one planted pair each (1); M3 Folder-triggered extraction with record and replay, ~8 product and ~6 mandate fields (1.5); M4 Minimal matching (ticket and geography filters, gap score, templated explanation) and screens (1) | Generate, drop files, watch status reach "extracted", see ranked products with "why not"; offline |
| P1 Product extraction | Trustworthy, measured extraction on messy formats | M5 Full product generator with mess (1.5); M6 Multi-format parsing and full Investment Profile (2); M7 Validation, normalisation, review queue (1.5); M8 Extraction evaluation (1) | Messy multi-format briefs, side-by-side review, per-field accuracy ≥ 90% |
| P2 Mandates and full matching | Explainable matching proven on planted pairs | M9 Investor generator and mandate extraction (2); M10 Stage 1 all hard filters (1); M11 Stage 2 with embeddings (1.5); M12 Stage 3 re-rank, cited explanations, match log (1.5) | Mandates, edits, match detail with breakdown and citations, both-way rankings, top-5 ≥ 80% |
| P3 Quarterly updates | New data visibly changes matches | M13 Quarterly generator and extraction (1); M14 Versioning and change history (1.5); M15 Rematching and change reports (1) | Quarter selector, contradictions flagged, match change report |
| P4 Cloud | Same code online with login, cheap, one-command up and down | M16 Cloud adapters (1.5); M17 Infrastructure as code with login, events, schedule, teardown, budget alarm (2) | Logged-in cloud demo, scheduled refresh, full teardown |
| P5 Hardening and lessons | Meet every criterion at full scale | M18 Full-scale run and demo script (1); M19 Production design lessons (0.5) | Rehearsed sub-10-minute demo; written lessons list |

UI delivery (this specification) runs in parallel against the API stubs, in this order: Phase I screens (section 5.8) first, then the rest of the Advisor view, then Staff governance, then Phase II screens.

The production-lessons write-up must cover at least: sending real data to hosted models; real versus synthetic data quality; extraction tolerances and review effort; eligibility and jurisdiction as legal decisions; an audit log fit for regulators; tenancy and entitlements; cost at scale; evaluation without ground truth. Each item states what was observed, the evidence and the recommended direction.

First two weeks: agree backend language and model provider; draft and sign off the API contract with stub examples; create the repository, compose file and first migration; define the adapter interfaces; write minimal profile and mandate schemas (shared with ground truth); build the seeded generator with the determinism test; build the watcher and extraction with record/replay and the quote-in-source test; build minimal matching with the no-violation test; wire stubs to real data; write the key-field list and correctness rules; send open questions to the spec author.

---

## 18. Visual design guidance

### 18.1 The chosen look: "retail brokerage"

The design explored several looks (private bank, modern fintech, ops console, retail brokerage, dark dashboard, amber terminal). The chosen look for the client-facing views is a **clean retail-brokerage style**. Describe it in roles, not brand colours; pick the client's own palette for the roles:

| Role | Guidance |
|---|---|
| Header band | Solid, saturated primary colour (the client's house colour) across the full width, with white text and controls; the search box is a white rounded field; Chat and avatar are white circles |
| Secondary bars (area bar, menus) | White, with a thin neutral rule beneath; the active area is underlined in the ink colour |
| Page background | Warm off-white |
| Surfaces (cards, sheets) | White, no shadow, thin warm-grey borders, small radius (about 6 px) |
| Ink | Near-black for text; mid grey for muted text |
| Accent | The header's primary colour, used for primary buttons, the active menu marker (a 3 px bar on the left of the active item) and selected states |
| Links | A deep blue, underlined with a small offset |
| Status | Green ok, amber warning, red error, blue in progress, dashed grey idle; always paired with an icon |
| Environment bar | Distinct colours for Dev, Test and Prod; Prod unlocked is unmistakably red |

Typography roles:

- One humanist sans-serif family for everything (UI, headings, numbers), Latin subset.
- Wordmark: a heavy, italic, slightly widened display weight at about 34 px in the header.
- Page titles: large (about 26 px) and light (weight 300), with a thin rule under the title block.
- UI text 14 px in the header; tables 12.5 px with bold dark column headers.
- Numbers right-aligned in tables.

Components:

- Buttons are pills (fully rounded). Primary is filled with the accent and bold; secondary is outlined in light grey with regular weight.
- The view switcher is a pill-shaped group with white outline; the selected item is a white pill with ink text.
- Tables are flat like a fund-performance table: no card, no fill, no zebra striping; a darker rule under the header row, light rules between rows, compact padding (about 3 px vertical), a faint hover tint.
- Avatars and stars in tables are small (16 px).

Density: comfortable page padding (about 24 px) and gaps (about 16 px), with compact tables.

### 18.2 Internal views

The Data and Alt Data views may use an "ops console" variant: darker or denser, monospace or tabular numbers, more rows per screen. It is acceptable for all views to share the retail look; what matters is that the header wordmark and environment bar make the current view and environment obvious.

### 18.3 Data visualisation

- Heatmaps: one hue per heatmap from very light (low) to dark (high); striped cells for missing data with an explanatory note; legend with the range.
- Treemap: green above median, red below, grey near; muted ends so the strongest tiles are not neon.
- Asset-class tags: a consistent tint per asset class across every screen.
- Charts: axes with labels; units from the label; no decoration.

### 18.4 Iconography

Thin line icons (about 1.5 px stroke on a 20 px grid) for menu items, areas, KPI tiles and row actions. Menu item icons are chosen by the item's meaning (for example a flask for test data, gears for jobs, a pencil for review, a shield for guardrails, a tick for evals, two circles for matching). No emoji. No company logos; logo slots are placeholders the client fills.

### 18.5 Tearsheet

Rendered as white printed sheets on the page: brand band across the top of each page, page number at the foot, two-column layout, compact tables, a performance line chart, a style box, and full disclosures. Downloadable as PDF and printable.

---

## 19. Sample (placeholder) data set

Use these consistently in fixtures, screenshots and demos. All figures are illustrative.

Managers and alternatives:

| Alternative | Manager | Asset class | Sub-strategy | Latest quarter |
|---|---|---|---|---|
| Sample Credit Fund IV | Manager A | Private credit | Direct lending | Q3 2026 |
| Sample Credit Fund III | Manager A | Private credit | Direct lending | Q2 2026 |
| Sample Opportunistic Credit Fund I | Manager A | Private credit | Special situations | Q3 2026 |
| Sample Infrastructure Fund II | Manager B | Infrastructure | Core-plus | Q3 2026 |
| Sample Real Estate Value Fund I | Manager C | Real estate | Value-add | Q2 2026 |
| Sample Secondaries Fund VI | Manager D | Secondaries | LP-led | Q3 2026 |
| Sample Venture Fund V | Manager D | Venture capital | Early stage | Q3 2026 |
| Sample Growth Fund III | Manager E | Private equity | Growth | Q3 2026 |
| Sample Growth Equity Fund III | Manager F | Private equity | Growth | Q3 2026 |
| Sample Secondaries Fund II | Manager G | Secondaries | LP-led | Q3 2026 |

Plus a sample list of public alternative funds (liquid alternative mutual funds) in categories Equity Market Neutral, Event Driven, Macro Trading, Multi-Asset Overlay, Multistrategy, Relative Value Arbitrage and Systematic Trend, with net assets, YTD, 1- and 5-year returns and expense ratios, used for the Fund Map and the auto-added rows of S10. Generate this list synthetically for the rebuild.

Clients:

| Client | Type | Jurisdiction | Allocation gap | Best match |
|---|---|---|---|---|
| Client A (family office) | Family office | United States | Private credit, 10% | Sample Credit Fund IV |
| Client B (pension plan) | Pension fund | Canada | Infrastructure, 8% | Sample Infrastructure Fund II |
| Client C (foundation) | Endowment / foundation | United Kingdom | Real estate, 6% | Sample Real Estate Value Fund I |

Illustrative portfolios: Client A — global equities 42%, investment-grade bonds 25%, real estate fund 12%, venture fund 8%, cash 13%. Client B — global equities 38%, government bonds 30%, core real estate 14%, private credit sleeve 10%, infrastructure 8%. Client C — equity index funds 48%, bond funds 22%, hedge fund of funds 15%, private equity 9%, cash 6%.

Illustrative notes: Client A, call by Advisor 1: "Wants more income; open to private credit if lock-up is under 5 years." Client B, meeting by Advisor 1: "Board approved raising infrastructure to 16%. Prefers core-plus over value-add." Client C, call by Advisor 1: "Asked about ESG screens on real estate funds."

People: Advisor 1, Advisor 2 (advisors at Advisory Firm A and Advisory Firm B), Fund Manager 1 (at Manager A), Analyst 1, Compliance Officer 1 and 2, Engineer 1 to 4 (pipeline owners).

Illustrative GP report quotes for the document viewer (Sample Credit Fund IV, Q3 2026): "Quarterly Report to Limited Partners — Third Quarter 2026"; "Net IRR since inception was 11.2%, with TVPI of 1.31x and DPI of 0.42x."; "Gross IRR since inception was 14.8%."; "The Fund's net asset value at September 30, 2026 was 1.84 billion."; "Capital called to date represents 78% of total commitments."; "The portfolio's weighted average loan-to-value was approximately 52%."; "Loans on non-accrual status represented 1.9% of the portfolio at fair value."; "Portfolio review: 38 senior secured loans across 11 sectors."

---

## 20. Assumptions, open questions and out-of-scope tooling

### 20.1 Assumptions

- "Key fields" for the 90% target are the brief fields: manager, strategy, sizes, returns, fees, minimum, lock-up, term, geography, sector. The team fixes the list before measuring.
- Ground truth is generated before mess is applied.
- Each investor has one planted correct match for the top-5 metric; with several, any one in the top 5 counts.
- "Under 10 minutes" covers ingestion, extraction, matching and the UI walkthrough, using mock mode or warm caches.
- Currency normalisation uses a fixed rate table.
- Corrections in review create a new version and trigger rematching.
- Login is needed only in the cloud; roles are not enforced in the POC.
- Stage 2 weights are fixed settings, not learned.
- The quarterly refresh processes pending updates and rematches; it fetches no external data.

### 20.2 Open questions

- Backend language and framework; which hosted model and embedding model locally (and whether they must equal the cloud ones).
- Exact key-field list and how numeric values with units or ranges are judged correct.
- Planted pair counts per dataset; the review confidence threshold; whether a correction counts against extraction accuracy.
- Contradiction policy across quarters (flag, latest wins, or both).
- Shape of the match change report and the "moved" threshold.
- Live versus mock for the demo; latency and cost budget per run; cloud budget and whether the stack stays up.
- Who reviews in the demo; whether advisors must record a decision on a match or only view it.
- How soft preferences are weighted against Stage 2, and who signs off the weights.
- Whether the generator produces Excel for investors too.
- Who owns the API contract and the production-lessons write-up.

### 20.3 Out-of-scope tooling seen in the design tool

The design was explored in a planning tool that added presentation aids around the mockups. They are not part of the product and should not be built: a screen-list panel and an "explanation" panel beside each mockup; a wireframe/"full contents" toggle; a style picker between alternative looks; a "show screen numbers" toggle (keep only as an optional staff setting); presentation callouts (numbered notes pinned to page elements, with arrows, for walkthroughs); and a Previous/Next pager across screens.
