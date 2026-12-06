---
inclusion: auto
name: context-loading-protocol
description: >
  5-step progressive context loading protocol for project-ai-context/ to prevent
  token bloat and hallucinations. Apply when inspecting project domains, components,
  repositories, architecture, or infrastructure.
---

# Context Loading Protocol

## 1. Purpose

Standardize progressive, just-in-time context loading from `project-ai-context/` to avoid token bloat and prevent hallucinations across multi-repo workspaces.

## 2. Scope

- **Applies to:** All agents on task intake or phase transitions.
- **Covers:** Reading `project-ai-context/` (`02-architecture/`, `03-domains/`, `04-components/`, `05-repositories/`, `09-infrastructure/`, `10-system-map/`).
- **Excludes:** Reading application source code or external libraries.
- **Dependencies:** Syncs with `.kiro/workflows/_shared/context-loading.md`.

## 3. Context

`project-ai-context/` documents business domains (`benefit`, `wage`, `tax`, `attendance`, etc.), orchestration (`aggregation`), shared libraries (`be-library`), batch jobs (`jobs-*`), and DB migrations (`flyway-*`). Loading the entire repo wastes tokens and degrades reasoning.

## 4. Principles

- **Progressive Disclosure:** Load only task-relevant files at the moment needed.
- **Hierarchical Order:** System overview -> Domain/Component `CONTEXT.md` -> Specific rules/dependencies.
- **Source of Truth Discipline:** Core business rules belong to Domains (`03-domains/`); Aggregation/BFF owns orchestration only.
- **No Speculative Fill-ins:** Flag missing or conflicting context as `UNVERIFIED (NEEDS CONFIRMATION)`.

## 5. Rules and Standards

### 5.1 5-Step Loading Order

- **MUST:** Follow this order when starting a task:
  1. **Locate Root:** Verify actual workspace path to `project-ai-context/`; never guess relative paths.
  2. **System Overview & Tech Stack (if needed):** Read `02-architecture/architecture-overview.md`, `02-architecture/tech-stack.md`, and `01-project-overview/glossary.md` when cross-system context or pinned framework versions are required.
  3. **Domain / Component Context:** Read `CONTEXT.md` of the target domain (`03-domains/<domain>/CONTEXT.md`) or component (`04-components/<component>/CONTEXT.md`), check `05-repositories/repository-catalog.yaml` for repo mapping (e.g., `flyway-<domain>`, `jobs-<domain>`), and check `team-ai-engineering/profiles/<team>/README.md` if a team profile applies.
  4. **Scoped Deep Rules:** Read only affected sub-domain `rules.md`, `dependencies.md`, or `10-system-map/relationships.yaml` edges.
  5. **Infrastructure (if relevant):** Read `09-infrastructure/` only for deployment, AWS, or server incident tasks.

### 5.2 Context Boundaries

- **MUST NOT:** Preload unrelated sub-domains or sibling domains into the same session.
- **MUST NOT:** Copy full context docs verbatim into task notes.
- **MUST:** Cite exact context file references in the analysis doc (using the user-chosen template from `.kiro/templates/analysis/` or freeform).

## 6. Implementation Guidelines

- **Handling Conflicts:** If `project-ai-context/` contradicts running source code, list both sources and ask the Domain Owner / engineer which is Source of Truth.
- **Templates:** When creating new domain/component docs in `project-ai-context/`, follow `project-ai-context/_templates/`.

## 7. Examples

### 7.1 Good Example

```text
Task: "Fix birth allowance calculation"
1. Read `project-ai-context/03-domains/benefit/CONTEXT.md`
2. Read `project-ai-context/03-domains/benefit/sub-benefits/birth/CONTEXT.md`
3. Read `project-ai-context/03-domains/benefit/sub-benefits/birth/rules.md`
Skip: childcare, coupon, family-event, wage, tax, and 09-infrastructure/.
```
*Why:* Focused loading saves tokens and keeps reasoning sharp.

### 7.2 Bad Example

```text
I will read every file across all domains in project-ai-context/ before inspecting a single function.
```
*Why:* Causes context bloat and wastes tokens.

## 8. Constraints and Restrictions

- Never copy internal IPs, secrets, or network details into open channels.
- Never modify `project-ai-context/03-domains/` business rules without Domain Owner confirmation.

## 9. Validation Checklist

- [ ] `project-ai-context/` path verified in active workspace.
- [ ] Only directly relevant `CONTEXT.md` and `rules.md` loaded.
- [ ] Referenced context paths cited in analysis doc.
- [ ] Unverified or conflicting facts flagged as `UNVERIFIED`.

## 10. References

- [project-ai-context README](../../../project-ai-context/README.md)
- [context-loading.md](../workflows/_shared/context-loading.md)
- [global-operating-rules.md](./global-operating-rules.md)
