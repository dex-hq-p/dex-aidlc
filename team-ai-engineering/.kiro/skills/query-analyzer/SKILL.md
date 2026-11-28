---
name: query-analyzer
description: >
  Phân tích cú pháp SQL, kế hoạch thực thi truy vấn (EXPLAIN ANALYZE), hiệu quả chỉ mục,
  cardinality, và rủi ro khóa bảng trong cơ sở dữ liệu PostgreSQL. Kích hoạt khi cần tối ưu
  câu truy vấn chậm, đánh giá index, hoặc khi người dùng yêu cầu: "phân tích query này",
  "explain kế hoạch truy vấn", "tại sao câu SQL này chạy chậm", "kiểm tra chỉ mục".
---

# Query Analyzer

## 1. Purpose

Cung cấp phương pháp phân tích chuyên sâu cho các câu lệnh truy vấn PostgreSQL, giải mã kết quả kế hoạch thực thi (`EXPLAIN`), đánh giá mức độ hữu dụng của chỉ mục (Index) và phát hiện các rủi ro về khóa bảng (Table Locks) hoặc quét tuần tự toàn bảng (Seq Scan).

## 2. Scope and Boundaries

### In Scope
- Phân tích cú pháp câu lệnh SQL và các mệnh đề `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY`.
- Đọc và giải thích chi tiết kế hoạch thực thi (Execution Plan: Seq Scan, Index Scan, Bitmap Scan, Nested Loop, Hash Join).
- Đánh giá tính hữu dụng của Composite Index dựa trên độ chọn lọc (Cardinality).
- Nhận diện rủi ro khóa dòng/khóa bảng trong các giao dịch dài.

### Out of Scope
- Tự ý thực thi câu lệnh ghi (`UPDATE`, `DELETE`) trên bất kỳ môi trường cơ sở dữ liệu thực tế nào.
- Suy đoán hiệu năng hoặc số mili-giây mà không có kết quả đo lường cụ thể.

## 3. Inputs and Preconditions

### Inputs
- **Câu lệnh SQL:** Truy vấn SQL cần phân tích.
- **Kế hoạch thực thi (Tùy chọn):** Kết quả `EXPLAIN (ANALYZE, BUFFERS)` nếu có.
- **Cấu trúc bảng (Schema):** Định nghĩa DDL của bảng và danh sách chỉ mục hiện hữu.

### Preconditions
- Database engine là PostgreSQL 14+.

## 4. Execution Workflow

### Step 1: Syntax & Clause Review (Rà soát Cú pháp)

- Kiểm tra câu lệnh: Các bảng tham gia, điều kiện lọc, mệnh đề sắp xếp và các phép nối (JOIN).
- Đảm bảo câu lệnh tuân thủ quy tắc viết HOA từ khóa và không chứa `SELECT *`.

### Step 2: Access Path Analysis (Phân tích Đường dẫn Truy cập)

- Xác định xem PostgreSQL đang dùng phương thức truy cập nào:
  - `Seq Scan`: Quét tuần tự toàn bộ bảng (nguy hiểm trên bảng lớn).
  - `Index Scan` / `Bitmap Index Scan`: Đọc qua chỉ mục.
- Kiểm tra chi phí (Cost: startup cost và total cost) và số dòng ước tính (Rows).

### Step 3: Index & Cardinality Evaluation (Đánh giá Chỉ mục)

- Kiểm tra xem điều kiện lọc có tận dụng được thứ tự các cột trong Composite Index không (Leftmost prefix rule).
- Đánh giá xem có bị mất chỉ mục do sử dụng hàm trên cột không (ví dụ: `WHERE LOWER(name) = ...`).

### Step 4: Lock & Concurrency Impact (Đánh giá Khóa)

- Đánh giá khả năng xung đột khóa (Lock Contention) nếu câu lệnh chạy trong giao dịch lặp lại thường xuyên.
- Kiểm tra xem câu lệnh có gây khóa độc quyền trên bảng dữ liệu không.

### Step 5: Optimization Recommendation (Khuyến nghị Tối ưu)

- Đề xuất câu lệnh SQL viết lại (Rewritten Query) nếu cấu trúc hiện tại kém tối ưu.
- Đề xuất định nghĩa chỉ mục mới (Index DDL) kèm điều kiện cụ thể.

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc các tệp schema SQL và Flyway migrations trong repo.

## 6. Processing Rules and Guidelines

### General Rules
- Không đưa ra kết luận về hiệu năng chỉ dựa vào cảm tính; phải dựa trên kế hoạch thực thi hoặc lý thuyết độ phức tạp thuật toán.
- Mọi khuyến nghị thêm chỉ mục đều phải cân nhắc chi phí làm chậm tốc độ ghi (`INSERT`/`UPDATE`).

### Decision Rules
- Nếu thấy `Seq Scan` trên bảng có > 100.000 dòng $\rightarrow$ Khuyến nghị tạo B-Tree Index cho cột trong mệnh đề `WHERE`.
- Nếu thấy phép nối với bảng con bị quét toàn bảng $\rightarrow$ Kiểm tra xem cột khóa ngoại đã được đánh index chưa.

## 7. Output and Artifacts

### Expected Outputs
- Bản báo cáo phân tích chi tiết kế hoạch thực thi câu lệnh SQL.
- Đoạn mã SQL đã được tối ưu hóa hoặc lệnh `CREATE INDEX` tương ứng.

## 8. Quality and Validation

- [ ] Câu truy vấn được viết lại bảo toàn chính xác 100% ngữ nghĩa dữ liệu gốc (xử lý null, thứ tự sắp xếp).
- [ ] Các chỉ mục đề xuất tuân thủ quy ước đặt tên tại `database-design.md`.

## 9. Constraints and Safety

- Tuyệt đối cấm chạy các lệnh DDL/DML trực tiếp trên môi trường production.
- Không khuyến nghị xóa chỉ mục hiện hữu khi chưa xác minh toàn bộ các câu truy vấn khác trong hệ thống.

## 10. Completion Criteria

- Báo cáo phân tích đã làm rõ nguyên nhân chậm và đề xuất được phương án xử lý tối ưu.

## 11. References and Resources

- [database-design.md](../../steering/database-design.md)
- [sql-optimization/SKILL.md](../sql-optimization/SKILL.md)
