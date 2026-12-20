---
inclusion: fileMatch
fileMatchPattern: "**/*.java"
---

# Spring Boot Conventions

## 1. Purpose

Define mandatory layered architecture, DTO isolation, transaction, security, and testing conventions for Spring Boot backend services (see `project-ai-context/02-architecture/tech-stack.md` for pinned JDK, Spring Boot, and build tool versions).

## 2. Scope

- **Applies to:** All Java source files (`**/*.java`) in backend modules.
- **Covers:** Layering, REST DTOs, global exception handling, method security, `@Transactional`, and Spring Data JPA.
- **Excludes:** Frontend code or cloud deployment configs.
- **Dependencies:** `security-policy.md` and `.kiro/skills/spring-boot/SKILL.md`.

## 3. Context

Backend services using Spring Boot (pinned JDK/framework versions in `project-ai-context/02-architecture/tech-stack.md`) are organized around DDD bounded contexts with strict 4-layer separation: `Controller -> Service -> Repository -> Entity`.

## 4. Principles

- **Layered Isolation:** Controllers never inject Repositories; Entities never leak in API responses.
- **Service-Layer Transactions:** Place `@Transactional` on Service methods only, never Controller or Repository.
- **DTO Separation:** Keep Request DTOs, Response DTOs, and JPA Entities distinct via MapStruct or explicit mappers.
- **Fail-Fast Exceptions:** Throw domain-specific exceptions handled centrally via `@RestControllerAdvice`.

## 5. Rules and Standards

### 5.1 Layering

- **MUST:** Follow the 4-layer structure:
  - `controller`: Parse HTTP requests, validate (`@Valid`), call Service, return Response DTO.
  - `service`: Business logic, `@Transactional` boundaries, authorization checks.
  - `repository`: Spring Data JPA queries only.
  - `entity`: JPA entity mappings only.
- **MUST NOT:** Inject `Repository` into `Controller` or expose `Entity` in REST endpoints.

### 5.2 Transactions & Financial Precision

- **MUST:** Annotate read-only service methods with `@Transactional(readOnly = true)`.
- **MUST:** Annotate write service methods with `@Transactional`.
- **MUST:** Use `BigDecimal` for all currency, allowance, tax, wage, and rate fields; NEVER `double` or `float`.

### 5.3 Security & Exceptions

- **MUST:** Guard business endpoints/methods with `@PreAuthorize`.
- **MUST:** Extend `RuntimeException` for domain exceptions (e.g., `BenefitNotFoundException`, `IneligibleEmployeeException`).
- **MUST:** Map exceptions centrally in `GlobalExceptionHandler` with consistent error code, status, timestamp, and message.

## 6. Implementation Guidelines

- **Lombok:** Use `@RequiredArgsConstructor` for constructor injection (never `@Autowired` field injection). Avoid `@Data` on JPA Entities; use `@Getter`/`@Setter`.
- **DTO Validation:** Apply Jakarta Validation (`@NotNull`, `@NotBlank`, `@Size`, `@Min`) on Request DTOs.
- **Testing:** JUnit 5 + Mockito for Service unit tests; `@WebMvcTest` for Controllers; `@DataJpaTest` for custom repository queries.

## 7. Examples

### 7.1 Good Example

```java
@Service
@RequiredArgsConstructor
public class BenefitServiceImpl implements BenefitService {

    private final BenefitRequestRepository requestRepository;
    private final BenefitMapper benefitMapper;

    @Override
    @Transactional
    @PreAuthorize("hasRole('EMPLOYEE')")
    public BenefitResponseDTO submitRequest(BenefitCreateRequestDTO dto, String tenantId) {
        if (dto.getAmount().compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidBenefitAmountException("Amount must be positive");
        }
        BenefitRequest entity = benefitMapper.toEntity(dto);
        entity.setTenantId(tenantId);
        entity.setStatus(RequestStatus.SUBMITTED);
        return benefitMapper.toResponseDTO(requestRepository.save(entity));
    }
}
```

### 7.2 Bad Example

```java
@RestController
public class BadBenefitController {
    @Autowired // bad: field injection
    private BenefitRequestRepository repo; // bad: controller accesses repo directly

    @PostMapping("/submit")
    public BenefitRequest submit(@RequestBody BenefitRequest request) { // bad: Entity exposed, no @Valid/@PreAuthorize
        return repo.save(request);
    }
}
```

## 8. Constraints and Restrictions

- Never concatenate strings into native SQL; use parameterized JPQL or Criteria queries.
- Never leak stack traces or SQL errors in API responses.
- Keep methods <= 30 lines and Cyclomatic complexity <= 10.

## 9. Validation Checklist

- [ ] Strict `Controller -> Service -> Repository -> Entity` layering.
- [ ] Constructor injection only (no `@Autowired` fields).
- [ ] `BigDecimal` used for all monetary fields.
- [ ] Jakarta validation + `@PreAuthorize` applied.
- [ ] JUnit 5 + Mockito unit tests included.

## 10. References

- [tech-stack.md](../../../project-ai-context/02-architecture/tech-stack.md)
- [architecture-overview.md](../../../project-ai-context/02-architecture/architecture-overview.md)
- [spring-boot skill](../skills/spring-boot/SKILL.md)
- [security-policy.md](./security-policy.md)
