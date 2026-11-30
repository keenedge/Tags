# Tags

A portable, intelligent personal organization system for Web, Windows, Android and iOS, with macOS and Linux as additional targets, built around universal artifacts, smart tags and spatiotemporal views.

> Project status: requirements and architecture definition. Features described here are target capabilities, not claims of an existing implementation.

## Vision

Organize tasks, notes, appointments, reminders and other personal information without rigid item types or folder hierarchies. Capture information naturally, associate it with reusable contextual tags, and explore the same information through maps, calendars, timelines, lists and boards.

The defining feature is the combination of spatial and temporal information, including interactive and animated maps that reveal where and when activities occur.

## Product principles

- Personal-first, private by default, with selective sharing.
- Universal artifacts rather than fixed item types.
- Ad hoc smart tags, reusable during future entry.
- View-centric navigation rather than folder-centric organization.
- Natural language as a primary interface, with conventional editing always available.
- Markdown-first, file-authoritative storage; no proprietary data dependency.
- Free, portable storage options and replaceable synchronization providers.
- Offline-capable operation and cross-platform synchronization.
- Hybrid intelligence: deterministic algorithms, optional cloud AI and local models.
- Platform-independent core engine before platform-specific interfaces.

## Universal artifacts

An artifact is a single flexible entity. Its properties and tags determine its behavior. It can simultaneously serve as a note, task and appointment without conversion or duplication.

Target properties include title, Markdown body, smart tags, completion state, checklists, attachments, external links, artifact references, priority, notifications, parent/child relationships, creation and modification timestamps, and archival state. Except for system identity and necessary metadata, properties are optional. A single line of text is sufficient to create an artifact.

Arbitrary artifact-to-artifact links are a proposed extension of the confirmed link capability; a dedicated knowledge graph interface is not yet specified.

## Smart tags

A smart tag has a stable identity and may contain any combination of supported contextual properties:

| Dimension | Examples |
|---|---|
| Text | Personal, Urgent, Bruce, Project X |
| Temporal | All-day date, date/time, time range, date range, recurring schedule |
| Spatial | Coordinates, address, establishment, city, country, region, custom label |
| Composite | Monday at Costco, recurring gym session, vacation in Italy |

Tags are created during artifact entry and can be reused later. No predefined taxonomy is required. Temporal qualifiers are optional: examples include scheduled, due, available, start and reminder. Unqualified temporal associations are valid.

Location labels need not resolve to coordinates. Unresolved locations remain searchable and editable but must not be plotted at invented positions. Resolved regions may be represented by boundaries rather than pins.

### Association semantics

Independent tags represent independent associations; composite tags explicitly bind their constituent properties. An artifact with independent Monday, Friday, Costco and Walmart tags appears on both dates and at both locations, without asserting which date belongs to which location. Composite tags Monday-at-Costco and Friday-at-Walmart establish those specific relationships. Queries and visualizations must preserve this distinction and never fabricate a Cartesian product of scheduled visits.

### Lifecycle

Tags support stable IDs, version history, aliases, renaming, merging, archiving, usage history, duplicate detection, suggestions and geographic relationships. Users can apply a change globally or preserve historical associations. For example, moving home must not necessarily relocate past activities.

Proposed implementation: references identify both a tag and a version, or explicitly follow its current version. Historical occurrences retain resolved versions where necessary. Merge operations preserve references and history.

## Recurrence

A recurring artifact defines a series, not a collection of duplicated files. Virtual occurrences are generated within bounded query windows. Individual occurrences can have completion states, notes, exceptions and overrides. Editing supports this occurrence, this and future occurrences, or the entire series. Historical states are retained in portable files.

Proposed implementation: stable occurrence keys based on series identity and original recurrence position; explicit timezone handling, all-day dates and daylight-saving behavior. Series splits must preserve historical occurrence identity. Recurrence expansion must be bounded.

## Smart views

Provide built-in views and named, saved user-defined views. Saved definitions include visualization type, filters, sorting, grouping and relevant presentation settings. Artifacts remain single entities regardless of how many views display them.

| View | Target behavior |
|---|---|
| List | Searchable, sortable, filterable artifacts |
| Calendar | Day, week, month and agenda presentations |
| Timeline | Chronological points, durations and ranges |
| Map | Geographic points and regions with temporal visualization |
| Board | Grouping by tags or artifact properties |

All views support applicable Boolean AND/OR/NOT filters, date ranges, relative time windows, spatial radius and region queries, map bounds, current-location proximity, property filters and full-text search. Dynamic saved filters are evaluated against current context, not frozen at creation.

### Spatiotemporal map

Location and time are first-class visual dimensions. The map should support manual time scrubbing, animated playback, adjustable time scale and playback speed, moving time windows, temporal coloring, geographic regions, and synchronization with calendar and timeline selections. Proposed display modes include all events, current time slice and elapsed events. Optional chronological connections must represent known temporal/location associations, not inferred travel routes. Undated locations should remain distinguishable from scheduled locations; unresolved locations should be available in a companion list.

Animation is a target feature, not the only way to visualize time. Provide accessible nonanimated alternatives and clear time labels.

## Intelligent interaction

Natural language entry converts user input into validated artifact operations. For example:

| Input | Interpretation |
|---|---|
| Meeting with Bruce on Thursday | Title, Bruce and meeting labels, resolved Thursday date, scheduled qualifier; no invented time or location |
| Buy milk at Costco tomorrow | Task-like artifact, location and date |
| Finish budget by Friday | Date with due qualifier |
| Call Mom every Sunday at 7 PM | Recurring temporal tag and person label |
| Vacation in Italy June 1–15 | Composite geographic and temporal association |

Automatically save high-confidence interpretations; ask targeted questions for meaningful ambiguity. Users can inspect and correct inferred properties. Reuse existing tags and aliases, learn from corrections, and distinguish explicit information from inferred information. Do not silently invent missing facts.

The conversational interface also supports search, editing, bulk operations, saved view creation, planning, summaries, conflict detection, discovery and proactive suggestions. Examples: “What do I need to do near home?”, “Move my Thursday meeting to Friday”, and “Show weekend errands on a map.”

### Intelligence architecture

- Deterministic date resolution, recurrence expansion, spatial queries, filtering and validation wherever possible.
- Interchangeable cloud AI providers and optional local language models.
- User-supplied API keys; credentials kept outside portable content and protected using platform-appropriate mechanisms.
- Retrieve only relevant authorized context for AI requests; provide privacy controls.
- AI returns structured proposed operations, not unrestricted filesystem writes. Validate permissions, schema and invariants before execution.
- Proposed safeguards: confirmation for destructive or consequential operations, undo where practical, and treating imported content as data rather than instructions.
- Essential manual functions work without an AI provider. Offline AI availability depends on local model support.

## Notifications and contextual automation

Support explicit reminders, intelligent suggestions and configurable automatic notifications. Triggers include absolute and relative time, deadlines, recurrence, geographic proximity, entry and exit, composite time/location conditions, nearby outstanding tasks, schedule conflicts and travel feasibility where supporting data is available.

Background location is opt-in. Provide granular controls, quiet periods and duplicate suppression as proposed defaults. OS permissions, background execution limits and browser capabilities constrain delivery; do not promise identical geofencing behavior on every platform.

## Data ownership and storage

The authoritative data is a portable collection of files, provisionally called a vault. Markdown with YAML front matter is preferred for artifacts. YAML or JSON may represent tags, views, occurrence overrides and other structured metadata. Attachments remain ordinary files. Databases are disposable, rebuildable indexes and caches, never the sole source of user content.

Illustrative layout (not a finalized schema):

```text
vault/
  manifest.yaml
  artifacts/
    a-001.md
  tags/
    t-001.yaml
  views/
    weekend-errands.yaml
  occurrences/
    a-001.yaml
  attachments/
  settings/
```

Example artifact:

```markdown
---
id: a-001
title: Meeting with Bruce
schema_version: 1
tags:
  - id: t-001
    version: 1
---
Discuss project progress.
```

Example tag:

```yaml
id: t-001
version: 1
label: Thursday meeting
temporal:
  date: '2026-12-03'
  qualifier: scheduled
```

These examples are illustrative; exact serialization, version history layout and reference syntax remain design decisions.

### Portability and interoperability

The vault must be readable without Tags, editable with ordinary text editors and transferable without proprietary export tools. Publish versioned schemas and migration rules. Detect external edits, validate them and refresh indexes. Preserve unknown fields where feasible, and report malformed files without destroying content. Use stable IDs rather than filenames as identity. Support complete vault backup, restore and migration.

File interoperability is the integration boundary for the current scope. Calendar/contact synchronization, public APIs, MCP, webhooks and broader integration platforms are out of scope. Optional Git compatibility is not a requirement for Git-backed storage.

### Hybrid local/cloud operation

Maintain comprehensive local data and indexes for offline reading, creation, editing and search. Cloud services provide synchronization, backup and selective sharing through replaceable adapters. The authoritative representation remains files, including when synchronized remotely. Reconcile concurrent changes without silently losing content; preserve conflict copies when safe automatic merging is impossible. Proposed design: revision identifiers, atomic writes where supported, deletion markers and idempotent synchronization.

Provide a zero-recurring-cost storage path without vendor lock-in. A free-tier service may be used, but the user must be able to migrate to another provider or local storage. Free-tier quotas, durability and availability are not guaranteed. AI usage may incur charges through user-supplied keys. Mapping, geocoding, app distribution and hosting costs must be evaluated separately.

Web filesystem access and durable offline storage vary by browser; mobile sandbox restrictions also apply. Implement platform-specific adapters and explicit import/export fallbacks. Uncached maps, remote AI and remote synchronization may require connectivity.

## Sharing and privacy

Personal content is private by default. Users may selectively share artifacts, smart tags and saved views. Support read-only or editable access as appropriate; detailed permissions remain to be specified. Sharing a view or tag must not implicitly expose unrelated private artifacts, attachment content or private contextual metadata. Enforce access at the storage/synchronization boundary, not just in the UI. Full team workspaces, organizational hierarchies and assignment systems are outside scope.

## User experience

Smart views are the main navigation structure. Provide readily accessible natural language capture and conversation, direct artifact editing, tag browsing and management, search, filters and saved views. Adapt to desktop, tablet and mobile. Physical file directories do not dictate the user-facing organization. Preserve manual alternatives to AI and accessible alternatives to animated visualizations.

## Architecture

**Approved decision:** Tauri 2 with a standards-first, framework-free web application.

```mermaid
flowchart TD
    UI[Web / Android / iOS UI] --> Core[Platform-independent core]
    Core --> Domain[Artifacts / tags / recurrence / views]
    Core --> Ports[Adapter interfaces]
    Ports --> Files[Portable file storage]
    Ports --> Index[Rebuildable local indexes]
    Ports --> Sync[Replaceable synchronization]
    Ports --> AI[Deterministic / cloud / local intelligence]
    Ports --> Geo[Mapping and geocoding]
    Ports --> Notify[Platform notifications and location]
```

The core owns domain invariants, queries, recurrence, validation, tag lifecycle and operation execution. Platform adapters own filesystem access, secure credentials, background execution and rendering integrations. Keep provider-specific data outside the domain model wherever possible. UI and AI should invoke the same validated core operations.

### Approved technology stack

| Layer | Selection |
|---|---|
| Native shell | Tauri 2 |
| Browser application | PWA, progressive enhancement |
| Core and UI logic | Vanilla TypeScript |
| UI | HTML5, native CSS, Web Components |
| Native integration | Rust; Swift and Kotlin when needed |
| Build and packages | Vite, npm, Cargo |
| Storage | Markdown + YAML; JSON where appropriate |
| Derived indexes | SQLite / IndexedDB |
| Mapping | MapLibre GL JS |
| Visualization | SVG, Canvas, WebGL |
| Tests | Vitest, Playwright; native device tests |
| Development | Native Windows, VS Code, Codex, GitHub |

Prefer standard browser APIs, then Tauri APIs and official plugins, then custom native extensions. Use focused libraries only for justified needs. No mandatory React, Electron, Capacitor, CSS framework, monorepo or backend server. Keep the core independent of DOM and Tauri. Browser adapters use OPFS/IndexedDB and explicit import/export; native adapters use permitted filesystem access. Native background services must not depend on a running WebView. Use capability detection and graceful degradation. iOS builds require macOS/Xcode infrastructure. Validate mobile file permissions, WebGL, notifications and geofencing on real devices.

### Capture architecture

A shared capture operation accepts source URL, title, selected text, screenshot, files, user comments, capture timestamp and optional contextual hints. It produces a universal artifact through the same validated operations as manual and conversational entry. A lightweight WebExtensions clipper (vanilla TypeScript, HTML/CSS, Manifest V3 where applicable) enables user-initiated capture of other webpages with minimal permissions. Manual URL paste, clipboard and drag/drop work without the extension. Mobile share sheets and desktop capture shortcuts use native adapters. No mandatory remote capture server. Ordinary web pages cannot inspect arbitrary other sites; URL-only capture must remain valid when page content is unavailable. Treat imported content as untrusted data, sanitize rendered Markdown and obtain consent before sending captured material to remote AI. This capture-specific integration is in scope; general public APIs and unrelated integrations remain out of scope.

## Reference development scenario: Switzerland trip planning

This scenario is the approved baseline for development, demonstrations, regression fixtures and end-to-end acceptance. It is not a dedicated travel module: every behavior must generalize to other personal information. The examples are fictional research candidates, not verified listings or bookings.

### Reference artifacts and portrayal

| Artifact | Source and content | Independent tag | Composite tag | State |
|---|---|---|---|---|
| Hiking in Zermatt | URL, screenshot, notes about trails and conditions | Switzerland trip | Hiking + Zermatt, Switzerland + June (flexible window) | Candidate, unscheduled |
| Cooking class in Interlaken | URL, screenshot, notes about class | Switzerland trip | Cooking class + Interlaken, Switzerland + May 29, 14:00–20:00 | Candidate, specific proposed slot; not booked |

The year is unspecified; do not silently invent it or make the dates annually recurring. The 2–8 time range is interpreted as PM for this illustrative portrayal; confirm if ambiguous. Use the destination timezone (Europe/Zurich) once the intended date/time is confirmed. Preserve original input and provenance. A test fixture may explicitly supply a synthetic year and timezone for deterministic tests. June is a month-long availability/planning window, not an all-day event on every day. A specific proposed slot is not a confirmed booking. Place labels can resolve to city/region geometry without inventing venue coordinates.

### Reference workflow and UI

1. Browse an external website and invoke Capture to Tags; alternatively paste URL, selected text or screenshot, or drop a file.
2. Capture panel displays title, source URL, screenshot preview, personal notes and editable suggested tags. Save quickly or defer organization to an inbox view.
3. Extract and reuse activity, trip, spatial and temporal tags. Show explicit versus inferred information; allow accepting, rejecting or editing suggestions. Ask only meaningful clarifications.
4. Save one Markdown artifact with attachment references and composite associations. Preserve original source and capture date; reopen source from the note.
5. Open the Switzerland trip saved view; switch between list, map, calendar, timeline and board without duplicating artifacts.
6. Map shows Interlaken and Zermatt with selectable notes, screenshots and links. Filter by trip, activity and time. Scrub May 29 through June 30: the class appears in its proposed slot and hiking appears as a flexible June candidate, not a scheduled daily event. Provide playback and accessible nonanimated controls. Do not imply a travel route from chronological connections.
7. Calendar/timeline distinguishes specific proposed slots, flexible windows, unscheduled items and confirmed bookings. Drag hiking onto a chosen date to schedule it; preserve the original research and availability window.
8. Ask AI to summarize research, suggest an itinerary or identify conflicts; review proposed changes before applying consequential edits. Manual alternatives remain available.
9. During travel, access offline research, nearby saved places and today's plan; record receipts, photographs and observations, revise plans, complete or archive artifacts, synchronize and selectively share.

### User stories

All stories below are target requirements. IDs are stable references for issues and tests. First-person statements describe the user's desired capability, not an existing implementation.

#### CAP — Web research and capture

| ID | As a user, I want to… |
|---|---|
| CAP-01 | Capture the current webpage without interrupting browsing. |
| CAP-02 | Capture selected webpage text. |
| CAP-03 | Capture a screenshot of a page or selected region. |
| CAP-04 | Capture images, links and documents. |
| CAP-05 | Add personal comments during capture. |
| CAP-06 | Retain original URL, page title and capture date. |
| CAP-07 | Capture without organizing immediately. |
| CAP-08 | Reopen the original webpage. |
| CAP-09 | Detect previously captured pages and suggest combining related information without automatic destructive merges. |
| CAP-10 | Access captured screenshots and notes offline. |

#### TAG — Intelligent tagging

| ID | As a user, I want to… |
|---|---|
| TAG-01 | Suggest relevant tags from captured content. |
| TAG-02 | Convert geographic references into spatial tags. |
| TAG-03 | Convert dates, months and time ranges into temporal tags. |
| TAG-04 | Convert activity names into semantic tags. |
| TAG-05 | Reuse existing tags rather than creating duplicates. |
| TAG-06 | Accept, reject or modify suggestions. |
| TAG-07 | Distinguish extracted, inferred and explicitly provided information. |
| TAG-08 | Recognize geographic relationships such as Zermatt in Switzerland. |
| TAG-09 | Clarify meaningful ambiguity. |
| TAG-10 | Learn from tagging corrections. |

#### NLP — Natural language interaction

| ID | As a user, I want to… |
|---|---|
| NLP-01 | Create an artifact from ordinary language. |
| NLP-02 | Add information to captured notes conversationally. |
| NLP-03 | Assign multiple tags in one sentence. |
| NLP-04 | Change dates and locations conversationally. |
| NLP-05 | Search research in natural language. |
| NLP-06 | Clarify uncertain dates, locations and intentions. |

#### MAP — Geographic exploration

| ID | As a user, I want to… |
|---|---|
| MAP-01 | See captured places on a map. |
| MAP-02 | Select a place and inspect associated notes, screenshots and links. |
| MAP-03 | Filter by activity, date or trip. |
| MAP-04 | Discover clusters of activities. |
| MAP-05 | See geographically close places. |
| MAP-06 | Visualize chronological sequences of planned activities. |
| MAP-07 | Scrub time and see the map change. |
| MAP-08 | Select a region and find relevant artifacts. |
| MAP-09 | Keep unscheduled activities visible. |

#### CAL — Calendar and itinerary

| ID | As a user, I want to… |
|---|---|
| CAL-01 | See scheduled activities in a calendar. |
| CAL-02 | Distinguish flexible activities from fixed appointments. |
| CAL-03 | Drag an unscheduled activity onto a date. |
| CAL-04 | Change activity duration. |
| CAL-05 | Identify overlapping activities. |
| CAL-06 | Distinguish tentative activities from confirmed bookings. |
| CAL-07 | See original research alongside scheduled activities. |
| CAL-08 | Maintain multiple potential itinerary options without duplicating authoritative artifacts unnecessarily. |

#### VIEW — Saved smart views

| ID | As a user, I want to… |
|---|---|
| VIEW-01 | Create and save a filtered trip view manually. |
| VIEW-02 | Generate a saved view conversationally. |
| VIEW-03 | Modify filters, grouping and sorting. |
| VIEW-04 | Switch among list, map, calendar, timeline and board. |
| VIEW-05 | Evaluate dynamic filters against current time and location. |

#### AI — Assisted planning

| ID | As a user, I want to… |
|---|---|
| AI-01 | Summarize captured research. |
| AI-02 | Suggest an itinerary using saved activities. |
| AI-03 | Identify scheduling conflicts. |
| AI-04 | Identify geographically inefficient plans when supporting data is available. |
| AI-05 | Identify missing information. |
| AI-06 | Suggest grouping nearby activities. |
| AI-07 | Distinguish facts from assumptions. |
| AI-08 | Review proposed itinerary changes before applying them. |
| AI-09 | Answer questions using captured research. |
| AI-10 | Retain source references for AI recommendations. |

#### TRIP — During travel

| ID | As a user, I want to… |
|---|---|
| TRIP-01 | Access captured research offline. |
| TRIP-02 | See today’s planned activities. |
| TRIP-03 | Find saved places near current location. |
| TRIP-04 | Receive reminders before scheduled activities. |
| TRIP-05 | Receive location-based reminders where native capabilities permit. |
| TRIP-06 | Capture photographs and associate them with artifacts. |
| TRIP-07 | Record expenses and attach receipts. |
| TRIP-08 | Change plans without losing original research. |
| TRIP-09 | Synchronize changes across devices. |
| TRIP-10 | Share selected itinerary information with companions. |

### Reference saved views

| View | Filter |
|---|---|
| Switzerland trip | Trip tag |
| Trip research | Trip + research |
| Outdoor activities | Trip + outdoor activity |
| Zermatt | Trip + Zermatt region |
| June activities | Trip + temporal overlap with June |
| Unscheduled activities | Trip + no specific scheduled date |
| Confirmed bookings | Trip + confirmed status |
| Things to book | Trip + booking required + incomplete |
| Trip expenses | Trip + expense properties |
| Trip map | Trip + spatial information |
| Trip itinerary | Trip + scheduled temporal information |

### Activity lifecycle

Discover → Capture → Organize → Consider → Plan → Book → Experience → Complete → Archive. These are optional tags/properties and actions, not rigid artifact types or a mandatory state machine. Record booking references and receipts when available; retain photographs, observations and original research. Alternative itinerary options may be represented by tags/views and proposed associations; exact option modeling remains open.

### Natural language reference commands

| Command | Expected behavior |
|---|---|
| Save this for hiking in Zermatt in June | Capture and propose composite association; retain unresolved year |
| Add a cooking class in Interlaken on May 29 from 2 to 8 PM | Create candidate with proposed time and place; resolve or clarify year |
| Move the cooking class to May 30 | Identify artifact, update intended association without changing unrelated users of a shared tag |
| Show me all outdoor activities I saved for Switzerland | Query semantic and geographic relationships |
| Which activities haven't I scheduled yet? | Find flexible and unscheduled candidates |

### Delivery priorities

| Priority | Scope |
|---|---|
| P0 | Universal capture, URL/text/screenshot/attachments, provenance, manual and intelligent tagging, composite tags |
| P1 | Web clipper, saved trip views, map/calendar/timeline, flexible and fixed scheduling |
| P2 | AI itinerary planning, mobile share sheet, offline synchronization |
| P3 | Contextual travel notifications, selective itinerary sharing |

Priorities describe delivery order, not removal of later requirements. The core capture path must work without AI or an extension.

### Baseline acceptance tests

- B01: Capture two fixture pages with source URLs, selected text and screenshots; verify two artifacts and readable offline attachments after restart.
- B02: Extract/reuse trip and activity tags and composite spatial/temporal associations; reject or correct a suggestion; verify no fabricated year, venue or booking status.
- B03: Save the trip view; display the same IDs in list, map, calendar and timeline; verify no duplicate files.
- B04: Scrub and play May 29–June 30 with an explicitly supplied fixture year; verify class slot, flexible June window, undated items and accessible controls; no invented route or daily hiking recurrence.
- B05: Schedule hiking on a chosen date, change class duration and detect an overlap using a test event; retain research and distinguish tentative from confirmed.
- B06: Execute the reference natural-language commands using validated operations; verify manual equivalents and no unrelated shared-tag edits.
- B07: Reopen sources, inspect provenance, detect duplicate capture, and sanitize malicious captured markup; verify permission denial and URL-only fallback.
- B08: Export vault, edit Markdown externally, rebuild indexes and reimport; verify attachments, tags and views survive.
- B09: Create/edit offline, synchronize conflicting changes without silent loss, and verify selective sharing excludes private notes and attachments.
- B10: On native devices, test scheduled and location-triggered reminders with granted/denied permissions; web must explain unavailable background features rather than promise delivery.
- B11: Record trip photos, expenses and receipts, complete/archive artifacts, and retain original research.
- B12: Repeat capture and organization with a non-travel fixture (e.g. home renovation) without introducing a special travel entity or workflow.

B01–B08 form the primary web vertical-slice target (AI-specific portions may follow in M7); B09–B12 extend validation through synchronization, native automation and generalization. No tests are claimed to have passed yet.

### Generalization

The same capture and tagging operations support home renovation (products, contractors, designs), academic research (articles, quotations, deadlines), shopping (products, prices, stores), job searching (listings, interviews), event planning (venues, suppliers, costs), real estate (listings, viewings) and personal knowledge management (articles, ideas, references).


## Immediate web viability prototype

The current development target is a browser-only vertical slice through M5, with selected visualization and tagging capabilities brought forward from M6/M7. Android, iOS and native Tauri work are deferred. The prototype is in `index.html`; serve the repository with a static HTTP server (for example `python -m http.server 8000`) and open localhost:8000. GitHub Pages can also serve the root if enabled.

Evaluate the seeded Zermatt hiking and Interlaken cooking-class artifacts, capture URLs and screenshots via paste or file selection, review rule-based tag suggestions, edit dates and status, search and save views, switch between list, schematic time-aware map, grouped calendar/timeline and board, reload to verify local persistence, and export JSON. The sample dates intentionally omit a year. No booking is implied.

Prototype shortcuts: single HTML file with vanilla JavaScript, localStorage, JSON export, two fixed schematic map locations, limited rule-based parsing, no browser extension, no AI provider, no Markdown vault or synchronization. These are not production architecture decisions. M0–M5 are not formally complete; browser runtime acceptance testing and deployment remain outstanding. The full roadmap below remains the long-term target.

## Development roadmap

The travel scenario below is the primary vertical slice. The following sequencing retains the full target scope.

| Phase | Deliverables |
|---|---|
| M0. Foundation | Windows toolchain, repository, architecture and agent instructions |
| M1. Feasibility | Tauri Windows/Android/browser builds, vault I/O, WebGL, notifications, native permissions; iOS validation when infrastructure is available |
| M2. Domain | Universal artifacts, smart tags, schemas, versions and validation |
| M3. Capture and vault | URL/text/screenshot capture, provenance, attachments, portable storage, indexes |
| M4. Query and recurrence | Boolean, spatial and temporal filters; recurrence and exceptions |
| M5. Usable web UI | Capture inbox, editing, tag suggestions/reuse, search, saved list views, browser clipper |
| M6. Differentiating views | Map, calendar, timeline, board, time scrubbing and playback; complete travel baseline |
| M7. Intelligence | Natural language capture, conversational edits, itinerary proposals and conflict detection |
| M8. Sync | Offline durability, conflict handling, backup/restore and cross-device synchronization |
| M9. Native automation | Share sheets, desktop shortcuts, notifications, geofencing and composite triggers |
| M10. Sharing | Selective sharing and privacy isolation |
| M11. Distribution | Cross-platform accessibility, performance, packaging and release validation |

Prototype platform storage and synchronization constraints early, even before full platform UI delivery. The proposed MVP is a milestone, not a reduction of the long-term scope.

## Acceptance criteria and testing

- Create an artifact from plain text, then edit its inferred properties manually.
- Create independent and composite tags ad hoc; reuse prior tags without unnecessary duplication.
- Display one artifact in multiple views without duplicating authoritative files.
- Preserve explicit spatial/temporal relationships and avoid invented locations or schedules.
- Scrub and play a time window on a map, including recurring occurrences and geographic regions.
- Save a dynamic filtered view and verify it updates as time or location changes.
- Update a tag globally or preserve historical versions; merge and archive tags without dangling references.
- Complete one recurrence without completing the series; preserve overrides across series edits.
- Edit a Markdown file externally, rebuild indexes and recover the same artifact and tag relationships.
- Move a complete vault between storage providers without losing content or requiring a proprietary service.
- Create and edit offline, then synchronize concurrent edits without silent data loss.
- Disable AI and retain essential manual operations; switch AI providers without migrating the vault.
- Verify shared views and tags cannot leak private artifacts or attachments.
- Test timezone changes, daylight-saving transitions, all-day dates, malformed files, migration, denied permissions, interrupted writes and unavailable services.

## Open technical decisions

- Exact repository layout, dependency versions and native plugin selection; the core language, framework-free UI, Tauri and build tooling are approved.
- Exact file schemas, tag version storage, recurrence encoding and migration policy.
- Free storage/sync provider, conflict protocol, authentication and sharing permissions.
- Mapping, geocoding, geographic boundary sources and licensing; offline map strategy.
- AI provider adapters, local model feasibility, confidence policy and context privacy controls.
- Notification delivery guarantees by platform, geofence limits and travel feasibility data.
- Encryption strategy, backup retention, recovery and credential handling.
- MVP release boundaries, performance targets, accessibility testing and distribution costs.
- Product branding and software license.

## Getting started

Implementation has not begun as part of this specification. After the environment and feasibility prototype, the first domain engineering task is to define versioned portable schemas and build a tested core engine capable of creating, reading, updating, querying and rebuilding a vault. Do not introduce a proprietary authoritative database or hard-wire a cloud or AI provider.