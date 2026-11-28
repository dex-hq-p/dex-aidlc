---
inclusion: always
---

# Development Lifecycle Process

## 1. Purpose

Quy chuẩn hóa quy trình phát triển phần mềm theo vòng đời AIDLC (AI-Driven Development Life Cycle). Định nghĩa trình tự các giai đoạn bắt buộc, điều kiện chuyển pha và các trạm kiểm soát (checkpoints) nhằm bảo đảm mọi tính năng hoặc sửa lỗi đều được phân tích thấu đáo, phê duyệt rõ ràng và kiểm thử đầy đủ trước khi bàn giao.

## 2. Scope

- **Áp dụng cho:** Tất cả các Agent thực hiện các luồng công việc (workflows): phát triển tính năng mới (`new-feature`), sửa lỗi (`bug-detection`/`maintenance`), tái cấu trúc (`refactor`) và đánh giá kiến trúc (`architecture-review`).
- **Phạm vi kỹ thuật:** Toàn bộ chu trình từ khi tiếp nhận Task ID đến khi hoàn tất kiểm tra mã nguồn tại kho cục bộ.
- **Loại trừ:** Không quản lý chi tiết việc cấp phát hạ tầng hay triển khai CI/CD thực tế trên AWS.
- **Quan hệ phụ thuộc:** Tương thích với các mẫu tài liệu tại `templates/` và giao thức tại `approval-and-push-policy.md`.

## 3. Context

Trong mô hình AIDLC của Kiro IDE, việc lập trình tự phát thiếu kế hoạch (vibe coding) bị nghiêm cấm vì dễ gây tràn context window, sai lệch logic nghiệp vụ và phát sinh lỗi tiềm ẩn. Thay vào đó, quy trình Spec-Driven Development được thực thi: Agent chia tách công việc thành các bước độc lập với ngữ cảnh sạch (clean context), tuân thủ kiểm duyệt con người tại các điểm rẽ nhánh quan trọng.

## 4. Principles

- **Spec-First, Code-Later:** Tuyệt đối không sinh mã nguồn khi thiết kế và giải pháp chưa được thẩm định và phê duyệt.
- **Small & Atomic Increments:** Chia nhỏ các thay đổi thành các bước khả thi, có khả năng cô lập và dễ kiểm tra hồi quy.
- **Mandatory Quality Gate:** Mỗi giai đoạn phải có sản phẩm đầu ra (artifact) đạt chuẩn trước khi bước sang giai đoạn tiếp theo.
- **Strict Boundary Preservation:** Không thay đổi bất kỳ hành vi hoặc hợp đồng giao diện nào ngoài phạm vi của Task ID.

## 5. Rules and Standards

### 5.1 Trình tự 7 Giai đoạn AIDLC

- **MUST:** Tuân thủ tuần tự 7 pha của quy trình:
  1. **Phase 1 - Analyze (Phân tích):** Làm rõ yêu cầu, xác nhận Task ID, đọc context liên quan từ `project-ai-context/`, xác định ranh giới ảnh hưởng, lập tài liệu phân tích theo `templates/analysis-template.md`.
  2. **Phase 2 - Design (Thiết kế giải pháp):** Solution Architect đề xuất phương án kiến trúc, mô hình dữ liệu, thay đổi API, trade-offs và chiến lược kiểm thử theo `templates/solution-template.md`.
  3. **Phase 3 - Checkpoint Approval (Phê duyệt giải pháp):** Trạm kiểm soát bắt buộc. Dừng thực thi và đợi người dùng xác nhận rõ ràng; ghi nhận quyết định theo `templates/approval-template.md`.
  4. **Phase 4 - Implement (Triển khai mã nguồn):** Sau khi được duyệt, chuyển giao cho kỹ sư chuyên môn (Backend, Frontend, DBA) hiện thực hóa mã nguồn đúng theo bản thiết kế đã duyệt.
  5. **Phase 5 - Verify (Kiểm thử & Rà soát):** Thực thi các bài kiểm tra mục tiêu (unit test, linting), Code Reviewer rà soát diff theo checklist chất lượng.
  6. **Phase 6 - Deliver (Bàn giao):** Báo cáo kết quả kiểm thử, xin quyền commit và push riêng biệt theo chính sách bàn giao.
  7. **Phase 7 - Audit (Lưu vết):** Lưu lại toàn bộ ghi chú công việc vào `notes/<TASK-ID>/` để bảo đảm tính truy vết.

### 5.2 Rào chắn Checkpoint Approval

- **MUST:** Dừng mọi thao tác can thiệp mã nguồn tại Bước 3 nếu chưa nhận được phản hồi chấp thuận từ kỹ sư con người.
- **MUST NOT:** Coi sự im lặng, câu lệnh tiếp tục chung chung, hoặc việc yêu cầu sửa tài liệu là sự chấp thuận cho phép bắt đầu viết code.
- **SHOULD:** Tái sử dụng các mẫu ghi chú tại thư mục `templates/` để duy trì định dạng tài liệu thống nhất cho toàn bộ dự án.

## 6. Implementation Guidelines

- **Khi phát hiện thay đổi kiến trúc trong quá trình code:** Nếu trong Phase 4 phát sinh vấn đề kỹ thuật buộc phải thay đổi giải pháp kiến trúc đã duyệt, Agent phải dừng viết code, cập nhật lại tài liệu giải pháp và quay lại Phase 3 để xin phê duyệt lại.
- **Kiểm thử lũy tiến:** Viết hoặc cập nhật bài kiểm thử tương ứng ngay song song với mã nguồn mới; không dồn việc viết test về sau.
- **Xử lý tác vụ nhỏ (Bugfix/Refactor đơn giản):** Có thể tinh gọn pha phân tích và thiết kế nhưng vẫn phải thông báo tóm tắt nguyên nhân và phương án sửa lỗi trước khi can thiệp vào file mã nguồn.

## 7. Examples

### 7.1 Good Example

```markdown
// Phản hồi của Agent khi kết thúc Phase 2:
Tôi đã hoàn thành bản đề xuất giải pháp cho Task [BENEFIT-102] tại `notes/BENEFIT-102/02-solution.md`.
Tóm tắt giải pháp: Bổ sung validation tuổi con dưới 6 tuổi tại ChildcareService.java và viết 3 test cases.
Hiện tại hệ thống đang ở Phase 3: Checkpoint Approval. 
Vui lòng kiểm tra và phản hồi xác nhận để tôi tiến hành triển khai mã nguồn (Phase 4).
```
*Giải thích:* Agent dừng đúng trạm kiểm soát, tóm tắt rõ giải pháp, dẫn chiếu artifact cụ thể và chờ phê duyệt.

### 7.2 Bad Example

```markdown
// Vi phạm quy trình:
Tôi vừa đọc yêu cầu và thấy rất đơn giản nên đã sửa luôn file ChildcareService.java, 
xóa luôn kiểm tra cũ và commit mã nguồn mới lên git.
```
*Giải thích:* Nhảy cóc bỏ qua Phase 1, 2, 3; không có tài liệu phân tích, không có phê duyệt và tự ý sửa code/commit.

## 8. Constraints and Restrictions

- Không được phép chuyển sang Phase 4 khi chưa có trạng thái `APPROVED` tại Phase 3.
- Không được gộp chung tác vụ sửa lỗi nghiệp vụ với việc tái cấu trúc mã nguồn diện rộng trong cùng một Task ID.
- Không tiến hành bàn giao (Deliver) nếu các bài kiểm tra tự động liên quan chưa được thực thi hoặc đang báo lỗi.

## 9. Validation Checklist

- [ ] Task ID được xác định rõ ràng và tạo thư mục ghi chú `notes/<TASK-ID>/`.
- [ ] Tài liệu phân tích yêu cầu đã được khởi tạo theo mẫu.
- [ ] Bản đề xuất giải pháp kỹ thuật đã nêu rõ các tệp tin dự kiến thay đổi và chiến lược test.
- [ ] Đã có văn bản phê duyệt tường minh từ kỹ sư trước khi viết dòng code đầu tiên.
- [ ] Các ca kiểm thử đơn vị tương ứng đã được chạy và báo cáo kết quả.

## 10. References

- [project-design-overview.md](../../docs/project-design-overview.md)
- [01-analyze.md](../workflows/new-feature/01-analyze.md)
- [03-CHECKPOINT-APPROVE.md](../workflows/new-feature/03-CHECKPOINT-APPROVE.md)
- [approval-and-push-policy.md](./approval-and-push-policy.md)
