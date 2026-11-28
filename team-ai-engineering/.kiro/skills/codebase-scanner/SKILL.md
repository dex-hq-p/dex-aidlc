---
name: codebase-scanner
description: >
  Khảo sát và quét mã nguồn mục tiêu để xác định luồng dữ liệu, các lớp, endpoint, tệp tin
  ảnh hưởng, bài kiểm thử và phụ thuộc của một task. Kích hoạt khi cần phân tích tác động,
  tìm kiếm symbol, rà soát codebase, hoặc khi người dùng yêu cầu: "khảo sát code",
  "tìm các file liên quan đến feature X", "truy vết luồng API".
---

# Codebase Scanner

## 1. Purpose

Cung cấp năng lực khảo sát và phân tích cấu trúc mã nguồn có phạm vi giới hạn, giúp AI Agent và kỹ sư nhanh chóng nắm bắt các luồng gọi (call graph), luồng dữ liệu, các lớp thực thể, DTOs, endpoints và bài kiểm thử liên quan trực tiếp đến một Task ID cụ thể mà không làm tràn context window.

## 2. Scope and Boundaries

### In Scope
- Tìm kiếm và định vị các symbol, classes, interfaces, methods, và endpoints liên quan.
- Truy vết luồng gọi hàm từ Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ Database.
- Rà soát các bài kiểm thử tự động hiện hữu tương ứng với luồng mã nguồn được khảo sát.
- Lập danh mục các tệp tin chịu ảnh hưởng trực tiếp và gián tiếp.

### Out of Scope
- Quét toàn bộ repository khi chỉ cần khảo sát một module hoặc tác vụ hẹp.
- Trực tiếp chỉnh sửa mã nguồn hoặc refactor mã nguồn trong quá trình quét.
- Tiến hành kiểm toán an ninh chuyên sâu (Security Audit) khi chưa có yêu cầu riêng biệt.

## 3. Inputs and Preconditions

### Inputs
- **Symbol / Keyword / Endpoint mục tiêu:** Tên class, tên hàm, đường dẫn API hoặc Task ID.
- **Phạm vi module (Tùy chọn):** Đường dẫn thư mục con cần giới hạn tìm kiếm (ví dụ: `services/aggregation/` hoặc `domains/benefit/`).

### Preconditions
- Quyền truy cập công cụ đọc mã nguồn (`read`, `shell`).
- Workspace ở trạng thái sẵn sàng, mã nguồn không bị khóa.

## 4. Execution Workflow

### Step 1: Narrow Search (Tìm kiếm Thu hẹp)

- Bắt đầu tìm kiếm chính xác từ symbol, tên method, route path hoặc keyword bằng lệnh grep/find hẹp.
- Xác định điểm vào (entry point) của luồng xử lý (Controller endpoint hoặc Job trigger).

### Step 2: Trace Call & Data Flows (Truy vết Luồng)

- Đi theo luồng gọi từ Controller sang Service interface và Service implementation.
- Xác định các Repository và Entity chịu tác động trực tiếp.
- Kiểm tra các DTOs được sử dụng để nhận và trả dữ liệu.

### Step 3: Identify Test Coverage (Xác định Kiểm thử)

- Tìm kiếm các test classes tương ứng (ví dụ: `<ClassName>Test.java` hoặc `<ComponentName>.test.tsx`).
- Đánh giá các kịch bản kiểm thử đã được bao phủ và các kịch bản còn thiếu.

### Step 4: Map Dependencies (Lập Bản đồ Phụ thuộc)

- Xác định các service ngoài, module dùng chung hoặc bảng cơ sở dữ liệu liên quan.
- Đối chiếu với tài liệu bối cảnh tại `project-ai-context/` để xác nhận ranh giới Bounded Context.

### Step 5: Report Findings (Báo cáo Kết quả)

- Tổng kết danh sách tệp tin liên quan (kèm đường dẫn tương đối).
- Sơ đồ hóa luồng dữ liệu bằng văn bản hoặc Mermaid diagram.
- Liệt kê các câu hỏi mở hoặc điểm nghi vấn kỹ thuật cần kỹ sư làm rõ.

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc chi tiết các tệp mã nguồn và cấu hình liên quan.
- `shell`: Sử dụng các lệnh tìm kiếm nhanh (`grep`, `find`) có giới hạn phạm vi.

### MCP Integrations
- Không bắt buộc MCP. Có thể kết hợp Bitbucket MCP để đối chiếu diff nếu cần.

## 6. Processing Rules and Guidelines

### General Rules
- Luôn ưu tiên tìm kiếm hẹp trước khi mở rộng phạm vi; không `grep` toàn bộ ổ đĩa.
- Kết luận dựa trên code thực tế; không suy diễn logic nghiệp vụ từ tên file.

### Decision Rules
- Nếu kết quả tìm kiếm trả về > 50 files $\rightarrow$ Dừng lại, bổ sung bộ lọc đường dẫn hoặc từ khóa chính xác hơn.
- Nếu không tìm thấy implementation của interface $\rightarrow$ Tìm kiếm theo tên class kế thừa hoặc Spring Bean name.

### Error Handling
- Khi đường dẫn file không tồn tại: Kiểm tra lại cấu trúc module và báo cáo chính xác.

## 7. Output and Artifacts

### Expected Outputs
- Danh mục các tệp tin liên quan trực tiếp đến tác vụ.
- Bảng tóm tắt luồng dữ liệu và các phụ thuộc chính.
- Danh sách bài kiểm thử hiện có cần chạy kiểm tra hồi quy.

## 8. Quality and Validation

- [ ] Tất cả các file được liệt kê đều tồn tại thực tế trong workspace.
- [ ] Luồng gọi phương thức được kiểm chứng qua code thực tế, không phỏng đoán.
- [ ] Báo cáo tập trung đúng phạm vi, không chứa thông tin rác ngoài task.

## 9. Constraints and Safety

- Tuyệt đối không can thiệp sửa đổi file mã nguồn trong quá trình quét.
- Không trích xuất dữ liệu nhạy cảm hoặc secrets vào báo cáo khảo sát.

## 10. Completion Criteria

- Đã xác định được toàn bộ các file, layer và bài test bị ảnh hưởng bởi task.
- Báo cáo khảo sát đã được đính kèm vào `notes/<TASK-ID>/01-analysis.md` hoặc gửi lại cho Agent yêu cầu.

## 11. References and Resources

- [context-loading-protocol.md](../../steering/context-loading-protocol.md)
- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
