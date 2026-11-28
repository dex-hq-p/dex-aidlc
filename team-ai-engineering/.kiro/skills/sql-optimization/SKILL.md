---
name: sql-optimization
description: >
  Tối ưu hóa câu lệnh SQL, thiết kế chiến lược chỉ mục (Indexing Strategy), viết lại truy vấn (Query Rewriting),
  và tối ưu thao tác theo lô (Batch Operations) trên PostgreSQL 14+. Kích hoạt khi cần tăng tốc
  truy vấn chậm, giảm chi phí I/O cơ sở dữ liệu, hoặc khi người dùng yêu cầu: "tối ưu SQL",
  "viết lại query", "thiết kế composite index", "khắc phục full table scan".
---

# SQL Optimization

## 1. Purpose

Cung cấp quy trình và kỹ thuật tối ưu hóa cơ sở dữ liệu PostgreSQL có căn cứ khoa học, giúp nâng cao tốc độ phản hồi của các câu truy vấn phức tạp, giảm thiểu tải I/O trên ổ đĩa và bộ nhớ máy chủ, bảo toàn ngữ nghĩa dữ liệu gốc và tính toán chi phí lưu trữ/ghi dữ liệu của chỉ mục.

## 2. Scope and Boundaries

### In Scope
- Phân tích và viết lại các câu lệnh SQL kém hiệu quả (thay thế `IN` bằng `EXISTS`, loại bỏ `SELECT *`, tối ưu `JOIN`).
- Thiết kế chiến lược chỉ mục: Composite Index (theo thứ tự độ chọn lọc), Partial Index, GIN Index cho JSONB.
- Tối ưu hóa các thao tác xử lý theo lô (Batch Insert/Update) thay cho xử lý từng dòng đơn lẻ.
- Đánh giá tác động của việc đánh chỉ mục đến tốc độ ghi dữ liệu (`INSERT`/`UPDATE`/`DELETE`).

### Out of Scope
- Tự ý thay đổi kết quả hoặc ngữ nghĩa nghiệp vụ của câu truy vấn gốc.
- Chạy trực tiếp các câu lệnh tối ưu hoặc di trú trên môi trường production.
- Tự ý xóa các chỉ mục hiện hữu khi chưa phân tích toàn diện toàn bộ workload của DB.

## 3. Inputs and Preconditions

### Inputs
- **Câu lệnh SQL gốc:** Truy vấn cần tối ưu.
- **Kế hoạch thực thi (Tùy chọn):** Kết quả `EXPLAIN (ANALYZE, BUFFERS)`.
- **Cấu trúc bảng & Chỉ mục hiện tại:** DDL schema và danh sách indexes.

### Preconditions
- Nắm vững các tiêu chuẩn tại `database-design.md`.
- Hệ quản trị cơ sở dữ liệu mục tiêu là PostgreSQL 14+.

## 4. Execution Workflow

### Step 1: Baseline Query Analysis (Phân tích Hiện trạng)

- Kiểm tra ngữ nghĩa của câu lệnh gốc: Điều kiện lọc, cách xử lý giá trị `NULL`, thứ tự sắp xếp `ORDER BY`, phân trang `LIMIT/OFFSET`.
- Xác định nguyên nhân gốc rễ gây chậm (Full Table Scan, Sort trên ổ đĩa, Hash Join quá tải RAM).

### Step 2: Query Rewriting (Viết lại Câu lệnh)

- Loại bỏ `SELECT *`; chỉ định danh sách cột thực sự cần thiết để tận dụng Index-Only Scan.
- Chuyển đổi các mệnh đề con `IN (SELECT ...)` thành `EXISTS` hoặc `JOIN` thích hợp.
- Tận dụng CTEs (Common Table Expressions) với `MATERIALIZED` hoặc `NOT MATERIALIZED` hợp lý trong PostgreSQL.

### Step 3: Index Design (Thiết kế Chỉ mục)

- Thiết kế Composite Index tuân thủ nguyên tắc tiền tố bên trái (Leftmost Prefix): Cột có điều kiện bằng (`=`) đứng trước, cột có điều kiện khoảng (`<`, `>`, `BETWEEN`) đứng sau.
- Sử dụng Partial Index cho các cột có phân bố dữ liệu lệch (ví dụ: `WHERE status = 'PENDING'`).

### Step 4: Cost & Trade-off Assessment (Đánh giá Đánh đổi)

- Ước tính dung lượng lưu trữ tăng thêm của chỉ mục mới.
- Đánh giá tác động làm chậm tốc độ ghi trên bảng có tần suất insert/update cao.

### Step 5: Validation Strategy (Kế hoạch Kiểm chứng)

- Soạn thảo script kiểm chứng kế hoạch thực thi trước và sau khi tối ưu trên môi trường test.
- Đóng gói giải pháp vào file migration Flyway an toàn (`CREATE INDEX CONCURRENTLY IF NOT EXISTS`).

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc các tệp migration và schema hiện hữu.
- `write`: Tạo script migration tối ưu trong repo.

## 6. Processing Rules and Guidelines

### General Rules
- Kết quả của câu lệnh sau khi tối ưu phải trùng khớp 100% với câu lệnh gốc trên mọi bộ dữ liệu kiểm thử.
- Mọi từ khóa SQL phải viết HOA theo đúng chuẩn `database-design.md`.

### Decision Rules
- Nếu bảng có khối lượng ghi chiếm > 80% $\rightarrow$ Hạn chế thêm chỉ mục; ưu tiên viết lại câu lệnh SQL hoặc dùng caching.
- Nếu trường dữ liệu tiền tệ lưu trữ số dư $\rightarrow$ Tuyệt đối không làm tròn số; giữ nguyên kiểu `NUMERIC`.

## 7. Output and Artifacts

### Expected Outputs
- Câu lệnh SQL đã được tối ưu hóa.
- Câu lệnh DDL tạo chỉ mục tương ứng (sử dụng cú pháp an toàn).
- Bảng giải trình chi tiết lý do tối ưu hóa và số liệu cải thiện kỳ vọng.

## 8. Quality and Validation

- [ ] Câu truy vấn mới trả về cùng kết quả với câu truy vấn cũ.
- [ ] Tên chỉ mục tuân thủ quy ước: `idx_{table}_{columns}`.
- [ ] Không có câu lệnh DDL phá hủy nào được đưa ra.

## 9. Constraints and Safety

- Không chạy câu lệnh benchmark trên production.
- Luôn sử dụng `CREATE INDEX CONCURRENTLY` trên môi trường có dữ liệu lớn để tránh khóa bảng ghi.

## 10. Completion Criteria

- Câu lệnh tối ưu đã được thẩm định tính đúng đắn và sẵn sàng chuyển giao cho DBA Agent hoặc Backend Engineer.

## 11. References and Resources

- [database-design.md](../../steering/database-design.md)
- [query-analyzer/SKILL.md](../query-analyzer/SKILL.md)
- [dba.md](../../agents/dba.md)
