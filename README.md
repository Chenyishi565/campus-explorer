# CampusExplorer V4.0

**Discover places. Plan trips. Share experiences.**

CampusExplorer is a multilingual travel discovery and planning prototype designed for tourists, anonymous guests and local businesses, with selectable exploration areas. It is an individual semester-end project for **Introduction to Systems Analysis and Design** at Asia-Pacific International University.

> **Project status:** Interactive client-side prototype, not a production travel or booking service. Sample listings, ratings and coordinates are illustrative. Verify actual locations, opening hours, prices and travel conditions before visiting.

## Problem definition

Tourists may need to consult separate services to find places, compare budgets, organize activities and share experiences. CampusExplorer proposes a single interface that connects these tasks while allowing users to browse in English, Simplified Chinese or Thai.

## Objectives and scope

- Provide searchable place listings and destination guides with filters and favorites.
- Help travelers plan multi-day trips, avoid overlapping activities and estimate expenses.
- Support community contributions, reviews and local business listing management.
- Demonstrate system analysis, UML design, interface design and validation of exceptional workflows.

## Features

| Module | Implemented prototype capabilities |
| --- | --- |
| Discover | Place search, categories, rating and price filters; cross-module search of guides and community content |
| Destinations | Guides for seven Thai destinations, recommended activities and starter itineraries |
| Maps | Leaflet / OpenStreetMap, browser geolocation where permitted, straight-line distance, offline schematic and external Google Maps links |
| Trip planner | Multiple trips, up to 30 days, stop duration and time-conflict checks, cross-day movement, rename, delete and undo |
| Budget and journal | Planned budget, actual expense records, per-person totals, packing checklist and travel journal |
| Community | Posts, editing and deletion, local comments, rating and like toggling |
| Accounts | Guest and local demo accounts, separate favorite/trip workspaces and guest-data merge confirmation |
| Business | Local business listing creation and editing, including description, location and price information |
| Data tools | TXT itinerary, ICS calendar export, browser print/PDF and personal-workspace JSON backup/import |
| Accessibility and language | Responsive interface and English, Chinese and Thai UI; user-authored content remains in its original language |
| Travel inspiration | Rule-based recommendations using existing guide data, not a live AI service |

## System design

### Actors

| Actor | Main use cases |
| --- | --- |
| Guest | Browse guides and listings, search, explore maps, maintain a local guest workspace |
| Registered tourist (demo) | Manage trips and favorites, rate places, publish posts and comment |
| Business owner (demo) | Create and update owned listings and participate in the community |
| Administrator (future) | Verify businesses, moderate content and manage platform access; not implemented |

### Selected requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Users can search and filter places and browse destination guides. |
| FR-02 | Users can create and edit multi-day itineraries and their activities. |
| FR-03 | The planner rejects overlapping activities when validating stop times. |
| FR-04 | Users can calculate budgets and record actual expenses. |
| FR-05 | Local traveler accounts can contribute ratings and community content. |
| FR-06 | Business accounts can manage their own local listings. |
| FR-07 | Users can export and import personal workspace data. |
| NFR-01 | The interface should adapt to desktop and mobile viewports. |
| NFR-02 | The interface should support English, Chinese and Thai. |
| NFR-03 | Input validation and storage error handling should prevent misleading success states. |
| NFR-04 | The map should degrade gracefully when external resources are unavailable. |
| NFR-05 | Production authentication and authorization must be enforced by a server; this is a future requirement. |

### UML models

The following conceptual diagrams describe the system design, not literal JavaScript classes:

- [Use case diagram](docs/uml/usecase.png)
- [Sequence diagram](docs/uml/sequence.png)
- [Activity diagram](docs/uml/activity.png)
- [Class diagram](docs/uml/class.png)

### Example use case: Add an itinerary stop

| Field | Description |
| --- | --- |
| Primary actor | Traveler or guest |
| Preconditions | The planner is accessible; a trip is selected or created through confirmation. |
| Main flow | Select day and place, enter start time and duration, validate, save, refresh the planner. |
| Alternative flow | If activities overlap, request a corrected time; if canceled, do not create a new stop. |
| Failure flow | If local persistence fails, present an error and preserve recovery information where supported. |
| Postcondition | A valid stop is added to the selected day after successful persistence. |

## Technical architecture

```mermaid
flowchart TD
    U[Traveler / Guest / Business] --> UI[HTML + CSS responsive interface]
    UI --> JS[JavaScript application logic]
    JS --> LS[(Browser localStorage)]
    JS --> MAP[Leaflet / OpenStreetMap]
    JS --> EXT[External map and travel information links]
    JS --> FILE[TXT / ICS / JSON / Browser print]
```

The application is a single HTML file with embedded CSS, JavaScript, translations and sample data. It does not require a build pipeline or a server-side database. Map tiles, remote images and external links depend on network access. Some browser features, including Web Crypto and geolocation, depend on browser security context and permissions.

## Run locally

Download or clone the repository, then open `index.html` with Chrome or Edge. For a more predictable local origin and browser storage behavior, use Python 3:

```bash
python -m http.server 8000
```

Open <http://localhost:8000> in your browser. No npm dependencies or database setup are required. Demo data is stored on the current browser/origin; different origins may not share the same data.

### Demo workflow

1. Open **Discover** and search for Khao Yai National Park or its translated name.
2. Open **Destinations**, select Khao Yai and create a recommended trip.
3. In **Trip Planner**, add activities on a day with overlapping times to demonstrate conflict validation; correct the time before saving.
4. Enter a budget of 800 THB food, 500 transport, 1,200 accommodation, 300 activities and 200 contingency for two travelers (3,000 THB total; 1,500 THB per person).
5. Explore the map, switch languages and export the itinerary or workspace.
6. Use the built-in demo account buttons to inspect community and account features. Do not use your real password.

## Project documentation

| File | Purpose |
| --- | --- |
| `index.html` | Complete CampusExplorer V4.0 prototype (V4 tourist and region update) |
| `README.md` | Project overview, setup and design summary |
| `docs/uml/` | Four UML design diagrams |
| `docs/CampusExplorer_Final_Presentation.pptx` | English final presentation |
| `docs/CampusExplorer_Defense_Guide_EN_ZH.pdf` | Bilingual design and defense guide |
| `docs/CampusExplorer_Web_Demo_Speech_EN_ZH.pdf` | Bilingual live website demonstration script |

## Testing and limitations

Earlier development included isolated browser regression checks covering search, favorites, itinerary validation, budget inputs, language switching, local persistence failure simulation and community interactions. These were not a production acceptance test. This packaging step preserves the original HTML and does not rerun the full browser suite. Live tiles, location permissions, actual concurrent writes, cross-device data sync and deployed authentication remain unverified or unavailable.

- Local account checks and PBKDF2 password hashing are demonstration mechanisms, not secure server authentication. Legacy/demo passwords may remain in local storage until migration. Never enter a real password.
- Data and authorization checks reside in the browser; users can manipulate them. No shared backend, server-side access control, account recovery or moderation is implemented.
- Map distances are straight-line estimates. Route links open an external service; the app does not calculate live road travel times.
- No live AI API, real-time weather or exchange rates, or booking transactions are implemented.
- Offline map mode is a schematic fallback, not a downloadable navigation map.

## Future development

A production version could introduce a Laravel API, Vue frontend and PostgreSQL database, server-side authentication and authorization, verified location records, moderation, cloud backup, and integrations for weather, route planning and booking. These are planned possibilities rather than completed features.

## Attribution

CampusExplorer is an independent educational project. It is not affiliated with Lonely Planet, Google Maps or the referenced mapping services. The prototype uses Leaflet, OpenStreetMap map data and remote Unsplash imagery; respective third-party terms and attributions apply. No open-source license is asserted for the project itself.

## V4 tourist and region update
- Registered tourist (`tourist`) replaces the legacy `student` role; existing stored student records migrate on load. The legacy demo login key is retained to preserve data and displayed as Tourist Alex.
- Tourist home address is optional, editable and local to the browser. It is independent of the selected exploration area and GPS.
- Seven Thai preset areas offer local directory filtering, guide highlights, food-search ideas and explicit optional OpenStreetMap queries. Custom city/country text supports external map searches, not automatic global coverage.
- Region selection is saved per local workspace, including anonymous guests. Changing area does not change trips, ratings or favorites.
- External map results are not verified businesses, and are not covered by local price/rating filters. They can be added as itinerary text.
- [Product requirements](PRD.md) and [logical data model](ERD.md). Existing V3 UML and presentation files are historical design materials and should be revised before describing V4.


## V4.1 Global travel map
The map uses MapLibre + OpenFreeMap Liberty and displays OSM directory entries independently of locally saved business listings. Select Bangkok, Muak Lek, Pattaya, Tokyo, Beijing, Singapore or a custom city (city, country or coordinates). The static site uses Open-Meteo geocoding and public Overpass; results depend on coverage and provider availability. No rating, hours or prices are inferred. Private home addresses remain local; do not submit private addresses as exploration queries. Public providers are best effort, not production SLAs.

### Optional server deployment
Node 22+: `node server.js` (default port 8080). Configure `GEOAPIFY_API_KEY` for street/address geocoding, `GEMINI_API_KEY` for AI candidate selection, optionally `GEMINI_MODEL`, `OVERPASS_URL`, `PORT`. Use host environment secrets, never put keys in HTML or global-map-config.js. Static GitHub Pages does not run Node; AI falls back to clearly labelled directory suggestions. For production use a contracted directory provider, authentication/quota protection, and a dedicated rate-limit store. Attribution: OpenFreeMap map style and OpenStreetMap contributors; geocoding by Open-Meteo/GeoNames or Geoapify. Review provider terms before public deployment.

Tests: `node --test tests/*.test.js` and `node tests/check-html.cjs`. See docs/global-map-v41.md for architecture, limitations and live verification checklist.
