# Part 10 — Production Readiness

One signal per area is monitored, plus lock waits because of the locking design. The three marked ★ are the most important.

| Area | Signal | Why |
| --- | --- | --- |
| API performance | ★ Latency (p50, p95, p99), separately for search and booking | A slower experience for agencies is easy to miss without measuring it. p95 and p99 show the slow requests that an average hides. Search and booking behave differently, so they are tracked separately. |
| Errors | ★ Rate of 5xx responses | Server errors mean failures that affect agencies and the business directly, so they are watched closely. 4xx responses such as `409 ROOM_SOLD_OUT` are normal results, not errors in the system. |
| Database | ★ Query execution time (slow queries, from `pg_stat_statements`) | As features are added, the number of queries grows. Slow queries are checked regularly, especially after each release. This is also the starting point for the investigation in Part 8. |
| Database | Lock wait time and number of deadlocks | Bookings use row locks (Part 5). When many agencies book the same room type at once, for example during a sale, lock waits increase. This signal shows when that becomes a problem. |
| Reservations | Successful reservations per minute | A sudden drop shows that booking is broken even if no error is reported, for example because of a bug that rejects valid requests. |
| Infrastructure | CPU and memory per service | Shows when a service needs more capacity, especially the Search Service, which receives most of the traffic. |
