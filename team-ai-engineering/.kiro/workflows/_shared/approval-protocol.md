# Approval Protocol

## Checkpoints

| Checkpoint | Required Question / Evidence (Ask user in Vietnamese) | If Not Approved |
|---|---|---|
| Input & Analysis Template | Ask user to pick a template in `.kiro/templates/analysis/` (or **no template**) and **where to store step artifacts** (`notes/<TASK-ID>/`, `.kiro/specs/<TASK-ID>/`, or custom path) | Do not write files before user choice |
| Confluence Publish & Template | After user confirms analysis is solid: ask whether to publish to Confluence, template choice in `.kiro/templates/confluence/` (or none), plus Space Key / Page Title / URL | Keep offline in agreed folder |
| Solution & Code-Edit Preview | Finalize solution and list **exact files and code sections to modify**; require explicit `APPROVED` | **Do NOT edit source code** |
| Push Code | Explicit approval + exact `remote` and `branch` (separate from commit approval) | Do not create push marker or run `git push` |
| Production / External Change | Explicit scope, impact, and separate operator approval | Stop and escalate to operator |

Approvals never carry over across tasks, systems, artifacts, or pushes. Record actual approver and timestamp; never fabricate metadata.
