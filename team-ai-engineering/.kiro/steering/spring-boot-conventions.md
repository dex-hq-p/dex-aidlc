---
inclusion: fileMatch
fileMatchPattern: "**/*.java"
---

# Spring Boot Conventions

## 1. Purpose

Xác lập các quy chuẩn thiết kế, cấu trúc tầng và tiêu chuẩn lập trình bắt buộc khi phát triển và bảo trì các dịch vụ backend viết bằng Java 17 và Spring Boot 3.x. Đảm bảo tính nhất quán về kiến trúc, an toàn giao dịch, kiểm soát phân quyền và khả năng mở rộng của hệ thống.

## 2. Scope

- **Áp dụng cho:** Tất cả các tệp tin mã nguồn Java (`**/*.java`) thuộc các module backend của dự án.
- **Phạm vi kỹ thuật:** Kiến trúc phân tầng, định nghĩa REST API DTOs, xử lý ngoại lệ toàn cục, bảo mật phương thức, quản lý giao dịch và truy cập cơ sở dữ liệu qua Spring Data JPA.
- **Loại trừ:** Không áp dụng cho mã nguồn frontend (TypeScript/React) hoặc cấu hình triển khai hạ tầng.
- **Quan hệ phụ thuộc:** Tuân thủ các nguyên tắc tại `security-policy.md` và kỹ năng tại `.kiro/skills/spring-boot/SKILL.md`.

## 3. Context

Hệ thống backend được xây dựng trên nền tảng Java 17 và Spring Boot 3.x theo mô hình Modular Monolith định hướng Domain-Driven Design (DDD). Mọi luồng xử lý dữ liệu phải tuân thủ nghiêm ngặt mô hình 4 tầng truyền thống: Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ Entity.

## 4. Principles

- **Layered Architecture Isolation:** Tách biệt rõ ràng trách nhiệm giữa các tầng; Controller không gọi trực tiếp Repository; Entity không được trả trực tiếp ra API.
- **Transaction Boundary at Service Layer:** Quản lý giao dịch (@Transactional) được đặt tại tầng Service; không đặt tại Controller hay Repository.
- **DTO Separation:** Tách biệt rạch ròi giữa Request DTO, Response DTO và Persistence Entity; sử dụng MapStruct hoặc mapper rõ ràng.
- **Fail-Fast with Global Exception Handling:** Ném ngoại lệ nghiệp vụ cụ thể và xử lý tập trung qua `@ControllerAdvice` / `@RestControllerAdvice`.

## 5. Rules and Standards

### 5.1 Kiến trúc Phân tầng và Trách nhiệm (Layering Standards)

- **MUST:** Tổ chức mã nguồn theo 4 tầng chuẩn:
  - `controller`: Tiếp nhận HTTP request, validate dữ liệu đầu vào (@Valid), gọi service và trả về Response DTO.
  - `service`: Chứa 100% logic nghiệp vụ, quản lý ranh giới giao dịch (@Transactional), kiểm tra điều kiện phân quyền.
  - `repository`: Giao tiếp cơ sở dữ liệu qua Spring Data JPA; chỉ thực hiện truy vấn dữ liệu.
  - `entity`: Định nghĩa mô hình dữ liệu ánh xạ bảng cơ sở dữ liệu; sử dụng JPA annotations chuẩn.
- **MUST NOT:** Inject hoặc gọi trực tiếp `Repository` từ `Controller`.
- **MUST NOT:** Trả về đối tượng JPA `Entity` trực tiếp qua API response; bắt buộc phải map sang `ResponseDTO`.

### 5.2 Quản lý Giao dịch và Dữ liệu (Transactions & Concurrency)

- **MUST:** Đánh dấu `@Transactional(readOnly = true)` cho các phương thức chỉ đọc để tối ưu hóa hiệu năng Hibernate session.
- **MUST:** Đánh dấu `@Transactional` cho các phương thức ghi/sửa đổi dữ liệu để bảo đảm tính toàn vẹn ACID.
- **MUST:** Sử dụng kiểu dữ liệu `BigDecimal` cho mọi trường liên quan đến tiền tệ, phụ cấp, hoặc tỷ giá; tuyệt đối không dùng `double` hoặc `float`.

### 5.3 Bảo mật và Xử lý Ngoại lệ (Security & Exceptions)

- **MUST:** Bảo vệ các phương thức nghiệp vụ bằng `@PreAuthorize` với biểu thức SpEL chuẩn để kiểm tra quyền hạn và vai trò.
- **MUST:** Định nghĩa các ngoại lệ nghiệp vụ rõ ràng kế thừa từ `RuntimeException` (ví dụ: `BenefitNotFoundException`, `IneligibleEmployeeException`).
- **MUST:** Xử lý ngoại lệ tập trung tại `GlobalExceptionHandler` và trả về cấu trúc lỗi chuẩn (HTTP status, error code, timestamp, message).

## 6. Implementation Guidelines

- **Sử dụng Lombok hợp lý:** Sử dụng `@RequiredArgsConstructor` cho Dependency Injection qua constructor; tránh dùng `@Autowired` trực tiếp trên field. Tránh dùng `@Data` trên JPA Entity (dễ gây lỗi lặp vô tận trong `toString()` và `hashCode()`), thay vào đó dùng `@Getter`, `@Setter`.
- **Validation DTO:** Áp dụng Jakarta Validation annotations (`@NotNull`, `@NotBlank`, `@Size`, `@Min`) trên các trường của Request DTO.
- **Kiểm thử đơn vị:** Viết test bằng JUnit 5 kết hợp Mockito. Mock toàn bộ phụ thuộc ở tầng Service; sử dụng `@WebMvcTest` cho Controller và `@DataJpaTest` cho custom repository queries.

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
        // Validation nghiệp vụ
        if (dto.getAmount().compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidBenefitAmountException("Số tiền yêu cầu phải lớn hơn 0");
        }
        
        BenefitRequest entity = benefitMapper.toEntity(dto);
        entity.setTenantId(tenantId);
        entity.setStatus(RequestStatus.SUBMITTED);
        
        BenefitRequest saved = requestRepository.save(entity);
        return benefitMapper.toResponseDTO(saved);
    }
}
```
*Giải thích:* Tuân thủ tiêm phụ thuộc qua Constructor, phân quyền rõ ràng, sử dụng BigDecimal, ranh giới giao dịch rõ ràng và ánh xạ qua DTO.

### 7.2 Bad Example

```java
@RestController
public class BadBenefitController {

    @Autowired // Vi phạm: Field injection
    private BenefitRequestRepository repo; // Vi phạm: Controller gọi trực tiếp Repository

    @PostMapping("/submit")
    public BenefitRequest submit(@RequestBody BenefitRequest request) { // Vi phạm: Dùng Entity làm Request/Response
        return repo.save(request); // Vi phạm: Thiếu validation, thiếu phân quyền, thiếu Service layer
    }
}
```
*Giải thích:* Vi phạm toàn bộ các nguyên tắc kiến trúc: bỏ qua Service layer, không kiểm tra quyền, không validate và để lộ Entity trực tiếp ra API.

## 8. Constraints and Restrictions

- Không được viết câu lệnh SQL native dạng chuỗi ghép (string concatenation); bắt buộc dùng JPQL tham số hóa hoặc JPA Criteria.
- Không để lộ thông tin cấu trúc cơ sở dữ liệu (stack trace, SQL errors) ra phản hồi API cho người dùng cuối.
- Độ dài một phương thức không vượt quá 30 dòng code; độ phức tạp Cyclomatic không vượt quá 10.

## 9. Validation Checklist

- [ ] File Java tuân thủ cấu trúc phân tầng Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ Entity.
- [ ] Không có field injection bằng `@Autowired`.
- [ ] Các trường tiền tệ sử dụng kiểu `BigDecimal`.
- [ ] Tất cả các API DTOs đều có Jakarta Validation annotations hợp lệ.
- [ ] Có bài kiểm thử đơn vị đi kèm với JUnit 5 và Mockito.

## 10. References

- [architecture-overview.md](../../../project-ai-context/_shared/architecture-overview.md)
- [spring-boot skill](../skills/spring-boot/SKILL.md)
- [security-policy.md](./security-policy.md)
