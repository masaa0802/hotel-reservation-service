# Part 7 — Database Design

Availability is stored as one row per room type per date, holding the number of rooms left and the price for that night. Searching reads these rows, and booking reduces them in the same transaction that creates the reservation.

## ER Diagram

```mermaid
erDiagram
    CITIES ||--o{ HOTELS : "has"
    HOTELS ||--o{ ROOM_TYPES : "has"
    ROOM_TYPES ||--o{ INVENTORY : "one row per date"
    ROOM_TYPES ||--o{ RESERVATIONS : "is booked in"
    HOTELS ||--o{ RESERVATIONS : "receives"
    TRAVEL_AGENCIES ||--o{ RESERVATIONS : "makes"

    CITIES {
        bigint id PK
        text name
        char country_code
    }
    TRAVEL_AGENCIES {
        bigint id PK
        text name
    }
    HOTELS {
        bigint id PK
        bigint city_id FK
        text name
    }
    ROOM_TYPES {
        bigint id PK
        bigint hotel_id FK
        text name
        smallint max_occupancy
    }
    INVENTORY {
        bigint room_type_id PK, FK
        date date PK
        integer available_rooms
        numeric price
    }
    RESERVATIONS {
        uuid id PK
        bigint travel_agency_id FK
        bigint hotel_id FK
        bigint room_type_id FK
        date check_in
        date check_out
        smallint adults
        smallint rooms
        numeric total_price
        char currency
        text status
        timestamptz status_updated_at
        timestamptz created_at
        text idempotency_key
    }
```

## Tables

### cities

| Column | Type | Notes |
| --- | --- | --- |
| `id` | bigint | Primary key. Used as `city_id` in the availability API. |
| `name` | text | City name. |
| `country_code` | char(2) | ISO 3166-1 country code. |

### travel_agencies

| Column | Type | Notes |
| --- | --- | --- |
| `id` | bigint | Primary key. Identified from the API key at the API Gateway. |
| `name` | text | Agency name. |

### hotels

| Column | Type | Notes |
| --- | --- | --- |
| `id` | bigint | Primary key. |
| `city_id` | bigint | Foreign key to `cities`. |
| `name` | text | Hotel name. |

### room_types

| Column | Type | Notes |
| --- | --- | --- |
| `id` | bigint | Primary key. |
| `hotel_id` | bigint | Foreign key to `hotels`. |
| `name` | text | Room type name, e.g. "Standard Twin". |
| `max_occupancy` | smallint | Maximum guests per room. |

### inventory

One row per room type per date: about 182.5 million rows (100,000 hotels × 5 room types × 365 days).

| Column | Type | Notes |
| --- | --- | --- |
| `room_type_id` | bigint | Foreign key to `room_types`. Part of the primary key. |
| `date` | date | The night being sold. Part of the primary key. |
| `available_rooms` | integer | Rooms still available for this night. |
| `price` | numeric(12,2) | Price per room for this night, in JPY. |

### reservations

| Column | Type | Notes |
| --- | --- | --- |
| `id` | uuid | Primary key. Returned to agencies as `reservation_id`. |
| `travel_agency_id` | bigint | Foreign key to `travel_agencies`. Taken from the API key, never from the request body. |
| `hotel_id` | bigint | Foreign key to `hotels`. Copied from the room type so hotel-level queries need no join. |
| `room_type_id` | bigint | Foreign key to `room_types`. |
| `check_in` | date | Check-in date. |
| `check_out` | date | Check-out date. |
| `adults` | smallint | Number of guests. |
| `rooms` | smallint | Number of rooms booked. |
| `total_price` | numeric(12,2) | Total price for the stay and all rooms, in `currency`. |
| `currency` | char(3) | ISO 4217 currency code of `total_price`. |
| `status` | text | `CONFIRMED` or `CANCELLED`. |
| `status_updated_at` | timestamptz | When `status` last changed. |
| `created_at` | timestamptz | When the reservation was created. |
| `idempotency_key` | text | Value of the `Idempotency-Key` header. Used to detect duplicate requests (see Part 6). |

## Primary Keys

- `cities`, `travel_agencies`, `hotels`, `room_types`: auto-generated `bigint`. These IDs appear in search results, but they are catalog data that any authenticated agency can see, so sequential values are fine.
- `inventory`: `(room_type_id, date)`. Each room type has exactly one row per date, so this pair identifies the row and needs no extra ID column.
- `reservations`: `uuid`. A reservation belongs to one agency, so its ID should not be guessable. The main protection is still authorization: an agency can only access its own reservations.

## Important Foreign Keys

| From | To | Why |
| --- | --- | --- |
| `hotels.city_id` | `cities.id` | Every hotel belongs to a city, which the search filters on. |
| `room_types.hotel_id` | `hotels.id` | Every room type belongs to a hotel. |
| `inventory.room_type_id` | `room_types.id` | Availability exists only for real room types. |
| `reservations.room_type_id` | `room_types.id` | A reservation cannot point to a room type that does not exist. |
| `reservations.hotel_id` | `hotels.id` | Same for the copied hotel ID. |
| `reservations.travel_agency_id` | `travel_agencies.id` | Every reservation belongs to a known agency. |

## Important Indexes

| Table | Index | Why |
| --- | --- | --- |
| `hotels` | `(city_id)` | First step of a search: find the hotels in the city without scanning all 100,000 hotels. |
| `room_types` | `(hotel_id)` | Find the room types of the matching hotels (2,500 hotels in Osaka) without scanning about 500,000 room types. |
| `inventory` | `(room_type_id, date)` | The most important index. Used by both search and booking to read only the few rows for a stay out of about 182.5 million. Created by the primary key. |
| `reservations` | `(travel_agency_id, idempotency_key)` | Finds an existing reservation for a retried request (Part 6). Created by the UNIQUE constraint. |

PostgreSQL creates indexes for primary keys and UNIQUE constraints, but not for foreign key columns, so the first two are created explicitly.

No index is added for listing reservations by agency or by hotel, because no API in this assignment does that. Indexes slow down every write a little, so they are added when a query needs them.

## Important Constraints

| Table | Constraint | Why |
| --- | --- | --- |
| `inventory` | One row per `(room_type_id, date)` (primary key) | Two rows for the same night would make availability ambiguous and could lead to double booking. |
| `inventory` | `CHECK (available_rooms >= 0)` | Even if the application has a bug, the database refuses to sell more rooms than exist. This is the last line of defence against overbooking (see Part 5). |
| `inventory` | `CHECK (price >= 0)` | Rejects impossible prices. |
| `reservations` | `CHECK (check_out > check_in)` | A stay is at least one night. |
| `reservations` | `CHECK (rooms BETWEEN 1 AND 5)` | Matches the API limit; larger group bookings are handled separately. |
| `reservations` | `CHECK (adults >= 1)` | A reservation has at least one guest. |
| `reservations` | `CHECK (status IN ('CONFIRMED', 'CANCELLED'))` | Only known statuses can be stored. |
| `reservations` | `UNIQUE (travel_agency_id, idempotency_key)` | One reservation per idempotency key per agency, so a retried request can never create a second reservation (Part 6). |

These checks repeat the API's validation rules on purpose. The API rejects bad input first (400), and the database guarantees that invalid data is never stored, even if a bug or another code path writes to it.

## How the Tables Are Used

- **Search:** find hotels by `city_id`, then their room types, then the `inventory` rows for each room type from `check_in` up to the night before `check_out`. A room type is bookable only if every night has `available_rooms >= rooms`. The total price is the sum of the nightly prices × `rooms`.
- **Booking:** in one transaction, reduce `available_rooms` on every night of the stay and insert the reservation. How concurrent bookings are handled is described in [Part 5](04-scenarios.md).
