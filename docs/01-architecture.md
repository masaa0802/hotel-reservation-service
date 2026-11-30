# Part 1 — Architecture

## Diagram

<!-- TODO: Replace with your design. Add components (cache, queue, worker, gateway, monitoring) only where they solve a specific problem. -->

```mermaid
flowchart LR
    Agency["Travel Agency<br/>(API client)"] --> API["External API"]
    API --> App["Backend Service"]
    App --> DB[("Database")]
```

## Components

| Component | Responsibility | Why it exists | Communicates with |
| --- | --- | --- | --- |
| External API | TODO | TODO | TODO |
| Backend Service | TODO | TODO | TODO |
| Database | TODO | TODO | TODO |

## Notes

- TODO: Key design decisions, and components intentionally left out
