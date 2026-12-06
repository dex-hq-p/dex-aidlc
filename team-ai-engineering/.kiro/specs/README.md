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
