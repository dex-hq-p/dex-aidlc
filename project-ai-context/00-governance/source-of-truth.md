# Source of Truth and Evidence Policy

## Authority order

Use the source appropriate to the claim:

1. Approved business policy, product requirement or explicit decision by the accountable business owner for business rules.
2. Approved architecture decision records and system design documents for intended architecture.
3. Actual source code, OpenAPI/event schemas, database migrations and deployment configuration for current implementation facts.
4. Operational dashboards, logs and incident records for observed runtime behavior.
5. `project-ai-context` summaries for discoverability and curated context; verify critical claims against the underlying source.
6. Inference from naming, folder layout or conventions is not authoritative evidence.

If sources conflict, record the conflict and its impact. Do not silently choose one.

## Evidence format

Every material graph relationship and implementation claim should include:

- `source_type`: code, api_spec, schema, config, approved_doc, owner_confirmation, operational_record, or other.
- `source_ref`: repository-relative path or stable document reference.
- `locator`: symbol, endpoint, section, topic, table or line range where available.
- `commit_sha`: for source-code evidence when available.
- `verified_by` and `verified_at`: when a human or agent verification is recorded.

## Status semantics

- `verified`: evidence directly supports the claim, or an accountable owner confirmed it.
- `inferred`: plausible relationship/interpretation that requires confirmation.
- `unknown`: insufficient evidence.
- `deprecated`: no longer valid for current work.

Do not promote `inferred` to `verified` without additional evidence or owner confirmation.
