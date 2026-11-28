---
inclusion: always
---

# Code Quality Standards

## 1. Purpose

Thiết lập các tiêu chuẩn chất lượng mã nguồn, quy tắc định dạng (linting/formatting), chiến lược kiểm thử mục tiêu và quy trình rà soát diff. Đảm bảo mã nguồn do AI Agent tạo ra hoặc chỉnh sửa luôn đáp ứng tiêu chuẩn kỹ thuật nội bộ, sạch sẽ, có kiểm thử bảo vệ và không đưa các lỗi tiềm ẩn vào hệ thống.

## 2. Scope

- **Áp dụng cho:** Tất cả các Agent lập trình và rà soát: Backend Engineer, Frontend Engineer, Full-Stack Engineer, DBA và Code Reviewer.
- **Phạm vi kỹ thuật:** Mã nguồn Java, TypeScript, React, SQL, bài kiểm thử tự động, cấu hình linter và báo cáo chất lượng SonarQube.
- **Loại trừ:** Không thay thế hoàn toàn các cổng kiểm tra chất lượng (Quality Gates) trên hệ thống CI/CD máy chủ tập trung.
- **Quan hệ phụ thuộc:** Phối hợp cùng hook `after-file-edit.json` và kỹ năng `.kiro/skills/code-review-checklist/SKILL.md`.

## 3. Context

Trong dự án doanh nghiệp đa tầng, việc AI sinh code tràn lan nhưng không có kiểm thử đi kèm hoặc vi phạm tiêu chuẩn định dạng sẽ tạo ra nợ kỹ thuật (technical debt) khổng lồ. Chất lượng code phải được kiểm soát chủ động ngay từ máy cục bộ của kỹ sư trước khi có ý định commit.

## 4. Principles

- **Test-Backed Changes:** Mọi tính năng mới hoặc sửa lỗi nghiệp vụ đều phải có ít nhất một bài kiểm thử đơn vị hoặc tích hợp tương ứng bảo vệ.
- **Targeted & Efficient Checks:** Ưu tiên chạy kiểm tra trên các file bị thay đổi thay vì chạy linter/test toàn bộ dự án gây chậm trễ và lãng phí tài nguyên.
- **Zero Cosmetic Noise:** Tôn trọng định dạng code hiện hữu của dự án; không tự ý reformat hàng loạt các file không liên quan làm loãng git diff.
- **Honest Verification Reporting:** Báo cáo trung thực kết quả thực thi kiểm thử; tuyệt đối không báo cáo "đạt" khi chưa chạy lệnh.

## 5. Rules and Standards

### 5.1 Kiểm tra Định dạng và Linter (Formatting & Linting)

- **MUST:** Kích hoạt linter tương ứng trên các file bị sửa đổi (ESLint/Prettier cho React/TypeScript, checkstyle cho Java nếu có).
- **MUST NOT:** Chạy lệnh format toàn bộ repository khi chỉ sửa đổi một vài file cục bộ.
- **SHOULD:** Tận dụng hook tự động `after-file-edit` để tự động sửa các lỗi format an toàn ngay sau khi lưu file.

### 5.2 Chiến lược Kiểm thử Tự động (Testing Standards)

- **MUST:** Viết bài kiểm thử đơn vị (Unit Test) cho các nhánh logic nghiệp vụ mới, điều kiện biên (edge cases) và xử lý ngoại lệ (exceptions).
- **MUST:** Chạy bộ kiểm thử mục tiêu (targeted tests) liên quan trực tiếp đến module thay đổi trước khi báo cáo hoàn thành.
- **MUST NOT:** Bỏ qua (skip) hoặc sửa đổi các assertions của bài kiểm thử hiện hữu chỉ để "vượt qua bài test" khi chưa hiểu rõ bản chất nghiệp vụ.
- **MUST NOT:** Đưa ra thông báo "All tests passed" nếu chưa kích hoạt và kiểm tra mã thoát (exit code 0) của lệnh test tương ứng.

### 5.3 Tích hợp SonarQube và Công cụ Phân tích Ngoài

- **MUST:** Hỏi ý kiến kỹ sư trước khi kích hoạt phân tích SonarQube hoặc gửi mã nguồn ra dịch vụ quét ngoài.
- **MUST NOT:** Gửi metadata chứa bí mật, token nội bộ hoặc thông tin cá nhân lên hệ thống phân tích bên ngoài.

### 5.4 Rà soát Khác biệt Mã nguồn (Diff Review)

- **MUST:** Code Reviewer agent phải kiểm tra diff để phát hiện:
  - Thay đổi ngoài phạm vi Task ID.
  - Hardcoded secrets hoặc thông tin nhạy cảm.
  - Lỗi tương thích ngược (backward compatibility) trong API contracts.
  - Thiếu sót trong xử lý null hoặc lỗi tài nguyên chưa được đóng (unclosed resources).

## 6. Implementation Guidelines

- **Quy trình chạy test mục tiêu:**
  - Đối với Backend (Maven): Chạy lệnh test nhắm đúng class kiểm thử: `mvn test -Dtest=BenefitServiceTest`.
  - Đối với Frontend (Vite/Jest): Chạy test riêng cho component bị ảnh hưởng: `npm test src/components/BenefitCard.test.tsx`.
- **Đánh giá mức độ nghiêm trọng khi Review:** Phân loại kết quả review thành 3 cấp độ:
  - **CRITICAL:** Chặn bàn giao ngay lập tức (lỗ hổng bảo mật, lỗi logic, vỡ API contract).
  - **WARNING:** Nên sửa trước khi merge (thiếu test case biên, đặt tên chưa chuẩn).
  - **INFO:** Góp ý tối ưu hóa (đề xuất cú pháp ngắn gọn hơn, cải thiện comment).

## 7. Examples

### 7.1 Good Example

```bash
# Thực hiện kiểm tra chất lượng nhắm đúng mục tiêu:
mvn test -Dtest=ChildcareBenefitCalculatorTest
# Báo cáo kết quả trung thực:
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
Đã xác nhận 4/4 test cases kiểm thử điều kiện tuổi con dưới 6 tuổi chạy thành công.
```
*Giải thích:* Lệnh test có phạm vi cụ thể, kết quả kiểm thử được trích xuất minh bạch và có dẫn chứng số liệu.

### 7.2 Bad Example

```markdown
// Báo cáo vi phạm:
Tôi đã cập nhật xong tính toán phụ cấp và code trông rất sạch sẽ, 
chắc chắn 100% không có lỗi nên tôi không cần chạy lại test suite.
```
*Giải thích:* Vi phạm nguyên tắc kiểm chứng thực tế (evidence-based), không chạy lệnh kiểm thử nhưng vẫn tự đưa ra khẳng định chất lượng.

## 8. Constraints and Restrictions

- Không được phép đẩy mã nguồn lên kho lưu trữ khi bài kiểm thử đơn vị liên quan vẫn đang thất bại (failing).
- Không được phép tắt các quy tắc kiểm tra nghiêm ngặt của TypeScript (`noImplicitAny`, `strictNullChecks`).
- Không thêm các thư viện tiện ích bên ngoài mới (new dependencies) nếu chưa có sự đồng thuận từ Solution Architect.

## 9. Validation Checklist

- [ ] Các tệp tin mã nguồn mới/sửa đổi đã vượt qua kiểm tra linter mà không có lỗi nghiêm trọng.
- [ ] Đã bổ sung các bài kiểm thử đơn vị bao phủ các trường hợp thành công và thất bại.
- [ ] Lệnh kiểm thử mục tiêu đã được chạy thành công với exit code 0.
- [ ] Mã nguồn đã được rà soát diff, loại bỏ toàn bộ log debug và comment thừa.
- [ ] Không có quy tắc bảo mật hoặc ranh giới kiến trúc nào bị vi phạm.

## 10. References

- [code-review-checklist](../skills/code-review-checklist/SKILL.md)
- [eslint-check.md](../skills/eslint-check/SKILL.md)
- [global-operating-rules.md](./global-operating-rules.md)
