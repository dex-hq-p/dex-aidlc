---
name: spring-boot
description: >
  Phát triển, bảo trì và kiểm thử các dịch vụ backend Java 17 và Spring Boot 3.x
  theo kiến trúc 4 tầng chuẩn (Controller, Service, Repository, Entity), quản lý transaction,
  phân quyền RBAC, và kiểm thử với JUnit 5/Mockito. Kích hoạt khi cần viết API, service nghiệp vụ,
  hoặc khi người dùng yêu cầu: "tạo API Spring Boot", "viết Service Java", "sửa logic nghiệp vụ backend".
---

# Spring Boot Development

## 1. Purpose

Cung cấp quy trình chuẩn mực và hướng dẫn chuyên môn cho việc phát triển, mở rộng và kiểm thử các dịch vụ backend viết bằng Java 17 và Spring Boot 3.x, đảm bảo tính phân tầng nghiêm ngặt, an toàn giao dịch, kiểm soát phân quyền và chất lượng mã nguồn doanh nghiệp.

## 2. Scope and Boundaries

### In Scope
- Xây dựng RESTful API Controllers với Jakarta Validation (`@Valid`).
- Triển khai logic nghiệp vụ tại tầng Service với ranh giới giao dịch `@Transactional`.
- Tương tác cơ sở dữ liệu an toàn qua Spring Data JPA Repositories.
- Ánh xạ dữ liệu độc lập giữa DTOs và JPA Entities (MapStruct/Custom Mappers).
- Xử lý ngoại lệ nghiệp vụ tập trung thông qua `@RestControllerAdvice`.
- Viết bài kiểm thử đơn vị với JUnit 5 và Mockito.

### Out of Scope
- Triển khai mã nguồn frontend (React/TypeScript).
- Tự ý thay đổi cấu trúc bảng cơ sở dữ liệu mà không có file Flyway migration tương ứng.
- Tự ý commit hoặc push mã nguồn lên Git repository.

## 3. Inputs and Preconditions

### Inputs
- **Bản giải pháp kiến trúc đã duyệt:** `notes/<TASK-ID>/02-solution.md`.
- **Hợp đồng API & Mô hình dữ liệu:** DTO schemas và bảng cơ sở dữ liệu liên quan.
- **Task ID:** Mã tác vụ hợp lệ.

### Preconditions
- Nắm vững các tiêu chuẩn tại `spring-boot-conventions.md` và `security-policy.md`.
- Dự án sử dụng Maven, Java 17, Spring Boot 3.x.

## 4. Execution Workflow

### Step 1: DTO & Validation Setup (Tạo DTOs)

- Tạo `RequestDTO` và `ResponseDTO` độc lập với Entity.
- Thêm Jakarta Validation annotations (`@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Pattern`).
- Sử dụng kiểu dữ liệu `BigDecimal` cho mọi trường tiền tệ hoặc hạn mức.

### Step 2: Repository & Entity Mapping (Tầng Dữ liệu)

- Kiểm tra Entity JPA tương ứng; đảm bảo có trường `tenantId` cho multi-tenancy.
- Viết Repository interface kế thừa `JpaRepository`; định nghĩa các query methods có tham số an toàn.

### Step 3: Service Layer Implementation (Tầng Nghiệp vụ)

- Định nghĩa Service Interface và Service Implementation.
- Áp dụng `@RequiredArgsConstructor` để tiêm phụ thuộc qua Constructor.
- Thêm `@Transactional(readOnly = true)` cấp class và `@Transactional` cho các phương thức ghi.
- Bảo vệ phương thức bằng `@PreAuthorize("hasRole('...')")`.
- Ném các ngoại lệ nghiệp vụ cụ thể khi vi phạm quy tắc.

### Step 4: Controller Layer Implementation (Tầng Điều khiển)

- Viết `@RestController` với `@RequestMapping` có tiền tố API version (ví dụ: `/api/v1/benefits`).
- Gắn `@Valid` trên `@RequestBody` DTOs.
- Chỉ gọi Service layer; tuyệt đối không inject Repository vào Controller.

### Step 5: Unit Testing & Targeted Build (Kiểm thử Mục tiêu)

- Viết unit test cho Service bằng JUnit 5 và Mockito (mocking repositories).
- Chạy lệnh test mục tiêu:
  `mvn test -Dtest=<TargetServiceTest>`
- Xác nhận mã thoát lệnh là 0 (All tests passed).

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc mã nguồn và cấu hình `application.yml`.
- `write`: Tạo hoặc cập nhật các file Java `.java`.
- `shell`: Thực thi lệnh Maven build và test (`mvn test`).

## 6. Processing Rules and Guidelines

### General Rules
- Tuân thủ quy tắc 4 tầng độc lập: Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ Entity.
- Tuyệt đối cấm trả về đối tượng JPA `Entity` trực tiếp qua API response; bắt buộc phải map sang `ResponseDTO`.
- Không sử dụng `@Autowired` trên field.

### Decision Rules
- Nếu phương thức chỉ đọc dữ liệu $\rightarrow$ Bắt buộc đánh dấu `@Transactional(readOnly = true)`.
- Nếu xử lý tiền tệ $\rightarrow$ Bắt buộc sử dụng `BigDecimal` với phương thức `compareTo()` và `setScale()`.

### Error Handling
- Tạo custom exception kế thừa `RuntimeException`.
- Định nghĩa xử lý tại `GlobalExceptionHandler` để trả về phản hồi JSON chuẩn (HTTP code, error message, timestamp).

## 7. Output and Artifacts

### Expected Outputs
- Các file mã nguồn Java: DTOs, Service, Controller, Exception classes.
- File bài kiểm thử đơn vị JUnit 5 (`*Test.java`).
- Báo cáo kết quả chạy lệnh Maven test.

## 8. Quality and Validation

- [ ] Phương thức không vượt quá 30 dòng code; độ phức tạp Cyclomatic $\le 10$.
- [ ] 100% các trường tiền tệ sử dụng `BigDecimal`.
- [ ] Bài test đơn vị bao phủ các trường hợp thành công và ngoại lệ biên.
- [ ] Lệnh Maven test chạy thành công với exit code 0.

## 9. Constraints and Safety

- Không hardcode secrets, passwords trong code hoặc file cấu hình.
- Không ghép chuỗi tạo truy vấn SQL; bắt buộc dùng tham số hóa để chống SQLi.
- Không tự ý commit hoặc push mã nguồn.

## 10. Completion Criteria

- Mã nguồn backend được triển khai hoàn chỉnh, compile thành công và toàn bộ unit test mục tiêu vượt qua.

## 11. References and Resources

- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
- [security-policy.md](../../steering/security-policy.md)
- [code-quality-standards.md](../../steering/code-quality-standards.md)
