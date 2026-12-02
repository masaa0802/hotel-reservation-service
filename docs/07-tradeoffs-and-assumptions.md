# Part 11 — Trade-Offs and Assumptions

## What would I improve with another week?

- **Move search load off the main database.** Add a read replica for searches, or a search engine if search conditions become more complex or the data grows further. Today every search reads from the same database that handles bookings.
- **Partition the inventory table by date.** With about 182.5 million rows, partitioning by date keeps indexes smaller and lets old dates be removed by dropping a partition instead of deleting millions of rows.

## What is intentionally simple?

- **Both services share one database.** Splitting the database per service would separate their load, but booking would then need to keep two databases consistent. One database lets a reservation be created in a single transaction, and ownership stays clear: only the Reservation Service writes availability and reservations.
- **Idempotency keys are stored in the reservations table.** This needs no extra table, and the key is saved in the same transaction as the reservation. The cost is that only successful bookings are recorded: a retry after a failed attempt runs the booking again.

## What assumptions did I make?

- Database: PostgreSQL, chosen for transactions, row-level locking, and UNIQUE / CHECK constraints. The language and framework are not specified, since no implementation is required.
- Scale: 100,000 hotels, an average of 5 room types per hotel, and bookings up to 365 days ahead. This gives about 182.5 million availability rows (100,000 × 5 × 365).
- Traffic: searches are far more frequent than reservations.
- Travel agencies are authenticated at the API Gateway.
- Availability is stored per room type per date: one row holds the rooms left and the price per room for that night.
- Hotel, room type, availability and price data is loaded and kept up to date by an existing process (for example, from the hotels). This service reads and books it but does not manage it.
- Availability rows for the next 365 days are created in advance. A night without a row is treated as not available.
- Destinations are given as city IDs. The list of city IDs is provided to agencies separately.
- Dates are the hotel's local calendar dates (`YYYY-MM-DD`).
- Prices default to JPY. Other currencies are converted using exchange rates from an external source.

### Out of scope

- Payments (agencies settle with the platform separately)
- Changing a reservation after it is made
- The cancellation API (the `CANCELLED` status exists for it)
- Guest details (such as the lead guest's name)
- Group bookings of more than 5 rooms

## What is the largest technical risk?

**Load concentrating on the shared database.** Availability and prices are not cached, so every search reaches PostgreSQL, the same database that handles bookings. A surge in searches could slow down bookings as well.

How it is handled now: the search queries use the indexes from Part 7, query time and lock waits are monitored (Part 10), and rate limiting at the API Gateway stops a single agency from flooding the system. The next step, if needed, is the first improvement above: moving searches to a read replica or a search engine.
