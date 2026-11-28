---
name: jira-fetch
description: >
  Lấy, đọc và tóm tắt thông tin Jira issue khi người dùng cung cấp issue key
  và MCP Jira đã được cấu hình. Kích hoạt khi người dùng yêu cầu: "lấy thông tin
  Jira", "xem task DEX-123", "đọc acceptance criteria Jira", "kiểm tra yêu cầu
  issue", "fetch Jira ticket", "xem mô tả task".
---

# Jira Fetch

## 1. Purpose

Cung cấp quy trình có kiểm soát để truy xuất thông tin Jira issue, trích xuất
acceptance criteria, mục tiêu task và trạng thái hiện tại. Giúp agent và người
dùng có đầy đủ context cần thiết trước khi bắt đầu implement, đồng thời đảm
bảo không rò rỉ thông tin nhạy cảm trong quá trình xử lý.

## 2. Scope and Boundaries

### In Scope
- Truy xuất Jira issue theo issue key (ví dụ: `DEX-123`).
- Trích xuất: summary, description, acceptance criteria, status, assignee, priority.
- Tóm tắt yêu cầu nghiệp vụ và technical requirements từ issue.
- Liệt kê các linked issues, subtasks và dependencies.
- Phân biệt rõ nội dung thực tế trong issue với suy luận của agent.

### Out of Scope
- Chỉnh sửa, cập nhật hoặc transition trạng thái Jira issue.
- Tạo comment hoặc log work lên Jira (trừ khi được yêu cầu rõ ràng).
- Truy xuất nhiều issue theo filter hoặc JQL mà không có issue key cụ thể.
- Xóa hoặc archive Jira issue.

## 3. Inputs and Preconditions

### Inputs
- **Issue Key:** Định danh Jira issue (ví dụ: `DEX-123`, `TEAM-456`). **Bắt buộc.**
- **Fields cần lấy (Tùy chọn):** Danh sách field cụ thể nếu chỉ cần một phần thông tin.
- **Context task:** Mô tả ngắn về task đang thực hiện để tóm tắt đúng trọng tâm.

### Preconditions
- MCP Jira được cấu hình với credential hợp lệ.
- Issue Key hợp lệ và tồn tại trong project.
- Nếu MCP không available: yêu cầu người dùng copy/paste nội dung issue.
- Tham khảo `../../steering/global-operating-rules.md` để biết quy tắc đọc context.

## 4. Execution Workflow

### Step 1: Xác nhận Issue Key

- Kiểm tra issue key có đúng format không (ví dụ: `[A-Z]+-[0-9]+`).
- Nếu thiếu hoặc không rõ → hỏi người dùng: "Bạn muốn xem issue nào? (ví dụ: DEX-123)"
- Không tự suy luận issue key từ context.

### Step 2: Truy xuất Issue

- Gọi MCP Jira tool với issue key đã xác nhận.
- Nếu MCP không available → thông báo rõ ràng và yêu cầu người dùng cung cấp nội dung thủ công.
- Chỉ đọc issue được yêu cầu, không truy xuất thêm issue khác.

### Step 3: Phân tích và Trích xuất

- Trích xuất các thông tin cốt lõi:
  - **Summary:** Tiêu đề ngắn gọn của issue.
  - **Description:** Mô tả chi tiết yêu cầu.
  - **Acceptance Criteria:** Danh sách điều kiện hoàn thành.
  - **Status:** Trạng thái hiện tại (To Do, In Progress, Done...).
  - **Priority:** Mức ưu tiên (Blocker, Critical, Major, Minor).
  - **Linked Issues / Subtasks:** Các issue liên quan.
- Phân biệt rõ: "Nội dung trong Jira" vs "Suy luận của tôi".

### Step 4: Tóm tắt Có Cấu trúc

- Trình bày theo format rõ ràng:
  ```
  ## Jira Issue: <KEY>
  **Summary:** ...
  **Status:** ...
  **Priority:** ...

  ### Mục tiêu
  ...

  ### Acceptance Criteria
  - [ ] ...
  - [ ] ...

  ### Dependencies / Linked Issues
  - ...
  ```
- Không thêm thông tin không có trong issue.

### Step 5: Báo cáo

- Xác nhận đã đọc xong issue và trình bày tóm tắt cho người dùng.
- Nếu issue thiếu acceptance criteria → thông báo rõ ràng, không tự bịa.
- Ghi nhận issue key vào task note nếu cần audit trail.

## 5. Tools and Integrations

### Available Tools
- **read:** Đọc steering files và context liên quan.
- **write:** Lưu tóm tắt issue vào task note nếu cần.

### MCP Integrations
- **MCP Jira:** Truy xuất thông tin Jira issue.
  - Operations: `get_issue`, `get_issue_fields`.
  - Required: Issue Key.
  - Nếu không available: yêu cầu người dùng cung cấp nội dung thủ công.

## 6. Processing Rules and Guidelines

### General Rules
- CHỈ đọc issue được yêu cầu, không truy xuất thêm.
- PHẢI phân biệt nội dung thực tế trong Jira với suy luận của agent.
- KHÔNG sửa, comment hoặc transition issue nếu chưa được yêu cầu rõ ràng.
- KHÔNG copy thông tin nhạy cảm (PII, credential, internal URL) vào note.

### Decision Rules
- MCP không available → yêu cầu người dùng copy/paste nội dung issue.
- Issue key không tồn tại → báo lỗi, yêu cầu xác nhận lại.
- Issue không có acceptance criteria → thông báo rõ, không tự suy luận.
- Issue đã Done/Closed → thông báo trạng thái cho người dùng trước khi tiếp tục.

### Error Handling
- MCP timeout → thử lại một lần, nếu vẫn thất bại thì yêu cầu thủ công.
- Không có quyền đọc issue → báo lỗi permission, không tự escalate.
- Issue bị xóa hoặc không tồn tại → báo rõ ràng cho người dùng.

## 7. Output and Artifacts

### Expected Outputs
- Tóm tắt có cấu trúc của Jira issue (summary, acceptance criteria, status).
- Danh sách linked issues và subtasks.
- Cảnh báo nếu issue thiếu thông tin quan trọng.

### File Generation (tùy chọn)
- Output location: `notes/<TASK-ID>/`
- File: `01-analysis.md`
- Nội dung: Issue key, summary, acceptance criteria, context đọc được.

## 8. Quality and Validation

- Tóm tắt phản ánh đúng nội dung trong Jira, không thêm thông tin không có.
- Acceptance criteria được trích xuất đầy đủ và rõ ràng.
- Không có thông tin nhạy cảm trong output.
- Issue key và trạng thái được xác nhận đúng.

## 9. Constraints and Safety

- KHÔNG sửa hoặc transition Jira issue khi không được yêu cầu.
- KHÔNG lưu Jira token hoặc credential trong bất kỳ file nào.
- KHÔNG copy PII hoặc nội dung nhạy cảm vào task note.
- KHÔNG tự suy luận acceptance criteria khi issue không có.

## 10. Completion Criteria

Skill hoàn thành khi:
- [ ] Issue key đã được xác nhận hợp lệ.
- [ ] Nội dung issue đã được truy xuất thành công.
- [ ] Tóm tắt có cấu trúc đã được trình bày cho người dùng.
- [ ] Acceptance criteria đã được liệt kê rõ ràng (hoặc thông báo thiếu).
- [ ] Không có thông tin nhạy cảm bị rò rỉ.

## 11. References and Resources

- `../../steering/global-operating-rules.md` — Quy tắc đọc context và tương tác.
- `../../steering/context-loading-protocol.md` — Quy trình load context trước khi thực thi.
- `../note-generator/SKILL.md` — Lưu tóm tắt issue vào task note.
