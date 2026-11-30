# Naming Conventions

## Stable IDs

Use prefixed, lowercase, kebab-case identifiers:

- `repo:<name>`
- `component:<name>`
- `service:<name>`
- `domain:<name>`
- `module:<name>`
- `integration:<name>`
- `data-store:<name>`
- `flow:<name>`
- `adr:<number>`

IDs describe stable concepts and should not change with repository folders or package names.

## Names

Use product or business names for domain and flow records.
Use repository or deployable names for repository and service records.
Do not infer a bounded context from a repository name.
