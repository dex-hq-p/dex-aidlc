---
name: query-analyzer
description: >
  Analyze SQL syntax, EXPLAIN ANALYZE execution plans, index usage, cardinality,
  and lock contention risks for the relational DB engine in project-ai-context/02-architecture/tech-stack.md.
---

# Query Analyzer

## 1. Purpose

Inspect PostgreSQL queries and `EXPLAIN (ANALYZE, BUFFERS)` plans to evaluate index effectiveness, sequential scans, and lock contention risks.

## 2. Scope and Boundaries

### In Scope
- Analyze `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY` clauses and execution plans (`Seq Scan`, `Index Scan`, `Bitmap Scan`, `Nested Loop`, `Hash Join`).
- Evaluate composite index leftmost-prefix usage and selectivity.
- Identify row/table lock risks in high-frequency transactions.

### Out of Scope
- Executing `UPDATE`/`DELETE` on live databases or guessing latencies without measurements.

## 3. Inputs and Preconditions

- SQL query, optional `EXPLAIN (ANALYZE, BUFFERS)` output, table DDL/index list, and `project-ai-context/02-architecture/tech-stack.md` (DB engine/version).

## 4. Execution Workflow

### Step 1: Syntax & Style Review
Check tables, filters, joins, uppercase SQL keywords, and flag `SELECT *`.

### Step 2: Access Path Analysis
Inspect `Seq Scan` vs `Index Scan` / `Bitmap Index Scan`, startup/total cost, and estimated vs actual rows.

### Step 3: Index & Cardinality Check
Verify composite index leftmost-prefix order and flag non-sargable predicates (e.g., `LOWER(col) = ...`).

### Step 4: Lock & Concurrency Check
Assess lock contention risk under concurrent transactions.

### Step 5: Recommendations
Provide rewritten SQL and/or safe `CREATE INDEX` DDL.

## 5. Tools and Integrations

- `read`: Inspect SQL schemas and `flyway-*` migrations.

## 6. Processing Rules and Guidelines

- Base findings on execution plans or algorithmic complexity; weigh write amplification of new indexes.
- Flag `Seq Scan` on large tables (> 100k rows) or unindexed foreign keys on joins.

## 7. Output and Artifacts

- Execution plan breakdown + optimized SQL / index DDL (saved to `output/<TASK-ID>/query-analysis.md` or `output/_adhoc/query-analysis.md` when file output is requested).

## 8. Quality and Validation

- [ ] Rewritten query preserves exact null/sort semantics; index names follow `database-design.md`.

## 9. Constraints and Safety

- Never run DDL/DML on production; never drop indexes without checking full DB workload.

## 10. Completion Criteria

Root cause of slow query identified with concrete optimization plan.

## 11. References and Resources

- [database-design.md](../../steering/database-design.md)
- [sql-optimization/SKILL.md](../sql-optimization/SKILL.md)
