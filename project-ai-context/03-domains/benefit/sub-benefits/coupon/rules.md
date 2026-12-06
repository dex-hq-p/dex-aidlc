# Rules: Coupon

## Application Rules

- Verify coupon eligibility conditions in source code and approved business specs.
- **Sign Convention Warning:** Per design notes, check amount sign conventions carefully—DB records may store negative values. NEVER flip signs or reinterpret values without checking `flyway-benefit` schema, queries, and existing tests.

## Unverified Items

- Entity/schema and sign conventions for every monetary column.
- Validity conditions, usage limits, and expired coupon handling.
- `/apply` API contract.
