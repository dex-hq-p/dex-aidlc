# Project Summary

> Replace every `[TODO]` or `[UNKNOWN]`. Remove instructions only after completing a section.
> Example values are illustrative and must not be copied into project facts.

## A. Basic Information

| Field | Value |
|---|---|
| Project name | `[TODO]` |
| Project identifier | `[TODO]` |
| Business owner | `[TODO]` |
| Technical owner | `[TODO]` |
| Team | `[TODO]` |
| Project status | `active / maintenance / pilot / deprecated / unknown` |
| Main programming languages | `[TODO]` |
| Main frameworks | `[TODO]` |
| Repository count | `[UNKNOWN]` |
| Deployment model | `[TODO: monolith / modular-monolith / microservices / hybrid / unknown]` |
| Last verified date | `[UNKNOWN]` |

## B. Executive Summary

**What does the project do?** `[TODO]`

**What business problem does it solve?** `[TODO]`

**Who uses the system?** `[TODO]`

**Primary capabilities:** `[TODO]`

**In scope:** `[TODO]`

**Out of scope:** `[TODO]`

## C. Business Context

- Business background: `[TODO]`
- Main stakeholders: `[TODO]`
- User types: `[TODO]`
- Core business capabilities: `[TODO]`
- Important terminology: link to `glossary.md`

## D. System Context

- External actors: `[TODO]`
- External systems: `[TODO]`
- Inputs: `[TODO]`
- Outputs: `[TODO]`
- System boundary: `[TODO]`
- Trust boundaries: `[TODO]`

```mermaid
flowchart LR
    Actor[External actor] --> System[Project system]
    System --> External[External system]
```

Replace or remove this illustrative diagram after identifying verified actors and boundaries.

## E. High-Level Architecture

- Architectural style: `[TODO]`
- Main layers or building blocks: `[TODO]`
- Major components: `[TODO]`
- Communication patterns: `[TODO]`
- Data flow: `[TODO]`
- Architectural constraints: `[TODO]`

```mermaid
flowchart TD
    ComponentA[Component A] -->|Verified protocol TBD| ComponentB[Component B]
```

## F. Component Overview

| Component ID | Component Name | Responsibility | Type | Repository | Domain |
|---|---|---|---|---|---|
| `[UNKNOWN]` | `[TODO]` | `[TODO]` | service/component/library/unknown | `[UNKNOWN]` | `[UNKNOWN]` |

## G. Repository Overview

| Repository | Purpose | Main Technology | Related Components | Related Domains |
|---|---|---|---|---|
| `[UNKNOWN]` | `[TODO]` | `[UNKNOWN]` | `[UNKNOWN]` | `[UNKNOWN]` |

## H. Domain Overview

| Domain ID | Domain Name | Business Responsibility | Related Components |
|---|---|---|---|
| `[UNKNOWN]` | `[TODO]` | `[TODO]` | `[UNKNOWN]` |

## I. Integration Overview

- Synchronous: `[UNKNOWN]`
- Asynchronous: `[UNKNOWN]`
- API contracts: `[UNKNOWN]`
- External integrations: `[UNKNOWN]`

## J. Data Overview

- Databases: `[UNKNOWN]`
- Data ownership: `[UNKNOWN]`
- Important entities: `[UNKNOWN]`
- Data synchronization: `[UNKNOWN]`
- Consistency strategy: `[UNKNOWN]`

## K. Infrastructure and Deployment

- Environments: `[UNKNOWN]`
- Deployment model: `[UNKNOWN]`
- Networking: `[UNKNOWN]`
- Security: `[UNKNOWN]`
- Monitoring and logging: `[UNKNOWN]`

## L. Important Business Flows

| Flow | Purpose | Detailed documentation |
|---|---|---|
| `[UNKNOWN]` | `[TODO]` | `[TODO]` |

## M. Architecture Constraints and Risks

- Technical constraints: `[UNKNOWN]`
- Known limitations: `[UNKNOWN]`
- Architectural risks: `[UNKNOWN]`
- Technical debt: `[UNKNOWN]`
- Operational concerns: `[UNKNOWN]`

## N. Open Questions

- `[UNKNOWN]`: `[TODO]`

## O. Related Documentation

- Architecture: `../02-architecture/`
- Domains: `../03-domains/`
- Components: `../04-components/`
- Repositories: `../05-repositories/`
- Integrations: `../06-integrations/`
- Data: `../07-data/`
- Deployment: `../09-infrastructure/`

## Illustrative Example

> ILLUSTRATIVE ONLY — The following section is not a project fact.

For an HRM system:

- Component `component:employee-service` owns Employee profile management.
- Repository `repo:employee-service` implements that component.
- Integration `integration:aggregation-employee-rest` is a verified concept only after
  controller and client evidence exists.
