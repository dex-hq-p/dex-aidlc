# Evidence and Confidence Model

## Confidence

| Level | Meaning |
|---|---|
| `verified` | Direct source code, contract, configuration, deployment evidence or accountable-owner confirmation |
| `inferred` | Supported by evidence but not explicitly confirmed |
| `unknown` | Insufficient evidence |
| `deprecated` | Historically retained but not current |

## Evidence fields

Every important statement or relationship should include:

- `source_type`
- `source_ref`
- `locator`
- `commit_sha` when source code is involved
- `verified_by`
- `verified_at`
- `note`
