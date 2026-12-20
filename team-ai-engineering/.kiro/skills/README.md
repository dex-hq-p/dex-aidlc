# Skill Catalog

Skills are loaded per agent on demand to keep context focused. Custom agents declare needed skills via `skill://.kiro/skills/.../SKILL.md` in `resources`; never load the entire catalog for every task.

When a skill writes a file report or artifact, save it inside `output/<TASK-ID>/` (or `output/_adhoc/` if no Task ID exists) unless the user specifies another directory.
