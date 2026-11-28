---
inclusion: always
---

# Security Policy

## 1. Purpose

Xác lập khung chính sách an toàn thông tin và bảo mật bắt buộc đối với toàn bộ quá trình phân tích, thiết kế, sinh mã và kiểm thử của AI Agents. Ngăn chặn triệt để nguy cơ lộ lọt dữ liệu nhạy cảm, giả mạo danh tính, tiêm mã độc (SQLi, XSS) và vi phạm ranh giới cách ly dữ liệu doanh nghiệp.

## 2. Scope

- **Áp dụng cho:** Tất cả các Agent, đặc biệt là Backend Engineer, Full-Stack Engineer, Frontend Engineer, DBA và DevOps Engineer.
- **Phạm vi kỹ thuật:** Mã nguồn Java/Spring Boot, React/TypeScript, truy vấn SQL, cấu hình MCP và tài liệu ghi chú bối cảnh.
- **Loại trừ:** Không thay thế các bài kiểm tra thâm nhập (Penetration Testing) chuyên sâu hoặc kiểm toán bảo mật cấp hạ tầng AWS.
- **Quan hệ phụ thuộc:** Liên kết trực tiếp với tiêu chuẩn headers tại `project-ai-context/_shared/security-headers.md`.

## 3. Context

Hệ thống quản lý phúc lợi doanh nghiệp xử lý các thông tin nhạy cảm của người lao động (chế độ thai sản, con cái, tiền trợ cấp, thông tin tài chính). Hệ thống vận hành theo mô hình đa khách thuê (Multi-Tenant) với kiến trúc Backend for Frontend (BFF Aggregation). Mọi truy cập dữ liệu đều phải được thẩm định danh tính và quyền hạn nghiêm ngặt ở phía máy chủ.

## 4. Principles

- **Zero Trust & Server-Side Enforcement:** Không bao giờ tin tưởng dữ liệu hoặc headers do client tự khai báo; mọi kiểm tra xác thực và phân quyền phải diễn ra tại máy chủ.
- **Defense in Depth:** Áp dụng kiểm soát an ninh ở mọi lớp (API Gateway, BFF, Domain Service, Repository/Database).
- **Tenant Isolation:** Dữ liệu của từng Tenant phải được phân lập tuyệt đối ở mọi tầng truy vấn và lưu trữ.
- **Privacy by Design:** Dữ liệu định danh cá nhân (PII), thông tin sức khỏe và tài chính phải được che giấu (masking/sanitization) trong mọi môi trường phi sản xuất và nhật ký ghi log.

## 5. Rules and Standards

### 5.1 Quản lý Thông tin Nhạy cảm và Bí mật (Secrets)

- **MUST:** Truy xuất secrets, passwords, private keys, API tokens thông qua biến môi trường hoặc AWS Secrets Manager.
- **MUST NOT:** Hardcode bất kỳ secret, mật khẩu, JWT secret key, hoặc connection string chứa credential vào mã nguồn, file cấu hình, repo git, hay MCP server config.
- **MUST NOT:** Ghi lại giá trị token đầy đủ, session ID, mật khẩu hoặc số tài khoản ngân hàng trong log hoặc trong các file `notes/<TASK-ID>/`.

### 5.2 Xác thực, Phân quyền và Multi-Tenancy

- **MUST:** Xác thực danh tính người dùng thông qua JWT token đã được ký và xác minh tại trusted edge/gateway.
- **MUST:** Kiểm tra quyền truy cập theo vai trò (RBAC) trước khi thực thi bất kỳ thao tác thay đổi trạng thái hoặc đọc dữ liệu nào.
- **MUST:** Áp dụng điều kiện lọc theo `tenant_id` ở mọi truy vấn dữ liệu từ cơ sở dữ liệu để bảo đảm cách ly dữ liệu.
- **MUST NOT:** Tin cậy trực tiếp các header nhận diện như `X-User-Id` hay `X-Tenant-Id` nếu chúng không xuất phát từ Gateway tin cậy nội bộ (trusted proxy/edge) theo quy định tại `_shared/security-headers.md`.

### 5.3 An toàn Mã nguồn và Chống Tiêm mã (Injection Prevention)

- **MUST:** Sử dụng truy vấn tham số hóa (Parameterized Queries / Prepared Statements) hoặc ORM an toàn cho 100% các câu lệnh SQL.
- **MUST:** Thẩm định và làm sạch (Validate & Sanitize) toàn bộ dữ liệu đầu vào tại Controller/DTO layer trước khi xử lý nghiệp vụ.
- **MUST:** Encode dữ liệu đầu ra khi render trên giao diện React để triệt tiêu nguy cơ Cross-Site Scripting (XSS).
- **MUST NOT:** Nối chuỗi trực tiếp (String concatenation) để tạo câu lệnh SQL hoặc shell command.

## 6. Implementation Guidelines

- **Xử lý Headers bảo mật:** Khi thiết kế hoặc cấu hình API, luôn đảm bảo các security headers tiêu chuẩn (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Strict-Transport-Security`) được kích hoạt theo `project-ai-context/_shared/security-headers.md`.
- **Làm sạch Log (Log Sanitization):** Khi trích xuất log lỗi để đưa vào tài liệu phân tích hoặc prompt cho AI, kỹ sư và agent phải chủ động làm mờ các trường nhạy cảm bằng cú pháp `[REDACTED]`.
- **Báo cáo Lỗ hổng:** Nếu phát hiện lỗ hổng bảo mật trong mã nguồn hiện hữu, agent không được công khai thông tin này lên các kênh không an toàn, mà phải ghi chú vào mục bảo mật nội bộ và thông báo cho người vận hành.

## 7. Examples

### 7.1 Good Example

```java
// Truy vấn cơ sở dữ liệu an toàn với tham số hóa và cô lập Tenant
@Query("SELECT b FROM BenefitRequest b WHERE b.tenantId = :tenantId AND b.employeeId = :employeeId")
List<BenefitRequest> findRequestsByEmployee(
    @Param("tenantId") String tenantId, 
    @Param("employeeId") String employeeId
);
```
*Giải thích:* Sử dụng Named Parameters loại trừ SQL Injection hoàn toàn, đồng thời tường minh kiểm tra điều kiện `tenantId`.

### 7.2 Bad Example

```java
// Vi phạm bảo mật nghiêm trọng: Ghép chuỗi SQL và bỏ qua Tenant Isolation
String query = "SELECT * FROM benefit_request WHERE employee_id = '" + employeeId + "'";
return entityManager.createNativeQuery(query).getResultList();
```
*Giải thích:* Lỗ hổng SQL Injection trực tiếp và không kiểm tra cô lập đa khách thuê (Tenant Isolation violation).

## 8. Constraints and Restrictions

- Không được phép tắt các bộ lọc bảo mật (CSRF, CORS whitelist, SecurityFilterChain) để "tiện kiểm thử".
- Không được phép cấp quyền truy cập công khai (public endpoint) cho các API quản trị nội bộ mà không qua gateway xác thực.
- Không đưa thông tin PII thực tế vào dữ liệu kiểm thử (test fixtures); phải dùng dữ liệu giả lập (mock data).

## 9. Validation Checklist

- [ ] Không có API key, secret, hoặc mật khẩu nào bị đưa vào commit hoặc cấu hình git.
- [ ] 100% các câu truy vấn cơ sở dữ liệu sử dụng Prepared Statement hoặc Spring Data JPA an toàn.
- [ ] Toàn bộ API endpoint mới đều có annotation kiểm tra phân quyền (ví dụ: `@PreAuthorize`).
- [ ] Dữ liệu trả về qua API đã được lọc bỏ các thông tin bảo mật nhạy cảm.
- [ ] Log hệ thống không in ra PII hoặc dữ liệu token nhạy cảm.

## 10. References

- [security-headers.md](../../../project-ai-context/_shared/security-headers.md)
- [global-operating-rules.md](./global-operating-rules.md)
- [approval-and-push-policy.md](./approval-and-push-policy.md)
