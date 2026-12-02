# Part 9 — Testing Strategy

Unit tests cover the pricing and availability rules, integration tests cover what only a real database can show (transactions, locks and constraints), and API tests cover the HTTP contract that agencies depend on.

## Unit tests

Business logic tested without a database:

- **Total price calculation:** the sum of the nightly prices × the number of rooms, and conversion to the requested currency.
- **Availability decision:** a room type is bookable only if there is an inventory row for every night of the stay and every night has `available_rooms >= rooms`.
- **Remaining rooms:** `remaining_rooms` is the lowest availability across the nights of the stay.

Input validation, cursor encoding and the idempotency "same content" check are not unit-tested separately, because the API tests (validation errors, `IDEMPOTENCY_KEY_REUSED`) and the pagination integration test already cover them.

## Integration tests

Integration tests run against a real PostgreSQL database (for example, one started in a container for each test run). Row locks, transactions and constraints behave differently in a mock, so a mock cannot prove that double booking is impossible.

| Components | What is tested |
| --- | --- |
| Reservation Service + PostgreSQL | A successful booking reduces `available_rooms` on every night and creates the reservation. A failed booking (sold out, price changed) changes nothing. |
| Reservation Service + PostgreSQL | Concurrent bookings for the last room: exactly one succeeds (Part 5). |
| Reservation Service + PostgreSQL | Duplicate requests with the same idempotency key create only one reservation, including when both arrive at almost the same time (Part 6). |
| Search Service + PostgreSQL | Paging through all results with the cursor returns every matching hotel exactly once, in price order. |
| Reservation Service + Queue | An email job is queued only after the reservation is committed, and never for a failed booking. |
| PostgreSQL constraints | An update that would make `available_rooms` negative is rejected by the database. This protects the last line of defence against overbooking from being removed by a future schema change. |

## API tests

HTTP behaviour that agencies rely on:

- **Success:** search returns `200`, a new reservation returns `201`, and a retry with the same idempotency key returns `200` with the same reservation.
- **Validation errors:** invalid input or a missing `Idempotency-Key` header returns `400` in the shared error format, listing every invalid field.
- **Not found:** a valid but unknown hotel or room type ID returns `404`.
- **Conflicts:** `409` with the right error code for `ROOM_SOLD_OUT`, `PRICE_CHANGED` and `IDEMPOTENCY_KEY_REUSED`.
- **API Gateway:** a missing or invalid API key returns `401`, and too many requests return `429`.

## Example test cases

### 1. Concurrent bookings for the last room (integration)

| | |
| --- | --- |
| **Given** | Room type 5678 has `available_rooms = 1` on 2027-10-10 and 2027-10-11. |
| **When** | Two different agencies send a reservation for check-in 2027-10-10, check-out 2027-10-12, 1 room, at the same time (two parallel requests started together). |
| **Then** | Exactly one request returns `201 Created` and the other returns `409 ROOM_SOLD_OUT`. The `reservations` table has exactly one new row. `available_rooms` is `0` on both nights, never negative. |

```python
def test_only_one_booking_succeeds_for_the_last_room(db, client):
    db.set_inventory(room_type_id=5678, dates=["2027-10-10", "2027-10-11"], available_rooms=1)
    stay = dict(hotel_id=1234, room_type_id=5678, check_in="2027-10-10", check_out="2027-10-12",
                adults=2, rooms=1, expected_total_price=24000)

    responses = run_in_parallel(
        lambda: client.post_reservation(agency="A", idempotency_key=new_uuid(), **stay),
        lambda: client.post_reservation(agency="B", idempotency_key=new_uuid(), **stay),
    )

    assert sorted(r.status_code for r in responses) == [201, 409]
    assert db.count_reservations(room_type_id=5678) == 1
    assert db.available_rooms(room_type_id=5678) == [0, 0]
```

### 2. Retry with the same idempotency key (integration)

| | |
| --- | --- |
| **Given** | Room type 5678 has `available_rooms = 3` on both nights, and agency A has sent a reservation with `Idempotency-Key: K`, which succeeded. |
| **When** | Agency A sends the same request again with the same key `K`. |
| **Then** | The response is `200 OK` with the same `reservation_id` as the first response. The `reservations` table still has one row for key `K`, and `available_rooms` is `2` on both nights (reduced once, not twice). |

The same test is repeated with both requests sent at the same time: the result must still be one reservation and one reduction.
