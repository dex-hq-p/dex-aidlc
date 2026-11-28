# Project AI Context

A curated business and system knowledge layer for AI-assisted engineering across multiple product repositories.

## Goals

- Explain business domains, sub-domains, services, jobs and infrastructure.
- Identify repository ownership and system relationships.
- Provide traceable context for AI agents before they inspect or change code.
- Keep business knowledge human-governed and implementation facts evidence-based.

## What this repository is — and is not

**It is:** a maintained knowledge base containing business context, system context, repository metadata, relationship maps and operational references.

**It is not:** a replacement for source code, API specifications, approved product requirements, infrastructure configuration or production observability. When information conflicts, follow the source-of-truth policy in `governance/source-of-truth.md` and record the conflict.

## Top-level structure

```text
project-ai-context/
├── README.md
├── _shared/                 # Cross-domain and system-wide knowledge
├── _templates/              # Reusable templates for new context records
├── domains/                 # Business domains and sub-domains
├── services/                # Logical/application services
├── jobs/                    # Batch, scheduled and asynchronous jobs
├── repositories/            # Product repository inventory and context
├── system-map/              # Typed nodes, relationships and visual views
├── infrastructure/          # Platform, deployment and operations context
└── governance/              # Ownership, evidence, lifecycle and change rules
```

## How to navigate

1. Start with `_shared/architecture-overview.md` and `_shared/global-glossary.md`.
2. Find the relevant domain under `domains/`.
3. Follow references to services and jobs.
4. Identify candidate source repositories in `repositories/catalog.yaml` and their `CONTEXT.md` files.
5. Use `system-map/relationships.yaml` to inspect verified cross-component relationships.
6. Consult `infrastructure/` for deployment and operational context.
7. Verify implementation details against the actual product repository, API contract or configuration before making code decisions.

## Adding or updating knowledge

- Copy the closest template from `_templates/`.
- Give every entity a stable ID (for example `domain:benefit`, `service:benefit-aggregation`, `repo:aggregation`).
- Cite evidence for implementation and relationship claims.
- Mark uncertain claims as `inferred` or `unknown`; do not present them as facts.
- Update the canonical graph edge in `system-map/relationships.yaml` when adding or changing a relationship.
- Record owner, status and verification metadata.
- Follow `governance/change-management.md` before publishing changes.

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
