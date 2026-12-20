---
name: ddd-modeling
description: >
  Model business domains using Domain-Driven Design (DDD): Bounded Contexts,
  Aggregate Roots, Entities, Value Objects, Domain Events, and data ownership boundaries.
---

# DDD Modeling

## 1. Purpose

Guide Solution Architects and agents in defining Bounded Contexts, domain models, and cross-domain contracts while preserving domain boundaries.

## 2. Scope and Boundaries

### In Scope
- Identify Bounded Contexts and database ownership (`07-data/`).
- Classify Aggregate Roots, Entities, Value Objects, and Domain Events.
- Define domain invariants and Anti-Corruption Layers (ACL).

### Out of Scope
- Writing JPA entities or Flyway migrations directly (hand off to Backend/DBA).
- Changing core domain boundaries without Domain Owner consent.

## 3. Inputs and Preconditions

### Inputs
- Business specs / user stories and existing `project-ai-context/03-domains/` + `01-project-overview/glossary.md`.

### Preconditions
- Understand system architecture in `project-ai-context/02-architecture/architecture-overview.md`.

## 4. Execution Workflow

### Step 1: Ubiquitous Language
Align terms with `project-ai-context/01-project-overview/glossary.md`; separate verified terms from assumptions.

### Step 2: Context Boundaries
Assign flow to existing domain (e.g., `benefit`, `wage`, `tax`, `attendance`) or flag new context; map Upstream/Downstream relationships.

### Step 3: Aggregate & Entity Modeling
Select Aggregate Root enforcing invariants (e.g., `BenefitRequest`), child entities, and immutable Value Objects (e.g., `Money`, `DateRange`).

### Step 4: Events & Integration
Define Domain Events and sync (REST) vs async (Kafka event) integration boundaries.

### Step 5: Document & Validate
Follow `project-ai-context/_templates/domain-template/CONTEXT.md` (or `domain.template.md`); list open questions for Domain Owner.

## 5. Tools and Integrations

- `read`: Inspect context docs and source code.
- `write`: Draft modeling notes in `output/<TASK-ID>/ddd-model.md` (or `project-ai-context/03-domains/` when authorized).

## 6. Processing Rules and Guidelines

- Name entities strictly from real ubiquitous language, never guesses.
- Keep aggregates small; one transaction modifies ONE Aggregate Root.
- If Domain B needs Domain A's data -> call Domain A's API/DTO; never share raw DB tables directly across domains.

## 7. Output and Artifacts

- Mermaid Class/ER diagram and `CONTEXT.md` / `domain-rules.md` draft (saved to `output/<TASK-ID>/ddd-model.md` when drafting offline).

## 8. Quality and Validation

- [ ] Clear Bounded Contexts with zero circular dependencies.
- [ ] Aggregate Roots enforce invariants.
- [ ] Terms match `glossary.md`.

## 9. Constraints and Safety

- Avoid God-Object aggregates; never allow Aggregation/BFF to own core business decisions.

## 10. Completion Criteria

DDD model documented and ready for design approval and implementation.

## 11. References and Resources

- [architecture-overview.md](../../../project-ai-context/02-architecture/architecture-overview.md)
- [domain-template CONTEXT.md](../../../project-ai-context/_templates/domain-template/CONTEXT.md)
