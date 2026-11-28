---
inclusion: fileMatch
fileMatchPattern: "**/*.{ts,tsx}"
---

# React TypeScript Conventions

## 1. Purpose

Xác lập các tiêu chuẩn phát triển giao diện người dùng bằng React 18 và TypeScript trong dự án. Đảm bảo mã nguồn UI có cấu trúc rõ ràng, kiểm soát chặt chẽ kiểu dữ liệu tĩnh (static typing), tối ưu hóa hiệu năng render, quản lý trạng thái nhất quán và tuân thủ các quy tắc bảo mật phía frontend.

## 2. Scope

- **Áp dụng cho:** Tất cả các tệp tin TypeScript và React (`**/*.{ts,tsx}`) trong các ứng dụng web của dự án.
- **Phạm vi kỹ thuật:** Component lifecycle, React Hooks, quản lý state (Zustand & React Query), tích hợp thư viện Ant Design, tương tác API, kiểm soát form validation và viết component tests.
- **Loại trừ:** Không áp dụng cho mã nguồn backend Java hoặc cấu hình CI/CD.
- **Quan hệ phụ thuộc:** Phối hợp cùng hook `after-file-edit.json` và kỹ năng `.kiro/skills/react/SKILL.md`.

## 3. Context

Ứng dụng frontend phục vụ người lao động và quản trị viên quản lý các chế độ phúc lợi. Giao diện được xây dựng bằng React 18, Vite, Ant Design và TypeScript ở chế độ nghiêm ngặt (Strict Mode). Frontend đóng vai trò là tầng trình diễn tiêu thụ dữ liệu từ Aggregation BFF Service; tuyệt đối không tái hiện hoặc tự quyết định các logic nghiệp vụ phức tạp của backend.

## 4. Principles

- **Strict Static Typing:** Tuyệt đối không dùng kiểu `any`; mọi props, state, API response đều phải có interface/type rõ ràng.
- **Server State vs Client State Separation:** Dùng React Query (TanStack Query) để quản lý cache và trạng thái từ máy chủ; dùng Zustand cho trạng thái cục bộ ứng dụng.
- **Component Modularity & Single Responsibility:** Chia nhỏ component theo nguyên tắc trách nhiệm duy nhất; tách biệt logic xử lý (Custom Hooks) khỏi giao diện trình bày (UI Components).
- **Security-First Frontend:** Chống XSS bằng cách không sử dụng `dangerouslySetInnerHTML`; không lưu trữ token nhạy cảm trong `localStorage`.

## 5. Rules and Standards

### 5.1 Định kiểu và Cú pháp TypeScript (TypeScript Standards)

- **MUST:** Bật các cờ kiểm tra nghiêm ngặt (`strict: true`, `noImplicitAny: true`).
- **MUST NOT:** Sử dụng kiểu `any`; khi không chắc chắn về kiểu dữ liệu phải dùng `unknown` kèm Type Guards hoặc Zod schema.
- **MUST:** Định nghĩa rõ ràng props interface cho 100% các functional components:
  ```typescript
  interface BenefitCardProps {
    readonly id: string;
    readonly title: string;
    readonly amount: number;
    readonly onSelect: (id: string) => void;
  }
  ```

### 5.2 Quản lý Trạng thái và Gọi API (State Management & Data Fetching)

- **MUST:** Sử dụng React Query (`useQuery`, `useMutation`) cho toàn bộ các tương tác lấy và cập nhật dữ liệu với API.
- **MUST:** Quản lý state chia sẻ toàn cục bằng Zustand; tránh lạm dụng Redux hoặc nhồi nhét quá nhiều state vào Context API gây re-render diện rộng.
- **MUST NOT:** Thực hiện logic tính toán tiền tệ hoặc áp dụng quy tắc nghiệp vụ cốt lõi tại frontend; chỉ hiển thị dữ liệu đã được tính toán từ backend.

### 5.3 Sử dụng Ant Design và Thiết kế Giao diện

- **MUST:** Sử dụng hệ thống component chuẩn của Ant Design (`antd`) để đảm bảo tính nhất quán về UI/UX.
- **MUST:** Đảm bảo form nhập liệu có validation đầy đủ thông qua Ant Design Form hoặc React Hook Form kết hợp schema validator.
- **SHOULD:** Bọc các thao tác bất đồng bộ hoặc render thành phần nặng bằng `React.Suspense` và Error Boundaries để tránh sập toàn bộ trang khi có lỗi cục bộ.

## 6. Implementation Guidelines

- **Tối ưu hóa Hiệu năng Render:**
  - Sử dụng `useCallback` cho các hàm callback truyền xuống component con có sử dụng `React.memo`.
  - Sử dụng `useMemo` cho các thao tác chuyển đổi dữ liệu nặng (filtering/sorting danh sách lớn).
- **Tương tác API qua Axios/Fetch:** Tập trung cấu hình HTTP Client tại một module duy nhất; gắn interceptor để tự động chèn các security headers và xử lý mã lỗi HTTP 401/403 tập trung.
- **Kiểm thử Component:** Sử dụng Vitest/Jest kết hợp React Testing Library; tập trung kiểm thử hành vi người dùng (user interaction) thay vì kiểm thử chi tiết triển khai bên trong (implementation details).

## 7. Examples

### 7.1 Good Example

```tsx
import React, { FC } from 'react';
import { Card, Button, Typography } from 'antd';

interface BenefitItemProps {
  readonly id: string;
  readonly name: string;
  readonly maxAmount: number;
  readonly onApply: (id: string) => void;
}

export const BenefitItem: FC<BenefitItemProps> = ({ id, name, maxAmount, onApply }) => {
  return (
    <Card title={name} extra={<Button type="primary" onClick={() => onApply(id)}>Đăng ký</Button>}>
      <Typography.Text type="secondary">
        Hạn mức tối đa: {maxAmount.toLocaleString('vi-VN')} VNĐ
      </Typography.Text>
    </Card>
  );
};
```
*Giải thích:* Kiểu dữ liệu chặt chẽ (FC, readonly props), sử dụng Ant Design chuẩn mực, không có biến `any`, tách biệt hành vi qua callback `onApply`.

### 7.2 Bad Example

```tsx
export default function BenefitItem(props: any) { // Vi phạm: props: any
  return (
    <div onClick={() => props.apply()}>
      {/* Vi phạm: Lỗ hổng XSS tiềm ẩn */}
      <span dangerouslySetInnerHTML={{ __html: props.description }} />
      <span>{props.amount}</span>
    </div>
  );
}
```
*Giải thích:* Vi phạm dùng `any`, đặt tên không rõ ràng, sử dụng `dangerouslySetInnerHTML` gây nguy cơ XSS nghiêm trọng.

## 8. Constraints and Restrictions

- Không sử dụng `dangerouslySetInnerHTML` dưới bất kỳ hình thức nào khi chưa có giải pháp sanitize (DOMPurify) và phê duyệt từ Security.
- Không lưu trữ Access Token hoặc Refresh Token trong `localStorage` hoặc `sessionStorage` (phải sử dụng HttpOnly Cookie).
- Không tự ý import thêm các thư viện component UI khác ngoài Ant Design để tránh phân mảnh phong cách thiết kế.

## 9. Validation Checklist

- [ ] Toàn bộ tệp tin `.ts` và `.tsx` không chứa bất kỳ từ khóa `any` nào.
- [ ] Component đã định nghĩa Props Interface với thuộc tính rõ ràng.
- [ ] Các thao tác gọi API sử dụng React Query hook chuẩn.
- [ ] Lệnh ESLint chạy trên file không xuất hiện cảnh báo hoặc lỗi.
- [ ] Không có lỗ hổng bảo mật XSS hoặc lưu trữ dữ liệu nhạy cảm ở client.

## 10. References

- [react skill](../skills/react/SKILL.md)
- [eslint-check skill](../skills/eslint-check/SKILL.md)
- [security-policy.md](./security-policy.md)
