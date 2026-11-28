---
name: git-operations
description: >
  Kiểm tra trạng thái Git, chuẩn bị commit message, và thực hiện git commit/push
  có kiểm soát sau khi nhận đủ approval. Kích hoạt khi người dùng yêu cầu:
  "commit code", "push lên git", "tạo commit", "kiểm tra git status",
  "xem diff trước khi push", "merge branch", "git push origin".
---

# Git Operations

## 1. Purpose

Cung cấp quy trình có kiểm soát để thực hiện các thao tác Git: kiểm tra trạng
thái, chuẩn bị commit message có chất lượng, và push code lên remote repository
chỉ sau khi nhận được approval rõ ràng từ người dùng. Đảm bảo không có hành
động push ngoài ý muốn và không làm mất công việc hiện có.

## 2. Scope and Boundaries

### In Scope
- Kiểm tra `git status`, `git diff` và danh sách file thay đổi.
- Chuẩn bị commit message theo Conventional Commits format.
- Thực hiện `git add` và `git commit` sau khi người dùng approve.
- Thực hiện `git push <remote> <branch>` sau khi xác nhận đích push.
- Xem lịch sử commit, branch list và remote configuration.

### Out of Scope
- Tự động commit/push mà không có approval của người dùng.
- Force push (`--force`, `--force-with-lease`) trừ khi được yêu cầu và xác nhận rủi ro.
- Xóa branch hoặc tag trừ khi được yêu cầu và xác nhận rõ ràng.
- Thay đổi lịch sử commit (`rebase`, `amend`, `reset --hard`) mà không có approval.
- Merge vào branch protected (main, master, develop) mà không qua Pull Request.

## 3. Inputs and Preconditions

### Inputs
- **Remote repository:** URL hoặc tên remote (ví dụ: `origin`).
- **Branch đích:** Tên branch sẽ push (ví dụ: `feature/DEX-123`).
- **Commit message:** Mô tả ngắn gọn theo Conventional Commits.
- **File scope:** Danh sách file sẽ được stage (hoặc tất cả).
- **Xác nhận của người dùng:** Approval rõ ràng cho từng bước.

### Preconditions
- Repository đã được khởi tạo (`git init` hoặc `git clone`).
- Không có conflict chưa được resolve.
- Tham khảo `../../steering/approval-and-push-policy.md` trước khi push.
- Hook `before-git-push.json` sẽ được kích hoạt tự động trước khi push.

## 4. Execution Workflow

### Step 1: Kiểm tra Trạng thái

- Chạy `git status` để xem file thay đổi, staged và untracked.
- Chạy `git diff` hoặc `git diff --staged` để xem chi tiết thay đổi.
- Xác nhận không có conflict đang chờ resolve.
- Báo cáo tóm tắt cho người dùng: số file thay đổi, nội dung thay đổi chính.

### Step 2: Xin Approval Commit

- Đề xuất commit message theo format: `<type>(<scope>): <description>`.
  - type: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`.
  - scope: tên module hoặc component liên quan.
- Hỏi người dùng: "Bạn muốn commit với message này không? Có muốn thêm file nào không?"
- KHÔNG tự ý commit khi chưa có approval.

### Step 3: Thực hiện Commit

- Stage file theo scope đã xác nhận: `git add <files>` hoặc `git add .`.
- Tạo commit: `git commit -m "<approved message>"`.
- Hiển thị commit hash và confirm thành công.
- Không tiến hành commit nếu chưa được approve.

### Step 4: Xin Approval Push

- Hỏi rõ: "Bạn muốn push lên remote nào? Branch nào?"
- Xác nhận: remote URL, branch đích, và rằng branch không phải protected branch.
- Trình bày tóm tắt: `git push <remote> <branch>` — xác nhận người dùng có muốn tiếp tục không.

### Step 5: Thực hiện Push và Báo cáo

- Chạy: `git push <remote> <branch>`.
- Hook `before-git-push.json` được kích hoạt tự động để validate.
- Ghi nhận: commit hash, remote, branch, thời điểm push.
- Không lưu credential hoặc token trong bất kỳ file nào.

## 5. Tools and Integrations

### Available Tools
- **shell:** Chạy các lệnh git (`git status`, `git diff`, `git add`, `git commit`, `git push`).
- **read:** Đọc `.gitignore`, `CHANGELOG.md`, hoặc steering files liên quan.
- **write:** Lưu task note push log nếu cần audit trail.

### MCP Integrations
- Không cần MCP cho git operations thông thường.
- Nếu có MCP Git server: sử dụng để xem remote branches và PRs.

## 6. Processing Rules and Guidelines

### General Rules
- PHẢI xin approval trước `git commit` và `git push`.
- PHẢI xác nhận remote, branch đích trước khi push.
- KHÔNG được force push trừ khi người dùng yêu cầu và xác nhận rủi ro rõ ràng.
- KHÔNG được xóa commit history hoặc branch mà không có approval.
- KHÔNG lưu credential git trong file hoặc command history.

### Decision Rules
- Người dùng chưa approve → dừng, không commit/push.
- Branch đích là `main`/`master`/`develop` → cảnh báo và yêu cầu xác nhận đặc biệt.
- Có file untracked không liên quan đến task → hỏi có muốn stage không.
- Có conflict → dừng, hướng dẫn resolve trước khi tiếp tục.

### Error Handling
- Push bị reject (non-fast-forward) → báo lỗi, hướng dẫn pull/rebase, không force push.
- Authentication fail → báo lỗi credential, không tự động renew.
- Branch không tồn tại trên remote → xác nhận tạo branch mới hay không.

## 7. Output and Artifacts

### Expected Outputs
- Commit hash sau khi commit thành công.
- Xác nhận push thành công kèm remote URL và branch.
- Task note push log nếu cần audit trail.

### File Generation
- Output location: `notes/<TASK-ID>/` (audit trail)
- File: `04-push-log.md`
- Nội dung: commit hash, remote, branch, timestamp, người xác nhận.

## 8. Quality and Validation

- Commit message theo Conventional Commits format.
- Không có file nhạy cảm (secret, `.env`, credential) được stage.
- Branch đích đúng với task requirement.
- Push thành công được xác nhận bằng output thực tế của `git push`.

## 9. Constraints and Safety

- KHÔNG tự động commit/push mà không có approval.
- KHÔNG force push vào protected branch.
- KHÔNG xóa branch hoặc rewrite history mà không có approval rõ ràng.
- KHÔNG lưu git credential hoặc SSH key trong file.
- Tuân thủ `../../steering/approval-and-push-policy.md` ở mọi bước.

## 10. Completion Criteria

Skill hoàn thành khi:
- [ ] Git status và diff đã được review và báo cáo.
- [ ] Commit message đã được đề xuất và người dùng approve.
- [ ] Commit tạo thành công với hash được ghi nhận.
- [ ] Push được thực hiện đến đúng remote/branch sau approval, HOẶC
- [ ] Người dùng quyết định không push (dừng an toàn).
- [ ] Không có credential nào bị expose.

## 11. References and Resources

- `../../steering/approval-and-push-policy.md` — Quy trình approval và push.
- `../../steering/security-policy.md` — Không expose credential trong commit.
- `../../hooks/before-git-push.json` — Hook tự động validate trước khi push.
- `../note-generator/SKILL.md` — Lưu audit trail cho push log.
