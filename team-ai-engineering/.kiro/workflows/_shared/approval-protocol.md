# Approval Protocol

## Checkpoints

| Checkpoint | Required Question / Evidence (Ask user in Vietnamese) | If Not Approved |
|---|---|---|
| Unclear Info / Ambiguity (Any Step) | Stop immediately when requirements, scope, business rules, or tech details are unclear; list concrete questions, options, and `UNVERIFIED` gaps | **Do NOT guess or proceed** until user clarifies |
| Input & Analysis Template (Before Phase 1) | Ask user to confirm Task ID, pick a template in `.kiro/templates/analysis/` (or **no template**), and **where to store step & skill outputs** (default: `output/<TASK-ID>/`, or `.kiro/specs/<TASK-ID>/` / custom path) | Do not write files before user choice |
| Analysis Confirmation (End of Phase 1) | Present analysis summary, impact scope, `UNVERIFIED` items, and open questions; require explicit user confirmation that analysis/scope is finalized | **Do NOT move to Phase 2 (Design/Solution)** |
| Confluence Publish & Template | After user confirms analysis is finalized: ask whether to publish to Confluence, template choice in `.kiro/templates/confluence/` (or none), plus Space Key / Page Title / URL | Keep offline in agreed folder |
| Solution & Code-Edit Preview (Phase 3) | Present solution options/trade-offs and list **exact files and code sections to modify**; require explicit `APPROVED` | **Do NOT edit source code** |
| Push Code (Phase 6) | Explicit approval + exact `remote` and `branch` (separate from commit approval) | Do not create push marker or run `git push` |
| Production / External Change | Explicit scope, impact, and separate operator approval | Stop and escalate to operator |

Approvals never carry over across steps, tasks, systems, artifacts, or pushes. Record actual approver and timestamp; never fabricate metadata.
