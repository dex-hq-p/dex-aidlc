# Kiro Specifications (Spec-Driven Development)

Storage for Kiro **Spec-Driven Development (SDD)** feature specifications.

## 1. Feature Spec Layout

Organize each feature or bugfix under `.kiro/specs/<feature-name>/`:

```text
.kiro/specs/<feature-name>/
├── requirements.md   # EARS-formatted requirements (or bugfix.md)
├── design.md         # Architecture, components, API contracts
└── tasks.md          # Sequential or parallel implementation tasks
```

## 2. Supported Workflows

1. **Requirements-First:** `requirements.md` -> `design.md` -> `tasks.md` -> Implementation.
2. **Design-First:** `design.md` -> `requirements.md` -> `tasks.md` -> Implementation (when strict architectural constraints apply).

## 3. EARS Syntax

Recommended acceptance criteria format in `requirements.md`:
- `WHEN [trigger/condition] THE SYSTEM SHALL [expected behavior]`
- `WHILE [system state] THE SYSTEM SHALL [maintained behavior]`
- `WHERE [feature/config] THE SYSTEM SHALL [specific behavior]`

## 4. `.kiro/specs/` vs `notes/<TASK-ID>/`

When starting a task, the AI asks where to store artifacts:

| Location | Best For | Git Tracking |
|---|---|---|
| `.kiro/specs/<feature-name>/` | Shared, long-lived feature specs (`requirements.md`, `design.md`, `tasks.md`) reviewed in the repo | Tracked (commit when approved) |
| `notes/<TASK-ID>/` | Task-scoped working notes (`01-analysis.md`, `02-solution.md`, `03-approval.md`, `04-push-log.md`) or offline fallback when not publishing to Confluence | Gitignored by default |

