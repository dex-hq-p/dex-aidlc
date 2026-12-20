# Team AI Engineering

Shared Kiro configuration for AI agents supporting AIDLC analysis, design, development, testing, and delivery. Secrets and environment-specific settings MUST be stored outside this repository.

## Getting Started

1. Read [Project Design Overview](./docs/project-design-overview.md).
2. Select the appropriate agent and workflow for the task.
3. Configure MCP per [integrations/](./integrations/) and keep credentials outside the repo.
4. Provide a Task ID and confirm where to store step & skill outputs (default: `output/<TASK-ID>/`).
5. Never publish docs or push code without explicit user approval and destination.

## Structure

- `.kiro/agents/`: Specialized agent roles, tools, and boundaries.
- `.kiro/steering/`: Shared governance, security, and engineering conventions.
- `.kiro/hooks/`: Post-save lint reminders and one-time push approval gate.
- `.kiro/workflows/`: AIDLC workflow definitions and checkpoints.
- `.kiro/skills/`: Reusable domain and tooling procedures.
- `.kiro/templates/`: Analysis, Confluence, solution, approval, task note, steering, agent, hook, and skill templates.
- `profiles/`: Team-specific extensions.
- `output/`: Unified task & skill output folder (`output/<TASK-ID>/`, gitignored by default).

## Version

See [VERSION](./VERSION) and [CHANGELOG.md](./CHANGELOG.md).

## Safety

- Never commit secrets, tokens, PII, or unsanitized logs.
- Never push without explicit approval and target destination. See [approval-and-push-policy.md](./.kiro/steering/approval-and-push-policy.md).
- Push hooks are an additional local guardrail; always review commands and obtain explicit user confirmation.
