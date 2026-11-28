---
inclusion: fileMatch
fileMatchPattern: "**/*.sql"
---

# Database Design

## 1. Purpose

Quy chuẩn hóa quy trình thiết kế cơ sở dữ liệu, cú pháp truy vấn SQL và quản lý phiên bản di trú dữ liệu (Flyway Migrations) cho hệ quản trị cơ sở dữ liệu PostgreSQL. Đảm bảo tính nhất quán của schema, tối ưu hóa hiệu năng truy vấn, an toàn giao dịch và bảo toàn dữ liệu trong môi trường đa khách thuê (Multi-Tenant).

## 2. Scope

- **Áp dụng cho:** Tất cả các tệp tin script SQL và di trú (`**/*.sql`) thuộc dự án.
- **Phạm vi kỹ thuật:** Đặt tên bảng, cột, khóa ngoại, chiến lược đánh chỉ mục (indexing), viết migration Flyway và tối ưu hóa câu lệnh truy vấn.
- **Loại trừ:** Không áp dụng cho cấu hình kết nối ứng dụng hoặc hạ tầng RDS vật lý.
- **Quan hệ phụ thuộc:** Phối hợp cùng DBA Agent, kỹ năng `.kiro/skills/sql-optimization/SKILL.md` và `.kiro/skills/query-analyzer/SKILL.md`.

## 3. Context

Dự án sử dụng PostgreSQL 14+ làm cơ sở dữ liệu quan hệ chính. Dữ liệu được tổ chức theo kiến trúc Multi-Tenant phân lập theo dòng (Row-level isolation) thông qua cột `tenant_id`. Mọi thay đổi schema phải được thực hiện thông qua các tệp script migration tuần tự và kiểm soát phiên bản bằng Flyway.

## 4. Principles

- **Zero-Downtime Migration:** Mọi thay đổi schema phải đảm bảo tương thích ngược (Backward Compatibility) với phiên bản ứng dụng đang chạy.
- **Tenant Isolation by Column:** 100% các bảng chứa dữ liệu nghiệp vụ phải có cột `tenant_id` và được lập chỉ mục phù hợp.
- **Evidence-Based Indexing:** Chỉ tạo chỉ mục (index) khi có bằng chứng về mẫu truy vấn cụ thể và đánh giá chi phí ghi dữ liệu.
- **Immutable Migration History:** Không bao giờ chỉnh sửa nội dung của file migration Flyway đã được áp dụng lên các môi trường thử nghiệm hoặc sản xuất.

## 5. Rules and Standards

### 5.1 Quy ước Đặt tên và Định dạng SQL (SQL Naming & Style)

- **MUST:** Viết HOA toàn bộ từ khóa SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY`).
- **MUST:** Sử dụng chữ thường kết hợp dấu gạch dưới (`snake_case`) cho tên bảng, tên cột, view và chỉ mục.
- **MUST:** Đặt tên bảng ở dạng số ít hoặc số nhiều nhất quán theo quy ước hiện có của dự án (ví dụ: `benefit_request`, `benefit_policy`).
- **MUST:** Định danh chỉ mục rõ ràng theo mẫu: `idx_{table}_{column(s)}` và ràng buộc duy nhất theo mẫu: `uq_{table}_{column(s)}`.

### 5.2 Quy tắc Di trú Flyway (Flyway Migration Standards)

- **MUST:** Đặt tên file migration theo đúng định dạng Flyway:
  `V{version}__{description}.sql` (ví dụ: `V20261128_1000__create_benefit_request_table.sql` hoặc `V1_2__add_birth_record.sql`).
- **MUST NOT:** Thực thi các thao tác xóa bảng (`DROP TABLE`), xóa cột (`DROP COLUMN`) hoặc đổi tên cột đột ngột trong migration mới mà không có kế hoạch chuyển đổi nhiều giai đoạn (Expand/Contract pattern).
- **MUST:** Viết script có tính idempotent hoặc kiểm tra sự tồn tại (sử dụng `IF NOT EXISTS` khi tạo bảng hoặc chỉ mục).

### 5.3 Thiết kế Chỉ mục và Tối ưu hóa Truy vấn

- **MUST:** Đánh composite index bắt đầu bằng `tenant_id` cho các bảng có tần suất truy vấn cao theo tenant (ví dụ: `(tenant_id, employee_id)`).
- **MUST NOT:** Dùng cú pháp `SELECT *` trong các truy vấn phức tạp hoặc view; chỉ định rõ ràng các cột cần lấy.
- **MUST:** Sử dụng `EXISTS` thay cho `IN` khi kiểm tra sự tồn tại của tập con lớn để tối ưu hóa bộ thực thi truy vấn PostgreSQL.

## 6. Implementation Guidelines

- **Đánh chỉ mục không khóa bảng:** Khi tạo chỉ mục trên các bảng lớn ở môi trường sản xuất, sử dụng cú pháp `CREATE INDEX CONCURRENTLY` để tránh khóa bảng ghi dữ liệu.
- **Quản lý khóa ngoại (Foreign Keys):** Luôn tạo chỉ mục trên các cột khóa ngoại để tránh tình trạng table lock khi cập nhật hoặc xóa dữ liệu ở bảng cha.
- **Xử lý số tiền và ngày tháng:**
  - Sử dụng kiểu dữ liệu `NUMERIC(18, 4)` hoặc `DECIMAL` cho các trường tiền tệ; không dùng `FLOAT` hay `REAL`.
  - Sử dụng `TIMESTAMPTZ` (Timestamp with time zone) cho mọi mốc thời gian lưu trữ; chuẩn hóa theo UTC.

## 7. Examples

### 7.1 Good Example

```sql
-- V20261128_1100__create_benefit_request_table.sql
CREATE TABLE IF NOT EXISTS benefit_request (
    id VARCHAR(36) PRIMARY KEY,
    tenant_id VARCHAR(64) NOT NULL,
    employee_id VARCHAR(64) NOT NULL,
    policy_id VARCHAR(36) NOT NULL,
    amount NUMERIC(18, 2) NOT NULL DEFAULT 0.00,
    status VARCHAR(32) NOT NULL DEFAULT 'DRAFT',
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_benefit_request_tenant_ref UNIQUE (tenant_id, id)
);

CREATE INDEX IF NOT EXISTS idx_benefit_request_tenant_emp 
ON benefit_request (tenant_id, employee_id, status);
```
*Giải thích:* Viết hoa từ khóa, dùng snake_case, có cột tenant_id, có composite index tối ưu cho tra cứu, dùng kiểu NUMERIC và TIMESTAMPTZ.

### 7.2 Bad Example

```sql
-- Migration vi phạm:
create table benefitRequest ( -- Vi phạm: camelCase, chữ thường từ khóa
    id int auto_increment,
    emp_id varchar(50),
    money float, -- Vi phạm: kiểu float làm sai lệch số dư tiền tệ
    created date
);
drop table old_benefits; -- Vi phạm nghiêm trọng: DROP TABLE gây mất dữ liệu đột ngột
```
*Giải thích:* Vi phạm toàn diện: không theo chuẩn chữ hoa từ khóa, camelCase, dùng float cho tiền, không có tenant_id và dùng lệnh DROP phá hủy.

## 8. Constraints and Restrictions

- Tuyệt đối cấm chạy các câu lệnh DDL phá hủy (`DROP DATABASE`, `TRUNCATE TABLE`, `DROP TABLE`) trong các script tự động.
- Không được bypass ràng buộc khóa ngoại (Foreign Keys) mà không có lý do kiến trúc được phê duyệt bằng văn bản.
- Mọi câu lệnh cập nhật dữ liệu (`UPDATE`, `DELETE`) trong script migration phải có mệnh đề `WHERE` rõ ràng; cấm cập nhật toàn bộ bảng không điều kiện.

## 9. Validation Checklist

- [ ] File migration tuân thủ đúng quy tắc đặt tên Flyway: `V{version}__{description}.sql`.
- [ ] Tất cả các từ khóa SQL được viết HOA đầy đủ.
- [ ] Bảng dữ liệu có chứa cột `tenant_id` phục vụ cô lập khách thuê.
- [ ] Các trường lưu trữ tiền tệ sử dụng kiểu `NUMERIC` hoặc `DECIMAL`.
- [ ] Đã có chỉ mục hỗ trợ cho các truy vấn tra cứu phổ biến.

## 10. References

- [sql-optimization skill](../skills/sql-optimization/SKILL.md)
- [query-analyzer skill](../skills/query-analyzer/SKILL.md)
- [security-policy.md](./security-policy.md)
