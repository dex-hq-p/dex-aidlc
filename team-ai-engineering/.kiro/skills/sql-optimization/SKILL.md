---
name: sql-optimization
description: >
  Optimize SQL queries, design Composite/Partial/GIN indexes, rewrite inefficient
  predicates, and tune batch operations safely per the DB engine in project-ai-context/02-architecture/tech-stack.md.
---

# SQL Optimization

## 1. Purpose

Optimize PostgreSQL queries and index strategies while preserving 100% query semantics and balancing write overhead.

## 2. Scope and Boundaries

### In Scope
- Rewrite inefficient SQL (`IN` -> `EXISTS`, remove `SELECT *`, optimize `JOIN`).
- Design Composite (selectivity order), Partial, and GIN indexes.
- Optimize batch inserts/updates and assess write amplification.

### Out of Scope
- Altering business query results, running production benchmarks, or dropping indexes without workload verification.

## 3. Inputs and Preconditions

- Original SQL, optional `EXPLAIN (ANALYZE, BUFFERS)`, schema/index DDL, `project-ai-context/02-architecture/tech-stack.md`, and `database-design.md`.

## 4. Execution Workflow

### Step 1: Baseline Analysis
Check filter predicates, `NULL` behavior, `ORDER BY`, `LIMIT/OFFSET`, and root bottleneck (Seq Scan, disk Sort, Hash Join spill).

### Step 2: Query Rewriting
Replace `SELECT *` with needed columns (Index-Only Scan), convert `IN (SELECT ...)` to `EXISTS`/`JOIN`, tune CTE materialization.

### Step 3: Index Design
Order Composite Index by Leftmost Prefix (`=` columns before range `<`, `>`, `BETWEEN`); use Partial Indexes for skewed values (`WHERE status = 'PENDING'`).

### Step 4: Trade-off Assessment
Estimate index storage and `INSERT`/`UPDATE`/`DELETE` write impact.

### Step 5: Safe Rollout
Package index changes in safe Flyway migration (`CREATE INDEX CONCURRENTLY IF NOT EXISTS`) inside `flyway-<domain>` if separated.

## 5. Tools and Integrations

- `read`, `write` (migration scripts).

## 6. Processing Rules and Guidelines

- Optimized SQL MUST return identical results across all edge cases (nulls, sorting).
- Uppercase all SQL keywords; avoid extra indexes on > 80% write-heavy tables; never round `NUMERIC` balances.

## 7. Output and Artifacts

- Rewritten SQL, safe index DDL, and trade-off/expected-gain summary (saved to `output/<TASK-ID>/sql-optimization.md` or `output/_adhoc/sql-optimization.md` when file output is requested).

## 8. Quality and Validation

- [ ] Identical query results; `idx_{table}_{columns}` naming; zero destructive DDL.

## 9. Constraints and Safety

- Never benchmark on production; use `CONCURRENTLY` on large tables.

## 10. Completion Criteria

Validated optimization ready for DBA/Backend review.

## 11. References and Resources

- [database-design.md](../../steering/database-design.md)
- [query-analyzer/SKILL.md](../query-analyzer/SKILL.md)
- [dba.md](../../agents/dba.md)
