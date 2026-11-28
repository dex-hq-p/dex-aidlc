---
inclusion: always
---

# Approval and Push Policy

## 1. Purpose

Thiết lập cơ chế kiểm soát tối cao của kỹ sư con người đối với việc bàn giao và đẩy dữ liệu ra bên ngoài (Git remote, Confluence space). Ngăn chặn tuyệt đối tình trạng AI Agent tự ý đưa mã nguồn chưa kiểm duyệt lên nhánh chung hoặc rò rỉ tài liệu nội bộ, bảo đảm tính toàn vẹn và an toàn của kho mã nguồn doanh nghiệp.

## 2. Scope

- **Áp dụng cho:** Tất cả các Agent, đặc biệt là Task Coordinator, Backend Engineer, Frontend Engineer và DevOps Engineer.
- **Phạm vi kỹ thuật:** Mọi thao tác tạo git commit, thực thi lệnh `git push`, tạo PR, và đẩy tài liệu qua Confluence MCP server.
- **Loại trừ:** Các thao tác lưu trữ file cục bộ trong thư mục nội bộ `notes/<TASK-ID>/`.
- **Quan hệ phụ thuộc:** Tích hợp trực tiếp với Kiro PreToolUse Hook tại `.kiro/hooks/before-git-push.json` và script thẩm định `.kiro/hooks/require_push_approval.py`.

## 3. Context

Trong quá trình phát triển tự động hóa, nguy cơ lớn nhất là việc agent tự động đẩy mã lỗi hoặc cấu hình nguy hiểm lên repository mà kỹ sư chưa kịp rà soát. Do đó, hệ thống cài đặt cơ chế "Push Gate" 2 lớp: lớp thỏa thuận bằng ngôn ngữ giao tiếp và lớp khóa cứng bằng script kỹ thuật (Python Hook chặn tool execution).

## 4. Principles

- **Separation of Permissions:** Quyền tạo commit và quyền thực thi `git push` là hai quyền hoàn toàn tách biệt; được phép commit không đồng nghĩa được phép push.
- **Explicit Destination Required:** Mọi sự phê duyệt phải gắn liền với đích đến cụ thể (remote, branch cho Git; không gian, topic cho Confluence).
- **Time-Bound Single-Use Token:** Phê duyệt push chỉ có giá trị sử dụng một lần và có thời hạn hiệu lực tối đa 10 phút.
- **No Blanket Approval:** Phê duyệt chỉ có giá trị cho đúng Task ID hiện tại, không tự động suy diễn sang các lần push tiếp theo hoặc task khác.

## 5. Rules and Standards

### 5.1 Quản trị Đẩy Tài liệu (Confluence Publishing)

- **MUST:** Khi tài liệu phân tích hoặc giải pháp hoàn tất, Agent phải hỏi người dùng theo mẫu:
  > *"Tài liệu đã sẵn sàng. Bạn có muốn push lên Confluent không? Nếu có, vui lòng cung cấp link/topic và xác nhận cho phép push. Nếu không, tôi sẽ lưu note offline theo Task ID."*
- **MUST NOT:** Kích hoạt Confluence MCP server khi người dùng chưa đồng ý rõ ràng hoặc chưa cung cấp link/topic đích cụ thể.
- **MUST:** Mặc định lưu trữ tài liệu dưới dạng offline note tại `notes/<TASK-ID>/` nếu người dùng từ chối, chưa phản hồi hoặc chưa cấu hình MCP.

### 5.2 Quản trị Đẩy Mã nguồn (Git Commit & Push)

- **MUST:** Khi hoàn thành code và kiểm thử, Agent phải hỏi người dùng theo mẫu:
  > *"Code đã hoàn thiện. Bạn có muốn tôi tạo commit và push không? Nếu có, vui lòng xác nhận quyền tạo commit, remote/branch đích và quyền chạy `git push`."*
- **MUST:** Yêu cầu người dùng xác nhận đủ 3 yếu tố trước khi push:
  1. Quyền tạo commit cho diff hiện tại.
  2. Tên remote và branch đích cụ thể (ví dụ: `origin feature/BENEFIT-102-childcare`).
  3. Quyền thực thi lệnh `git push`.
- **MUST:** Chỉ tạo file đánh dấu phê duyệt tạm thời `.kiro/local/push-approval.json` sau khi đã nhận đủ xác nhận tường minh từ người dùng. File này bắt buộc chứa:
  - `task_id`: Mã định danh task.
  - `approved_by`: Định danh người phê duyệt (lấy từ thông tin người dùng cung cấp).
  - `approved_at`: Thời điểm phê duyệt (ISO-8601).
  - `expires_at`: Thời điểm hết hạn (tối đa 10 phút kể từ lúc duyệt).
  - `remote`: Tên remote đích.
  - `branch`: Tên branch đích.
- **MUST NOT:** Chạy lệnh `git push` nếu thiếu marker hoặc nội dung marker không khớp chính xác với remote/branch của câu lệnh.

### 5.3 Lưu vết và Bảo mật Audit Trail

- **MUST:** Ghi nhận nhật ký phê duyệt vào `notes/<TASK-ID>/03-approval.md` và nhật ký push vào `notes/<TASK-ID>/04-push-log.md`.
- **MUST NOT:** Lưu trữ token truy cập, mật khẩu git, hay credential trong file nhật ký phê duyệt.

## 6. Implementation Guidelines

- **Trình tự thực thi an toàn của Agent:**
  1. Trình bày bảng tổng hợp thay đổi mã nguồn (`git diff --stat`) và kết quả chạy test.
  2. Gửi lời nhắc xin quyền commit và push riêng biệt.
  3. Khi nhận được phê duyệt kèm remote/branch đích $\rightarrow$ Tạo file `.kiro/local/push-approval.json`.
  4. Thực hiện commit các thay đổi đã được rà soát.
  5. Gọi lệnh `git push <remote> <branch>` (Hook Python sẽ tự động kiểm tra marker, cho phép chạy và hủy marker ngay lập tức).
  6. Kiểm tra mã thoát của lệnh và báo cáo commit hash thực tế về cho người dùng.

## 7. Examples

### 7.1 Good Example

```bash
# Trình tự lệnh chuẩn sau khi nhận được sự đồng thuận của kỹ sư:
# 1. Tạo marker cục bộ tạm thời:
cat <<EOF > .kiro/local/push-approval.json
{
  "task_id": "BENEFIT-102",
  "approved_by": "hieutm",
  "approved_at": "2026-11-28T10:00:00Z",
  "expires_at": "2026-11-28T10:10:00Z",
  "remote": "origin",
  "branch": "feature/BENEFIT-102-childcare"
}
EOF

# 2. Thực thi lệnh push chính xác:
git push origin feature/BENEFIT-102-childcare
```
*Giải thích:* Marker có đầy đủ thông số kiểm duyệt, khớp với câu lệnh push và thời hạn hiệu lực hợp lệ dưới 10 phút.

### 7.2 Bad Example

```bash
# Vi phạm nghiêm trọng:
git push origin main
# hoặc
git push --force origin feature/BENEFIT-102
```
*Giải thích:* Cố tình push thẳng vào nhánh chính `main`, sử dụng cờ ép buộc `--force` khi chưa có phê duyệt đặc biệt và không tạo marker hợp lệ (sẽ bị hook `require_push_approval.py` chặn đứng với mã lỗi 2).

## 8. Constraints and Restrictions

- Tuyệt đối cấm sử dụng cờ `--force` hoặc `--delete` trong lệnh `git push`.
- Không sử dụng sự phê duyệt cho Confluent để suy diễn thành quyền push Git hoặc ngược lại.
- Nếu lệnh push thất bại hoặc marker hết hạn, Agent không được tự ý tạo lại marker mới nếu không có sự xác nhận lại từ người dùng.

## 9. Validation Checklist

- [ ] Lời nhắc xin quyền phân định rõ giữa quyền tạo commit và quyền push.
- [ ] Tên remote và branch đích đã được xác nhận chính xác trước khi thực thi.
- [ ] File marker `.kiro/local/push-approval.json` có thời hạn `expires_at` không quá 10 phút.
- [ ] Hook `require_push_approval.py` đã xác thực và tự động dọn dẹp file marker sau khi chạy.
- [ ] Kết quả push và commit hash thực tế đã được ghi vào `notes/<TASK-ID>/04-push-log.md`.

## 10. References

- [before-git-push.json](../hooks/before-git-push.json)
- [require_push_approval.py](../hooks/require_push_approval.py)
- [05-push-code.md](../workflows/new-feature/05-push-code.md)
- [global-operating-rules.md](./global-operating-rules.md)
