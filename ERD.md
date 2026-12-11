# CampusExplorer V4 — Logical ERD

This is a proposed relational design, not a deployed PostgreSQL database. The current HTML uses localStorage objects.

```mermaid
erDiagram
    USER ||--o| WORKSPACE : owns
    WORKSPACE ||--o{ TRIP : contains
    WORKSPACE ||--o{ FAVORITE : saves
    WORKSPACE }o--o| REGION : selects
    TRIP ||--|{ TRIP_DAY : contains
    TRIP_DAY ||--o{ STOP : schedules
    TRIP ||--o{ EXPENSE : records
    REGION ||--o{ PLACE : groups
    USER o|--o{ PLACE : owns
    PLACE ||--o{ FAVORITE : saved_as
    USER ||--o{ RATING : writes
    PLACE ||--o{ RATING : receives
    USER ||--o{ POST : publishes
    POST ||--o{ COMMENT : contains
    USER ||--o{ COMMENT : writes
    USER ||--o{ POST_LIKE : toggles
    POST ||--o{ POST_LIKE : receives
    USER {
        uuid user_id PK
        string username UK
        string role
        string password_hash
        string home_address "optional tourist address"
    }
    WORKSPACE {
        uuid workspace_id PK
        uuid user_id FK "nullable for guest"
        string region_id FK "nullable for all or custom"
        string custom_area
        uuid active_trip_id
    }
    REGION {
        string region_id PK
        string name_en
        string name_zh
        string name_th
        decimal center_lat
        decimal center_lng
    }
    PLACE {
        uuid place_id PK
        uuid owner_id FK
        string region_id FK
        string name
        string category
        string address
        decimal latitude
        decimal longitude
    }
    TRIP {
        uuid trip_id PK
        uuid workspace_id FK
        string name
        date departure_date
        int travelers
    }
    TRIP_DAY {
        uuid day_id PK
        uuid trip_id FK
        int day_number
    }
    STOP {
        uuid stop_id PK
        uuid day_id FK
        string name
        time start_time
        int duration_minutes
        string note
    }
    EXPENSE {
        uuid expense_id PK
        uuid trip_id FK
        string name
        decimal amount
    }
    FAVORITE {
        uuid workspace_id PK,FK
        uuid place_id PK,FK
    }
    RATING {
        uuid user_id PK,FK
        uuid place_id PK,FK
        int score
    }
    POST {
        uuid post_id PK
        uuid user_id FK
        string title
        string content
    }
    COMMENT {
        uuid comment_id PK
        uuid post_id FK
        uuid user_id FK
        string content
    }
    POST_LIKE {
        uuid user_id PK,FK
        uuid post_id PK,FK
    }
```

## V4 implementation mapping
| Logical field | Actual HTML local data |
|---|---|
| USER.role | `db.users[].role` (`tourist` or `store`; old `student` migrates) |
| USER.home_address | `db.users[].homeAddress4` optional, tourist only |
| WORKSPACE.region_id / custom_area | `db.travel.accounts[accountKey()].explore4.id` / `.custom` |
| REGION | `regions4` static preset records, approximate centers |
| PLACE | `db.places[]` local illustrative/user listings; region membership inferred from text in current prototype |
| TRIP, TRIP_DAY, STOP, EXPENSE | Workspace trips, nested day arrays, stops and expenses |
| FAVORITE | Workspace favorites array |
| RATING, POST, COMMENT, POST_LIKE | Place ratings, posts, nested comments and account likes |

The selected exploration area does not own or restrict user trips or favorites. Guests may have a workspace without a user. Live OpenStreetMap results are transient and not stored as verified places. User-generated itinerary stop names need not correspond to directory records. The proposed future database must enforce foreign keys, uniqueness, roles, resource ownership, and transactions on the server.


## V4.1 transient discovery data (not persisted in existing account tables)
```mermaid
erDiagram
  DESTINATION_QUERY ||--o{ DIRECTORY_PLACE : returns
  DESTINATION_QUERY ||--o| CACHE_ENTRY : cached_by
  DIRECTORY_PLACE ||--o{ AI_SELECTION : referenced_by
  DIRECTORY_PLACE ||--o{ TRIP_STOP : optionally_copied_to
  DESTINATION_QUERY { string area string category }
  DIRECTORY_PLACE { string osm_id string name float lat float lng string kind string address }
  CACHE_ENTRY { string query_key datetime expires_at }
  AI_SELECTION { string osm_id }
  TRIP_STOP { string name }
```
Directory entries are external OSM records, not new local business accounts. Browser cache is separate from the existing workspace. AI selections reference candidate IDs and never create business records. Existing account/favorites/trip schema is unchanged.
