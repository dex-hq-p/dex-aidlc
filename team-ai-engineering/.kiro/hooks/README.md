# Kiro Hooks Subsystem

Thư mục này chứa các cấu hình Hook tự động hóa (Event-Driven Hooks) theo chuẩn **Kiro Hooks v1**. Các hooks này đóng vai trò là rào chắn an toàn (guardrails) và bộ kích hoạt tự động gắn liền với vòng đời làm việc trong workspace.

---

## 1. Danh mục Hooks Hiện hữu

| Tên Hook | Tệp cấu hình | Trigger | Matcher | Loại Action | Mục đích |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Git Push Approval Gate** | [`before-git-push.json`](./before-git-push.json) | `PreToolUse` | `shell` | `command` (`python3 require_push_approval.py`) | Chặn câu lệnh `git push` nếu thiếu marker phê duyệt một lần (`.kiro/local/push-approval.json`). |
| **ESLint after File Save** | [`after-file-edit.json`](./after-file-edit.json) | `PostFileSave` | `\.(tsx\|jsx)$` | `agent` | Nhắc AI Agent tự động chạy linter/format cho file React vừa được chỉnh sửa. |

---

## 2. Cơ chế Hoạt động của Push Approval Gate

- **Script thẩm định:** [`require_push_approval.py`](./require_push_approval.py) (85 dòng code).
- **Trạng thái phê duyệt:** Đọc từ file tạm cục bộ `.kiro/local/push-approval.json` (bị Git ignore).
- **Yêu cầu dữ liệu trong marker:**
  - `task_id`: Mã tác vụ hợp lệ.
  - `approved_by`: Danh tính kỹ sư phê duyệt.
  - `approved_at`: Thời điểm phê duyệt (ISO-8601).
  - `expires_at`: Thời điểm hết hạn (tối đa 10 phút, tự hủy sau khi dùng).
  - `remote`: Khớp chính xác remote trong câu lệnh push (ví dụ: `origin`).
  - `branch`: Khớp chính xác branch trong câu lệnh push.
- **Hành vi chặn:** Nếu không có marker hoặc marker không khớp, script thoát với exit code `2`, Kiro sẽ chặn đứng lệnh shell không cho thực thi.

---

## 3. Tạo mới Hook

Khi cần tạo thêm Hook tự động hóa cho dự án:
1. Sử dụng tệp mẫu: [`../../templates/hook-template.json`](../../templates/hook-template.json) hoặc [`.kiro/templates/hook-template.json`](../templates/hook-template.json).
2. Sử dụng Prompt Template: [`../../templates/author-hook-prompt-template.md`](../../templates/author-hook-prompt-template.md).
3. Đặt file cấu hình mới tại `.kiro/hooks/<descriptive-name>.json` tuân thủ Kiro Hooks v1 schema.

---

## 4. Nguyên tắc Vận hành An toàn

- Hooks là cơ chế bảo vệ bổ trợ ở máy cục bộ (guardrail); không thay thế việc kiểm duyệt Pull Request phía server.
- Sử dụng `command` action cho các tác vụ mang tính tất định (chạy linter, kiểm tra file marker).
- Sử dụng `agent` action khi cần AI suy luận hoặc đưa ra lời nhắc ngữ cảnh.
- Mọi câu lệnh command action phải có cấu hình `timeout` hợp lý (tránh treo tiến trình ngầm).
