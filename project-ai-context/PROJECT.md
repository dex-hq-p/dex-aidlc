# Architecture Knowledge Template Contract

## Purpose

This repository is a reusable, project-agnostic architecture knowledge template.
It is maintained independently from application source code and may describe monoliths,
modular monoliths, microservices, event-driven systems, or hybrid architectures.

## Scope

Use this knowledge base to answer:

- what architectural components exist and what they own;
- where implementation evidence is located;
- how repositories are categorized and related;
- how requests and data flow at runtime;
- which modules are build-time dependencies;
- which business rules belong to each bounded context;
- what remains unverified.

## Ground rules

1. Source code, API specifications, schemas and configuration are implementation sources of truth.
2. Approved business documents and accountable owners are sources of truth for business rules.
3. AI Context is derived knowledge, never proof by itself.
4. Keep runtime, build-time and business relationships separate.
5. Never invent repositories, endpoints, databases, modules or dependencies.
6. Record unknown evidence explicitly rather than filling gaps with assumptions.
7. Repository-specific implementation details are linked from here, not duplicated.

## Required source tiers

| Tier | Information |
|---|---|
| Repository inventory | Actual Git repository metadata |
| Build dependencies | Maven or Gradle build files |
| API contracts | OpenAPI or other approved specifications |
| REST implementation | Controllers and HTTP clients |
| Business rules | Approved documentation and domain implementation |
| Persistence | Entities, repositories, migrations and datasource configuration |
| Deployment | Kubernetes manifests and infrastructure configuration |
| Architecture decisions | Approved ADRs |
| Derived context | This knowledge base |

## Relationship types

- **Runtime:** HTTP, messaging, database access and deployment-time relationships.
- **Build-time:** imports, modules and compiled dependencies.
- **Business:** ownership and interaction supported by approved or implementation evidence.

These types must not be merged into a single dependency graph.

## Evidence confidence

- `verified`: supported directly by source code, configuration, a contract or owner confirmation.
- `inferred`: derived from multiple supporting signals but not explicitly confirmed.
- `unknown`: no reliable evidence is available.
- `deprecated`: retained for history only.

## Canonical locations

| Concern | Canonical location |
|---|---|
| Governance and evidence rules | `00-governance/` |
| Project and stakeholder context | `01-project-overview/` |
| Architecture and diagrams | `02-architecture/` |
| Domains and bounded contexts | `03-domains/` |
| Components and services | `04-components/` |
| Repository inventory | `05-repositories/` |
| REST, messaging and external integrations | `06-integrations/` |
| Databases and data flows | `07-data/` |
| End-to-end business flows | `08-business-flows/` |
| Infrastructure and deployment | `09-infrastructure/` |
| Canonical graph | `10-system-map/` |
| Architecture decisions | `11-architecture-decisions/` |
| Unknowns and assumptions | `12-open-questions/` |
