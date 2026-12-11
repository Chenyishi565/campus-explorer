# Global travel map V4.1

## Architecture
```mermaid
flowchart TD
 A[Destination and category] --> B[Geocoder or preset coordinates]
 B --> C[TTL cache and bounded Overpass query]
 C --> D[Parse and deduplicate OSM places]
 D --> E[Shared map and list]
 F[OpenFreeMap vector tiles] --> E
 F -->|failure| G[Labelled schematic]
 D --> H[Optional same-origin Gemini backend]
 H --> I[Allowlisted place IDs]
 I --> E
 E --> J[Details and existing trip planner]
```

## Verification matrix
| Scenario | Automated scope | Manual live check |
|---|---|---|
| Bangkok, Muak Lek, Pattaya, Tokyo, Beijing, Singapore | Coordinate and query fixtures | Select each city, confirm basemap and actual directory results |
| Custom city | Country disambiguation and coordinate parsing | Search another city with country; inspect resolved label |
| Street address | Optional Geoapify server path | Configure key and test public landmark address |
| Provider unavailable | Cache corruption/expiry and API invalid requests | Block map and directory requests; verify schematic and retry |
| Rapid city change | Query key isolation | Switch cities during request; confirm no stale markers |
| Gemini | Allowlist rejects invented IDs | Configure backend secret and inspect recommendations |
| Regression | Inline syntax and integration checks | Sign in, language switch, favorites, trip planner, store listing |

Public OSM data is not verified business information. Static hosting cannot execute server.js; use Node hosting for Gemini and street geocoding. Live requests may be blocked or rate limited; do not interpret empty results as proof that no businesses exist. Automated tests are fixtures, not evidence of live geographic coverage.
