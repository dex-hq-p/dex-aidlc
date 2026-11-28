---
# Chọn 1 trong 4 chế độ nạp (Inclusion Mode) phù hợp nhất và xóa các chế độ còn lại:

# 1. Chế độ nạp vĩnh viễn (Luôn nạp cho mọi tác vụ):
# inclusion: always

# 2. Chế độ nạp theo mẫu tệp tin (Chỉ nạp khi mở/sửa file khớp pattern):
# inclusion: fileMatch
# fileMatchPattern: "**/*.{extension}"

# 3. Chế độ nạp tự động thông minh (Kiro tự quyết định nạp dựa trên mô tả):
# inclusion: auto
# name: [steering-name]
# description: [Mô tả chi tiết khi nào nên kích hoạt steering này]

# 4. Chế độ nạp thủ công (Chỉ nạp khi kỹ sư kích hoạt bằng tay):
# inclusion: manual

inclusion: always
---

# [Steering Title]

## 1. Purpose

Mô tả ngắn gọn, súc tích:
- Vì sao steering này tồn tại.
- Vấn đề cốt lõi mà steering giải quyết.
- Trách nhiệm kỹ thuật/nghiệp vụ chính mà steering bao quát.

## 2. Scope

Xác định phạm vi áp dụng rõ ràng:
- **Áp dụng cho:** Các module, services, hoặc thành phần mã nguồn cụ thể.
- **Phạm vi kỹ thuật:** Ngôn ngữ, framework, hoặc loại tệp tin chịu sự điều chỉnh.
- **Loại trừ tường minh:** Những phần KHÔNG thuộc phạm vi điều chỉnh của steering này.
- **Quan hệ phụ thuộc:** Liên hệ với các domain, services hoặc quy chuẩn khác.

## 3. Context

Cung cấp bối cảnh kỹ thuật và nghiệp vụ trọng yếu để AI Agent ra quyết định đúng đắn:
- Bối cảnh kiến trúc hệ thống liên quan.
- Technology stack và phiên bản áp dụng.
- Các mẫu thiết kế (design patterns) và quy ước hiện hữu trong dự án.
- Các ràng buộc thực tế cần lưu ý.
*(Lưu ý: Không lặp lại các thông tin đã có trong các tài liệu gốc khác; sử dụng liên kết dẫn chiếu).*

## 4. Principles

Liệt kê các nguyên tắc nền tảng định hướng cho mọi quyết định thiết kế và lập trình:
- **[Nguyên tắc 1]:** Giải thích ngắn gọn cách áp dụng.
- **[Nguyên tắc 2]:** Giải thích ngắn gọn cách áp dụng.
*(Chỉ đưa vào các nguyên tắc liên quan trực tiếp đến phạm vi của steering này).*

## 5. Rules and Standards

Quy định các tiêu chuẩn kỹ thuật có tính hành động và kiểm chứng được.
Sử dụng chuẩn từ khóa RFC 2119:
- **MUST:** Yêu cầu bắt buộc tuân thủ 100%.
- **MUST NOT:** Các thực hành bị nghiêm cấm tuyệt đối.
- **SHOULD:** Khuyến nghị áp dụng trừ khi có lý do kỹ thuật chính đáng.
- **MAY:** Tùy chọn, có thể áp dụng khi phù hợp.

### 5.1 [Tiêu chuẩn Nhóm 1]

- **MUST:** [Yêu cầu bắt buộc cụ thể].
- **MUST NOT:** [Hành vi cấm cụ thể].
- **SHOULD:** [Khuyến nghị cụ thể].
- **MAY:** [Thực hành tùy chọn].

### 5.2 [Tiêu chuẩn Nhóm 2]

- **MUST:** [Yêu cầu bắt buộc cụ thể].
- **MUST NOT:** [Hành vi cấm cụ thể].

## 6. Implementation Guidelines

Hướng dẫn CHI TIẾT CÁCH THỨC AI Agent áp dụng các quy tắc khi triển khai hoặc chỉnh sửa mã nguồn:
- Hướng tiếp cận triển khai được khuyến nghị.
- Mẫu thiết kế dự kiến (Expected design patterns).
- Yêu cầu tích hợp giữa các tầng/module.
- Xử lý lỗi và ngoại lệ (Error handling).
- Ghi log và khả năng quan sát (Logging & Observability).
- Cân nhắc tối ưu hóa hiệu năng (Performance considerations).

## 7. Examples

Cung cấp các ví dụ đối chiếu trực quan để làm rõ quy tắc.

### 7.1 Good Example

```[language]
// Minh họa đoạn mã hoặc cấu hình mẫu đáp ứng chuẩn
```
*Giải thích:* Nêu ngắn gọn lý do tại sao đoạn mã trên là đúng và đáp ứng các nguyên tắc.

### 7.2 Bad Example

```[language]
// Minh họa đoạn mã hoặc cấu hình vi phạm chuẩn
```
*Giải thích:* Chỉ rõ điểm vi phạm, hậu quả kỹ thuật và cách khắc phục tương ứng.

## 8. Constraints and Restrictions

Xác lập các rào chắn kỹ thuật không thể thương lượng (Non-negotiable constraints):
- Không tự ý thêm thư viện ngoài (dependencies) khi chưa có sự phê duyệt.
- Không sửa đổi hợp đồng API công khai (Public API contracts) gây mất tương thích ngược.
- Không bỏ qua cơ chế xác thực hoặc phân quyền hiện hữu.
- Không nhân bản logic nghiệp vụ đã tồn tại ở nơi khác.

## 9. Validation Checklist

Bảng kiểm tra tự động/thủ công để AI Agent tự thẩm định mức độ tuân thủ trước khi hoàn thành:
- [ ] Tuân thủ các nguyên tắc kiến trúc và phân tầng được định nghĩa.
- [ ] Tuân thủ quy ước đặt tên (Naming conventions).
- [ ] Xử lý lỗi và ngoại lệ theo đúng tiêu chuẩn dự án.
- [ ] Đã bao gồm các bài kiểm thử đơn vị hoặc kiểm thử tích hợp cần thiết.
- [ ] Không đưa vào các pattern hoặc dependencies bị cấm.

## 10. References

Danh sách tài liệu tham chiếu (Ưu tiên dùng đường dẫn tương đối):
- [Tài liệu liên quan 1](./relative-path-to-file.md)
- [Tài liệu liên quan 2](../../relative-path-to-file.md)
