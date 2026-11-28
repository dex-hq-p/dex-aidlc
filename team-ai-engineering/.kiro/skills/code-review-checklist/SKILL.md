---
name: code-review-checklist
description: >
  Cung cấp danh sách kiểm tra chi tiết khi review code diff, bao gồm logic,
  bảo mật, compatibility, test coverage và phạm vi thay đổi. Kích hoạt khi
  người dùng yêu cầu: "review code", "check diff", "code review checklist",
  "kiểm tra code".
---

# Code Review Checklist

## 1. Purpose

Cung cấp quy trình chuẩn và danh sách các tiêu chí cần kiểm tra khi thực hiện
code review trên các thay đổi (diff). Đảm bảo chất lượng, an toàn bảo mật và
tính tương thích của mã nguồn, đồng thời giảm rủi ro regressions và vi phạm
tiêu chuẩn code.

## 2. Scope and Boundaries

### In Scope
- Review các file thay đổi trong diff (Java, TypeScript, SQL, cấu hình).
- Kiểm tra logic, boundary, null‑handling, exception handling.
- Kiểm tra bảo mật: validation, authentication, authorization, secret handling.
- Kiểm tra test coverage: unit, integration, end‑to‑end tests có liên quan.
- Kiểm tra compatibility: migration, backward compatibility, versioning.
- Kiểm tra observability: logging, metrics, error handling.
- Đưa ra checklist dưới dạng markdown checklist (`- [ ]`).

### Out of Scope
- Thực hiện sửa code trực tiếp trong vai trò reviewer.
- Tự động chạy toàn bộ test suite (được thực hiện bởi skill `performance-check`).
- Đánh giá performance hoặc profiling chi tiết (được thực hiện bởi skill `performance-check`).
- Xử lý dữ liệu hoặc secrets trong code.

## 3. Inputs and Preconditions

### Inputs
- **Diff output:** Kết quả `git diff` hoặc list file changed (có thể là path list).
- **Project language/framework:** Định danh ngôn ngữ (Java, TypeScript, SQL, …).
- **Context task:** Thông tin về yêu cầu thay đổi (ticket ID, mô tả).

### Preconditions
- Diff đã được sinh ra và truyền vào skill.
- Người dùng đã cung cấp hoặc đồng ý với danh sách file thay đổi.
- Tham khảo `../../steering/code-quality-standards.md` và `../../steering/security-policy.md`.

## 4. Execution Workflow

### Step 1: Nhận Diff và Xác định Ngôn ngữ

- Kiểm tra danh sách file thay đổi, phân loại theo ngôn ngữ ( `.java`, `.ts`, `.tsx`, `.sql`).
- Nếu có file không thuộc ngôn ngữ hỗ trợ → báo cho người dùng và bỏ qua.

### Step 2: Kiểm tra Logic & Boundary

- Đối với mỗi file Java/TS:
  - Kiểm tra điều kiện `null`/`undefined` handling.
  - Kiểm tra các branch logic (if/else, switch) có covering edge cases.
  - Kiểm tra exception handling và tài nguyên được giải phóng (`try/finally`).
- Đối với SQL: Kiểm tra query có `WHERE` phù hợp, không có full table scan không cần thiết.

### Step 3: Kiểm tra Bảo mật

- Xác minh mọi input được validate (parameter sanitization).
- Kiểm tra việc không log secret, token, password.
- Kiểm tra quyền truy cập (authorization) cho các endpoint hoặc service.
- Kiểm tra sử dụng prepared statements cho SQL, tránh SQL injection.

### Step 4: Kiểm tra Test Coverage

- Kiểm tra có thêm/ cập nhật unit test cho các thay đổi.
- Kiểm tra coverage report (nếu có) có tăng/giảm đáng kể.
- Đảm bảo integration test cho các endpoint mới hoặc thay đổi lớn.

### Step 5: Kiểm tra Compatibility & Migration

- Đối với migration scripts: Kiểm tra không xóa data quan trọng mà không có backup.
- Kiểm tra versioning (semver) nếu có thay đổi API.
- Kiểm tra backward compatibility cho client code.

### Step 6: Kiểm tra Observability

- Đảm bảo log level phù hợp (info/debug), không log quá chi tiết trong production.
- Kiểm tra metrics được cập nhật nếu có tính năng mới.
- Kiểm tra error handling và fallback mechanisms.

### Step 7: Tổng hợp Checklist

- Tạo markdown checklist dưới dạng:
  ```markdown
  - [ ] Logic & Boundary checks passed
  - [ ] Security validation passed
  - [ ] Test coverage added/updated
  - [ ] Compatibility ensured
  - [ ] Observability (logging/metrics) verified
  ```
- Đối với mỗi mục, nếu không đạt, ghi chú chi tiết vấn đề.

### Step 8: Báo cáo

- Trình bày checklist và các vấn đề (nếu có) cho người dùng.
- Gợi ý hành động sửa (ví dụ: "Add null check", "Add unit test for X").

## 5. Tools and Integrations

### Available Tools
- **read:** Đọc steering files và mẫu checklist.
- **write:** Lưu checklist vào task note nếu cần.
- **shell:** Chạy `git diff` hoặc lệnh phân tích static nếu có.

### MCP Integrations
- Không cần MCP; chỉ sử dụng các công cụ nội bộ.

## 6. Processing Rules and Guidelines

### General Rules
- PHẢI kiểm tra mọi hạng mục trong checklist.
- PHẢI đưa ra mô tả chi tiết cho mỗi vi phạm hoặc thiếu sót.
- KHÔNG tự sửa code; chỉ đưa ra đề xuất.
- KHÔNG lưu secret hoặc credential trong báo cáo.

### Decision Rules
- Nếu diff không có file thay đổi → trả lời "No changes to review".
- Nếu file không thuộc ngôn ngữ hỗ trợ → thông báo và bỏ qua.
- Nếu phát hiện security issue → ưu tiên báo cáo trước các mục khác.
- Nếu thiếu test coverage → yêu cầu bổ sung test.

### Error Handling
- Lỗi đọc diff (file không tồn tại) → báo lỗi và yêu cầu cung cấp diff.
- Lỗi khi truy cập steering file → báo lỗi hệ thống.

## 7. Output and Artifacts

### Expected Outputs
- Checklist markdown với các mục đã tick hoặc chưa tick.
- Danh sách issues chi tiết (nếu có) kèm ví dụ dòng code.
- Đề xuất hành động sửa cho từng vấn đề.

### File Generation (tùy chọn)
- Output location: `notes/<TASK-ID>/` (nếu người dùng muốn lưu).
- File: `02-review-checklist.md`
- Nội dung: Checklist và notes chi tiết.

## 8. Quality and Validation

- Đảm bảo checklist bao phủ tất cả các mục trong phần Scope.
- Kiểm tra không còn vi phạm security hoặc logic nghiêm trọng.
- Đảm bảo mô tả chi tiết, không mơ hồ.

## 9. Constraints and Safety

- KHÔNG tự sửa code.
- KHÔNG expose secret, token, PII trong báo cáo.
- KHÔNG thực hiện bất kỳ hành động ghi đè nào trên repository.
- Tuân thủ `../../steering/code-quality-standards.md` và `../../steering/security-policy.md`.

## 10. Completion Criteria

Skill hoàn thành khi:
- [ ] Diff được phân tích và các hạng mục checklist được đánh giá.
- [ ] Checklist được tạo và trình bày cho người dùng.
- [ ] Các vi phạm (nếu có) được liệt kê chi tiết.
- [ ] Không có thông tin nhạy cảm bị rò rỉ.

## 11. References and Resources

- `../../steering/code-quality-standards.md` — Tiêu chuẩn code quality.
- `../../steering/security-policy.md` — Chính sách bảo mật.
- `../note-generator/SKILL.md` — Lưu checklist vào note nếu cần.
