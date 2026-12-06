---
name: [skill-name]
description: >
  Concise description of what this skill does, its capabilities, keywords,
  and example triggers for Kiro progressive disclosure.
---

# [Skill Name]

## 1. Purpose

Describe the problem solved, core capability provided, and expected outcome.

## 2. Scope and Boundaries

### In Scope
- [Responsibility 1]
- [Allowed operation 2]

### Out of Scope
- [Explicit exclusion 1]
- [Disallowed autonomous action 2]

## 3. Inputs and Preconditions

### Inputs
- **[Required input 1]:** Format and source (e.g., Task ID, file path).
- **[Optional input 2]:** Additional parameters.
- **[Context references]:** Relevant `project-ai-context/` or steering docs.

### Preconditions
- Workspace state, required tools/MCP servers, and required human approvals.
*(If required input is missing, report the gap instead of fabricating.)*

## 4. Execution Workflow

### Step 1: Understand / Analyze
- Read code/context and gather technical evidence.

### Step 2: Process / Plan
- Apply rules, analyze options, or prepare edits.

### Step 3: Execute / Generate
- Write artifacts or run targeted commands.

### Step 4: Validate
- Run tests, linters, or logic checks.

### Step 5: Report
- Summarize completed work, changed files, and open questions.

## 5. Tools and Integrations

### Available Tools
- `read`, `write`, `shell` (scoped to task needs).

### MCP Integrations (if applicable)
- **[MCP Server]:** Expected operations and safe fallback when unavailable.

## 6. Processing Rules and Guidelines

### General Rules
- [Rule 1: Steering compliance]
- [Rule 2: Backward compatibility]

### Decision Rules
- **If condition A:** -> [Action Y].
- **If missing B:** -> [Stop and ask engineer].

### Error Handling
- **[Error scenario]:** [Safe recovery/fallback].

## 7. Output and Artifacts

### Expected Outputs
- [Artifact / code / test output]

### File Generation (if applicable)
- **Location:** [User-selected folder or relative path]
- **Format & Naming:** [Markdown / Java / TS / SQL]

## 8. Quality and Validation

- [ ] Correctness against acceptance criteria.
- [ ] Completeness (edge cases, error handling, tests).
- [ ] Evidence-based outputs with zero unverified claims.

## 9. Constraints and Safety

- Never invent business rules, API schemas, or DB columns.
- Never run destructive commands or expose secrets/PII.
- Never suppress execution errors silently.

## 10. Completion Criteria

- [ ] All workflow steps executed.
- [ ] Targeted checks passed.
- [ ] Truthful summary reported to the developer.

## 11. References and Resources

- `references/[file].md`, `assets/[template]`, `scripts/[script]` (list ONLY files that actually exist).
