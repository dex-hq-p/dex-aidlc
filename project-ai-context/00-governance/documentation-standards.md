# Documentation Standards

## Entity records

Every domain, component and repository record should contain:

- stable ID;
- purpose and scope;
- owner or `TBD`;
- status;
- sources;
- open questions;
- evidence for important claims.

## IDs

Use lowercase, hyphen-separated names:

- `repo:<name>`
- `service:<name>`
- `domain:<name>`
- `subdomain:<name>`
- `module:<name>`
- `api:<name>`
- `database:<name>`
- `infrastructure:<name>`

IDs are stable and must not be renamed because of a repository folder or package name.

## Evidence

Reference evidence using repository-relative paths and, when available, commit SHAs.
Do not cite generated output or another AI summary as the primary source.

## Graph

Canonical nodes and edges are defined in `07-system-map/nodes.yaml` and
`07-system-map/relationships.yaml`. Mermaid views may be generated or curated from those records.

## Documentation boundaries

- Markdown explains and links.
- YAML stores machine-readable inventory and relationships.
- Mermaid communicates architecture visually.
- Source code remains the detailed implementation source.
