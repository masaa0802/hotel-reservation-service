# Hotel Availability & Reservation Service

Design submission for the Mid-Level Backend Engineer technical assignment.

An API Gateway handles authentication and rate limiting in front of two services: a read-heavy Search Service and a Reservation Service. Both use one PostgreSQL database, where availability and prices are stored as one row per room type per date. A booking locks those rows and reduces them in a single transaction, so a room is never sold twice, and a required idempotency key makes sure a retried request never creates a second reservation.

Key assumptions are listed in [docs/07-tradeoffs-and-assumptions.md](docs/07-tradeoffs-and-assumptions.md#what-assumptions-did-i-make).

## Contents

| # | Deliverable | Assignment part | Document |
| --- | --- | --- | --- |
| 1 | Architecture diagram | Part 1 | [docs/01-architecture.md](docs/01-architecture.md) |
| 2 | API design | Parts 2–4 | [docs/02-api-design.md](docs/02-api-design.md) |
| 3 | Database design | Part 7 | [docs/03-database-design.md](docs/03-database-design.md) |
| 4 | Answers to the scenarios | Parts 5, 6, 8 | [docs/04-scenarios.md](docs/04-scenarios.md) |
| 5 | Testing approach | Part 9 | [docs/05-testing-strategy.md](docs/05-testing-strategy.md) |
| 6 | Production-readiness considerations | Part 10 | [docs/06-production-readiness.md](docs/06-production-readiness.md) |
| 7 | Trade-offs and assumptions | Part 11 | [docs/07-tradeoffs-and-assumptions.md](docs/07-tradeoffs-and-assumptions.md) |
| 8 | Optional implementation | — | [Optional Implementation](#optional-implementation) |

## Optional Implementation

Not implemented. The time was spent on the design and the reasoning behind it.

## AI Tool Usage

| Tool | Used for |
| --- | --- |
| Claude | Translating the assignment, discussing design options as a sounding board, drafting the English documents, and creating the diagrams. |

All content in this repository has been reviewed, and I can explain and defend every decision.
