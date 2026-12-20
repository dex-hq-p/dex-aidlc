---
inclusion: auto
name: code-quality-standards
description: >
  Code quality, targeted linting, unit/integration testing, external scanner consent,
  and diff review severity tiers (CRITICAL/WARNING/INFO). Apply when writing, editing,
  testing, or reviewing code or SQL across the stacks in project-ai-context/02-architecture/tech-stack.md.
---

# Code Quality Standards

## 1. Purpose

Establish coding quality standards, targeted linting/testing practices, and structured diff review criteria to prevent technical debt and regressions.

## 2. Scope

- **Applies to:** Backend, Frontend, Full-Stack, DBA, and Code Reviewer agents.
- **Covers:** Application code, database scripts, automated tests, linters, and static-analysis scans per `project-ai-context/02-architecture/tech-stack.md`.
- **Excludes:** Server-side CI/CD quality gates.
- **Dependencies:** Works with `.kiro/hooks/after-file-edit.json` and `.kiro/skills/code-review-checklist/SKILL.md`.

## 3. Context

AI-generated edits must stay minimal, well-tested, and formatted locally without noisy repo-wide reformatting before commit.

## 4. Principles

- **Test-Backed Changes:** New behavior or bugfixes MUST include unit or integration tests.
- **Targeted & Efficient Checks:** Run linters/tests only on modified files/modules.
- **Zero Cosmetic Noise:** Respect existing code style; never bulk-reformat unrelated files.
- **Honest Verification Reporting:** Report actual command exit codes and outputs; never claim pass without running checks.

## 5. Rules and Standards

### 5.1 Formatting & Linting

- **MUST:** Run the project's configured linters on changed files (see `project-ai-context/02-architecture/tech-stack.md` and repo config).
- **MUST NOT:** Run repo-wide formatters for localized edits.
- **SHOULD:** Use `after-file-edit` hook to lint saved frontend files; run `--fix` ONLY after explicit user approval.

### 5.2 Automated Testing

- **MUST:** Write unit tests covering happy paths, edge cases, and exception handling.
- **MUST:** Run targeted tests for affected modules before reporting completion.
- **MUST NOT:** Skip, comment out, or weaken existing assertions to force a pass.
- **MUST NOT:** Claim "All tests passed" without verifying exit code `0`.

### 5.3 SonarQube & External Scanners

- **MUST:** Ask explicit user consent before running SonarQube or sending code externally.
- **MUST NOT:** Send secrets, internal tokens, or PII to external analysis services.

### 5.4 Diff Review

- **MUST:** Code Reviewer inspects diff for out-of-scope edits, hardcoded secrets, API breaking changes, null-safety gaps, and unclosed resources.

## 6. Implementation Guidelines

- **Targeted Tests:** Run the scoped backend/frontend test commands defined in `project-ai-context/02-architecture/tech-stack.md` and the repo manifest (e.g., `mvn test -Dtest=BenefitServiceTest` for Maven or `npm test src/components/BenefitCard.test.tsx` for JS/TS).
- **Review Severity Tiers:**
  - **CRITICAL:** Blocks merge/push (security bugs, logic defects, broken contracts).
  - **WARNING:** Should fix before merge (missing edge-case tests, naming issues).
  - **INFO:** Optional minor polish.

## 7. Examples

### 7.1 Good Example

```bash
mvn test -Dtest=ChildcareBenefitCalculatorTest
# Output: Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 (exit code 0)
```
*Why:* Scoped execution with factual output cited.

### 7.2 Bad Example

```text
Code looks clean and bug-free, so I skipped running the tests.
```
*Why:* Violates evidence-based verification.

## 8. Constraints and Restrictions

- Never push code with failing unit tests.
- Never disable TypeScript strict flags (`noImplicitAny`, `strictNullChecks`).
- Never add new external dependencies without Solution Architect / user approval.

## 9. Validation Checklist

- [ ] Modified files pass targeted lint checks with 0 errors.
- [ ] Unit tests added/updated for happy and failure paths.
- [ ] Targeted tests executed and passed with exit code `0`.
- [ ] Diff reviewed; debug logs and unused imports removed.
- [ ] Zero security or architectural violations.

## 10. References

- [code-review-checklist](../skills/code-review-checklist/SKILL.md)
- [eslint-check](../skills/eslint-check/SKILL.md)
- [global-operating-rules.md](./global-operating-rules.md)
