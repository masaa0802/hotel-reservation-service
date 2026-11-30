# Scenarios (Parts 5, 6 and 8)

## Part 5 — Concurrency Scenario

A hotel has exactly 1 room remaining. Two customers try to book it at almost exactly the same time, and both requests reach the backend.

### What happens in the application

TODO

### What happens in the database

TODO

```sql
-- TODO
```

### How the second request is handled

TODO

### Sequence diagram

```mermaid
sequenceDiagram
    participant A as Agency A
    participant B as Agency B
    participant App as Backend Service
    participant DB as Database
    A->>App: Create reservation
    B->>App: Create reservation
    Note over App,DB: TODO
```

## Part 6 — Duplicate Request Scenario

The reservation was created, but the agency timed out before receiving the response and resent the same request 5 seconds later.

### Approach

TODO

### Sequence diagram

```mermaid
sequenceDiagram
    participant Agency
    participant App as Backend Service
    participant DB as Database
    Agency->>App: Create reservation
    Note over Agency,App: Response lost (timeout)
    Agency->>App: Same request (retry after 5s)
    Note over App,DB: TODO
```

## Part 8 — Performance Scenario

The availability API normally responds in 250 ms but now takes 4–5 seconds; the database query appears to be slow.

### Investigation steps

1. TODO
2. TODO
3. TODO
