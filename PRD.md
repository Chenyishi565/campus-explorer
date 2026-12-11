# CampusExplorer V4.0 — Product Requirements Document

| Document field | Value |
| --- | --- |
| Product | CampusExplorer — multilingual travel discovery and planning |
| Version | 4.0 / tourist and region revision |
| Course | Introduction to Systems Analysis and Design |
| Status | Client-side educational prototype; production capabilities proposed only |
| Source baseline | `index.html` (CampusExplorer_V4_Tourist.html) |

## 1. Problem definition
Tourists exploring their own or other destinations may have to consult separate sources for places, maps, budgets and trip planning. Information in different languages can also be difficult to navigate. CampusExplorer brings discovery, planning and community contributions into a single interface. This is a design hypothesis, not a claim that user interviews or market validation have been completed.

## 2. Goals and success criteria
- Help a visitor find a relevant place or destination guide by name, category, rating or price.
- Allow a traveler to create, edit and export a multi-day itinerary, with clear rejection of conflicting timed activities.
- Make estimated and actual trip expenses easy to compare in THB.
- Support English, Simplified Chinese and Thai interface text; preserve user-authored content.
- Enable local community contributions and owner-controlled business listings in the prototype.
- Demonstrate clear workflows, meaningful validation and graceful failure handling. Production goals include secure multi-user access and verified travel data.

Acceptance criteria below are proposed verification targets, not a new test report.

## 3. Actors and user needs
| Actor | Need | Scope |
| --- | --- | --- |
| Guest | Discover places, browse maps, save favorites and plan a trip without registering | V4 local workspace |
| Tourist (`tourist`) | Retain a personal workspace, rate places, write posts and comment | V4 demo account |
| Business owner (`store`) | Create and edit owned listings, participate in community | V4 demo account |
| Administrator | Verify listings, review reports and manage access | Future server-backed role only |

## 4. Scope and priorities
**Must:** discovery, guides, planner, conflict checks, budget, multilingual navigation, local account isolation and explicit data limitations. **Should:** maps with fallback, community, business listing edits, export, backup and recovery. **Could:** inspiration, expense tracking, packing checklist, journal and local activity. **Out of scope for V3:** live reservations, AI API, real-time road routing, verified business identity, shared database, cloud sync, email recovery and moderation. All priorities describe product design, not an external assessment.

## 5. Functional requirements and acceptance criteria
| ID | Priority | Requirement | Acceptance criterion / manual check | V3 design status |
| --- | --- | --- | --- | --- |
| FR-01 | Must | Search places, guides and community content; filter place listings | Search Khao Yai; relevant guide results appear; reset filters; strict price excludes listings above the selected maximum | Local implementation |
| FR-02 | Must | Browse destination guide and recommended activities | Open Khao Yai; view overview, highlights and season advice; create recommended trip | Local implementation; seven curated guides |
| FR-03 | Must | Create, rename, edit and remove trips (1–30 days) | Create a two-day trip, rename it, add a day; cancel add-stop dialog without creating an empty trip | Local implementation |
| FR-04 | Must | Add, edit, reorder, move and remove activities; undo removal | Move a stop between days and undo a removal; check selected trip and day | Local implementation |
| FR-05 | Must | Validate timed activities | Add 09:00 / 60 min and attempt 09:30 / 30 min on same day: reject; 10:30 / 30 min: allow; reject end after midnight | Local implementation; untimed stops allowed |
| FR-06 | Must | Calculate planned trip budget and per-person costs | Food 800 + transport 500 + stay 1200 + activities 300 + reserve 200 = THB 3000; 2 travelers = THB 1500 each | Local implementation |
| FR-07 | Should | Track expenses, packing and journal | Record an expense and compare to budget; tick packing item; enter journal text | Local implementation |
| FR-08 | Should | Explore map, optional browser position and external directions | Show list/map; deny location permission; use schematic fallback when online tiles unavailable; open destination-qualified external query | Local + external links; no live routing engine |
| FR-09 | Must | Maintain isolated workspaces and optional guest-data merge | Save guest favorite, sign in, confirm or decline merge; switch accounts and inspect isolation | Local implementation only |
| FR-10 | Should | Register, sign in and sign out | Register in a secure browser context, verify local sign-in; clear password field on exit; local attempt limiting | Demo only; no server authentication |
| FR-11 | Should | Community posts, comments, likes and ratings | Publish/edit/delete own post, add/remove own comment, toggle a like; traveler rates a listing | Local implementation; not shared across devices |
| FR-12 | Should | Owner listing management | Store owner creates/edits own listing; unrelated local account cannot edit through UI; changed address invalidates stale unchanged coordinates | Local implementation; no verified ownership |
| FR-13 | Should | Export itinerary and personal workspace | Export TXT, ICS and JSON; print to PDF via browser; import a valid personal backup; reject malformed file | Local implementation |
| FR-14 | Must | Handle cancellation, save errors and stale tabs | Cancel without mutation; simulate storage quota failure; preserve recovery data and prevent normal success flow; reload after stale-tab warning | Local implementation; not atomic concurrency |
| FR-15 | Must | Switch UI languages | Switch EN/ZH/TH on guide and planner; verify user post text is unchanged; inspect form drafts | Local implementation; full coverage not guaranteed |
| FR-16 | Could | Generate travel inspiration and view local activity | Select interest and travel days; show rule-based suggestions; view session activity | Local rules and session notices, not AI or push messages |
| FR-17 | Future | Secure multi-user access and account recovery | Server authenticates users, authorizes each resource, rate-limits login and supports verified recovery | Not implemented |
| FR-18 | Future | Verified data, moderation and integrations | Verify business and coordinates; review reports; integrate licensed routing/weather/booking services where required | Not implemented |

## 6. Non-functional requirements
| ID | Quality attribute | Target / verification method |
| --- | --- | --- |
| NFR-01 | Usability | Core navigation, forms and cards remain usable at mobile and desktop widths; keyboard access and focus checked manually. |
| NFR-02 | Localization | System labels are available in EN/ZH/TH; canonical place names retained for external search; user content not automatically translated. |
| NFR-03 | Reliability | Invalid input must not silently produce success; interrupted saves must show errors; backup file import validated; browser quota and stale tabs tested. |
| NFR-04 | Availability | Guides and planner work from local source; map and image failures degrade gracefully. Network is required for live map tiles and external links. |
| NFR-05 | Privacy | Do not collect unnecessary personal data; geolocation only on permission; backup excludes credentials; no real password in demo. |
| NFR-06 | Security | V3 local checks and PBKDF2 are demo safeguards only. Future production must enforce server-side authorization, TLS, secure sessions, password recovery, rate limiting and audit logs. |
| NFR-07 | Data integrity | Positive traveler count, valid coordinate pairs, valid budget values, unique favorites/likes and non-overlapping timed stops. Database constraints and transactions are future work. |
| NFR-08 | Maintainability | Separate requirements, UML, ERD and source documentation; future refactor separates UI, service and persistence layers. |
| NFR-09 | Performance | Proposed target: responsive local filter and planner interactions under ordinary dataset size; benchmark on target devices before setting numerical SLA. |
| NFR-10 | Data accuracy | Mark illustrative data and unverified coordinates; verify opening hours, prices and travel advisories before real use. |

## 7. Business rules
- BR-01: Guest and signed-in workspaces are separate; a guest merge requires confirmation.
- BR-02: A trip must have 1–30 days; each stop belongs to a selected day. Two timed intervals on the same day may not overlap; an interval ending at midnight is allowed, extending beyond it is not. Untimed stops are not collision-checked.
- BR-03: The planner uses start time and duration; it does not calculate driving or walking time. Users must allow realistic travel buffers.
- BR-04: Planned costs use five categories: food, transport, stay, activities and reserve. Total is their sum; per-person cost is total divided by traveler count. Actual expenses are separate.
- BR-05: Only the tourist demo role rates places. A rating can be changed rather than duplicated. Signed-in accounts can toggle a post like and manage their own posts/comments through the interface.
- BR-06: Business owners may create listings and edit their own listings; all identity/ownership checks in V3 are local and can be bypassed by browser manipulation.
- BR-07: A supplied map coordinate pair must be numeric and valid; sample coordinates are not verified navigation data.
- BR-08: Workspace export/import is for favorites and trips, not account recovery or whole-platform backup.
- BR-09: Production data must enforce ownership, referential integrity, unique keys and atomic transactions on the server.

## 8. Tabular use case descriptions
| Field | UC-01 — Discover a place |
| --- | --- |
| Primary actor | Guest, traveler, owner |
| Precondition | Discover page is available |
| Trigger | Search or change filters |
| Main flow | Enter keyword → filter results → select place/guide → view details → optionally save or plan |
| Alternative | No match → show empty state; change keyword or filters |
| Postcondition | Matching result displayed; favorite saved only if user chooses it and persistence succeeds |

| Field | UC-02 — Add an itinerary stop |
| --- | --- |
| Primary actor | Guest or signed-in user |
| Precondition | Planner accessible |
| Trigger | Add stop from planner or destination guide |
| Main flow | Select trip/day (or new trip) → enter activity, optional time, duration and notes → validate → persist → display planner |
| Alternative | Cancel: no new trip/stop; overlapping time or end after midnight: reject and correct |
| Exception | Storage failure: rollback and present recovery information |
| Postcondition | Valid stop belongs to the selected day after a successful save |

| Field | UC-03 — Manage trip budget |
| --- | --- |
| Primary actor | Guest or signed-in user |
| Precondition | Trip selected |
| Main flow | Enter planned expenses → calculate total and per-person cost → record actual expenses → compare amounts |
| Alternative | Edit amount or number of travelers and recalculate |
| Postcondition | Budget and expenses retained in trip workspace after successful save |

| Field | UC-04 — Contribute community content |
| --- | --- |
| Primary actor | Signed-in traveler or business owner |
| Precondition | Local demo account active |
| Main flow | Open composer → enter title/body and optional place/photo → validate → save → display post |
| Alternative | Guest prompted to sign in; invalid image/input rejected; owner can edit or delete own post |
| Postcondition | Post stored locally and displayed in community |

| Field | UC-05 — Maintain business listing |
| --- | --- |
| Primary actor | Business owner |
| Precondition | Local store account active; existing listing belongs to owner for edits |
| Main flow | Enter name, category, address, description and optional price/photo/coordinates → validate → save listing |
| Alternative | Invalid coordinate pair or required fields rejected; stale coordinates removed when address changes |
| Postcondition | Listing available in local directory |

| Field | UC-06 — Back up and restore workspace |
| --- | --- |
| Primary actor | Guest or signed-in user |
| Precondition | Browser supports local file operations |
| Main flow | Export workspace JSON → select backup → validate format and records → import into current workspace |
| Exception | Invalid or oversized file rejected; no credential recovery |
| Postcondition | Validated personal trip/favorite data imported, subject to successful local persistence |

## 9. Interface and system models
- Home / Discover: orientation, category cards, search and result filters.
- Destinations: multilingual guide detail and itinerary actions.
- Trip Planner: day-based activity editor, budget, expenses, checklist, journal and export.
- Explore Map: map/list, location permission, offline schematic and external directions.
- Community / Profile: post interactions, account workspace and business listing management.

UML: [use case](docs/uml/usecase.png), [sequence](docs/uml/sequence.png), [activity](docs/uml/activity.png), [class](docs/uml/class.png). Data model: [ERD and field mapping](ERD.md). These are conceptual design models based on V3 behavior; no SQL database is running.

## 10. Acceptance plan and release boundary
Before a classroom demo: execute FR-01–06, verify EN/ZH/TH, run mobile layout checks, exercise cancel and save failure, and prepare screenshots when offline. Before a production release: implement and test server-side authorization, database constraints/transactions, account recovery, verified listings, data privacy, moderation and external service integration. Previous isolated tests are historical evidence only; this documentation revision does not rerun them.

## 11. V4 requirements and business rules
| ID | Requirement | Acceptance criterion |
|---|---|---|
| FR-19 | Replace student role with tourist | Existing local student accounts migrate to tourist; tourist can rate places; store role unchanged. |
| FR-20 | Edit optional personal home address | Tourist saves or clears city/district; changing address does not change selected exploration area or GPS. |
| FR-21 | Select independent exploration area | Guest or account switches between seven preset areas, all areas or custom city/country; selection persists per workspace. |
| FR-22 | Region-based discovery | Home recommendations, Discover directory and map listings exclude unrelated areas; regional guide highlights and food-search ideas appear. |
| FR-23 | Optional live mapped-place lookup | Request named mapped places near preset approximate area center via public Overpass service; show results or explicit failure; never invent rating, price, hours or availability. Custom areas use external search links. |
| FR-24 | Preserve existing plans | Switching area does not delete favorites, ratings, trips or community posts; guide or mapped place can be added to itinerary. |

- BR-10: `tourist` and `store` are registered roles; anonymous guest has no user record. A tourist's optional address is local and not used to restrict browsing.
- BR-11: Exploration area is independent of personal address and actual GPS. Seven presets and a custom label are supported.
- BR-12: Only the selected preset center and category are sent to optional map lookup. Live results are transient, community-sourced, and not part of local price/rating filtering. External search links may send the search text to their provider.
- BR-13: No user can be required to hold student status. Existing student accounts migrate without changing account identity.
- BR-14: Region changes must not create or remove a trip, rating or favorite.

### UC-07 — Change exploration area
| Field | Description |
|---|---|
| Actor | Guest, tourist, business owner |
| Main flow | Select preset / all areas, or enter custom city → validate → save workspace preference → refresh relevant discovery view. |
| Alternative | Cancel: retain previous selection. No directory results: show guide or map search options. |
| Postcondition | Only exploration context changes; personal address and saved trips are unchanged. |

### UC-08 — Edit personal address
| Field | Description |
|---|---|
| Actor | Registered tourist |
| Main flow | Open My Address → enter city/district or clear field → save → show updated local profile. |
| Alternative | Cancel or persistence failure: retain committed data. |
| Postcondition | Optional local home address updated; exploration area and GPS unchanged. |

### V4 test boundary
17 isolated Chromium checks passed, including tourist role/display, personal address, Bangkok food and guide filtering, guest/account isolation, custom-country search, Chinese/Thai and mocked map lookup. Actual external services, real browser persistence and production security were not verified. Existing V3 diagrams and slides are historical baseline documents, not updated V4 models.


## V4.1 global discovery requirements (supersedes earlier map-only limitations)
- One renderer; MapLibre basemap with labelled schematic fallback, location markers and list from the same transient OSM result set. Local demo pins remain distinct.
- Preset and custom city selection, optional server-backed address geocoding, category filtering and automatic online lookup; query coordinates may be approximate. No personal home address is submitted automatically.
- Provider calls have timeout, cancellation/stale-result guards, throttling, bounded queries, TTL cache, empty/error states and retry.
- Gemini optional backend returns allowlisted place IDs only. Unknown ratings, hours, prices and availability remain unknown. Missing AI configuration falls back to non-AI suggestions.
- Preserve existing browser accounts, language, favorites, local listings and trip planner. Online entries can be added as named itinerary stops; no synthetic ratings. Static deployment supports city/coordinate lookup; full street geocoding requires provider key and Node deployment.
- Acceptance: automated fixture tests and manual live browser checklist in docs/global-map-v41.md; external availability not guaranteed.
