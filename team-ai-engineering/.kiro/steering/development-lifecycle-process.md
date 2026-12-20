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

- **Ask & Confirm at Every Step:** At any step, if requirements, scope, or technical facts are unclear, STOP and ask the user first. Always confirm template choice, storage path, analysis findings, Confluence publish, solution + code-edit preview, and delivery actions before executing.
- **Spec-First, Code-Later:** Never edit code before solution design and code-edit preview are approved.
- **Small Atomic Increments:** Keep changes minimal, isolated, and regression-tested.
- **Strict Boundary Preservation:** Never alter behavior or API contracts outside the assigned Task ID.

## 5. Rules and Standards

### 5.1 7 AIDLC Phases

- **MUST:** Execute phases sequentially:
  1. **Phase 1 - Analyze:** Accept flexible inputs (text descriptions, images/screenshots, verbal task context, or Jira). Before writing files, **ask the user (in Vietnamese)**:
     - Which template in `.kiro/templates/analysis/` to use (or **no template**).
     - Where to store step & skill outputs (default: `output/<TASK-ID>/`, or `.kiro/specs/<TASK-ID>/` / custom path).
     - Any immediate clarifying questions if the input is ambiguous.
     Load `project-ai-context/`, scan code, and write the analysis (marking gaps as `UNVERIFIED`). Present a concise summary + all open questions / `UNVERIFIED` items and **STOP for explicit user confirmation** that the analysis and scope are finalized. Only AFTER confirmation, **ask** whether to publish to **Confluence** (and which template in `.kiro/templates/confluence/` to use, or none) before moving to Phase 2.
  2. **Phase 2 - Design & Code-Edit Preview:** Based on the user-confirmed analysis, Solution Architect proposes architecture, data/API changes, alternatives/trade-offs (asking user to pick if multiple viable options exist), and test strategy per `.kiro/templates/custom/solution-template.md`, including an **Exact Code-Edit Preview** (every file, method/block, current -> planned change) for user review before touching code.
  3. **Phase 3 - Checkpoint Approval:** Mandatory stop. Wait for explicit user `APPROVED` confirmation on both the solution and the planned code edits; log per `.kiro/templates/custom/approval-template.md`.
  4. **Phase 4 - Implement:** After approval, implement only the reviewed and approved edits. If any unclear case or unexpected code constraint arises during implementation, **STOP and ask the user** before proceeding.
  5. **Phase 5 - Verify:** Run targeted tests/linters; Code Reviewer audits diff against checklist.
  6. **Phase 6 - Deliver:** Report test results; ask about Confluence update (with template choice) if applicable; request separate commit and push approvals.
  7. **Phase 7 - Audit:** Save full step logs in the user-selected storage folder.

### 5.2 Interactive Gates & Checkpoint Approval

- **MUST:** Stop and ask the user whenever anything is unclear at any phase; never guess or silently auto-advance between phases:
  1. **Before Phase 1 (Intake):** Confirm Task ID, analysis template choice (`.kiro/templates/analysis/` or none), storage path, and resolve initial input ambiguities.
  2. **After Phase 1 (Analysis Confirmation):** Present analysis summary, impact scope, and `UNVERIFIED` / open questions; wait for explicit user confirmation **before** advancing to Phase 2 (and ask Confluence publish + template in `.kiro/templates/confluence/` or none).
  3. **After Phase 2 / Phase 3 (Solution & Code-Edit Preview):** Present solution options/trade-offs and exact **files and code sections to modify**; wait for explicit `APPROVED` before editing code.
  4. **During Phase 4 & 5 (Implement & Verify):** Stop and ask if unexpected behavior or design drift occurs; confirm execution plan if any step changed.
  5. **Phase 6 (Delivery):** Request separate explicit approvals for Confluence publish, `git commit`, and `git push <remote> <branch>`.
- **MUST:** Stop all source code edits at Phase 3 until explicit `APPROVED` is received.
- **MUST NOT:** Treat silence, generic "continue", or doc revision requests as approval to advance or modify code.

## 6. Implementation Guidelines

- **Design drift during coding:** If Phase 4 uncovers required design/API changes, STOP coding, update the solution + code-edit preview, and re-seek Phase 3 approval.
- **Incremental testing:** Add/update tests alongside code changes.
- **Small bugfixes/refactors:** May streamline analysis/design docs, but MUST still confirm storage path and show exact code sections to edit before modifying source.
- **Fresh Session on Phase Transition (Token Optimization):** Once Phase 3 is `APPROVED` (before Phase 4 implementation, and before Phase 5 review on large tasks), recommend starting a **fresh Kiro session** and provide a concise copy-paste handoff prompt referencing only `Task ID`, `<output_dir>/02-solution.md`, and target file paths so Phase 4 does not carry Phase 1–2 discovery history.
- **Context Bloat Guard:** If a single session exceeds ~10–15 turns or starts drifting, summarize current state into `<output_dir>/` and recommend starting a fresh session (or compacting history).
- **Focused Bug Triage (Anti-Rambling):** For bug investigation, trace strictly ONE vertical call chain from entry point (`Controller`/`Consumer`/`Job` -> `Service` -> `Repository`/`flyway-*`). Present at most 2–3 ranked causes with exact `file:line` evidence (`HYPOTHESIS` if unverified), keep chat summary <= 15 lines (cause, minimal Code-Edit Preview with zero unrelated refactoring, and <= 2 concrete questions if evidence is missing).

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
- [ ] Fresh-session handoff prompt provided at Phase 3 -> Phase 4 transition when needed.
- [ ] Targeted unit tests executed and passing.

## 10. References

- [project-design-overview.md](../../docs/project-design-overview.md)
- [new-feature.workflow.yaml](../workflows/new-feature/new-feature.workflow.yaml)
- [approval-protocol.md](../workflows/_shared/approval-protocol.md)
- [approval-and-push-policy.md](./approval-and-push-policy.md)
