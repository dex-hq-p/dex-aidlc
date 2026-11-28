# Kiro Specifications (Spec-Driven Development)

Thư mục này là nơi lưu trữ các bộ tài liệu đặc tả kỹ thuật theo phương pháp **Spec-Driven Development (SDD)** của Kiro IDE.

---

## 1. Cấu trúc một Feature Spec

Mỗi tính năng hoặc bản vá lỗi được tổ chức trong một thư mục con: `.kiro/specs/<feature-name>/`:

```text
.kiro/specs/<feature-name>/
├── requirements.md   # Yêu cầu chức năng viết theo cú pháp EARS (hoặc bugfix.md)
├── design.md         # Bản thiết kế kiến trúc chi tiết, components, API contracts
└── tasks.md          # Danh sách tác vụ thực thi tuần tự hoặc song song (parallel waves)
```

---

## 2. Quy trình làm việc (Supported Workflows)

1. **Requirements-First Workflow:**
   * Phù hợp cho tính năng mới.
   * `requirements.md` $\rightarrow$ `design.md` $\rightarrow$ `tasks.md` $\rightarrow$ Kích hoạt Agents thực thi code.
2. **Design-First Workflow:**
   * Phù hợp khi hệ thống có ràng buộc kỹ thuật cứng hoặc bắt đầu từ kiến trúc có sẵn.
   * `design.md` $\rightarrow$ `requirements.md` $\rightarrow$ `tasks.md` $\rightarrow$ Kích hoạt Agents thực thi code.

---

## 3. Cú pháp EARS trong `requirements.md`

Các tiêu chí chấp thuận (Acceptance Criteria) được khuyến nghị viết theo cú pháp chuẩn EARS:
- `WHEN [sự kiện/điều kiện kích hoạt] THE SYSTEM SHALL [hành vi mong đợi]`
- `WHILE [trạng thái hệ thống] THE SYSTEM SHALL [hành vi duy trì]`
- `WHERE [tính năng được cấu hình] THE SYSTEM SHALL [hành vi đặc thù]`
