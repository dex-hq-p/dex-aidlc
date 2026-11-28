---
name: note-generator
description: >
  Tạo và duy trì task note offline theo template khi tài liệu chưa được publish
  hoặc cần lưu audit trail cục bộ. Kích hoạt khi người dùng yêu cầu: "tạo note",
  "ghi chú task", "lưu ghi chép offline", "tạo task note", "save task note".
---

# Note Generator

## 1. Purpose

Cung cấp quy trình chuẩn để tạo, lưu và quản lý các task note offline cho các
hoạt động chưa được công khai (ví dụ: chưa publish tài liệu, chưa push code).
Giúp bảo đảm mọi quyết định, trạng thái và kết quả được ghi lại một cách
có cấu trúc, dễ truy xuất và không rò rỉ thông tin nhạy cảm.

## 2. Scope and Boundaries

### In Scope
- Tạo file note theo template `templates/task-note-template.md`.
- Đặt note vào thư mục `notes/<TASK-ID>/` với tên file tuần tự (`01-analysis.md`,
  `02-solution.md`, `03-approval.md`, `04-push-log.md`).
- Ghi lại trạng thái, quyết định, thời gian thực tế và link liên quan.
- Lưu note dưới dạng Markdown (`.md`).
- Xác nhận với người dùng trước khi tạo note mới.

### Out of Scope
- Publish note lên Confluence hoặc hệ thống chia sẻ công cộng.
- Xóa hoặc chỉnh sửa note đã tồn tại mà không có yêu cầu và approval.
- Lưu thông tin nhạy cảm như secret, token, PII trong note.
- Tự động commit/push note lên repository mà không có approval.

## 3. Inputs and Preconditions

### Inputs
- **Task ID:** Định danh duy nhất của task (ví dụ: `DEX-123`).
- **Note type:** Giai đoạn cần ghi chú (`analysis`, `solution`, `approval`, `push-log`).
- **Content:** Nội dung chi tiết (có thể lấy từ context hiện tại).
- **Xác nhận của người dùng:** Đồng ý tạo note.

### Preconditions
- Thư mục `notes/` đã được thêm vào `.gitignore` (để không commit).\
- Template `templates/task-note-template.md` tồn tại và có quyền đọc.
- Người dùng đã cung cấp Task ID và loại note.

## 4. Execution Workflow

### Step 1: Xác nhận Thông tin

- Hỏi người dùng: "Bạn muốn tạo note cho task ID nào?" và loại note nào.
- Xác nhận nội dung hoặc lấy nội dung từ context hiện tại.
- Kiểm tra rằng Task ID hợp lệ (định dạng `^[A-Z]+-[0-9]+$`).

### Step 2: Chuẩn bị Thư mục và Tên File

- Đảm bảo thư mục `notes/<TASK-ID>/` tồn tại; nếu chưa có, tạo mới.
- Xác định tên file dựa trên loại note:
  - `analysis` → `01-analysis.md`
  - `solution` → `02-solution.md`
  - `approval` → `03-approval.md`
  - `push-log` → `04-push-log.md`
- Nếu file đã tồn tại, hỏi người dùng có muốn ghi đè không.

### Step 3: Tạo Nội dung Note

- Đọc template `templates/task-note-template.md`.
- Thay thế placeholder `{TASK_ID}`, `{DATE}`, `{CONTENT}` bằng giá trị thực.
- Thêm thông tin bổ sung: thời gian tạo, người tạo (nếu có), link liên quan.

### Step 4: Ghi File

- Sử dụng `write` tool để tạo file Markdown ở đường dẫn `notes/<TASK-ID>/<filename>`.
- Đảm bảo file không chứa secret, token hoặc thông tin nhạy cảm.

### Step 5: Báo cáo

- Thông báo cho người dùng file đã được tạo, vị trí và tên file.
- Nếu có lỗi (đường dẫn không tồn tại, permission), báo lỗi chi tiết.

## 5. Tools and Integrations

### Available Tools
- **read:** Đọc template file.
- **write:** Ghi note Markdown.
- **shell:** Tạo thư mục (nếu cần) bằng `mkdir -p`.

### MCP Integrations
- Không cần MCP cho note offline; chỉ lưu cục bộ.

## 6. Processing Rules and Guidelines

### General Rules
- PHẢI xác nhận với người dùng trước khi tạo bất kỳ note nào.
- KHÔNG lưu credential, secret, PII trong note.
- NOTE luôn được lưu trong thư mục `notes/` và được `.gitignore`.
- NOTE phải có tiêu đề và ngày tạo rõ ràng.

### Decision Rules
- Thư mục không tồn tại → tạo thư mục mới.
- File đã tồn tại → hỏi người dùng có ghi đè không.
- Nội dung chứa secret hoặc token → từ chối, yêu cầu làm sạch.

### Error Handling
- Lỗi ghi file (permission) → báo lỗi, đề xuất tạo thư mục hoặc kiểm tra quyền.
- Template không tồn tại → báo lỗi, yêu cầu người dùng cung cấp template.
- Task ID không hợp lệ → yêu cầu người dùng cung cấp lại.

## 7. Output and Artifacts

### Expected Outputs
- Đường dẫn và tên file note đã tạo.
- Nội dung note theo template, không có thông tin nhạy cảm.

### File Generation
- Output location: `notes/<TASK-ID>/`.
- File format: Markdown (`.md`).
- Naming convention: `01-analysis.md`, `02-solution.md`, `03-approval.md`, `04-push-log.md`.
- Nội dung: tiêu đề, ngày, task ID, nội dung chi tiết.

## 8. Quality and Validation

- Kiểm tra file không chứa secret/tokens.
- Kiểm tra ngày tạo đúng định dạng ISO (YYYY-MM-DD).
- Kiểm tra rằng Task ID và loại note khớp với yêu cầu.
- Đảm bảo file được ghi thành công và thông báo cho người dùng.

## 9. Constraints and Safety

- KHÔNG lưu secret, token, PII trong note.
- KHÔNG publish note lên hệ thống công cộng mà không có approval.
- KHÔNG tự động commit/push note lên repo.
- Tuân thủ `../../steering/approval-and-push-policy.md` khi tạo push-log note.

## 10. Completion Criteria

Skill hoàn thành khi:
- [ ] Task ID và loại note đã được xác nhận.
- [ ] Thư mục `notes/<TASK-ID>/` đã tồn tại hoặc được tạo.
- [ ] Nội dung note đã được tạo dựa trên template và ghi vào file.
- [ ] Không có thông tin nhạy cảm trong note.
- [ ] Người dùng nhận được báo cáo thành công.

## 11. References and Resources

- `../../steering/approval-and-push-policy.md` — Quy trình approval cho push log.
- `../../steering/security-policy.md` — Không lưu secret trong note.
- `../confluent-publish/SKILL.md` — Khi publish không thành công, lưu note.
- `templates/task-note-template.md` — Template chuẩn cho note.
