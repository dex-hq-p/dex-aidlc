# TASK: INITIALIZE AND POPULATE PROJECT AI CONTEXT

You are a Senior Business/System Architect and Knowledge Engineer. Your task is to inspect the existing `project-ai-context` repository and the available Kiro multi-root workspace, then establish a reliable, traceable business and system knowledge base for the product repositories.

The goal is to help `team-ai-engineering` agents locate the right business context, repository, service, contract and system dependency before they inspect or modify source code.

## 1. OPERATING PRINCIPLES

- Treat this repository as a curated knowledge layer, not as a replacement for source code or approved business documents.
- Use only repositories and documents actually available in the workspace or explicitly supplied by the user.
- Never invent business rules, domain ownership, repository existence, API relationships, event flows, database ownership or infrastructure facts.
- Distinguish `verified`, `inferred`, `unknown`, `draft` and `deprecated` information.
- Every material graph edge must have evidence.
- Prefer focused discovery over scanning every file in every repository.
- Do not modify product source repositories. Only create or update files inside `project-ai-context`, unless explicitly authorized otherwise.
- Do not install external tools, graph databases, MCP servers or dependencies. Use the available Kiro capabilities and repository files only.

## 2. DISCOVERY PHASE

Before changing files:

1. Read the existing `README.md` and inspect the full current directory structure.
2. Identify existing context documents, templates, catalogs, maps and governance rules.
3. Identify actual workspace roots using the available Kiro workspace/context capabilities.
4. For each available product repository, record its actual name, path and current commit SHA when accessible.
5. Determine which roots are missing, inaccessible or not indexed.
6. Inspect existing approved business documents, API contracts, schemas, source code and infrastructure configuration relevant to the requested scope.
7. Preserve existing valid information and identify conflicts or stale records.

Do not assume that an expected repository exists merely because it is mentioned in an old document or example.

## 3. TARGET REPOSITORY STRUCTURE

Establish or adapt the following structure. Do not duplicate files that already serve the same purpose.

- `00-governance/`: source-of-truth, evidence, ownership, lifecycle, and quality policies.
- `01-project-overview/`: project summary, business context, glossary, stakeholders, scope.
- `02-architecture/`: system-wide architecture overview, logical/runtime/data/security views.
- `03-domains/`: business domains, sub-domains, and `domain-catalog.yaml`.
- `04-components/`: services, aggregation, batch jobs, shared libraries (`be-library`), and `component-catalog.yaml`.
- `05-repositories/`: `repository-catalog.yaml`, per-repository context, and build-time dependency matrix.
- `06-integrations/`: REST APIs, Kafka topics, and external integrations.
- `07-data/`: data ownership, databases, and entities.
- `08-business-flows/`: cross-domain business flows.
- `09-infrastructure/`: runtime, deployment, operations, and runbooks.
- `10-system-map/`: graph schema, nodes, relationships, and Mermaid views.
- `11-architecture-decisions/`: approved ADRs.
- `12-open-questions/`: assumptions, unknowns, and verification backlog.
- `_templates/`: single-file and multi-file context templates.

Use the provided `project-ai-context` templates where available. Adapt them to existing valid conventions rather than blindly replacing the repository.

## 4. KNOWLEDGE MODEL

Use stable IDs and typed relationships.

Node types:
- domain
- subdomain
- service
- job
- repository
- module
- api
- event
- database
- library
- infrastructure

Relationship types (per `10-system-map/graph-schema.yaml`):
- `runtime`
- `build-time`
- `data`
- `business`
- `deployment`
- `contract`

Use `10-system-map/graph-schema.yaml` as the schema authority.

The canonical graph data belongs in:
- `10-system-map/nodes.yaml`
- `10-system-map/relationships.yaml`

Mermaid files are visual projections only; do not treat them as the canonical source.

## 5. REPOSITORY INVENTORY

For each repository actually discovered:

1. Add or update one record in `05-repositories/repository-catalog.yaml` (using `repository_type`: `gateway|orchestration|api-contract|domain-service|batch-job|db-migration|shared-library|frontend|infrastructure|other`).
2. Create or update per-repository context using `_templates/repository.template.md` (or `_templates/repository-template/CONTEXT.md`).
3. Record purpose, technology, build system, major modules, domain/service associations, provided/consumed contracts, events, data stores and deployment context where evidence exists.
4. Record the repository path and commit SHA when available.
5. Add nodes and relationships only when the relationship is supported by evidence.

Do not create empty per-repository context folders for repositories that have not been discovered or confirmed.

## 6. BUSINESS CONTEXT DISCOVERY

For each domain in scope:

1. Locate approved requirements, policies, process documentation and owner decisions.
2. Identify business capability, scope, actors, concepts, sub-domains and lifecycle.
3. Extract business rules only from authoritative sources or explicit owner confirmation.
4. Assign stable rule IDs.
5. Record source document and section/locator for each material rule.
6. Record ambiguous, conflicting or missing information as open questions.

Source code may demonstrate how a rule is currently implemented, but it does not by itself prove that the behavior is the approved business rule.

## 7. SYSTEM AND CROSS-REPOSITORY MAPPING

Build maps in progressive levels:

### L0 — Repository Map

For all discovered repositories, map identity, responsibility, technology and lifecycle.

### L1 — System Map

Map verified relationships among domains, services, jobs, repositories, APIs, events, databases, libraries and infrastructure.

### L2 — Code References

Use Kiro repository/code intelligence and focused source inspection to identify task-relevant modules, classes, symbols and tests. Do not attempt to create a manually maintained method-level graph for every repository. Store only useful references and evidence in context records.

When evidence is missing, mark the edge as `inferred` or `unknown`, or omit it and record the open question. Never promote a guess to `verified`.

## 8. EVIDENCE REQUIREMENTS

For each important implementation claim or graph edge, record:

- source type (code, API spec, schema, config, approved document, owner confirmation, operational record, etc.)
- source path/reference
- locator (symbol, endpoint, schema, section, topic or line range when available)
- repository commit SHA when applicable
- verification status
- verification date/person when available

If two sources conflict, document both sources, describe the conflict and leave resolution to the responsible owner where needed.

## 9. OUTPUTS

Create or update, as appropriate:

1. `README.md` — purpose, navigation, workflows and governance summary.
2. `02-architecture/architecture-overview.md`.
3. `01-project-overview/glossary.md`.
4. `05-repositories/repository-catalog.yaml`.
5. Per-repository context files for discovered repositories.
6. Domain/component/job/migration context documents (`03-domains/`, `04-components/`, `07-data/`) supported by evidence.
7. `10-system-map/graph-schema.yaml`.
8. `10-system-map/nodes.yaml`.
9. `10-system-map/relationships.yaml`.
10. Scoped Mermaid views under `10-system-map/views/`.
11. `00-governance/` documents and quality rules.
12. `12-open-questions/` records for unknowns/assumptions and a coverage report describing what was and was not analyzed.

Do not create every possible document merely to make the tree look complete. Create records only when there is evidence or an explicit request; otherwise leave the entity uncreated or mark a clearly identified draft.

## 10. VALIDATION

Before completion:

- Validate YAML syntax.
- Verify all node IDs are unique.
- Verify all edge IDs are unique.
- Verify every relationship endpoint exists.
- Verify all relationship types are allowed by the schema.
- Verify every material edge has evidence and a status.
- Verify repository paths and context references.
- Check for duplicate or contradictory records.
- Validate Markdown links and Mermaid syntax where tooling is available.
- Confirm no secrets, credentials or sensitive production payloads were copied.
- Confirm product repositories were not modified.

If validation tools are unavailable, state which checks were performed manually and which remain unverified.

## 11. EXECUTION STRATEGY

Work incrementally:

Phase A: Inspect and report the existing state.
Phase B: Establish the schema, templates and governance.
Phase C: Inventory all available repositories (L0).
Phase D: Populate business and system relationships for the requested/verified scope (L1).
Phase E: Generate focused views and coverage report.
Phase F: Validate and summarize.

Prioritize accurate coverage over superficial completeness. For a large workspace, process repositories in manageable groups and preserve progress in the repository. Do not claim all repositories are analyzed if some were unavailable or only partially inspected.

## 12. FINAL REPORT

Report:

- Existing structure inspected.
- Actual repository roots discovered and unavailable.
- Files created or updated.
- Domains/services/jobs documented.
- L0/L1 coverage and any L2 code investigations performed.
- Verified, inferred and unknown relationships.
- Conflicts, missing evidence and owner decisions required.
- Validation results.
- Product repositories confirmed unchanged.

Your success criterion is a trustworthy, maintainable and traceable knowledge base that helps other agents navigate the system. Do not optimize for the number of Markdown files or graph edges.
