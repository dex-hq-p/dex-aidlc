---
name: code-review-checklist
description: >
  Structured diff review checklist covering logic, boundaries, security,
  backward compatibility, test coverage, and observability.
---

# Code Review Checklist

## 1. Purpose

Provide a systematic diff review checklist to ensure correctness, security, compatibility, and test coverage before delivery.

## 2. Scope and Boundaries

### In Scope
- Review changed files (`.java`, `.ts`, `.tsx`, `.sql`, configs) for logic, boundaries, null/exception handling.
- Audit security (validation, authN/authZ, `tenant_id`, secrets, XSS).
- Verify test coverage, DB migration safety, API compatibility, and observability.

### Out of Scope
- Editing code directly in reviewer role.
- Executing full test suites (handled by engineer / implementation agent via targeted tests).
- Deep performance profiling (handled by `performance-check`).

## 3. Inputs and Preconditions

- Diff or changed file list, language/stack, Task ID, and `code-quality-standards.md` + `security-policy.md`.

## 4. Execution Workflow

### Step 1: Classify Changed Files
Group by `.java`, `.ts`/`.tsx`, `.sql`, and tests.

### Step 2: Logic & Boundaries
Check null/undefined handling, edge-case branches, resource cleanup (`try-with-resources`), and SQL `WHERE` / `tenant_id` filters.

### Step 3: Security Audit
Verify DTO validation, parameterized SQL, `@PreAuthorize`, zero hardcoded secrets/PII in code or logs, and zero XSS vectors.

### Step 4: Test Coverage
Verify meaningful unit/integration tests for new/changed paths and no skipped/weakened assertions.

### Step 5: Compatibility & Migration
Verify backward-compatible API contracts and zero-downtime Expand/Contract migrations (`flyway-*` & `jobs-*` safety).

### Step 6: Observability
Verify appropriate log levels, zero sensitive log fields, and clean error handling.

### Step 7: Build Checklist & Report
Output `[CRITICAL | WARNING | INFO] file:line - issue -> fix` summary; save to `output/<TASK-ID>/05-review.md` if requested.

## 5. Tools and Integrations

- `read`: Inspect steering, `02-solution.md`, and changed files.
- `write`: Optionally save review report to `output/<TASK-ID>/05-review.md`.

## 6. Processing Rules and Guidelines

- Check every category; provide actionable fixes; prioritize security defects first.
- Never approve without inspecting all changed files.

## 7. Output and Artifacts

- Markdown checklist + `[SEVERITY] file:line - issue -> fix` table (saved as `output/<TASK-ID>/05-review.md` when file output is requested).

## 8. Quality and Validation

- [ ] All scope categories checked with concrete `file:line` citations.

## 9. Constraints and Safety

- Read-only review; zero secret/PII exposure in report.

## 10. Completion Criteria

Checklist and verdict (`APPROVED WITH COMMENTS` or `REJECTED`) delivered to developer/Orchestrator in Vietnamese.

## 11. References and Resources

- [code-quality-standards.md](../../steering/code-quality-standards.md)
- [security-policy.md](../../steering/security-policy.md)
