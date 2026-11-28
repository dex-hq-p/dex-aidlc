---
name: ddd-modeling
description: >
  Mô hình hóa nghiệp vụ theo Domain-Driven Design (DDD): xác định Bounded Contexts,
  Aggregate Roots, Entities, Value Objects, Domain Events và ranh giới sở hữu dữ liệu. Kích hoạt
  khi thiết kế tính năng mới, phân tách domain, hoặc khi người dùng yêu cầu: "mô hình hóa DDD",
  "thiết kế thực thể nghiệp vụ", "xác định bounded context", "phân rã domain".
---

# DDD Modeling

## 1. Purpose

Cung cấp phương pháp luận và kỹ thuật phân tích nghiệp vụ theo định hướng Domain-Driven Design (DDD), giúp AI Agent và Solution Architect thiết lập ranh giới ngữ cảnh (Bounded Context), mô hình hóa thực thể và thiết kế giao tiếp giữa các domain mà không làm vỡ tính toàn vẹn của hệ thống Modular Monolith.

## 2. Scope and Boundaries

### In Scope
- Phân tích yêu cầu nghiệp vụ để xác định Bounded Context và tính sở hữu dữ liệu (Data Ownership).
- Xác định và phân loại các thành phần: Aggregate Root, Entity, Value Object, Domain Event.
- Thiết lập các bất biến nghiệp vụ (Invariants) cần được bảo vệ trong Aggregate.
- Thiết kế lớp chống suy thoái (Anti-Corruption Layer - ACL) giữa các domain khác nhau.

### Out of Scope
- Trực tiếp viết mã nguồn JPA Entities hoặc viết Flyway migrations (chuyển giao cho Backend/DBA).
- Tự ý thay đổi ranh giới domain cốt lõi mà không có sự đồng thuận từ Domain Owner.

## 3. Inputs and Preconditions

### Inputs
- **Tài liệu nghiệp vụ / User Stories:** Mô tả yêu cầu nghiệp vụ, quy tắc xét duyệt.
- **Tài liệu bối cảnh hiện có:** `project-ai-context/domains/` và `project-ai-context/_shared/global-glossary.md`.

### Preconditions
- Nắm rõ kiến trúc Modular Monolith của dự án tại `architecture-overview.md`.

## 4. Execution Workflow

### Step 1: Ubiquitous Language Extraction (Trích xuất Ngôn ngữ Chung)

- Phân tích tài liệu yêu cầu, đối chiếu với `global-glossary.md`.
- Tách bạch các thuật ngữ nghiệp vụ đã được xác nhận khỏi các giả thuyết hoặc thuật ngữ tự đặt.

### Step 2: Context Boundary Definition (Xác định Ranh giới Context)

- Xác định xem luồng nghiệp vụ thuộc về Domain hiện có (ví dụ: `benefit`) hay đòi hỏi Domain mới.
- Xác định mối quan hệ giữa các Bounded Contexts: Upstream (Cung cấp dữ liệu) vs Downstream (Tiêu thụ dữ liệu).

### Step 3: Aggregate & Entity Modeling (Mô hình hóa Aggregate)

- Chọn Aggregate Root đảm bảo việc thực thi các bất biến nghiệp vụ (ví dụ: `BenefitRequest`).
- Xác định các Entities con và các Value Objects bất biến (ví dụ: `Money`, `DateRange`).

### Step 4: Event & Integration Design (Thiết kế Sự kiện và Tích hợp)

- Xác định các Domain Events quan trọng (ví dụ: `BenefitRequestApprovedEvent`).
- Thiết kế cơ chế giao tiếp đồng bộ (qua API interface) hoặc bất đồng bộ (qua message queue/events).

### Step 5: Document & Validate (Tài liệu hóa và Thẩm định)

- Soạn thảo tài liệu mô hình hóa theo mẫu `project-ai-context/_templates/domain-template/CONTEXT.md`.
- Lập bảng danh mục các câu hỏi mở gửi tới Domain Owner.

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc các tệp tài liệu bối cảnh và mã nguồn hiện hữu.
- `write`: Tạo hoặc cập nhật tài liệu mô hình hóa trong `project-ai-context/domains/` hoặc `notes/`.

## 6. Processing Rules and Guidelines

### General Rules
- Không bao giờ đặt tên thực thể hoặc trường dữ liệu dựa trên phỏng đoán; phải dựa trên ngôn ngữ nghiệp vụ thực tế.
- Aggregates nên được thiết kế nhỏ gọn; một transaction chỉ nên thay đổi trạng thái của MỘT Aggregate Root duy nhất.

### Decision Rules
- Nếu một khái niệm không có định danh duy nhất (ID) và chỉ dùng để mô tả đặc tính $\rightarrow$ Thiết kế là **Value Object** (bất biến).
- Nếu dữ liệu thuộc về Domain A nhưng Domain B cần hiển thị $\rightarrow$ Domain B phải gọi API/DTO của Domain A; cấm chia sẻ trực tiếp Entity bảng cơ sở dữ liệu.

## 7. Output and Artifacts

### Expected Outputs
- Bản vẽ mô hình thực thể và liên kết domain (Mermaid Class/ER Diagram).
- File tài liệu `CONTEXT.md` và `domain-rules.md` cho domain hoặc sub-domain mới.

## 8. Quality and Validation

- [ ] Ranh giới Bounded Context rõ ràng, không có sự phụ thuộc vòng (circular dependencies).
- [ ] Aggregate Root bảo vệ toàn vẹn các bất biến nghiệp vụ.
- [ ] Thuật ngữ sử dụng khớp với `global-glossary.md`.

## 9. Constraints and Safety

- Không thiết kế các Aggregates khổng lồ (God Objects) ôm đồm quá nhiều trách nhiệm.
- Không cho phép các tầng trình diễn (Aggregation/BFF) đưa ra các quyết định nghiệp vụ cốt lõi.

## 10. Completion Criteria

- Mô hình hóa DDD hoàn tất, được ghi nhận vào tài liệu kiến trúc và sẵn sàng làm đầu vào cho Phase Triển khai.

## 11. References and Resources

- [architecture-overview.md](../../../project-ai-context/_shared/architecture-overview.md)
- [domain-template CONTEXT.md](../../../project-ai-context/_templates/domain-template/CONTEXT.md)
