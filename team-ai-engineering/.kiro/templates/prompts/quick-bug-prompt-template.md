# Quick Prompt Template: Focused Bug Triage

> **Usage:** Copy this 5-line prompt into a **fresh Kiro session** and fill in `[...]` so AI pinpoints the root cause without rambling or scanning unrelated repos.

```text
Task ID: [TASK-ID]
Repo & Entry Point: [e.g., attendance/ — POST /api/v1/checkin or Job X]
Expected vs Actual: [Expected A, actual B]
Evidence (15–20 sanitized lines): [Error snippet / payload / attached screenshot]

Rules:
- Trace ONLY this vertical call path (do not scan unrelated modules or suggest refactoring).
- Reply in Vietnamese in <= 15 lines with:
  1. Top 1–2 root causes/hypotheses with exact `file:line` evidence.
  2. Minimal Code-Edit Preview (do NOT edit files yet).
  3. At most 2 specific questions if evidence is missing.
```
