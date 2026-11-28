---
name: performance-check
description: >
  Phân tích và phát hiện các điểm nghẽn hiệu năng (bottlenecks) về CPU, bộ nhớ, I/O,
  khóa tài nguyên hoặc mạng từ metrics, APM traces, log hoặc mã nguồn chỉ định. Kích hoạt khi
  cần kiểm tra độ trễ API, tối ưu batch job, hoặc khi người dùng yêu cầu: "kiểm tra hiệu năng",
  "tìm memory leak", "tại sao API chạy chậm", "tối ưu hóa batch job".
---

# Performance Check

## 1. Purpose

Cung cấp quy trình phân tích và đánh giá hiệu năng hệ thống dựa trên bằng chứng đo lường thực tế, giúp xác định nguyên nhân gây suy thoái tốc độ xử lý của API hoặc tác vụ ngầm (Batch Jobs) và đề xuất phương án tối ưu hóa an toàn.

## 2. Scope and Boundaries

### In Scope
- Phân tích mã nguồn để phát hiện các mẫu chống tối ưu hóa (anti-patterns) như N+1 queries, vòng lặp lồng nhau vô hạn, giữ tham chiếu đối tượng lớn gây memory leak.
- Đánh giá thời gian phản hồi API và thời lượng thực thi của các batch jobs (ví dụ: `jobs-benefit`).
- Phân tích dữ liệu profiler, metrics CloudWatch hoặc APM traces được kỹ sư cung cấp.

### Out of Scope
- Tự ý sinh tải (Load testing) hoặc chạy benchmark trực tiếp trên môi trường production.
- Thay đổi cấu hình phần cứng hạ tầng mà không có sự phê duyệt của SRE.

## 3. Inputs and Preconditions

### Inputs
- **Mã nguồn hoặc module nghi vấn:** Tên API endpoint, Class, hoặc Job cần kiểm tra.
- **Dữ liệu đo lường:** APM traces, log thời gian thực thi, CloudWatch metrics hoặc heap dump summary.
- **Chỉ số mục tiêu (SLO/SLA):** Hạn mức thời gian phản hồi mong đợi (ví dụ: API < 500ms, batch job < 15 phút).

### Preconditions
- Có quyền đọc mã nguồn và log hiệu năng.

## 4. Execution Workflow

### Step 1: Baseline & Symptom Analysis (Thu thập Dữ liệu Cơ sở)

- Xác định triệu chứng cụ thể: API phản hồi chậm, batch job bị treo, hay CPU/Memory tăng cao đột biến.
- Phân loại tài nguyên bị nghẽn: CPU-bound, Memory-bound, I/O-bound, hay Lock Contention.

### Step 2: Code & Pattern Inspection (Rà soát Mã nguồn)

- Kiểm tra luồng gọi cơ sở dữ liệu: Tìm kiếm vòng lặp gọi Repository (vấn đề N+1).
- Kiểm tra quản lý bộ nhớ: Rà soát việc khởi tạo các collection lớn trong bộ nhớ, đóng luồng kết nối/stream chưa đầy đủ.
- Kiểm tra bất đồng bộ và đồng thời: Rà soát các vùng gán khóa `@Synchronized` hoặc deadlock tiềm ẩn.

### Step 3: Identify Root Cause (Xác định Nguyên nhân Gốc rễ)

- Trích dẫn chính xác dòng code hoặc truy vấn cơ sở dữ liệu gây ra độ trễ lớn nhất.
- Đánh giá mức độ tự tin (Confidence Level) của chẩn đoán dựa trên dữ liệu thu được.

### Step 4: Propose Optimization (Đề xuất Giải pháp)

- Đề xuất giải pháp cải tiến: Thêm bộ đệm (Redis Cache), chuyển sang xử lý phân trang (Pagination), thực thi bất đồng bộ, hoặc đánh chỉ mục DB.
- Đánh giá trade-off của giải pháp (chi phí bộ nhớ bổ sung vs tốc độ CPU).

### Step 5: Verification Strategy (Chiến lược Kiểm chứng)

- Đưa ra phương pháp tái hiện an toàn trên môi trường phát triển (Local/Staging).
- Thiết kế bài kiểm thử hồi quy để đo lường lại hiệu năng sau tối ưu hóa.

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc mã nguồn, cấu hình Spring Boot / DB pooling.
- `shell`: Chạy các lệnh kiểm thử benchmark cục bộ an toàn.

## 6. Processing Rules and Guidelines

### General Rules
- Không bao giờ suy đoán nguyên nhân hiệu năng khi chưa có số liệu đo lường hoặc phân tích luồng code.
- Phân biệt rõ ràng giữa tối ưu hóa cần thiết (bottleneck thực tế) và việc tối ưu hóa sớm (premature optimization).

### Decision Rules
- Nếu phát hiện N+1 query $\rightarrow$ Đề xuất sử dụng `JOIN FETCH`, `EntityGraph` hoặc chuyển qua DBA Skill.
- Nếu phát hiện batch job xử lý toàn bộ dữ liệu trong RAM $\rightarrow$ Chuyển sang xử lý theo lô (Chunk-based processing / Pagination).

## 7. Output and Artifacts

### Expected Outputs
- Bản báo cáo phân tích hiệu năng chi tiết (Symptom $\rightarrow$ Root Cause $\rightarrow$ Proposal $\rightarrow$ Verification).
- Bảng đối chiếu chỉ số trước và sau khi tối ưu hóa (dự kiến).

## 8. Quality and Validation

- [ ] Nguyên nhân chỉ ra có dẫn chứng cụ thể từ dòng code hoặc log thực tế.
- [ ] Giải pháp đề xuất không làm thay đổi ngữ nghĩa hoặc kết quả nghiệp vụ của hàm.

## 9. Constraints and Safety

- Tuyệt đối không chạy lệnh stress test trên môi trường thực tế.
- Giữ nguyên tính toàn vẹn dữ liệu trong mọi đề xuất tối ưu.

## 10. Completion Criteria

- Đã xác định được điểm nghẽn chính và có phương án khắc phục khả thi được kỹ sư đồng thuận.

## 11. References and Resources

- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
- [code-quality-standards.md](../../steering/code-quality-standards.md)
