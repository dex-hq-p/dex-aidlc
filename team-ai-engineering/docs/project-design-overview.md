# Project Design Overview

## 1. Goal

`team-ai-engineering` provides shared steering rules, agents, workflows, skills, and templates for AIDLC software delivery, prioritizing developer control, auditability, and team extensibility.

## 2. Component Architecture

```text
Developer
   |
   v
Orchestrator ----> Task Coordinator (approvals, notes, delivery)
   |
   +----> Solution Architect / DBA
   +----> Backend / Frontend / Full-stack
   +----> DevOps
   +----> Code Reviewer
   |
   +----> Steering + Workflows + Skills + Templates
   |
   +----> project-ai-context (loaded on demand)
   |
   +----> MCP integrations (only when configured and approved)
```

- **Agents:** Define roles, tool scopes, and boundaries.
- **Steering:** Enforce cross-cutting policies and conventions.
- **Workflows:** Define step order and human checkpoints.
- **Skills:** Provide on-demand specialist procedures.
- **Templates:** Standardize analysis, Confluence, solution, and audit artifacts.
- **Profiles:** Allow team-specific extensions without overriding baseline security/approval rules.
- **Integrations:** Document external tool setup; secrets stay outside the repo.

## 3. AIDLC Lifecycle

1. **Analyze:** Accept flexible inputs (text, images, verbal context, Jira); ask user to select an analysis template (or none) and artifact storage path; produce analysis.
2. **Confluence Check:** Once analysis is confirmed, ask whether to publish to Confluence (and which template to use, or none).
3. **Design & Code-Edit Preview:** Propose solution, trade-offs, and exact files/code sections to edit.
4. **Approve:** Wait for explicit developer approval of both solution and planned code edits.
5. **Implement:** Apply approved edits in small increments with targeted tests.
6. **Verify:** Run tests/linters and independent diff review.
7. **Deliver & Audit:** Request separate commit/push approvals; record audit trail in the agreed folder.

Silence, missing Task ID, missing destination, or unreviewed code-edit plans NEVER count as approval.

## 4. Push Gate & Notes Control

- **Docs:** Ask whether to publish to Confluence; require template choice (or none), Space Key/Page Title/URL, and explicit approval. Otherwise keep offline in user-selected storage (e.g., `notes/<TASK-ID>/`).
- **Code:** Request separate approval for `git commit` and `git push <remote> <branch>`.
- `.kiro/hooks/before-git-push.json` enforces single-use, time-bound approval via `.kiro/hooks/require_push_approval.py`.
- Hooks supplement—never replace—PR reviews, branch protection, or explicit developer confirmation.

## 5. `project-ai-context` Integration

Load `project-ai-context` progressively per task:
1. Overall architecture overview if system-wide context is needed.
2. Relevant domain/component `CONTEXT.md`.
3. Specific `rules.md`, dependencies, or runbooks strictly within task scope.

Verify actual workspace paths instead of assuming; never copy secrets or unrelated context into notes.

## 6. Multi-Team Extensions

- `.kiro/steering/` is the shared baseline.
- Teams add scoped conventions under `profiles/<team>/` without weakening security or approval policies.
- Document owner, scope, and overrides per profile; update `VERSION` and `CHANGELOG.md` for shared changes.

## 7. Boundaries & Assumptions

- This is a shared scaffold; MCP endpoints, permissions, lint commands, and release pipelines must be configured per environment.
- Agents MUST NOT self-approve, run production mutations, or fabricate missing facts.
