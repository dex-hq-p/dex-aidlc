# Team Profiles

Team-scoped extensions layered on top of baseline `.kiro/steering/` without relaxing security, approval, or push policies.

## How Agents Load Profiles

1. When a task maps to a team/domain (via Task ID, `project-ai-context/05-repositories/repository-catalog.yaml` owner, or user input), agents check `profiles/<team>/README.md` (e.g., `team-hr/`, `team-payment/`).
2. Read the team profile alongside `project-ai-context/03-domains/<domain>/CONTEXT.md`.
3. If any profile rule conflicts with `.kiro/steering/security-policy.md`, `global-operating-rules.md`, or `approval-and-push-policy.md`, baseline steering ALWAYS wins.

## Creating a Profile

Copy [`_profile-template/`](./_profile-template/README.md) into `profiles/<team-name>/` and document owner, owned domains/repos, and verified conventions.
