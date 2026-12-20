---
name: git-operations
description: >
  Inspect Git status/diff, propose Conventional Commits, and run controlled
  git commit and git push after separate explicit approvals.
---

# Git Operations

## 1. Purpose

Safely inspect diffs, prepare Conventional Commits, and execute `git commit` / `git push` only after separate explicit user approvals.

## 2. Scope and Boundaries

### In Scope
- Inspect `git status`, `git diff`, branches, and remotes.
- Propose Conventional Commit messages and execute `git add`/`git commit` after commit approval.
- Execute exact `git push <remote> <branch>` after destination + push approval.

### Out of Scope
- Autonomous commit or push without explicit approval.
- Force push (`--force`, `--force-with-lease`), branch deletion, or history rewriting (`rebase`, `amend`, `reset --hard`) without explicit risk confirmation.
- Direct pushes to protected branches (`main`, `master`, `develop`).

## 3. Inputs and Preconditions

- Target `remote` (`origin`), `branch`, Conventional Commit message, file scope, and `../../steering/approval-and-push-policy.md`.

## 4. Execution Workflow

### Step 1: Inspect Status & Diff
Run `git status` and `git diff`; verify no merge conflicts or sensitive untracked files.

### Step 2: Request Commit Approval
Propose `<type>(<scope>): <description>` and ask user (in Vietnamese) to confirm commit message and file scope.

### Step 3: Commit
Stage approved files (`git add <files>`) and run `git commit -m "<approved message>"`.

### Step 4: Request Push Approval
Ask separately (in Vietnamese) for exact `remote`, `branch`, and push permission; verify marker `.kiro/local/push-approval.json` (TTL <= 10m) is created per `approval-and-push-policy.md`.

### Step 5: Push & Verify
Run exact `git push <remote> <branch>` (no `-u` or `-C` flags so `.kiro/hooks/before-git-push.json` validates 4 parts); log commit hash (`git rev-parse HEAD`), remote, branch, and timestamp.

## 5. Tools and Integrations

- `shell`: `git status`, `git diff`, `git add`, `git commit`, `git push`, `git rev-parse HEAD`.
- `read`: `.gitignore`, steering; `write`: push log note.

## 6. Processing Rules and Guidelines

- Commit approval != push approval; request both separately.
- Stop and warn if target branch is `main`/`master`/`develop` or conflicts exist.
- On non-fast-forward rejection -> report error and guide safe pull/rebase; never force push.

## 7. Output and Artifacts

- Actual commit hash, push verification output, and `output/<TASK-ID>/06-push-log.md` (in agreed output folder).

## 8. Quality and Validation

- [ ] Zero secrets/credentials staged; Conventional Commit format used; real `git push` exit code verified.

## 9. Constraints and Safety

- Strictly enforce `../../steering/approval-and-push-policy.md` and `../../hooks/before-git-push.json`.

## 10. Completion Criteria

Commit/push executed safely with real output logged, or safely aborted if user declines push.

## 11. References and Resources

- [approval-and-push-policy.md](../../steering/approval-and-push-policy.md)
- [security-policy.md](../../steering/security-policy.md)
- [before-git-push.json](../../hooks/before-git-push.json)
- [note-generator/SKILL.md](../note-generator/SKILL.md)
