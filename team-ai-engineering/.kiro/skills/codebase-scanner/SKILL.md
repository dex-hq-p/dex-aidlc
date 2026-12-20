---
name: codebase-scanner
description: >
  Scan targeted source code to trace call flows, classes, endpoints, affected files,
  tests, and dependencies for a task without bloating context.
---

# Codebase Scanner

## 1. Purpose

Provide scoped source inspection to map call graphs, data flows, entities, DTOs, endpoints, and tests for a Task ID without overflowing the context window.

## 2. Scope and Boundaries

### In Scope
- Locate relevant symbols, classes, interfaces, methods, and REST endpoints.
- Trace call flows (`Controller -> Service -> Repository -> DB`).
- Find existing unit/integration tests for affected paths.
- List directly and indirectly impacted files.

### Out of Scope
- Scanning entire repositories when only one module/task is targeted.
- Editing or refactoring source code during discovery.
- Running full security audits unless explicitly requested.

## 3. Inputs and Preconditions

### Inputs
- **Target symbol / keyword / endpoint:** Class, method, route, or Task ID.
- **Module scope (optional):** Subdirectory filter (e.g., `04-components/aggregation/` or `03-domains/benefit/`).

### Preconditions
- Read/search access (`read`, `shell`).

## 4. Execution Workflow

### Step 1: Narrow Search
Run targeted `grep`/`find` by exact symbol, method, or route; locate entry point (Controller or Job).

### Step 2: Trace Call & Data Flows
Trace Controller -> Service interface/impl -> Repository & Entity -> DTOs.

### Step 3: Identify Test Coverage
Locate matching tests (`*Test.java`, `*.test.tsx`) and note missing scenarios.

### Step 4: Map Dependencies
Identify external services, `be-library` modules, or DB tables; cross-check `project-ai-context/` (`03-domains/`, `04-components/`, `05-repositories/`).

### Step 5: Report Findings
List verified relative file paths, flow diagram (text or Mermaid), and open questions.

## 5. Tools and Integrations

- `read`: Inspect source files and configs.
- `shell`: Scoped `grep`/`find` searches.

## 6. Processing Rules and Guidelines

- Always start narrow; never `grep` the entire filesystem blindly.
- Report observed code only; never infer business logic from file names.
- If > 50 files match -> STOP and refine path or keyword filters.
- Check Spring Bean names or subclasses if an interface implementation is not obvious.

## 7. Output and Artifacts

- Verified list of impacted files, dependency/flow summary, and regression tests to run (saved to `output/<TASK-ID>/01-analysis.md` when file output is requested).

## 8. Quality and Validation

- [ ] Every listed file exists in the workspace.
- [ ] Call flow verified in actual code.
- [ ] Zero out-of-scope noise.

## 9. Constraints and Safety

- Never edit files while scanning; never expose secrets in scan summaries.

## 10. Completion Criteria

All impacted files, layers, and tests identified and attached to `output/<TASK-ID>/01-analysis.md` (or agreed output folder).

## 11. References and Resources

- [context-loading-protocol.md](../../steering/context-loading-protocol.md)
- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
