# Kiro Hooks Subsystem

Event-driven **Kiro Hooks v1** guardrails and automation triggers for the workspace.

## 1. Active Hooks

| Hook | File | Trigger | Matcher | Action | Purpose |
|---|---|---|---|---|---|
| **Git Push Approval Gate** | [`before-git-push.json`](./before-git-push.json) | `PreToolUse` | `shell` | `command` (`python3 .kiro/hooks/require_push_approval.py`) | Block `git push` unless a valid single-use marker exists at `.kiro/local/push-approval.json`. |
| **ESLint after File Save** | [`after-file-edit.json`](./after-file-edit.json) | `PostFileSave` | `\.(ts\|tsx\|js\|jsx)$` | `agent` | Run ESLint check on saved frontend file; ask approval before `--fix`. |

## 2. Push Approval Gate Mechanism

- **Validator script:** [`require_push_approval.py`](./require_push_approval.py)
- **Marker file:** `.kiro/local/push-approval.json` (gitignored, single-use, <=10 min TTL).
- **Required fields:** `task_id`, `approved_by`, `approved_at` (ISO-8601), `expires_at` (ISO-8601), `remote`, `branch`.
- **Blocking behavior:** Missing, expired, mismatched, or malformed commands (`-u`, `-C`, chaining) exit with code `2` so Kiro blocks execution.

## 3. Authoring New Hooks

1. Base template: [`.kiro/templates/hook-template.json`](../templates/hook-template.json).
2. Prompt template: [`.kiro/templates/prompts/author-hook-prompt-template.md`](../templates/prompts/author-hook-prompt-template.md).
3. Place at `.kiro/hooks/<kebab-case>.json` per Kiro Hooks v1 (`timeout` at `hooks[]` item level, sibling to `action`).

## 4. Safety Principles

- Local hooks supplement—never replace—server-side PR reviews and branch protection.
- Use `command` actions for deterministic checks with explicit `timeout`; use `agent` actions for reasoning/reminders.
