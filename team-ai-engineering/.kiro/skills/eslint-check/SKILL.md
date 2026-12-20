---
name: eslint-check
description: >
  Run scoped ESLint checks on changed frontend files (.ts/.tsx/.js/.jsx) and
  apply --fix only after explicit user approval.
---

# ESLint Check

## 1. Purpose

Run targeted ESLint checks on changed frontend files to catch lint/style issues without bulk-reformatting unrelated code.

## 2. Scope and Boundaries

### In Scope
- Identify changed `.ts`, `.tsx`, `.js`, `.jsx` files from diff.
- Verify ESLint config exists (`.eslintrc*`, `eslint.config.js`).
- Run `eslint <files>`; apply `--fix` ONLY with explicit user consent.

### Out of Scope
- Installing/configuring ESLint from scratch or linting the entire repo.
- Committing/pushing auto-fixed files without approval.

## 3. Inputs and Preconditions

- Changed file list, optional user `--fix` approval, Node.js + ESLint configured in repo, and `../../steering/react-typescript-conventions.md`.

## 4. Execution Workflow

### Step 1: Filter Changed Files
Extract `.ts`, `.tsx`, `.js`, `.jsx` from `git diff --name-only`; stop if none.

### Step 2: Verify ESLint Config
Check project root for ESLint config; report and stop if missing.

### Step 3: Run ESLint Check (No `--fix`)
Run `npx eslint <files>` and inspect errors/warnings.

### Step 4: Ask Before `--fix`
If fixable issues exist, ask the user (in Vietnamese) for explicit approval before running `npx eslint <files> --fix`.

### Step 5: Report
Summarize file count, errors/warnings, and fixed files; optionally save to `output/<TASK-ID>/eslint-report.md` (or `output/_adhoc/eslint-report.md`).

## 5. Tools and Integrations

- `shell`: `git diff`, `npx eslint`.
- `read`: ESLint config; `write`: optional lint report.

## 6. Processing Rules and Guidelines

- NEVER run `--fix` without explicit user confirmation.
- NEVER lint unrelated files or fabricate pass status.

## 7. Output and Artifacts

- Lint summary (exit code, errors, warnings) and optional `output/<TASK-ID>/eslint-report.md`.

## 8. Quality and Validation

- [ ] Output matches real `eslint` command exit code and counts.

## 9. Constraints and Safety

- Follow `../../steering/react-typescript-conventions.md` and `code-quality-standards.md`.

## 10. Completion Criteria

Changed files checked cleanly and reported truthfully.

## 11. References and Resources

- [react-typescript-conventions.md](../../steering/react-typescript-conventions.md)
- [code-quality-standards.md](../../steering/code-quality-standards.md)
- [note-generator/SKILL.md](../note-generator/SKILL.md)
