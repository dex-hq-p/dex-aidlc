# Project AI Context

A reusable architecture knowledge template for documenting unfamiliar software estates.

A curated business and system knowledge layer for AI-assisted engineering across multiple product repositories.

## Goals

- Explain business domains, sub-domains, services, jobs and infrastructure.
- Identify repository ownership and system relationships.
- Provide traceable context for AI agents before they inspect or change code.
- Keep business knowledge human-governed and implementation facts evidence-based.

## What this repository is — and is not

**It is:** a maintained knowledge base containing business context, system context, repository metadata, relationship maps and operational references.

**It is not:** a replacement for source code, API specifications, approved product requirements, infrastructure configuration or production observability. When information conflicts, follow `00-governance/source-of-truth.md` and record the conflict.

## Top-level structure

```text
project-ai-context/
├── README.md
├── PROJECT.md
├── CHANGELOG.md
├── 00-governance/
├── 01-project-overview/
├── 02-architecture/
├── 03-domains/
├── 04-components/
├── 05-repositories/
├── 06-integrations/
├── 07-data/
├── 08-business-flows/
├── 09-infrastructure/
├── 10-system-map/
├── 11-architecture-decisions/
├── 12-open-questions/
└── _templates/
```

## How to navigate

1. Start with `PROJECT.md` and `01-project-overview/project-summary.md`.
2. Review evidence rules in `00-governance/source-of-truth.md`.
3. Find a domain under `03-domains/`.
4. Identify repositories in `05-repositories/repository-catalog.yaml`.
5. Inspect integrations in `06-integrations/`.
6. Use `10-system-map/relationships.yaml` to inspect canonical relationships.
7. Consult `09-infrastructure/` and `07-data/`.
8. Verify implementation details against the actual product repository, API contract or configuration before making code decisions.

## Adding or updating knowledge

- Copy the closest template from `_templates/`.
- Give every entity a stable ID (for example `domain:benefit`, `service:benefit-aggregation`, `repo:aggregation`).
- Cite evidence for implementation and relationship claims.
- Mark uncertain claims as `inferred` or `unknown`; do not present them as facts.
- Update the canonical graph edge in `10-system-map/relationships.yaml` when adding or changing a relationship.
- Record owner, status and verification metadata.
- Follow `00-governance/change-management.md` before publishing changes.

## Knowledge status

Use these statuses consistently:

- `draft`: newly written and not reviewed.
- `verified`: checked against an authoritative source or confirmed by the responsible owner.
- `inferred`: plausible but not yet confirmed.
- `unknown`: not currently known.
- `deprecated`: retained for history but should not guide new work.

A document's `verified` status does not mean every statement in it is verified. Important statements and graph edges must carry their own evidence.

## Graph levels

- **L0 — Repository map:** repository identity, purpose, technology and lifecycle.
- **L1 — System map:** domains, services, jobs, APIs, events, databases, libraries and infrastructure relationships.
- **L2 — Code map:** classes, methods, call chains and tests. Keep detailed code indexing in Kiro's code intelligence/workspace capabilities; record only task-relevant code references here when useful. Do not manually maintain a full method-level graph in this repository.

## Scope and scale

The repository may describe approximately 20 product repositories, but only include repositories that are actually discovered or explicitly provided. A name in a plan or old document is not proof that a repository exists or is active.

## Validation checklist

- [ ] Every entity has a stable, unique ID.
- [ ] Every graph edge points to existing nodes.
- [ ] Every material relationship has evidence and a status.
- [ ] No inferred relationship is presented as verified.
- [ ] Repository paths and names are checked against the actual workspace/catalog.
- [ ] Business rules link to an approved source or named owner.
- [ ] YAML and Mermaid files parse/render successfully where tooling is available.
- [ ] Deprecated or stale information is clearly marked.
