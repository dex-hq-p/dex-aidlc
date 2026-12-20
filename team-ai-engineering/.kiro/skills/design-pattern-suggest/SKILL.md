---
name: design-pattern-suggest
description: >
  Analyze technical extensibility problems and propose GoF or Enterprise design patterns
  with KISS trade-off comparisons before refactoring.
---

# Design Pattern Suggest

## 1. Purpose

Help engineers choose pragmatic GoF or Enterprise patterns balancing extensibility with simplicity (avoiding over-engineering).

## 2. Scope and Boundaries

### In Scope
- Evaluate GoF and Enterprise patterns (Strategy, Factory, Chain of Responsibility, Specification, Saga).
- Provide >= 2 alternatives with pros/cons and brief Java/TypeScript snippets.

### Out of Scope
- Refactoring code autonomously before human approval.
- Forcing patterns where simple conditionals suffice.

## 3. Inputs and Preconditions

- Problem description, existing code, and `spring-boot-conventions.md` / `react-typescript-conventions.md`.

## 4. Execution Workflow

### Step 1: Analyze Current Code
Identify pain points (deep nested `if/else`/`switch`, OCP/SRP violations).

### Step 2: Filter Candidate Patterns
Select 2–3 viable patterns (e.g., `Strategy` for dynamic rules, `Factory` for creation, `Chain of Responsibility` for multi-step checks).

### Step 3: Trade-off Matrix vs KISS
Compare class/test overhead against a simple function/conditional.

### Step 4: Draft Recommendation
Present chosen pattern, concise sample, rationale, and misuse risks.

### Step 5: Await Confirmation
Include proposal in `output/<TASK-ID>/02-solution.md` (or agreed output folder) and wait for approval before implementing.

## 5. Tools and Integrations

- `read`: Inspect existing classes.
- `write`: Document proposal in `02-solution.md`.

## 6. Processing Rules and Guidelines

- Prefer simplicity: if 10 stable lines solve it, do not add 5 interfaces.
- When branching rules grow frequently -> recommend `Strategy` with Spring DI (`Map<String, Strategy>`).
- For independent sequential checks -> recommend `Chain of Responsibility` / Pipeline.

## 7. Output and Artifacts

- Pattern trade-off matrix and type-safe sample snippet (saved in `output/<TASK-ID>/02-solution.md` when file output is requested).

## 8. Quality and Validation

- [ ] Solves root extensibility issue without excessive abstraction.
- [ ] Sample complies with project steering.

## 9. Constraints and Safety

- Never modify source code prior to user approval.

## 10. Completion Criteria

Pattern recommendation integrated into `02-solution.md`.

## 11. References and Resources

- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
- [solution-architect.md](../../agents/solution-architect.md)
