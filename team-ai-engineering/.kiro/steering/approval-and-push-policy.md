---
inclusion: always
---

# Approval and Push Policy

## 1. Purpose

Enforce strict human-in-the-loop control over external deliveries (Git remotes, Confluence pages) to prevent unreviewed code or sensitive internal docs from leaving local workspaces.

## 2. Scope

- **Applies to:** All agents, especially Task Coordinator, Backend, Frontend, Full-Stack, and DevOps Engineers.
- **Covers:** `git commit`, `git push`, PR creation, and Confluence MCP publishing.
- **Excludes:** Local artifact storage inside the user-selected folder (e.g., `notes/<TASK-ID>/`).
- **Dependencies:** Enforced by `.kiro/hooks/before-git-push.json` and `.kiro/hooks/require_push_approval.py`.

## 3. Context

To prevent unauthorized pushes, delivery uses a 2-layer Push Gate: explicit interactive approval (asked in Vietnamese) plus a technical Python `PreToolUse` hook validating a single-use local approval token.

## 4. Principles

- **Separation of Permissions:** `git commit` approval and `git push` approval are strictly separate; commit permission NEVER implies push permission.
- **Explicit Destination Required:** Every approval binds to an exact destination (`remote` + `branch` for Git; Space Key + Page Title/URL for Confluence).
- **Time-Bound Single-Use Token:** Push approval markers are valid once and expire within 10 minutes.
- **No Blanket Approval:** Approvals never carry over across tasks, branches, or subsequent pushes.

## 5. Rules and Standards

### 5.1 Confluence Publishing

- **MUST:** After the user confirms analysis/docs are ready, ask (in Vietnamese):
  - Whether to publish to Confluence.
  - Which template in `.kiro/templates/confluence/` to use (or no template).
  - Exact Space Key, Page Title (or target URL), and explicit publish approval.
- **MUST NOT:** Call Confluence MCP without explicit consent and concrete target metadata.
- **MUST:** Keep docs offline in the user-selected folder (default suggestion: `notes/<TASK-ID>/`) if declined, unanswered, or MCP is unconfigured.

### 5.2 Git Commit & Push Control

- **MUST:** After implementation and review pass, ask the user (in Vietnamese) separately for:
  1. Permission to create `git commit` for the reviewed diff.
  2. Exact target `remote` and `branch` (e.g., `origin feature/BENEFIT-102-childcare`).
  3. Explicit permission to execute `git push`.
- **MUST:** Create `.kiro/local/push-approval.json` ONLY after receiving all 3 confirmations, containing:
  - `task_id`, `approved_by` (from user), `approved_at` (ISO-8601 UTC), `expires_at` (ISO-8601 UTC, `<= approved_at + 10m`), `remote`, `branch`.
- **MUST NOT:** Run `git push` without a valid matching marker.

### 5.3 Audit Trail

- **MUST:** Record approval decisions (`03-approval.md`) and delivery logs (`04-push-log.md` / `06-push-log.md`) in the user-selected storage folder.
- **MUST NOT:** Store git credentials, tokens, or raw secrets in audit files.

## 6. Implementation Guidelines

1. Present `git diff --stat` and actual test results.
2. Ask separately for commit and push permissions (in Vietnamese).
3. Upon explicit approval with `remote` and `branch`, create `.kiro/local/push-approval.json`.
4. Execute `git commit`.
5. Execute exact `git push <remote> <branch>` (do NOT pass flags like `-u` or `-C` — `require_push_approval.py` strictly requires 4 tokens; the hook verifies and unlinks the marker atomically).
6. Verify exit code `0` and report actual `git rev-parse HEAD` hash.

## 7. Examples

### 7.1 Good Example

```bash
cat <<EOF > .kiro/local/push-approval.json
{
  "task_id": "BENEFIT-102",
  "approved_by": "hieutm",
  "approved_at": "2026-11-28T10:00:00Z",
  "expires_at": "2026-11-28T10:10:00Z",
  "remote": "origin",
  "branch": "feature/BENEFIT-102-childcare"
}
EOF
git push origin feature/BENEFIT-102-childcare
```
*Why:* Single-use marker matches exact remote/branch and expires in 10 minutes.

### 7.2 Bad Example

```bash
git push origin main
git push --force origin feature/BENEFIT-102
```
*Why:* Unapproved push / `--force` flag — blocked with exit code `2` by `require_push_approval.py`.

## 8. Constraints and Restrictions

- NEVER use `git push --force` or `git push --delete`.
- NEVER infer Git push permission from Confluence publish approval (or vice versa).
- If a push fails or the marker expires, ask the user again before creating a new marker.

## 9. Validation Checklist

- [ ] Commit and push permissions requested separately.
- [ ] Exact `remote` and `branch` confirmed before creating marker.
- [ ] `.kiro/local/push-approval.json` TTL <= 10 minutes.
- [ ] `require_push_approval.py` validated and consumed marker.
- [ ] Actual commit hash and destination logged in push log.

## 10. References

- [before-git-push.json](../hooks/before-git-push.json)
- [require_push_approval.py](../hooks/require_push_approval.py)
- [new-feature.workflow.yaml](../workflows/new-feature/new-feature.workflow.yaml)
- [approval-protocol.md](../workflows/_shared/approval-protocol.md)
- [global-operating-rules.md](./global-operating-rules.md)
