---
inclusion: auto
name: development-lifecycle-process
description: >
  7-phase AIDLC software lifecycle (Analyze, Design & Code-Edit Preview, Checkpoint Approval,
  Implement, Verify, Deliver, Audit) with interactive template, storage, and Confluence prompts.
  Apply when planning, analyzing, designing, or executing feature/bugfix/refactor tasks.
---

# Development Lifecycle Process

## 1. Purpose

Standardize the 7-phase AIDLC workflow, mandatory phase gates, user prompts (template selection, storage path, Confluence publishing, code-edit preview), and audit trail.

## 2. Scope

- **Applies to:** All agents executing `new-feature`, `bug-detection`, `maintenance`, `refactor`, and `architecture-review`.
- **Covers:** Task intake through local verified delivery.
- **Excludes:** AWS infrastructure provisioning or production CI/CD releases.
- **Dependencies:** `.kiro/templates/` and `approval-and-push-policy.md`.

## 3. Context

Spec-driven development prevents context overflow and vibe-coding bugs by splitting work into clean phases with explicit human checkpoints.

## 4. Principles

- **Ask Before Assuming:** Confirm template choice, artifact storage path, Confluence publish, and exact code edits with the user.
- **Spec-First, Code-Later:** Never edit code before solution design and code-edit preview are approved.
- **Small Atomic Increments:** Keep changes minimal, isolated, and regression-tested.
- **Strict Boundary Preservation:** Never alter behavior or API contracts outside the assigned Task ID.

## 5. Rules and Standards

### 5.1 7 AIDLC Phases

- **MUST:** Execute phases sequentially:
  1. **Phase 1 - Analyze:** Accept flexible inputs (text descriptions, images/screenshots, verbal task context, or Jira). Before writing files, **ask the user (in Vietnamese)**:
     - Which template in `.kiro/templates/analysis/` to use (or **no template**).
     - Where to store work steps and artifacts (suggest `notes/<TASK-ID>/`, `.kiro/specs/<TASK-ID>/`, or custom path).
     Load `project-ai-context/`, scan code, and write the analysis. Once the user confirms the analysis is ready, **ask** whether to publish to **Confluence** and which template in `.kiro/templates/confluence/` to use (or none).
  2. **Phase 2 - Design & Code-Edit Preview:** Solution Architect proposes architecture, data/API changes, trade-offs, and test strategy per `.kiro/templates/custom/solution-template.md`, including an **Exact Code-Edit Preview** (every file, method/block, current -> planned change) for user review before touching code.
  3. **Phase 3 - Checkpoint Approval:** Mandatory stop. Wait for explicit user `APPROVED` confirmation on both the solution and the planned code edits; log per `.kiro/templates/custom/approval-template.md`.
  4. **Phase 4 - Implement:** After approval, implement only the reviewed and approved edits.
  5. **Phase 5 - Verify:** Run targeted tests/linters; Code Reviewer audits diff against checklist.
  6. **Phase 6 - Deliver:** Report test results; ask about Confluence update (with template choice) if applicable; request separate commit and push approvals.
  7. **Phase 7 - Audit:** Save full step logs in the user-selected storage folder.

### 5.2 Interactive Gates & Checkpoint Approval

- **MUST:** Never silently assume template, storage path, or code edits:
  1. **Before Phase 1:** Ask analysis template choice (`.kiro/templates/analysis/` or none) + storage path.
  2. **After Phase 1 / 2 (once doc is solid):** Ask Confluence publish + template (`.kiro/templates/confluence/` or none) vs offline.
  3. **Before Phase 4 (before editing code):** Present exact **files and code sections to modify** for user review.
- **MUST:** Stop all source code edits at Phase 3 until explicit `APPROVED` is received.
- **MUST NOT:** Treat silence, generic "continue", or doc revision requests as code approval.

## 6. Implementation Guidelines

- **Design drift during coding:** If Phase 4 uncovers required design/API changes, STOP coding, update the solution + code-edit preview, and re-seek Phase 3 approval.
- **Incremental testing:** Add/update tests alongside code changes.
- **Small bugfixes/refactors:** May streamline analysis/design docs, but MUST still confirm storage path and show exact code sections to edit before modifying source.

## 7. Examples

### 7.1 Good Example

```text
Done with `02-solution.md` for [BENEFIT-102] in your selected folder.
Summary: Add child age < 6 check in `ChildcareService.validateEligibility()`.
Code-Edit Preview: `ChildcareService.java` L42-55 (add age check + throw IneligibleChildException).
Waiting at Phase 3: please review and confirm `APPROVED` before I edit the code.
```
*Why:* Stops at gate, shows exact code-edit preview, awaits approval.

### 7.2 Bad Example

```text
Task looked simple so I skipped analysis/review, edited `ChildcareService.java`, and committed.
```
*Why:* Bypassed Phases 1–3 and edited code without preview approval.

## 8. Constraints and Restrictions

- Never enter Phase 4 without explicit `APPROVED` status at Phase 3.
- Never bundle unrelated refactoring into a feature/bugfix Task ID.
- Never deliver with failing or unexecuted tests.

## 9. Validation Checklist

- [ ] Task ID, analysis template choice (or none), and storage path confirmed.
- [ ] Analysis confirmed; Confluence publish + template choice asked.
- [ ] Solution + Exact Code-Edit Preview reviewed and `APPROVED` before editing code.
- [ ] Targeted unit tests executed and passing.

## 10. References

- [project-design-overview.md](../../docs/project-design-overview.md)
- [new-feature.workflow.yaml](../workflows/new-feature/new-feature.workflow.yaml)
- [approval-protocol.md](../workflows/_shared/approval-protocol.md)
- [approval-and-push-policy.md](./approval-and-push-policy.md)
