---
inclusion: always
---

# Context Loading Protocol

## 1. Purpose

Chuẩn hóa giao thức định vị, lựa chọn và nạp ngữ cảnh dự án từ kho tri thức `project-ai-context/`. Tối ưu hóa việc sử dụng cửa sổ ngữ cảnh (Context Window) của mô hình ngôn ngữ lớn, ngăn chặn tình trạng quá tải thông tin không liên quan (token bloat) và triệt tiêu nguy cơ ảo giác (hallucination) do thiếu thông tin nghiệp vụ.

## 2. Scope

- **Áp dụng cho:** Tất cả các Agent khi tiếp nhận tác vụ mới hoặc chuyển pha trong chu trình AIDLC.
- **Phạm vi kỹ thuật:** Đọc và phân tích các tệp tin tài liệu trong `project-ai-context/` (kiến trúc chung, domain rules, API dependencies, runbooks hạ tầng).
- **Loại trừ:** Không áp dụng cho việc đọc mã nguồn thực thi hoặc thư viện bên ngoài.
- **Quan hệ phụ thuộc:** Tương thích với quy trình nạp bối cảnh dùng chung tại `.kiro/workflows/_shared/context-loading.md`.

## 3. Context

Repository `dex-aidlc` lưu trữ một kho tri thức độc lập tại `project-ai-context/` mô tả chi tiết các quy tắc nghiệp vụ, thực thể và ranh giới hệ thống (ví dụ: Chế độ phúc lợi `benefit` với 4 phân hệ con: thai sản, nuôi con, phiếu giảm giá, sự kiện gia đình). Việc nạp toàn bộ thư mục này cùng một lúc sẽ làm giảm sút độ tập trung của AI và tiêu tốn hạn ngạch token vô ích.

## 4. Principles

- **Progressive & Just-in-Time Disclosure:** Chỉ nạp bối cảnh vừa đủ đúng với phạm vi tác vụ tại thời điểm cần thiết.
- **Hierarchical Loading Order:** Nạp theo thứ tự từ tổng quan hệ thống đến chi tiết nghiệp vụ sâu.
- **Source of Truth Discipline:** Thông tin nghiệp vụ thuộc quyền sở hữu của Domain context; dịch vụ Aggregation không có quyền tự định đoạt logic nghiệp vụ.
- **No Speculative Context Creation:** Khi tài liệu bối cảnh còn thiếu hoặc mâu thuẫn, ghi nhận là điểm "Cần xác minh" thay vì tự suy diễn.

## 5. Rules and Standards

### 5.1 Thứ tự Ưu tiên Nạp Bối cảnh (Loading Order)

- **MUST:** Tuân thủ trình tự nạp 5 bước khi bắt đầu tác vụ:
  1. **Bước 1 - Xác định đường dẫn:** Định vị chính xác vị trí thư mục `project-ai-context/` trong workspace hiện tại; không giả định vị trí tương đối.
  2. **Bước 2 - Đọc Kiến trúc hệ sinh thái (nếu cần):** Đọc `_shared/architecture-overview.md` và `_shared/global-glossary.md` nếu task đòi hỏi hiểu biết toàn hệ thống hoặc thuật ngữ chuẩn.
  3. **Bước 3 - Đọc Bối cảnh Domain/Service cấp cao:** Đọc tệp `CONTEXT.md` tại thư mục gốc của domain (ví dụ: `domains/benefit/CONTEXT.md`) hoặc service liên quan để nắm ranh giới nghiệp vụ và các thực thể chính.
  4. **Bước 4 - Đọc Quy tắc Chuyên sâu theo Phạm vi:** Chỉ mở các tệp `rules.md`, `dependencies.md` của sub-domain hoặc job cụ thể bị tác động (ví dụ: `domains/benefit/sub-benefits/childcare/rules.md`).
  5. **Bước 5 - Đọc Tài liệu Vận hành Hạ tầng (nếu liên quan):** Chỉ đọc `infrastructure/` khi task liên quan đến triển khai, cấu hình AWS, hoặc xử lý sự cố máy chủ.

### 5.2 Giới hạn và Kiểm soát Ngữ cảnh

- **MUST NOT:** Nạp đồng thời tất cả các tài liệu của các sub-domain không liên quan vào cùng một phiên làm việc.
- **MUST NOT:** Sao chép nguyên văn toàn bộ nội dung file tài liệu bối cảnh vào các file ghi chú `notes/<TASK-ID>/`.
- **MUST:** Ghi rõ nguồn tài liệu bối cảnh đã tham chiếu trong tài liệu phân tích theo mẫu `templates/analysis-template.md`.

## 6. Implementation Guidelines

- **Xử lý khi bối cảnh bị mâu thuẫn:** Nếu thông tin trong `project-ai-context` có sự khác biệt so với logic đang chạy trong mã nguồn thực tế, Agent phải lập danh sách các điểm mâu thuẫn, trích dẫn cả 2 nguồn và đặt câu hỏi cho Domain Owner hoặc kỹ sư phụ trách để xác nhận đâu là nguồn chân lý (Source of Truth).
- **Tận dụng Templates:** Khi kỹ sư yêu cầu tạo bối cảnh cho một domain hoặc dịch vụ mới, Agent bắt buộc phải sử dụng các khuôn mẫu có sẵn tại thư mục `project-ai-context/_templates/`.

## 7. Examples

### 7.1 Good Example

```markdown
// Trình tự nạp bối cảnh của Agent khi nhận task: "Sửa lỗi tính trợ cấp thai sản"
1. Đọc: `project-ai-context/domains/benefit/CONTEXT.md` (Hiểu ranh giới domain phúc lợi)
2. Đọc: `project-ai-context/domains/benefit/sub-benefits/birth/CONTEXT.md` (Thực thể BirthRecord)
3. Đọc: `project-ai-context/domains/benefit/sub-benefits/birth/rules.md` (Quy tắc hạn mức 3.000.000 VNĐ)
-> Bỏ qua không nạp: childcare, coupon, family-event và infrastructure.
```
*Giải thích:* Agent nạp tối ưu, đúng trọng tâm nghiệp vụ thai sản, tiết kiệm ngữ cảnh và tránh phân tâm.

### 7.2 Bad Example

```markdown
// Vi phạm quy tắc nạp bối cảnh:
Tôi sẽ đọc toàn bộ tất cả 35 file trong project-ai-context/ để có cái nhìn toàn diện nhất 
về công ty trước khi sửa một dòng code trong hàm tính toán trợ cấp thai sản.
```
*Giải thích:* Nạp bừa bãi làm tràn context window, dễ dẫn đến ảo giác và làm giảm sút chất lượng suy luận của mô hình.

## 8. Constraints and Restrictions

- Tuyệt đối không sao chép các thông tin bảo mật, IP máy chủ hoặc cấu hình mạng từ tài liệu bối cảnh vào các kênh mở.
- Không tự ý sửa đổi các file bối cảnh nghiệp vụ (`project-ai-context/domains/`) khi chưa có sự xác nhận từ Domain Owner.

## 9. Validation Checklist

- [ ] Đường dẫn đến `project-ai-context/` đã được kiểm tra tính tồn tại thực tế.
- [ ] Chỉ có các tệp `CONTEXT.md` và `rules.md` liên quan trực tiếp đến tác vụ được nạp.
- [ ] Danh sách các tệp bối cảnh đã đọc được trích dẫn rõ trong tài liệu phân tích.
- [ ] Các thông tin chưa chắc chắn hoặc mâu thuẫn đã được đánh dấu rõ ràng là "Cần xác minh".

## 10. References

- [project-ai-context README](../../../project-ai-context/README.md)
- [context-loading.md](../workflows/_shared/context-loading.md)
- [global-operating-rules.md](./global-operating-rules.md)
