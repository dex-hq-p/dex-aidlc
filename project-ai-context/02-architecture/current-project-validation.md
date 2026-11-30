# Current Project Validation Case

> This page is for the known characteristics of the current reference project.
> It must not be presented as a reusable architecture or as verified source evidence.

## Known characteristics

- The estate consists of approximately 20 Git repositories.
- The system is organized around DDD concepts.
- API Gateway and Aggregation are separate deployable applications.
- Nginx Ingress routes traffic to the API Gateway.
- Aggregation orchestrates business use cases and calls Domain Services through REST.
- Domain Services own business logic and persistence responsibilities.
- `be-library` is a multi-module shared library repository.
- `aggregation-openapi` is an external-facing API contract repository; its exact relationship
  to Aggregation remains unverified.

## Conceptual runtime path

```mermaid
flowchart LR
    Client[External Client]
    Ingress[Nginx Ingress]
    Gateway[Gateway]
    Aggregation[Aggregation]
    Employee[Domain Employee]
    Benefit[Domain Benefit]

    Client --> Ingress --> Gateway --> Aggregation
    Aggregation -->|REST| Employee
    Aggregation -->|REST| Benefit
    Employee -->|persistence| EmployeeData[(Persistence - unknown)]
    Benefit -->|persistence| BenefitData[(Persistence - unknown)]
```

## Conceptual build-time path

```mermaid
flowchart BT
    Library[be-library]
    Aggregation[Aggregation]
    Domain[Domain Services]

    Aggregation -->|build-time dependency| Library
    Domain -->|build-time dependency| Library
```

The library must not be placed in the HTTP request path.

## Remaining validation facts

- Repository names and paths outside the available context workspace.
- Exact aggregation and openapi relationship.
- Active domain-service REST endpoints.
- Database ownership and consistency boundaries.
- Shared-library module names and direct consumers.
- Deployment manifests and runtime environments.
