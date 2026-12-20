---
inclusion: fileMatch
fileMatchPattern: "**/*.sql"
---

# Database Design

## 1. Purpose

Standardize PostgreSQL schema design, SQL style, query optimization, and Flyway migrations across multi-tenant services and shared-DB batch jobs.

## 2. Scope

- **Applies to:** All SQL and Flyway migration files (`**/*.sql`).
- **Covers:** Naming, foreign keys, indexing, Flyway scripts (including separate `flyway-<domain>` repos), and query tuning.
- **Excludes:** App datasource wiring or AWS RDS infra.
- **Dependencies:** Works with DBA agent, `.kiro/skills/sql-optimization/SKILL.md`, and `.kiro/skills/query-analyzer/SKILL.md`.

## 3. Context

Relational database with row-level multi-tenancy (`tenant_id`); verify exact engine, version, and migration tool in `project-ai-context/02-architecture/tech-stack.md`. Schema changes must be backward-compatible because domain services and `jobs-*` batch repos often share the same database, and migrations may reside in dedicated `db-migration` repositories (check `project-ai-context/05-repositories/repository-catalog.yaml`).

## 4. Principles

- **Zero-Downtime Migration:** Preserve backward compatibility with running services and `jobs-*` batch jobs (Expand/Contract).
- **Tenant Isolation by Column:** Include `tenant_id` and appropriate indexes on all business tables.
- **Evidence-Based Indexing:** Index based on actual query plans, balancing write overhead.
- **Immutable Migration History:** Never edit Flyway migrations already applied to shared/prod environments.

## 5. Rules and Standards

### 5.1 SQL Naming & Style

- **MUST:** UPPERCASE all SQL keywords (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY`).
- **MUST:** Use `snake_case` for tables, columns, views, and indexes.
- **MUST:** Follow existing table naming conventions (e.g., `benefit_request`, `benefit_policy`).
- **MUST:** Name indexes `idx_{table}_{column(s)}` and unique constraints `uq_{table}_{column(s)}`.

### 5.2 Flyway Migration Standards

- **MUST:** Name files `V{version}__{description}.sql` (e.g., `V20261128_1000__create_benefit_request_table.sql`).
- **MUST NOT:** Run destructive `DROP TABLE`, `DROP COLUMN`, or direct column renames without multi-phase Expand/Contract rollout.
- **MUST:** Use `IF NOT EXISTS` guards where supported.

### 5.3 Indexing & Query Optimization

- **MUST:** Lead composite indexes with `tenant_id` for tenant-scoped queries (e.g., `(tenant_id, employee_id)`).
- **MUST NOT:** Use `SELECT *` in production queries or views.
- **MUST:** Prefer `EXISTS` over `IN` for large subquery checks.

## 6. Implementation Guidelines

- **Non-blocking indexes:** Use `CREATE INDEX CONCURRENTLY` on large production tables.
- **Foreign Keys:** Always index FK columns to prevent parent update/delete lock contention.
- **Money & Timestamps:** Use `NUMERIC(18, 4)` / `NUMERIC(18, 2)` (never `FLOAT`/`REAL`) and `TIMESTAMPTZ` normalized to UTC.

## 7. Examples

### 7.1 Good Example

```sql
-- V20261128_1100__create_benefit_request_table.sql
CREATE TABLE IF NOT EXISTS benefit_request (
    id VARCHAR(36) PRIMARY KEY,
    tenant_id VARCHAR(64) NOT NULL,
    employee_id VARCHAR(64) NOT NULL,
    policy_id VARCHAR(36) NOT NULL,
    amount NUMERIC(18, 2) NOT NULL DEFAULT 0.00,
    status VARCHAR(32) NOT NULL DEFAULT 'DRAFT',
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_benefit_request_tenant_ref UNIQUE (tenant_id, id)
);

CREATE INDEX IF NOT EXISTS idx_benefit_request_tenant_emp
ON benefit_request (tenant_id, employee_id, status);
```

### 7.2 Bad Example

```sql
create table benefitRequest ( -- bad: lowercase keywords, camelCase
    id int auto_increment,
    money float -- bad: float for money, missing tenant_id
);
drop table old_benefits; -- bad: destructive DDL
```

## 8. Constraints and Restrictions

- Never generate `DROP DATABASE`, `TRUNCATE TABLE`, or unapproved `DROP TABLE`.
- Never bypass FK constraints without written architectural approval.
- Every `UPDATE`/`DELETE` in migrations MUST include an explicit `WHERE` clause.

## 9. Validation Checklist

- [ ] Migration follows `V{version}__{description}.sql` and targets the right `flyway-<domain>` repo if separated.
- [ ] All SQL keywords are UPPERCASE; identifiers are `snake_case`.
- [ ] Business tables include `tenant_id` and supporting indexes.
- [ ] Monetary fields use `NUMERIC`/`DECIMAL`; timestamps use `TIMESTAMPTZ`.

## 10. References

- [tech-stack.md](../../../project-ai-context/02-architecture/tech-stack.md)
- [sql-optimization skill](../skills/sql-optimization/SKILL.md)
- [query-analyzer skill](../skills/query-analyzer/SKILL.md)
- [security-policy.md](./security-policy.md)
