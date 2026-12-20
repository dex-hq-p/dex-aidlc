---
inclusion: always
---

# Security Policy

## 1. Purpose

Enforce mandatory information security controls across AI-assisted analysis, design, coding, and testing to prevent data leaks, identity spoofing, injections (SQLi, XSS), and multi-tenant isolation breaches.

## 2. Scope

- **Applies to:** All agents, especially Backend, Full-Stack, Frontend, DBA, and DevOps Engineers.
- **Covers:** Java/Spring Boot, React/TypeScript, SQL queries, MCP configs, and task notes.
- **Excludes:** Dedicated penetration testing or AWS infrastructure security audits.
- **Dependencies:** Linked to `project-ai-context/_shared/security-standards.md` and `project-ai-context/02-architecture/security-architecture.md`.

## 3. Context

The system processes sensitive employee, payroll, tax, and benefit data in a Multi-Tenant architecture behind an Aggregation BFF layer. Every identity and authorization check MUST be enforced server-side.

## 4. Principles

- **Zero Trust & Server-Side Enforcement:** Never trust client-asserted headers or inputs; verify authN/authZ on the server.
- **Defense in Depth:** Enforce controls at Gateway, BFF, Domain Service, and Database layers.
- **Tenant Isolation:** Scope every business query and mutation by `tenant_id`.
- **Privacy by Design:** Mask PII and financial data in non-prod fixtures, logs, and notes.

## 5. Rules and Standards

### 5.1 Secrets Management

- **MUST:** Load secrets, passwords, keys, and tokens via environment variables or AWS Secrets Manager.
- **MUST NOT:** Hardcode secrets, JWT keys, or credentials in code, configs, git history, or `.kiro/settings/mcp.json`.
- **MUST NOT:** Write full tokens, session IDs, passwords, or bank accounts into logs or `output/<TASK-ID>/`.

### 5.2 Authentication, RBAC & Multi-Tenancy

- **MUST:** Verify signed JWTs at trusted gateway/edge layers.
- **MUST:** Enforce RBAC permissions before executing reads or state mutations.
- **MUST:** Filter by `tenant_id` in all database queries to preserve tenant isolation.
- **MUST NOT:** Trust identity headers (`X-User-Id`, `X-Tenant-Id`) unless originating from a verified internal trusted gateway per `project-ai-context/_shared/security-standards.md`.

### 5.3 Secure Coding & Injection Prevention

- **MUST:** Use parameterized queries / prepared statements / ORM bindings for 100% of SQL.
- **MUST:** Validate and sanitize all inputs at Controller/DTO boundaries.
- **MUST:** Encode outputs in React UI to prevent XSS.
- **MUST NOT:** Concatenate strings to construct SQL queries or shell commands.

## 6. Implementation Guidelines

- **Security Headers:** Enforce standard headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Strict-Transport-Security`) per `project-ai-context/_shared/security-standards.md`.
- **Log Sanitization:** Replace sensitive fields with `[REDACTED]` before pasting logs into prompts or notes.
- **Vulnerability Disclosure:** Report discovered vulnerabilities privately to the operator; never publish to open channels.

## 7. Examples

### 7.1 Good Example

```java
@Query("SELECT b FROM BenefitRequest b WHERE b.tenantId = :tenantId AND b.employeeId = :employeeId")
List<BenefitRequest> findRequestsByEmployee(
    @Param("tenantId") String tenantId,
    @Param("employeeId") String employeeId
);
```
*Why:* Parameterized named query prevents SQLi and enforces explicit `tenantId` scoping.

### 7.2 Bad Example

```java
String query = "SELECT * FROM benefit_request WHERE employee_id = '" + employeeId + "'";
return entityManager.createNativeQuery(query).getResultList();
```
*Why:* Direct SQL injection vulnerability and missing `tenant_id` isolation.

## 8. Constraints and Restrictions

- Never disable CSRF, CORS whitelists, or `SecurityFilterChain` for testing convenience.
- Never expose internal/admin endpoints publicly without gateway authentication.
- Never use real PII in test fixtures; use synthetic mock data.

## 9. Validation Checklist

- [ ] Zero API keys, secrets, or passwords in code or git config.
- [ ] 100% database queries use prepared statements or safe JPA bindings.
- [ ] All new endpoints enforce authorization (e.g., `@PreAuthorize`).
- [ ] API responses omit sensitive internal fields.
- [ ] Logs contain zero PII or token values.

## 10. References

- [security-standards.md](../../../project-ai-context/_shared/security-standards.md)
- [global-operating-rules.md](./global-operating-rules.md)
- [approval-and-push-policy.md](./approval-and-push-policy.md)
