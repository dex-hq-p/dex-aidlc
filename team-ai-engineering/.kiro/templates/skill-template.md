---
name: [skill-name]
description: >
  Mô tả rõ ràng kỹ năng này làm gì, năng lực cụ thể của nó, và khi nào nên được sử dụng.
  Bao gồm các loại tác vụ cụ thể, từ khóa nhận diện, và các câu lệnh mẫu của người dùng
  để giúp Kiro phát hiện và kích hoạt kỹ năng này theo cơ chế Progressive Disclosure.
---

# [Skill Name]

## 1. Purpose

Mô tả mục đích cốt lõi của kỹ năng này:
- Vấn đề nghiệp vụ hoặc kỹ thuật mà kỹ năng giải quyết.
- Năng lực chuyên môn mà kỹ năng cung cấp cho AI Agent.
- Kết quả hoặc giá trị đạt được sau khi thực thi.

## 2. Scope and Boundaries

### In Scope
- [Trách nhiệm 1: Phạm vi cụ thể được xử lý]
- [Trách nhiệm 2: Các thao tác được phép thực hiện]
- [Trách nhiệm 3: Các thành phần hoặc module thuộc phạm vi]

### Out of Scope
- [Loại trừ tường minh 1: Logic hoặc phạm vi thuộc về Skill/Agent khác]
- [Loại trừ tường minh 2: Thao tác không được phép tự ý thực hiện]

Xác định ranh giới rõ ràng để tránh chồng chéo trách nhiệm với các kỹ năng khác.

## 3. Inputs and Preconditions

Xác định đầy đủ thông tin đầu vào cần thiết trước khi thực thi kỹ năng:

### Inputs
- **[Đầu vào bắt buộc 1]:** Mô tả định dạng, nguồn cung cấp (ví dụ: Task ID, đường dẫn file).
- **[Đầu vào tùy chọn 2]:** Các tham số bổ sung nếu có.
- **[Thông tin bối cảnh tham chiếu]:** Tài liệu từ `project-ai-context/` hoặc steering cần đọc.

### Preconditions
- Yêu cầu về trạng thái workspace hoặc cấu hình môi trường.
- Công cụ (tools) hoặc dịch vụ MCP cần sẵn sàng.
- Quyền hạn phê duyệt cần có trước khi kích hoạt.
*(Nếu thiếu thông tin bắt buộc, Agent phải nêu rõ giới hạn thay vì tự bịa đặt).*

## 4. Execution Workflow

Mô tả trình tự thực thi logic theo từng bước hành động cụ thể:

### Step 1: [Understand / Analyze - Khảo sát & Phân tích]

- [Hành động cụ thể 1: Đọc mã nguồn, kiểm tra bối cảnh]
- [Hành động cụ thể 2: Thu thập bằng chứng kỹ thuật]
- **Kết quả kỳ vọng:** [Artifact hoặc dữ liệu trung gian thu được]

### Step 2: [Investigate / Process - Xử lý / Biến đổi]

- [Hành động cụ thể: Áp dụng quy tắc nghiệp vụ, tính toán hoặc refactor]
- **Kết quả kỳ vọng:** [Trạng thái xử lý sẵn sàng triển khai]

### Step 3: [Execute / Generate - Thực thi / Sinh mã hoặc tài liệu]

- [Hành động cụ thể: Viết file, thực thi lệnh shell mục tiêu]
- **Kết quả kỳ vọng:** [File mã nguồn, migration hoặc artifact được tạo/sửa]

### Step 4: [Validate - Kiểm chứng & Kiểm thử]

- [Hành động kiểm tra: Chạy lệnh test, linter hoặc thẩm định logic]
- **Kết quả kỳ vọng:** [Kết quả pass kiểm thử, không có cảnh báo/lỗi]

### Step 5: [Complete / Report - Tổng kết & Báo cáo]

- Tóm tắt công việc đã hoàn thành.
- Liệt kê các file đã tạo hoặc chỉnh sửa.
- Nêu rõ các rủi ro hoặc câu hỏi còn tồn đọng cho kỹ sư.

## 5. Tools and Integrations

Xác định các công cụ và tích hợp bên ngoài cần thiết:

### Available Tools
- `read`: Đọc file mã nguồn và tài liệu bối cảnh.
- `write`: Tạo hoặc cập nhật file trong phạm vi cho phép.
- `shell`: Chạy các lệnh kiểm thử hoặc build mục tiêu.

### MCP Integrations (nếu áp dụng)
- **[Tên MCP Server]:** Ví dụ: Jira, Bitbucket, Confluence, SonarQube.
- **Thao tác kỳ vọng:** Đọc issue, lấy acceptance criteria, kiểm tra quality gate.
- **Xử lý khi thiếu MCP:** Dừng lại, hỏi thông tin từ kỹ sư hoặc chuyển sang chế độ lưu offline note.

## 6. Processing Rules and Guidelines

Quy định các quy tắc chi phối quá trình ra quyết định và xử lý lỗi:

### General Rules
- [Quy tắc chung 1: Tuân thủ các Steering Files liên quan].
- [Quy tắc chung 2: Không phá vỡ tương thích ngược].

### Decision Rules
- **Điều kiện A:** [Nếu phát hiện X] $\rightarrow$ [Hành động xử lý tương ứng Y].
- **Điều kiện B:** [Nếu thiếu Y] $\rightarrow$ [Dừng lại và yêu cầu kỹ sư làm rõ].

### Error Handling
- **[Kịch bản lỗi 1]:** [Cách khắc phục hoặc cơ chế fallback an toàn].
- **[Kịch bản thiếu dữ liệu]:** [Báo cáo giới hạn rõ ràng, không suy đoán].

## 7. Output and Artifacts

Xác định sản phẩm đầu ra bắt buộc của kỹ năng:

### Expected Outputs
- [Sản phẩm đầu ra 1: Mã nguồn đã test, bản báo cáo phân tích,...]
- [Sản phẩm đầu ra 2: File ghi chú tiến độ tại `notes/<TASK-ID>/`]

### File Generation (nếu có sinh file)
- **Vị trí file:** [Đường dẫn tương đối dự kiến]
- **Định dạng file:** [Markdown / Java / TypeScript / SQL / JSON]
- **Quy ước đặt tên:** [kebab-case / PascalCase / Flyway convention]
- **Cấu trúc nội dung:** [Theo template chuẩn của dự án]

## 8. Quality and Validation

Tiêu chí nghiệm thu chất lượng trước khi kết thúc:
- [ ] Tính đúng đắn (Correctness): Logic đáp ứng 100% acceptance criteria.
- [ ] Tính đầy đủ (Completeness): Đầy đủ test cases và xử lý lỗi biên.
- [ ] Tính nhất quán (Consistency): Tuân thủ quy ước đặt tên và phong cách code hiện hữu.
- [ ] Không có giả định thiếu căn cứ (Evidence-based).

## 9. Constraints and Safety

- Không tự ý bịa đặt yêu cầu nghiệp vụ, API schema hay cấu trúc DB.
- Không vượt quá phạm vi phân công được định nghĩa trong mục Scope.
- Không thực thi các thao tác phá hủy dữ liệu hoặc hạ tầng.
- Không làm lộ lọt secrets, access tokens hoặc dữ liệu nhạy cảm PII.
- Không âm thầm bỏ qua các lỗi thực thi (silent failure).

## 10. Completion Criteria

Kỹ năng được coi là hoàn thành khi:
- [ ] Toàn bộ các bước trong Execution Workflow đã được thực hiện.
- [ ] Toàn bộ các bài kiểm thử tự động tương ứng đã chạy thành công.
- [ ] Báo cáo kết quả đã được cung cấp minh bạch cho kỹ sư.
*(Nếu không thỏa mãn bất kỳ tiêu chí nào, bắt buộc phải báo cáo rõ lý do).*

## 11. References and Resources

Danh mục tài nguyên hỗ trợ đính kèm:
- `references/[reference-file].md`: Tài liệu kỹ thuật chi tiết, API schema.
- `assets/[template-file]`: Mẫu văn bản hoặc khuôn mẫu sinh file.
- `scripts/[script-file]`: Script tự động hóa hoặc kiểm tra xác thực.
*(Chỉ liệt kê các tài nguyên thực sự tồn tại trong thư mục của skill).*
