# Analysis Templates

Templates for initial task analysis (supporting text descriptions, attached images/screenshots, or verbal task context).

## Agent Rules

1. At the start of analysis, scan `.md` files in this folder (excluding `README.md`).
2. **Ask the user (in Vietnamese):**
   - Pick a template from `.kiro/templates/analysis/`, **OR** choose **"no template"** (concise freeform analysis).
   - Confirm **where to store work steps and artifacts** (default suggestion: `notes/<TASK-ID>/` or `.kiro/specs/<TASK-ID>/`).

## Available Templates

| File | Best For |
|---|---|
| [`standard-analysis.md`](./standard-analysis.md) | New features, enhancements, or refactoring |
| [`bug-analysis.md`](./bug-analysis.md) | Bug or incident RCA from descriptions, screenshots, or logs |
