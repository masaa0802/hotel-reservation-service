# API Design (Parts 2–4)

## Common Conventions

- Base URL: TODO
- Authentication: TODO
- Date format: TODO
- Error response format (shared by all endpoints):

```json
{
  "TODO": "error format"
}
```

## Part 2 — Hotel Availability API

### Method and endpoint

TODO

### Request parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| TODO | TODO | TODO | TODO |

### Example request

Example: Osaka, check-in October 10, check-out October 12, 2 adults, 1 room.

```http
TODO
```

### Example successful response

```json
{
  "TODO": "success response"
}
```

### Example validation/error response

```json
{
  "TODO": "error response"
}
```

## Part 3 — Large Search Results

Osaka has 2,500 available hotels; the client must not receive them all in one response.

### Pagination strategy

TODO

### Page size

TODO

### Sorting

TODO

### Why this approach

TODO

## Part 4 — Reservation API

### Method and endpoint

TODO

### Example request

```http
TODO
```

### Example successful response

```json
{
  "TODO": "success response"
}
```

### Example failure response

```json
{
  "TODO": "failure response"
}
```

### Reservation status

TODO: Possible statuses and transitions
