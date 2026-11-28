---
name: design-pattern-suggest
description: >
  Phân tích bài toán kỹ thuật và đề xuất các mẫu thiết kế (Design Patterns) GoF hoặc Enterprise
  Patterns phù hợp kèm đánh giá trade-offs và giải pháp thay thế. Kích hoạt khi cần tái cấu trúc,
  xử lý bài toán mở rộng phức tạp, hoặc khi người dùng yêu cầu: "đề xuất design pattern",
  "nên dùng pattern nào ở đây", "refactor đoạn này theo pattern", "áp dụng Strategy/Factory".
---

# Design Pattern Suggest

## 1. Purpose

Hỗ trợ Solution Architect và kỹ sư lựa chọn mẫu thiết kế phần mềm (Design Pattern) tối ưu nhất cho một vấn đề kỹ thuật cụ thể, cân nhắc kỹ lưỡng giữa tính linh hoạt, khả năng mở rộng và độ phức tạp mã nguồn (Avoid Over-Engineering).

## 2. Scope and Boundaries

### In Scope
- Phân tích cấu trúc mã nguồn hiện có để xác định sự phù hợp của các mẫu thiết kế GoF (Creational, Structural, Behavioral) và Enterprise Patterns (Specification, Unit of Work, Saga).
- Đưa ra tối thiểu 2 phương án giải quyết kèm phân tích ưu và nhược điểm.
- Cung cấp đoạn mã giả lập hoặc mã mẫu minh họa cách áp dụng trong Java/TypeScript.

### Out of Scope
- Tự ý áp dụng và viết lại toàn bộ mã nguồn theo pattern mới khi chưa có sự phê duyệt tường minh.
- Ép buộc áp dụng pattern khi bài toán chỉ cần một hàm hoặc câu lệnh điều kiện đơn giản.

## 3. Inputs and Preconditions

### Inputs
- **Vấn đề kỹ thuật cần giải quyết:** Mô tả bài toán (ví dụ: cần tính toán hạn mức phúc lợi theo nhiều công thức khác nhau phụ thuộc vào loại hợp đồng).
- **Mã nguồn hiện tại:** Các class hoặc phương thức đang chịu trách nhiệm xử lý logic đó.

### Preconditions
- Nắm rõ các quy chuẩn lập trình tại `spring-boot-conventions.md` hoặc `react-typescript-conventions.md`.

## 4. Execution Workflow

### Step 1: Analyze Code Structure (Phân tích Hiện trạng)

- Đọc mã nguồn hiện tại để hiểu rõ rào cản: Có quá nhiều câu lệnh `if-else`/`switch-case` lồng nhau? Hay việc thêm loại mới đòi hỏi sửa đổi nhiều class hiện có?
- Xác định nguyên lý SOLID đang bị vi phạm (thường là Open/Closed Principle hoặc Single Responsibility).

### Step 2: Identify Candidate Patterns (Lọc Mẫu Thiết kế Khả dĩ)

- Lựa chọn 2 đến 3 pattern có thể giải quyết bài toán:
  - Ví dụ: `Strategy Pattern` cho thuật toán tính toán động.
  - `Factory Method` cho khởi tạo đối tượng phức tạp.
  - `Chain of Responsibility` cho chuỗi xét duyệt phê duyệt nhiều cấp.

### Step 3: Trade-off & Alternative Analysis (Đánh giá Đánh đổi)

- So sánh phương án đề xuất với giải pháp đơn giản nhất (KISS - Keep It Simple, Stupid).
- Phân tích chi phí: Số lượng class/interface tăng thêm, độ phức tạp cho việc bảo trì và viết unit test.

### Step 4: Draft Pattern Recommendation (Soạn thảo Đề xuất)

- Trình bày bài toán, pattern đề xuất, mã mẫu ngắn gọn, và lý do vì sao pattern này là phù hợp nhất.
- Nêu rõ các rủi ro nếu áp dụng sai cách.

### Step 5: Await Human Confirmation (Chờ Phê duyệt)

- Đưa đề xuất vào bản giải pháp `notes/<TASK-ID>/02-solution.md`.
- Dừng lại và chỉ chuyển sang triển khai khi kỹ sư xác nhận lựa chọn.

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc mã nguồn hiện tại.
- `write`: Ghi chú đề xuất vào tài liệu giải pháp.

## 6. Processing Rules and Guidelines

### General Rules
- Ưu tiên sự đơn giản: Nếu giải pháp 10 dòng code giải quyết xong bài toán và ít khi thay đổi, không tạo thêm 5 class/interface mới chỉ để "cho đúng pattern".
- Luôn tuân thủ quy ước đặt tên và phong cách code hiện hữu của dự án.

### Decision Rules
- Nếu logic phân nhánh nghiệp vụ thường xuyên thay đổi hoặc thêm mới loại hình $\rightarrow$ Khuyến nghị **Strategy Pattern** kết hợp Spring Dependency Injection (`Map<String, StrategyService>`).
- Nếu quy trình xử lý qua nhiều bước kiểm tra độc lập $\rightarrow$ Khuyến nghị **Chain of Responsibility** hoặc **Pipeline Pattern**.

## 7. Output and Artifacts

### Expected Outputs
- Bản phân tích so sánh các pattern (Bảng Trade-off matrix).
- Đoạn mã mẫu minh họa cách áp dụng (Clean, Type-safe).

## 8. Quality and Validation

- [ ] Pattern đề xuất giải quyết triệt để vấn đề gốc rễ mà không gây dư thừa trừu tượng hóa.
- [ ] Mã minh họa tuân thủ các quy tắc trong Steering Files của dự án.

## 9. Constraints and Safety

- Không tự động thay đổi mã nguồn trước khi kỹ sư phê duyệt.
- Không áp dụng các pattern kỳ dị hoặc biến thể không chuẩn mực gây khó hiểu cho team.

## 10. Completion Criteria

- Đề xuất được hoàn thiện và tích hợp vào tài liệu `02-solution.md`.

## 11. References and Resources

- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
- [solution-architect.md](../../agents/solution-architect.md)
