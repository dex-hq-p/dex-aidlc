---
name: spring-boot
description: >
  Develop and test Spring Boot services (pinned versions in project-ai-context/02-architecture/tech-stack.md)
  using 4-layer architecture (Controller, Service, Repository, Entity), @Transactional, RBAC, and unit tests.
---

# Spring Boot Development

## 1. Purpose

Guide implementation and testing of Spring Boot backend services (checking `project-ai-context/02-architecture/tech-stack.md` for pinned JDK, Spring Boot, mapper, and test tool versions) with strict layering, transaction safety, and RBAC enforcement.

## 2. Scope and Boundaries

### In Scope
- REST Controllers with Jakarta `@Valid`, Service layer with `@Transactional`, Spring Data JPA Repositories.
- Independent DTO <-> Entity mappers (MapStruct/custom) and `@RestControllerAdvice` error handling.
- JUnit 5 + Mockito unit tests.

### Out of Scope
- Frontend React code, autonomous DB schema changes (coordinate `flyway-*`), or autonomous git commit/push.

## 3. Inputs and Preconditions

- Approved `02-solution.md` + Code-Edit Preview, DTO/DB schemas, Task ID, `project-ai-context/02-architecture/tech-stack.md`, and `spring-boot-conventions.md` + `security-policy.md`.

## 4. Execution Workflow

### Step 1: DTOs & Validation
Create Request/Response DTOs separate from Entities; add `@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Pattern`; use `BigDecimal` for all money/rate fields.

### Step 2: Repository & Entity
Verify JPA Entity includes `tenantId`; define parameterized `JpaRepository` queries.

### Step 3: Service Layer
Use `@RequiredArgsConstructor`, `@Transactional(readOnly = true)` / `@Transactional`, `@PreAuthorize`, and domain exceptions.

### Step 4: Controller Layer
Build versioned `@RestController` calling Service only with `@Valid` DTOs (never inject Repository).

### Step 5: Unit Tests & Targeted Run
Write JUnit 5 + Mockito tests and run `mvn test -Dtest=<TargetServiceTest>` (verify exit code `0`).

## 5. Tools and Integrations

- `read`, `write`, `shell` (`mvn test`).

## 6. Processing Rules and Guidelines

- Enforce `Controller -> Service -> Repository -> Entity`; never return `Entity` from API; never use `@Autowired` field injection.
- Use `BigDecimal.compareTo()` and `setScale()` for monetary math.

## 7. Output and Artifacts

- Java DTOs, Services, Controllers, Exceptions, `*Test.java`, and Maven test output.

## 8. Quality and Validation

- [ ] Methods <= 30 lines, Cyclomatic complexity <= 10; 100% `BigDecimal` for money; targeted `mvn test` passes (`exit code 0`).

## 9. Constraints and Safety

- Never hardcode secrets, concatenate native SQL, or commit/push autonomously.

## 10. Completion Criteria

Backend code compiles and all targeted unit tests pass.

## 11. References and Resources

- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
- [security-policy.md](../../steering/security-policy.md)
- [code-quality-standards.md](../../steering/code-quality-standards.md)
