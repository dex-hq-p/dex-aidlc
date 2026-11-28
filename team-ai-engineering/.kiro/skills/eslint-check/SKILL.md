---
name: eslint-check
description: >
  Chạy ESLint cho các file frontend (TSX/JSX) thay đổi khi workspace đã có cấu hình
  ESLint. Kích hoạt khi người dùng yêu cầu: "run eslint", "lint changed files",
  "eslint check", "kiểm tra eslint", "eslint fix".
---

# ESLint Check

## 1. Purpose

Cung cấp quy trình chuẩn để chạy ESLint (với hoặc không có `--fix`) trên các
file frontend (TypeScript/React) đã thay đổi, nhằm phát hiện và (nếu được cho
phép) tự động sửa các lỗi style, lint và nguyên tắc mã nguồn. Đảm bảo code
đáp ứng các quy tắc lint đã được cấu hình trong dự án.

## 2. Scope and Boundaries

### In Scope
- Xác định danh sách file `.ts`, `.tsx`, `.js`, `.jsx` đã thay đổi trong diff.
- Kiểm tra tồn tại file cấu hình ESLint (`.eslintrc`, `.eslintrc.js`, `eslint.config.js`).
- Chạy lệnh `eslint <files>`; nếu người dùng đồng ý, chạy thêm `--fix`.
- Báo cáo số lỗi, cảnh báo và các file đã được auto‑fix.
- Lưu kết quả lint vào task note nếu cần.

### Out of Scope
- Cài đặt hoặc cấu hình ESLint mới (không có sẵn).
- Chạy lint trên toàn bộ codebase (chỉ chạy trên các file thay đổi).
- Tự động commit/push các thay đổi được fix bởi ESLint nếu không có approval.
- Kiểm tra lỗi phụ thuộc vào môi trường runtime (runtime errors).

## 3. Inputs and Preconditions

### Inputs
- **Changed file list:** Đầu vào từ `git diff` hoặc danh sách file được cung cấp.
- **ESLint config path (optional):** Đường dẫn tới file cấu hình nếu không nằm ở gốc.
- **User approval for `--fix`:** Xác nhận rõ ràng nếu muốn áp dụng auto‑fix.

### Preconditions
- Dự án đã có cấu hình ESLint hợp lệ và các plugin cần thiết đã được cài đặt.
- Node.js và npm/yarn/pnpm đã được cài đặt và có thể chạy `eslint`.
- Kiểm tra `node_modules/.bin/eslint` hoặc toàn cục `eslint` có thể thực thi.
- Tham khảo `../../steering/react-typescript-conventions.md` để biết quy tắc lint.

## 4. Execution Workflow

### Step 1: Xác định File Thay đổi

- Nhận danh sách file đã thay đổi (có thể từ `git diff --name-only`).
- Lọc ra các file có phần mở rộng `.ts`, `.tsx`, `.js`, `.jsx`.
- Nếu không có file phù hợp → thông báo "Không có file frontend cần lint" và dừng.

### Step 2: Kiểm tra ESLint Config

- Tìm file cấu hình ESLint ở gốc dự án (`.eslintrc`, `.eslintrc.js`, `eslint.config.js`).
- Nếu không tìm thấy → báo lỗi và yêu cầu người dùng cung cấp cấu hình hoặc cài đặt.

### Step 3: Xin Approval cho --fix (nếu cần)

- Đề xuất: "Chạy ESLint với `--fix` để tự động sửa các lỗi có thể fix được?"
- Chỉ thực hiện `--fix` khi nhận được approval rõ ràng.

### Step 4: Chạy ESLint

- Nếu `--fix` đã được approve → `eslint <files> --fix`.
- Nếu không → `eslint <files>`.
- Thu thập output: số lỗi, số warning, danh sách file đã được sửa.
- Kiểm tra exit code: 0 (no errors) hoặc 1 (errors/warnings).

### Step 5: Báo cáo và Lưu Note

- Trình bày tóm tắt:
  - Số file linted.
  - Số lỗi và warning.
  - Danh sách file đã auto‑fix (nếu có).
- Nếu người dùng yêu cầu, lưu kết quả vào `notes/<TASK-ID>/02-lint-report.md`.
- Không commit/push các thay đổi linted mà không có approval.

## 5. Tools and Integrations

### Available Tools
- **shell:** Chạy lệnh `eslint` và `git diff`.
- **read:** Đọc file cấu hình ESLint.
- **write:** Ghi báo cáo lint vào note nếu cần.

### MCP Integrations
- Không cần MCP; chỉ sử dụng công cụ lint nội bộ.

## 6. Processing Rules and Guidelines

### General Rules
- PHẢI xác nhận với người dùng trước khi chạy `--fix`.
- KHÔNG commit/push các thay đổi linted nếu không có approval.
- KHÔNG chạy lint nếu không có file phù hợp.
- KHÔNG lưu secret, token trong kết quả lint.

### Decision Rules
- Không tìm thấy ESLint config → dừng, thông báo người dùng.
- Không có file thay đổi → trả lời "Không có file cần lint".
- Lỗi runtime ESLint (missing plugin) → báo lỗi chi tiết, không tiếp tục.
- Người dùng từ chối `--fix` → chạy chỉ lint (không fix).

### Error Handling
- ESLint command exit with non‑zero code → báo lỗi, cung cấp output.
- Permission error khi ghi note → báo lỗi, hướng dẫn tạo thư mục.
- Node not found → thông báo cần cài đặt Node.js.

## 7. Output and Artifacts

### Expected Outputs
- Summary markdown with lint results (error/warning count, file list).
- Optional detailed report saved as `notes/<TASK-ID>/02-lint-report.md`.

### File Generation
- Output location: `notes/<TASK-ID>/` (optional).
- File: `02-lint-report.md`.
- Format: Markdown.
- Nội dung: Summary, danh sách lỗi, file đã fix.

## 8. Quality and Validation

- Đảm bảo output phản ánh đúng số lỗi và warning thực tế.
- Kiểm tra rằng không có secret hoặc PII trong output.
- Nếu `--fix` được chạy, xác nhận các file đã được sửa thành công.

## 9. Constraints and Safety

- KHÔNG commit/push tự động các thay đổi linted.
- KHÔNG chạy lint trên toàn dự án nếu không được yêu cầu.
- KHÔNG lưu credential hoặc token trong báo cáo.
- Tuân thủ `../../steering/react-typescript-conventions.md` và `../../steering/code-quality-standards.md`.

## 10. Completion Criteria

Skill hoàn thành khi:
- [ ] File thay đổi được lọc và xác định.
- [ ] ESLint config được xác nhận tồn tại.
- [ ] Người dùng đã approve hoặc từ chối `--fix`.
- [ ] ESLint chạy và kết quả được báo cáo.
- [ ] Nếu yêu cầu, báo cáo lint được lưu vào note.
- [ ] Không có thông tin nhạy cảm bị rò rỉ.

## 11. References and Resources

- `../../steering/react-typescript-conventions.md` — Quy tắc lint cho React/TS.
- `../../steering/code-quality-standards.md` — Tiêu chuẩn code quality.
- `../note-generator/SKILL.md` — Lưu lint report vào task note.
