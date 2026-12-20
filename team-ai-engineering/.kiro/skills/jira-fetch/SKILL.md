---
name: jira-fetch
description: >
  Fetch and summarize Jira issue details (summary, acceptance criteria, status, links)
  when MCP Jira is configured and an issue key is provided.
---

# Jira Fetch

## 1. Purpose

Retrieve Jira issue details in read-only mode to extract acceptance criteria, status, and linked dependencies while distinguishing Jira facts from AI inference.

## 2. Scope and Boundaries

### In Scope
- Fetch single Jira issue by key (e.g., `DEX-123`).
- Extract summary, description, acceptance criteria, status, priority, linked issues/subtasks.

### Out of Scope
- Updating, transitioning, commenting, or deleting Jira issues.
- Broad JQL queries without an explicit issue key.

## 3. Inputs and Preconditions

- Valid **Issue Key** (`[A-Z]+-[0-9]+`); Jira MCP configured (if unavailable, ask user to paste ticket details).

## 4. Execution Workflow

### Step 1: Confirm Issue Key
Verify key format; ask user if missing (never guess).

### Step 2: Fetch Issue
Call Jira MCP (`get_issue`, `get_issue_fields`); if unavailable, ask user to copy/paste details.

### Step 3: Extract & Separate Facts
Extract Summary, Description, Acceptance Criteria, Status, Priority, Linked Issues. Explicitly separate "Jira Content" vs "AI Inference".

### Step 4: Structured Summary
Present clean Markdown summary; flag missing Acceptance Criteria explicitly instead of inventing them.

### Step 5: Log
Attach summary to `output/<TASK-ID>/01-analysis.md` (or agreed output folder) if authorized.

## 5. Tools and Integrations

- `read`, `write`; **Jira MCP:** `get_issue`, `get_issue_fields`.

## 6. Processing Rules and Guidelines

- Read-only; never invent missing Acceptance Criteria; never copy PII/secrets/internal URLs into notes.

## 7. Output and Artifacts

- Structured issue summary (saved in `output/<TASK-ID>/01-analysis.md` when file output is requested).

## 8. Quality and Validation

- [ ] Matches real Jira fields 100%; missing criteria flagged.

## 9. Constraints and Safety

- Never mutate Jira issues or store credentials.

## 10. Completion Criteria

Issue fetched, summarized, and verified free of sensitive data.

## 11. References and Resources

- [global-operating-rules.md](../../steering/global-operating-rules.md)
- [context-loading-protocol.md](../../steering/context-loading-protocol.md)
- [note-generator/SKILL.md](../note-generator/SKILL.md)
