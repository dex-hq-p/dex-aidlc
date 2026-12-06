---
name: note-generator
description: >
  Create and maintain offline task notes and audit trails in the user-chosen storage
  folder (default suggestion: notes/<TASK-ID>/) using selected or freeform templates.
---

# Note Generator

## 1. Purpose

Standardize offline task notes and audit trails (analysis, solution, approval, push log) without leaking secrets or PII.

## 2. Scope and Boundaries

### In Scope
- Ask user (in Vietnamese) where to save step artifacts (`notes/<TASK-ID>/`, `.kiro/specs/<TASK-ID>/`, or custom path).
- Generate Markdown notes using the user-selected template (e.g., `.kiro/templates/notes/task-note-template.md`, `.kiro/templates/analysis/`) or freeform if no template is desired.
- Write sequential files (`01-analysis.md`, `02-solution.md`, `03-approval.md`, `04-push-log.md`).

### Out of Scope
- Publishing notes to Confluence without approval.
- Storing secrets, tokens, or PII; committing/pushing notes autonomously.

## 3. Inputs and Preconditions

- **Task ID**, **Note type** (`analysis`, `solution`, `approval`, `push-log`), **Storage directory**, **Template choice** (or none), and **Content**.
- `notes/` is gitignored when used as storage.

## 4. Execution Workflow

### Step 1: Confirm Task, Storage Path & Template
Ask the user (in Vietnamese):
1. Task ID (e.g., `DEX-123`).
2. Storage directory for step artifacts (default suggestion: `notes/<TASK-ID>/`).
3. Template choice (or no template) and note type.

### Step 2: Prepare Directory & Filename
Ensure target directory exists; map note type (`analysis -> 01-analysis.md`, `solution -> 02-solution.md`, `approval -> 03-approval.md`, `push-log -> 04-push-log.md`). Ask before overwriting existing files.

### Step 3: Populate Content
Read selected template (e.g., `.kiro/templates/notes/task-note-template.md`) if used, replace `{TASK_ID}`, `{DATE}`, `{CONTENT}`, and sanitize content.

### Step 4: Write File
Write Markdown via `write`; verify zero secrets, tokens, or PII.

### Step 5: Report
Confirm created file path to the user (in Vietnamese).

## 5. Tools and Integrations

- `read`, `write`, `shell` (`mkdir -p` if needed). No MCP required.

## 6. Processing Rules and Guidelines

- Confirm storage path and overwrite intent before writing.
- Never store credentials, tokens, or raw PII.

## 7. Output and Artifacts

- Markdown files in the user-chosen folder (default `notes/<TASK-ID>/`).

## 8. Quality and Validation

- [ ] Zero secrets/PII; ISO date (`YYYY-MM-DD`); matches requested Task ID.

## 9. Constraints and Safety

- Follow `../../steering/approval-and-push-policy.md` and `../../steering/security-policy.md`.

## 10. Completion Criteria

Note created cleanly in user-selected location and confirmed to the user.

## 11. References and Resources

- [approval-and-push-policy.md](../../steering/approval-and-push-policy.md)
- [security-policy.md](../../steering/security-policy.md)
- [confluence-publish/SKILL.md](../confluence-publish/SKILL.md)
- [task-note-template.md](../../templates/notes/task-note-template.md)
