# Templates Guide

Two template styles exist here for different levels of detail:

1. **Single-file lightweight templates** (recommended for fast catalog/entity bootstrap):
   - `domain.template.md`, `component.template.md`, `repository.template.md`, `data-store.template.md`, `integration.template.md`, `business-flow.template.md`, `adr.template.md`, `project-summary.template.md`, `catalog-entry.template.yaml`.
2. **Multi-file deep context templates** (use when a domain, service, job, or repo requires split rules/contracts/runbooks):
   - `domain-template/`, `service-template/`, `job-template/`, `repository-template/`, `infrastructure-template/` (including `runbook-template.md`).

Reference examples reside under `examples/hrm/` (illustrative only; never treat as verified project facts).
