# Part 11 — Trade-Offs and Assumptions

## What would I improve with another week?

TODO

## What is intentionally simple?

TODO

## What assumptions did I make?

- Database: PostgreSQL, chosen for transactions, row-level locking, and UNIQUE / CHECK constraints. The language and framework are not specified, since no implementation is required.
- Scale: 100,000 hotels, an average of 5 room types per hotel, and bookings up to 365 days ahead. This gives about 182.5 million availability rows (100,000 × 5 × 365).
- Traffic: searches are far more frequent than reservations.
- Travel agencies are authenticated at the API Gateway.
- Availability is stored per room type per date: one row holds the rooms left and the price per room for that night.
- Destinations are given as city IDs. The list of city IDs is provided to agencies separately.
- Dates are the hotel's local calendar dates (`YYYY-MM-DD`).
- Prices default to JPY. Other currencies are converted using exchange rates from an external source.

### Out of scope

- Guest details (such as the lead guest's name)
- The cancellation API (the `CANCELLED` status exists for it)
- Group bookings of more than 5 rooms
- TODO: e.g. payments, modifications

## What is the largest technical risk?

TODO
