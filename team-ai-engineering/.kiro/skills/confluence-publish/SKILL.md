---
name: confluence-publish
description: >
  Prepare, sanitize, and publish approved technical documents to Confluence
  using a user-selected template (or none) and explicit destination approval.
---

# Confluence Publish

## 1. Purpose

Provide a controlled workflow to publish confirmed analysis/design docs to Confluence after explicit user approval, template choice, and secret/PII sanitization.

## 2. Scope and Boundaries

### In Scope
- Ask user (in Vietnamese) whether to publish, which template in `.kiro/templates/confluence/` to use (or none), and target Space Key / Page Title / URL.
- Sanitize content and publish via Confluence MCP when configured.
- Fall back to offline storage in user-selected folder if declined or MCP is unavailable.

### Out of Scope
- Publishing without explicit user consent or target Space/Page.
- Deleting or archiving existing Confluence pages.

## 3. Inputs and Preconditions

### Inputs
- Confirmed Markdown document, optional template from `.kiro/templates/confluence/` (or "none"), Space Key, Page Title / Parent ID, and explicit user consent.

### Preconditions
- User confirmed the analysis/doc is ready; follow `../../steering/approval-and-push-policy.md`.

## 4. Execution Workflow

### Step 1: Confirm Need, Template & Target
Ask the user (in Vietnamese):
1. Do you want to publish this doc to Confluence?
2. If yes, which template in `.kiro/templates/confluence/` should be used (list files), or **no template**?
3. Target Space Key and Page Title (or URL)?
If declined or missing target -> keep offline in agreed folder.

### Step 2: Sanitize & Format
Verify zero secrets, tokens, PII, or raw logs; format per selected `.kiro/templates/confluence/` template (or keep current structure if "none") and convert to Confluence Storage Format if needed.

### Step 3: Final Approval
Summarize target Space, Page Title, and template; request explicit confirmation before MCP call.

### Step 4: Publish
If Confluence MCP is available -> call `create_page`/`update_page`/`get_page`; if unavailable -> notify user and store offline via `note-generator`.

### Step 5: Verify & Log
Verify actual returned Page URL/ID and log result via `../note-generator/SKILL.md`.

## 5. Tools and Integrations

- `read`, `write`, `shell` (if CLI MCP needed).
- **Confluence MCP:** `create_page`, `update_page`, `get_page`.

## 6. Processing Rules and Guidelines

- MUST obtain explicit consent, template choice (or none), and target Space/Page before calling MCP.
- NEVER store Confluence tokens in repo files or fabricate success if MCP fails.

## 7. Output and Artifacts

- Verified Page URL/ID or offline note (`04-push-log.md` in agreed storage folder).

## 8. Quality and Validation

- [ ] Zero secrets/PII; explicit approval logged; real URL verified (or saved offline).

## 9. Constraints and Safety

- Strictly follow `../../steering/approval-and-push-policy.md`.

## 10. Completion Criteria

Published with verified URL OR safely saved offline per user choice.

## 11. References and Resources

- [approval-and-push-policy.md](../../steering/approval-and-push-policy.md)
- [security-policy.md](../../steering/security-policy.md)
- [note-generator/SKILL.md](../note-generator/SKILL.md)
