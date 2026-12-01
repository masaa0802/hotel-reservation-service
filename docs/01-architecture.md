# Part 1 — Architecture

## Diagram

```mermaid
flowchart TB
    Agency["Travel Agency<br/>(API client)"]
    Gateway["API Gateway<br/>authentication, rate limiting"]
    Search["Search Service<br/>read-heavy"]
    Reservation["Reservation Service<br/>synchronous, transactional"]
    Cache[("Cache<br/>hotel and room type details")]
    DB[("PostgreSQL<br/>availability and reservation data")]
    Queue[["Queue<br/>email jobs"]]
    Worker["Worker<br/>sends emails"]
    Email["Email Provider<br/>(external)"]

    Agency -->|HTTPS| Gateway
    Gateway -->|HTTP| Search
    Gateway -->|HTTP| Reservation
    Search -->|read| Cache
    Search -->|read only| DB
    Reservation -->|read / write in one transaction| DB
    Reservation -. enqueue after commit .-> Queue
    Queue -.-> Worker
    Worker --> Email
```

Solid arrows are synchronous calls. Dashed arrows are asynchronous.

## Components

| Component | Responsibility | Why it exists | Communicates with |
| --- | --- | --- | --- |
| API Gateway | Authenticates each travel agency, applies per-agency rate limits, and routes requests to the Search or Reservation Service. | Both services need the same authentication and rate limiting, so it is handled once at the entry point. Rate limiting also protects the backend from a single agency sending too many searches. | Receives HTTPS requests from agencies. Forwards them synchronously over HTTP to the services. |
| Search Service | Handles availability search: finds hotels and room types that can be booked for the requested dates. | Search traffic is much higher than booking traffic. Running search as its own service lets it scale independently, so a spike in searches does not slow down reservations at the application layer. | Called synchronously by the API Gateway. Reads hotel and room type details from the Cache. Reads availability and prices from PostgreSQL (read only). |
| Reservation Service | Creates reservations. In one database transaction, it reduces availability and creates the reservation, then returns success or failure immediately. | It is the only component that writes availability and reservation data, which keeps consistency rules in one place. Agencies get the result immediately, which is more reliable than checking back later. | Called synchronously by the API Gateway. Reads and writes PostgreSQL in transactions. Puts an email job on the Queue after the transaction commits. |
| Cache | Stores data that rarely changes, such as hotel and room type details. | Reduces repeated database reads for the same static data on a read-heavy workload. Availability and prices are not cached because they change often; they are always read from PostgreSQL so agencies never see stale availability. | Read by the Search Service. On a cache miss, the data is loaded from PostgreSQL. |
| PostgreSQL | Stores hotels, room types, availability and prices by date, and reservations. | Transactions keep each reservation consistent, row-level locks control concurrent updates, and UNIQUE and CHECK constraints stop invalid data at the database level. | Read by the Search Service. Read and written by the Reservation Service. |
| Queue | Holds email notification jobs. | Sending email is slower and can fail. Moving it out of the request keeps the reservation response fast. | Receives jobs from the Reservation Service. Jobs are consumed by the Worker. |
| Worker | Takes jobs from the Queue and sends reservation emails. | Runs email sending in the background, outside the request path. | Reads from the Queue. Calls the external Email Provider. |

## Notes

- Both services share one PostgreSQL database so that a reservation can be created in a single transaction. To keep ownership clear, only the Reservation Service writes availability and reservation data; the Search Service is read only.
- Search queries rely on database indexes first. If search conditions become more complex or the data grows further, a read replica or a dedicated search engine can be added (see [Part 11](07-tradeoffs-and-assumptions.md)).
- Monitoring is covered in [Part 10](06-production-readiness.md) and is left out of the diagram to keep it simple.
