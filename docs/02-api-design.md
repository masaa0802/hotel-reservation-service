# API Design (Parts 2–4)

## Common Conventions

- Base URL: `https://api.example.com/v1`. The version is part of the path, so a future `/v2` can run alongside `/v1`.
- Authentication: every request carries the travel agency's API key in the `X-API-Key` header. The API Gateway checks the key and passes the agency's identity to the services. Agencies never send their own agency ID in a request.
- Dates use the `YYYY-MM-DD` format and are the hotel's local calendar dates.
- Prices are totals for the whole stay. The default currency is JPY; agencies can request another currency with the `currency` parameter.
- Every error uses the same format, so clients can handle errors in one place:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Some request parameters are invalid.",
    "details": [
      { "field": "check_out", "reason": "check_out must be after check_in." }
    ]
  }
}
```

`code` is a stable, machine-readable value. `details` lists every invalid field, so the client can fix all problems at once.

## Part 2 — Hotel Availability API

### Method and endpoint

```
GET /v1/hotels/availability
```

GET is used because the request only reads data: calling it any number of times does not change anything on the server.

### Request parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `city_id` | integer | Yes | Destination city. City IDs are used instead of names to avoid spelling variations (Osaka / OSAKA / 大阪). |
| `check_in` | date | Yes | Check-in date. |
| `check_out` | date | Yes | Check-out date. |
| `adults` | integer | Yes | Total number of adults across all rooms. |
| `rooms` | integer | Yes | Number of rooms of the same room type (1–5). |
| `currency` | string | No | ISO 4217 currency code. Default: `JPY`. |
| `limit` | integer | No | Results per page. Default: 20, maximum: 100. See Part 3. |
| `cursor` | string | No | `next_cursor` from the previous page. See Part 3. |

### Validation rules

A request is rejected with `400 VALIDATION_ERROR` when:

- a required parameter is missing or has the wrong format
- `check_out` is the same as or earlier than `check_in`
- `check_in` is in the past
- a date is more than 365 days ahead (bookings open up to 365 days ahead)
- `adults` is less than 1
- `rooms` is less than 1, more than 5, or more than `adults`
- `currency` is not a supported code, `limit` is outside 1–100, or `cursor` is invalid

### Example request

Osaka (`city_id=1001`), check-in October 10, check-out October 12, 2 adults, 1 room:

```http
GET /v1/hotels/availability?city_id=1001&check_in=2027-10-10&check_out=2027-10-12&adults=2&rooms=1 HTTP/1.1
Host: api.example.com
X-API-Key: <api-key>
```

### Example successful response

`200 OK` (2 of the 20 hotels on the page are shown):

```json
{
  "search": {
    "city_id": 1001,
    "check_in": "2027-10-10",
    "check_out": "2027-10-12",
    "nights": 2,
    "adults": 2,
    "rooms": 1,
    "currency": "JPY"
  },
  "total_count": 2500,
  "next_cursor": "eyJwcmljZSI6Mjg4MDAsImhvdGVsX2lkIjoyMDg3fQ",
  "hotels": [
    {
      "hotel_id": 1234,
      "name": "Example Hotel Namba",
      "room_types": [
        {
          "room_type_id": 5678,
          "name": "Standard Twin",
          "max_occupancy": 2,
          "remaining_rooms": 3,
          "total_price": 24000
        },
        {
          "room_type_id": 5679,
          "name": "Deluxe Double",
          "max_occupancy": 2,
          "remaining_rooms": 1,
          "total_price": 36000
        }
      ]
    },
    {
      "hotel_id": 1301,
      "name": "Example Inn Umeda",
      "room_types": [
        {
          "room_type_id": 6010,
          "name": "Twin",
          "max_occupancy": 2,
          "remaining_rooms": 5,
          "total_price": 24400
        }
      ]
    }
  ]
}
```

- A room type is returned only if the requested number of rooms is available for every night of the stay, and the rooms can hold all adults.
- `total_price` covers the whole stay and all requested rooms.
- `remaining_rooms` is the lowest availability across the nights of the stay.
- Availability and prices are always read from the database, never from the cache (see Part 1), so they are current at the time of the request.

### Example validation error response

`400 Bad Request`:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Some request parameters are invalid.",
    "details": [
      { "field": "check_out", "reason": "check_out must be after check_in." },
      { "field": "rooms", "reason": "rooms must not be greater than adults." }
    ]
  }
}
```

## Part 3 — Large Search Results

Osaka has 2,500 available hotels. They are returned in pages instead of one response.

### Pagination strategy

Cursor pagination. Each response includes `next_cursor`; the client sends it back as `cursor` to get the next page.

```http
GET /v1/hotels/availability?city_id=1001&check_in=2027-10-10&check_out=2027-10-12&adults=2&rooms=1&cursor=eyJwcmljZSI6Mjg4MDAsImhvdGVsX2lkIjoyMDg3fQ HTTP/1.1
```

The cursor encodes the sort position of the last hotel on the page (its lowest total price and its hotel ID). The next page starts right after that position. Clients treat the cursor as an opaque string. On the last page, `next_cursor` is `null`.

### Page size

Default 20, maximum 100 (`limit`). The maximum keeps a single response from becoming too large.

### Sorting

Hotels are sorted by their lowest available total price, cheapest first. Hotels with the same price are ordered by `hotel_id`. This tie-breaker gives a fixed order, which cursor pagination needs: without it, hotels with equal prices could swap places between requests.

### Page information

Each response returns `next_cursor` and `total_count` (the number of hotels that match the search).

### Why this approach

- Availability changes often. With offset pagination, a hotel selling out between two page requests shifts every later result, so the client sees duplicates or misses hotels. A cursor continues from a fixed position, so this does not happen.
- A cursor query reads from a position instead of skipping rows, so deep pages stay as fast as the first page.

Trade-offs:

- Clients cannot jump straight to page 50. For an API used by agency systems, reading page by page is enough.
- If a hotel's price changes between two page requests, it can move across the cursor position and be skipped or shown twice. This is rare and accepted to keep the design simple.
- Counting `total_count` adds work to each request. If it becomes expensive, it can be returned only on the first page.

## Part 4 — Reservation API

### Method and endpoint

```
POST /v1/reservations
```

A reservation is created as its own resource. The travel agency comes from the API key, not from the request body, so one agency cannot book on behalf of another.

### Request headers

| Name | Required | Description |
| --- | --- | --- |
| `X-API-Key` | Yes | The agency's API key. |
| `Idempotency-Key` | Yes | A unique value (for example a UUID) generated by the agency for each new booking attempt. A retry of the same attempt reuses the same value, so the reservation is never created twice (see [Part 6](04-scenarios.md)). |
| `Content-Type` | Yes | `application/json` |

### Request fields

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `hotel_id` | integer | Yes | Hotel to book. |
| `room_type_id` | integer | Yes | Room type to book. Must belong to the hotel. |
| `check_in` | date | Yes | Check-in date. |
| `check_out` | date | Yes | Check-out date. |
| `adults` | integer | Yes | Number of guests (adults). |
| `rooms` | integer | Yes | Number of rooms of this room type (1–5). Larger group bookings are handled separately. |
| `expected_total_price` | integer | Yes | The total price the agency saw in the search result. |
| `currency` | string | No | Currency of `expected_total_price`. Default: `JPY`. |

The same validation rules as the availability API apply. In addition, if the current total price differs from `expected_total_price`, the reservation is rejected with `PRICE_CHANGED`, so an agency never books at a price it did not see.

### Example request

```http
POST /v1/reservations HTTP/1.1
Host: api.example.com
X-API-Key: <api-key>
Idempotency-Key: 9b2f6c1e-7d4a-4e8b-a3f0-5c6d7e8f9a0b
Content-Type: application/json
```

```json
{
  "hotel_id": 1234,
  "room_type_id": 5678,
  "check_in": "2027-10-10",
  "check_out": "2027-10-12",
  "adults": 2,
  "rooms": 1,
  "expected_total_price": 24000,
  "currency": "JPY"
}
```

### Example successful response

`201 Created`, with `Location: /v1/reservations/4108af0f-58f3-446c-9967-78a04284e0de`. The reservation is confirmed before the response is returned.

```json
{
  "reservation_id": "4108af0f-58f3-446c-9967-78a04284e0de",
  "status": "CONFIRMED",
  "travel_agency_id": 42,
  "hotel_id": 1234,
  "room_type_id": 5678,
  "check_in": "2027-10-10",
  "check_out": "2027-10-12",
  "adults": 2,
  "rooms": 1,
  "total_price": 24000,
  "currency": "JPY",
  "created_at": "2027-01-15T09:30:00Z"
}
```

If the agency retries with the same `Idempotency-Key` and the same content, the response is `200 OK` with this same reservation. The `200` instead of `201` tells the agency that the reservation already existed and nothing new was created.

### Reservation status

| Status | Meaning |
| --- | --- |
| `CONFIRMED` | The rooms are held and the reservation is complete. A successful request always returns this status. |
| `CANCELLED` | The reservation was cancelled. The cancellation API is out of scope for this assignment. |

### Failure responses

| HTTP status | Error code | When |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | A field or the `Idempotency-Key` header is missing or invalid, including an ID in the wrong format. |
| 401 | `UNAUTHORIZED` | The API key is missing or invalid (returned by the API Gateway). |
| 404 | `HOTEL_NOT_FOUND` / `ROOM_TYPE_NOT_FOUND` | The ID has a valid format but does not exist. |
| 409 | `ROOM_SOLD_OUT` | Not enough rooms are left for one or more nights. |
| 409 | `PRICE_CHANGED` | The current total price differs from `expected_total_price`. |
| 409 | `IDEMPOTENCY_KEY_REUSED` | The `Idempotency-Key` was already used for a reservation with different content. |
| 429 | `RATE_LIMITED` | The agency sent too many requests (returned by the API Gateway). |

All 409 cases mean "the request conflicts with the current state", and the error code tells them apart.

### Example failure responses

`409 Conflict` — sold out:

```json
{
  "error": {
    "code": "ROOM_SOLD_OUT",
    "message": "Not enough rooms are available for the requested dates.",
    "details": [
      { "field": "rooms", "reason": "Only 0 rooms are left on 2027-10-11." }
    ]
  }
}
```

`409 Conflict` — price changed. The current price is included, so the agency can decide whether to book again:

```json
{
  "error": {
    "code": "PRICE_CHANGED",
    "message": "The total price has changed since the search.",
    "details": [
      {
        "field": "expected_total_price",
        "reason": "The current total price is 26000 JPY.",
        "current_total_price": 26000
      }
    ]
  }
}
```

Duplicate requests (the same reservation sent twice) are covered in [Part 6](04-scenarios.md).
