---
name: confluent-publish
description: >
  Chuẩn bị, review và xuất bản tài liệu kỹ thuật lên Confluence theo đúng
  quy trình xin phép và xác nhận của dự án. Kích hoạt khi người dùng yêu cầu:
  "publish tài liệu lên Confluence", "đẩy doc lên wiki", "tạo Confluence page",
  "cập nhật trang Confluence", "xuất bản tài liệu kỹ thuật".
---

# Confluent Publish

## 1. Purpose

Cung cấp quy trình có kiểm soát để chuẩn bị, review và xuất bản tài liệu kỹ
thuật lên Confluence. Đảm bảo nội dung được xác nhận trước khi publish, không
rò rỉ thông tin nhạy cảm, và mọi hành động push đều có approval rõ ràng.

## 2. Scope and Boundaries

### In Scope
- Chuẩn bị và format tài liệu kỹ thuật để publish lên Confluence.
- Xác nhận Space Key, Page ID hoặc URL đích với người dùng trước khi publish.
- Thực thi lệnh publish qua MCP Confluence khi credential đã được cấu hình.
- Lưu task note offline khi MCP chưa cấu hình hoặc publish thất bại.
- Xác minh kết quả publish thực tế và ghi nhận link trang đã tạo.

### Out of Scope
- Tự động publish mà không có sự xác nhận của người dùng.
- Xóa hoặc archive trang Confluence hiện có.
- Quản lý quyền truy cập Confluence Space hoặc người dùng.
- Publish nội dung không thuộc phạm vi task đang thực hiện.

## 3. Inputs and Preconditions

### Inputs
- **Nội dung tài liệu:** Markdown hoặc nội dung đã được chuẩn bị.
- **Space Key:** Định danh Confluence Space đích (ví dụ: `DEX`, `TEAM`).
- **Thông tin trang:** Page title, Parent Page ID (nếu tạo trang con).
- **Xác nhận của người dùng:** Đồng ý publish rõ ràng bằng ngôn ngữ tự nhiên.

### Preconditions
- Người dùng đã xác nhận nội dung và đích publish.
- MCP Confluence được cấu hình với credential hợp lệ (nếu publish thực tế).
- Nội dung đã được review và không chứa thông tin nhạy cảm.
- Tham khảo `../../steering/approval-and-push-policy.md` trước khi thực thi.

## 4. Execution Workflow

### Step 1: Xác nhận Thông tin

- Xác nhận Space Key và thông tin trang đích với người dùng.
- Hỏi rõ: "Bạn muốn publish lên Space nào? Page title là gì?"
- Nếu thiếu thông tin đích → từ chối publish, lưu task note offline.

### Step 2: Review Nội dung

- Đọc toàn bộ nội dung tài liệu cần publish.
- Kiểm tra: không chứa secret, token, PII, log thô, hoặc thông tin nội bộ nhạy cảm.
- Format nội dung phù hợp với Confluence markup hoặc Storage Format nếu cần.

### Step 3: Xin Approval

- Trình bày tóm tắt: nội dung sẽ publish, Space đích, page title.
- Hỏi xác nhận cuối: "Bạn có đồng ý publish tài liệu này không? (Yes/No)"
- Chỉ tiếp tục khi nhận được xác nhận rõ ràng.

### Step 4: Thực thi Publish

- Nếu MCP Confluence available: gọi MCP tool với payload đã làm sạch.
- Nếu MCP không available: thông báo rõ ràng và lưu tài liệu vào task note offline bằng skill `note-generator`.
- Không gửi request thứ hai nếu request đầu đã thành công.

### Step 5: Xác minh và Báo cáo

- Xác minh kết quả: lấy link trang thực tế từ response của MCP.
- Ghi nhận: Page URL, Page ID, thời điểm publish.
- Không tuyên bố thành công nếu chưa nhận được xác nhận từ Confluence API.
- Lưu kết quả vào task note theo `../note-generator/SKILL.md`.

## 5. Tools and Integrations

### Available Tools
- **read:** Đọc nội dung tài liệu nguồn.
- **write:** Lưu task note offline khi publish thất bại.
- **shell:** Gọi MCP CLI nếu không có native MCP tool.

### MCP Integrations
- **MCP Confluence:** Publish tài liệu lên Confluence Space.
  - Operations: `create_page`, `update_page`, `get_page`.
  - Required: Space Key, Page Title, Content (Storage Format).
  - Nếu không available: lưu offline, không giả lập kết quả.

## 6. Processing Rules and Guidelines

### General Rules
- PHẢI xin approval trước mỗi hành động publish.
- PHẢI xác nhận Space Key và Page Title trước khi publish.
- KHÔNG được publish khi thiếu thông tin đích hoặc chưa được approve.
- KHÔNG được lưu credential hoặc token trong file.

### Decision Rules
- MCP không available → lưu task note offline bằng `note-generator`, thông báo người dùng.
- Nội dung chứa secret/PII → từ chối publish, yêu cầu làm sạch trước.
- Người dùng không xác nhận → dừng lại, không tiếp tục.
- Publish thất bại → báo lỗi thực tế, không tuyên bố thành công.

### Error Handling
- MCP timeout hoặc lỗi API → báo lỗi cụ thể, lưu note offline.
- Space Key không hợp lệ → yêu cầu người dùng cung cấp lại.
- Credential hết hạn → thông báo cần renew, không tự động renew.

## 7. Output and Artifacts

### Expected Outputs
- Xác nhận publish thành công kèm Page URL thực tế.
- Hoặc task note offline nếu publish không thực hiện được.

### File Generation
- Output location: `notes/<TASK-ID>/` (khi lưu offline)
- File format: Markdown (`.md`)
- Naming: `04-push-log.md` theo convention của `note-generator`
- Nội dung: Page title, Space Key, nội dung tài liệu, lý do lưu offline.

## 8. Quality and Validation

- Nội dung không chứa secret, token, PII trước khi publish.
- Approval từ người dùng được ghi nhận rõ ràng.
- Page URL thực tế được xác minh sau publish.
- Task note offline được tạo khi publish thất bại hoặc không thể thực hiện.

## 9. Constraints and Safety

- KHÔNG tự publish mà không có xác nhận người dùng.
- KHÔNG lưu Confluence token hoặc API key trong bất kỳ file nào.
- KHÔNG publish thông tin nhạy cảm: secret, PII, nội dung chưa được review.
- KHÔNG thực hiện destructive action (xóa, archive) trừ khi được yêu cầu và approve.
- Tuân thủ `../../steering/approval-and-push-policy.md` ở mọi bước.

## 10. Completion Criteria

Skill hoàn thành khi:
- [ ] Nội dung đã được review và làm sạch.
- [ ] Người dùng đã xác nhận Space Key, Page Title và đồng ý publish.
- [ ] Publish thành công với Page URL thực tế được ghi nhận, HOẶC
- [ ] Task note offline được lưu khi publish không thực hiện được.
- [ ] Không có thông tin nhạy cảm nào bị rò rỉ.

## 11. References and Resources

- `../../steering/approval-and-push-policy.md` — Quy trình xin phép và push.
- `../../steering/security-policy.md` — Chính sách bảo mật thông tin.
- `../note-generator/SKILL.md` — Lưu task note offline khi không publish được.
