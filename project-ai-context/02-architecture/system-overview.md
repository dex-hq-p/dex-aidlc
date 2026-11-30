# System Overview

## Status

`draft` — source repositories for the target organization were not available during
the creation of this standard. All project-specific facts must be discovered and verified later.

## Conceptual architecture

```mermaid
flowchart LR
    Client[External clients]
    Ingress[Nginx Ingress]
    Gateway[Gateway]
    Aggregation[Aggregation]
    Domains[Domain services]
    Data[(Domain data stores)]
    Library[Shared library]

    Client --> Ingress --> Gateway --> Aggregation
    Aggregation -->|runtime REST| Domains
    Domains --> Data
    Library -. build-time dependency .-> Aggregation
    Library -. build-time dependency .-> Domains
```

This diagram is a discovery template, not a verified topology.

## Component categories

| Category | Responsibility |
|---|---|
| Gateway | Routing and applicable cross-cutting request concerns |
| Orchestration/Application | External use-case orchestration and response composition |
| API Contract | External or internal API specifications |
| Domain Service | Domain logic, APIs and persistence |
| Shared Library | Build-time reusable models, clients and utilities |
| Frontend | User-facing application |
| Batch/Job | Scheduled or asynchronous processing |
| Infrastructure | Platform and delivery resources |

## Discovery questions

- Which repositories implement each category?
- Which domains own persistence?
- Which REST calls are active in production?
- Which shared modules are consumed by each repository?
- Which external integrations exist?
- How is request authentication propagated?
