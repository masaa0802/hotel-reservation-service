# Scenarios (Parts 5, 6 and 8)

## Part 5 — Concurrency Scenario

A hotel has exactly 1 room remaining. Two customers try to book it at almost exactly the same time, and both requests reach the backend.

Only one booking succeeds because the Reservation Service locks the inventory rows for the stay before changing them. The second request waits for the lock, then sees 0 rooms left and is rejected.

### What happens in the application

The Reservation Service handles each request in one database transaction:

1. Check the idempotency key (see Part 6). If this request was already processed, return the existing reservation.
2. Begin a transaction.
3. Lock the inventory row for every night of the stay, in date order.
4. Check the locked rows:
   - there is one row for every night of the stay
   - every row has `available_rooms >= rooms`
   - the current total price matches `expected_total_price`

   If a check fails, roll back and return `409 ROOM_SOLD_OUT` or `409 PRICE_CHANGED`. The idempotency key is also checked again here, in case the same request was committed while this one was waiting (see Part 6).
5. Reduce `available_rooms` by `rooms` on every locked row.
6. Insert the reservation with status `CONFIRMED`.
7. Commit, put the email job on the queue, and return `201 Created`.

### What happens in the database

Example for check-in 2027-10-10, check-out 2027-10-12 (2 nights), 1 room:

```sql
BEGIN;

-- Lock one row per night. ORDER BY date makes every transaction lock rows in the same order.
SELECT date, available_rooms, price
FROM inventory
WHERE room_type_id = 5678
  AND date >= '2027-10-10'
  AND date <  '2027-10-12'
ORDER BY date
FOR UPDATE;

-- The application checks the rows, availability and price (step 4).

UPDATE inventory
SET available_rooms = available_rooms - 1
WHERE room_type_id = 5678
  AND date >= '2027-10-10'
  AND date <  '2027-10-12';

INSERT INTO reservations (id, travel_agency_id, hotel_id, room_type_id, check_in, check_out,
                          adults, rooms, total_price, currency, status,
                          status_updated_at, created_at, idempotency_key)
VALUES ('4108af0f-58f3-446c-9967-78a04284e0de', 42, 1234, 5678, '2027-10-10', '2027-10-12',
        2, 1, 24000, 'JPY', 'CONFIRMED', now(), now(), '9b2f6c1e-7d4a-4e8b-a3f0-5c6d7e8f9a0b');

COMMIT;
```

- `SELECT ... FOR UPDATE` takes a row lock on each night's row. Any other transaction that tries to lock the same rows waits until the first one commits or rolls back.
- PostgreSQL's default isolation level, READ COMMITTED, is enough. When the waiting transaction gets the lock, it reads the latest committed values of the rows.
- Rows are always locked in date order. If two transactions locked the same nights in different orders, each could hold one row and wait for the other forever (a deadlock).
- Searches are plain `SELECT`s, so they are not blocked by these locks. PostgreSQL lets readers see the last committed data while rows are locked for update.
- The `CHECK (available_rooms >= 0)` constraint (Part 7) is the last line of defence: even if the application had a bug, the database would refuse to sell a room that does not exist.

### How the second request is handled

```mermaid
sequenceDiagram
    participant A as Agency A
    participant B as Agency B
    participant S as Reservation Service
    participant DB as PostgreSQL

    A->>S: POST /v1/reservations
    B->>S: POST /v1/reservations
    S->>DB: Transaction A: SELECT ... FOR UPDATE
    DB-->>S: Rows locked for A (available_rooms = 1)
    S->>DB: Transaction B: SELECT ... FOR UPDATE
    Note over DB: B waits for A's locks
    S->>DB: Transaction A: UPDATE, INSERT, COMMIT
    DB-->>S: A committed, locks released
    S-->>A: 201 Created (CONFIRMED)
    DB-->>S: Rows locked for B (available_rooms = 0)
    S->>DB: Transaction B: ROLLBACK
    S-->>B: 409 ROOM_SOLD_OUT
```

The second request is not an error in the system: it is a normal "sold out" result, returned as `409 ROOM_SOLD_OUT` (see Part 4).

### Why pessimistic locking

- The flow is easy to follow and to explain.
- The price is checked while the rows are locked, so it cannot change between the check and the booking. This is what makes the `PRICE_CHANGED` rule (Part 4) reliable.

Alternatives considered:

- **Conditional UPDATE** (`... WHERE available_rooms >= 1`) holds locks for a shorter time, but needs a row-count check and a separate way to check the price.
- **Optimistic locking** (a version column) avoids waiting, but when many requests target the same row, such as the last room, most of them fail and retry.

Trade-off: when many agencies book the same room type at once, requests wait for each other. The transaction is kept short (no external calls inside it; the email is sent through the queue after commit), and a lock timeout can be set so that no request waits too long.

## Part 6 — Duplicate Request Scenario

The reservation was created, but the agency timed out before receiving the response and resent the same request 5 seconds later.

A second reservation is prevented with an idempotency key: the agency sends the same key on the retry, and the service returns the reservation it already created instead of creating a new one.

### Approach

1. The `Idempotency-Key` header is required on `POST /v1/reservations`. The agency generates a new unique value (for example a UUID) for each new booking attempt, and reuses the same value when it retries that attempt.
2. The key is stored in the `reservations` table, in the same transaction that creates the reservation. A UNIQUE constraint on `(travel_agency_id, idempotency_key)` guarantees one reservation per key per agency (see Part 7).
3. When a request arrives, the service looks for a reservation with the same agency and key:

| Found? | Same content? | Response |
| --- | --- | --- |
| No | — | Normal booking flow (Part 5): `201 Created` |
| Yes | Yes | `200 OK` with the existing reservation. Nothing new is created. |
| Yes | No | `409 IDEMPOTENCY_KEY_REUSED` |

"Same content" means the same hotel, room type, check-in, check-out, adults and rooms. All of these are already stored in the reservation, so no extra data is needed to compare them.

`200 OK` (instead of the original `201 Created`) tells the agency that the reservation already existed, while still returning the full reservation so the agency can continue as if the first response had arrived.

### The timeout scenario

```mermaid
sequenceDiagram
    participant Agency
    participant S as Reservation Service
    participant DB as PostgreSQL

    Agency->>S: POST /v1/reservations (Idempotency-Key: K)
    S->>DB: No reservation for K: book and store K (Part 5)
    DB-->>S: Committed
    S--xAgency: 201 Created (response lost, timeout)
    Note over Agency: Retries 5 seconds later with the same key
    Agency->>S: POST /v1/reservations (Idempotency-Key: K)
    S->>DB: Find reservation for (agency, K)
    DB-->>S: Found, same content
    S-->>Agency: 200 OK (the existing reservation)
```

### If the retry arrives while the first request is still running

The first reservation is not committed yet, so the retry does not find it in step 3 and starts its own booking. It then waits for the inventory locks held by the first request (Part 5). Once it gets the locks, it checks the key again; the first reservation is now committed and visible, so it rolls back and returns `200 OK` with that reservation. If anything got past this check, the UNIQUE constraint would reject the second insert. Either way, only one reservation is created.

### Design notes

- Storing the key in `reservations` needs no extra table, and the key and the reservation are always saved together.
- Keys do not expire: they stay with their reservation. Keys are UUIDs, so an agency does not reuse one by accident.
- Only successful bookings store a key. If the first attempt failed (for example, sold out), nothing was created, so a retry simply runs the booking again.

## Part 8 — Performance Scenario

The availability API normally responds in 250 ms but now takes 4–5 seconds, and the database query appears to be slow.

The investigation goes from the big picture to the exact cause: first understand what changed and how wide the problem is, then find the slow query and why it is slow, and finally test a fix and confirm it worked.

### Investigation steps

1. **Check recent changes.** Look for deployments, schema or index changes, configuration changes, and sudden growth in data or traffic around the time the slowdown started. A sudden slowdown often follows a change, so this is the fastest lead.
2. **Check the scope.** Using latency metrics (p50, p95, p99), find out since when it is slow and whether every search is slow or only some, for example certain cities or long stays. This narrows down which data or query is involved.
3. **Check the overall health of the database.** Look at CPU, memory, disk I/O, the number of connections, lock waits, long-running transactions and autovacuum activity. If the whole database is overloaded, every query is slow and the cause is not a single query.
4. **Find the slow query.** Use the slow query log (`log_min_duration_statement`) and `pg_stat_statements` to find which queries have become slower or take the most total time.
5. **Check the execution plan.** Run `EXPLAIN (ANALYZE, BUFFERS)` on the slow query. Check whether it still uses the expected indexes (`hotels (city_id)`, `room_types (hotel_id)`, the `inventory` primary key) or now scans whole tables, and whether the estimated row counts are far from the actual ones, which suggests outdated statistics.
6. **Form a hypothesis, test it, and confirm the result.** Reproduce the problem in a staging environment with similar data, test the fix there, then apply it to production and check that latency returns to normal.

Examples of what these steps can reveal: a dropped or unused index, outdated statistics, table bloat, much more data for some cities or dates, or an exhausted connection pool. Reservation locks (Part 5) do not block searches, so lock waits would mainly slow down bookings rather than searches.
