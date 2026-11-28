# System Map Views

Mermaid files in this folder are human-readable projections of the canonical graph data in `nodes.yaml` and `relationships.yaml`.

- Do not treat a Mermaid diagram as the source of truth.
- Update the canonical nodes/relationships first, then regenerate or reconcile the views.
- Label inferred or unknown relationships visibly.
- Keep diagrams scoped: one system overview, one domain/service view, one repository dependency view and optional API/event views.
- Avoid rendering all code symbols or methods in one diagram.
