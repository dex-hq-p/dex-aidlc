# Context Change Management

## Ownership

- Each domain should have an accountable business owner.
- Each service/repository should have an accountable technical owner.
- Shared architecture and glossary changes should have a designated reviewer.
- Unknown ownership must be recorded as `TBD`, not guessed.

## Change workflow

1. Identify the affected context records and graph edges.
2. Inspect authoritative source material.
3. Update the smallest relevant set of files.
4. Add or update evidence and verification metadata.
5. Validate IDs, references, relationships and diagrams.
6. Request owner review for business-rule or ownership changes.
7. Mark records with an appropriate status.

## Change constraints

- Do not overwrite existing content wholesale when a focused update is possible.
- Do not infer business rules from implementation alone.
- Do not add dependencies without evidence.
- Do not delete historical information without an approved reason; use `deprecated` where appropriate.
- Keep generated views separate from curated source records.
- Never store secrets, credentials, personal data or production payloads.

## Freshness

Where relevant, record repository commit SHA and last verification timestamp. A code-derived relationship becomes stale when its evidence commit is older than the current repository commit; flag it for revalidation rather than silently treating it as current.
