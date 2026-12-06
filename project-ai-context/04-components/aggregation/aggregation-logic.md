# Aggregation Logic: Aggregation

## Data Sources

| Domain | Expected Role | Status |
|---|---|---|
| Benefit | Employee benefit data | Verify endpoint and schema |
| Wage | Payroll/wage data | Verify endpoint and schema |
| Authen | Identity/authentication claims | Verify responsibility and schema |

## Aggregation Rules

- Merge/format payloads for Frontend display per BFF contract.
- Compute display totals strictly from domain-verified data and rules; never duplicate core domain logic in BFF.
- Cross-check DTO schemas, missing-field handling, and date formats against active code/tests.
