# Unified Output Directory

Default workspace location for all AI agent and skill outputs (gitignored by default; never store secrets, tokens, PII, or raw production data).

## Directory Layout

Group all artifacts for a task under `output/<TASK-ID>/` (or `output/_adhoc/` when no Task ID exists):

```text
output/
├── README.md
└── <TASK-ID>/
    ├── 01-analysis.md         # Analysis / codebase-scanner / jira-fetch
    ├── 02-solution.md         # Solution + Code-Edit Preview / design-pattern-suggest
    ├── 03-approval.md         # Phase 3 approval log
    ├── 04-implementation.md   # Implementation & test summary
    ├── 05-review.md           # Code review checklist report
    ├── 06-push-log.md         # Git push & Confluence publish log
    ├── bug-report.md          # bug-detection / bug-analysis output
    ├── ddd-model.md           # ddd-modeling draft output
    ├── eslint-report.md       # eslint-check report
    ├── performance-report.md  # performance-check report
    ├── query-analysis.md      # query-analyzer report
    ├── sonarqube-report.md    # sonarqube-run report
    └── sql-optimization.md    # sql-optimization report
```

Only share or commit outputs when explicitly requested by the developer.
