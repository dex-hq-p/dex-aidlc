---
name: react
description: >
  Phát triển, bảo trì và kiểm thử giao diện người dùng React 18 và TypeScript
  sử dụng Ant Design, React Query, Zustand và React Testing Library. Kích hoạt khi cần
  xây dựng component, tích hợp API frontend, xử lý form, hoặc khi người dùng yêu cầu:
  "viết component React", "tạo màn hình giao diện", "sửa form Ant Design", "tích hợp useQuery".
---

# React Development

## 1. Purpose

Cung cấp quy trình chuẩn mực và hướng dẫn chuyên môn cho việc xây dựng, tối ưu và kiểm thử các thành phần giao diện người dùng bằng React 18, TypeScript và thư viện Ant Design, đảm bảo tính thẩm mỹ, độ tin cậy về kiểu dữ liệu (Strict Type-Safety) và trải nghiệm mượt mà.

## 2. Scope and Boundaries

### In Scope
- Xây dựng functional components sử dụng React Hooks và Ant Design (`antd`).
- Quản lý trạng thái từ máy chủ bằng TanStack React Query (`useQuery`, `useMutation`).
- Quản lý trạng thái ứng dụng toàn cục bằng Zustand store.
- Xây dựng form validation tương tác bằng Ant Design Form hoặc React Hook Form + Zod.
- Viết component tests sử dụng React Testing Library và Vitest/Jest.

### Out of Scope
- Triển khai logic tính toán nghiệp vụ cốt lõi (thuộc về Backend/Domain).
- Cài đặt thêm các thư viện CSS hoặc component framework khác ngoài Ant Design khi chưa được duyệt.
- Tự ý commit hoặc push mã nguồn frontend lên Git repository.

## 3. Inputs and Preconditions

### Inputs
- **Đặc tả giao diện / Wireframe:** Mô tả màn hình hoặc trường dữ liệu cần hiển thị.
- **API Contract:** Schema JSON đầu vào/đầu ra từ Backend hoặc Aggregation Service.
- **Task ID:** Mã tác vụ đang thực thi.

### Preconditions
- Nắm vững các quy chuẩn trong `react-typescript-conventions.md`.
- Dự án frontend đã cài đặt sẵn `antd`, `@tanstack/react-query`, `zustand`.

## 4. Execution Workflow

### Step 1: Interface & Contract Definition (Định nghĩa Kiểu Dữ liệu)

- Định nghĩa TypeScript interfaces cho Props của component:
  - Khai báo thuộc tính tường minh, đặt thuộc tính là `readonly`.
  - Tuyệt đối cấm sử dụng kiểu `any`.
- Định nghĩa interface cho dữ liệu phản hồi từ API.

### Step 2: Custom Hook / Data Layer (Tầng Dữ liệu)

- Viết custom hook bọc `useQuery` để gọi API lấy dữ liệu.
- Định nghĩa query key rõ ràng theo chuẩn: `['benefits', tenantId, employeeId]`.
- Cấu hình các trạng thái xử lý: `isLoading`, `isError`, `data`.

### Step 3: UI Component Implementation (Xây dựng Giao diện)

- Tạo component sử dụng các thẻ của Ant Design: `Card`, `Table`, `Form`, `Button`, `Modal`, `Typography`.
- Áp dụng các quy tắc về khả năng tiếp cận (Accessibility - a11y): gắn nhãn `aria-label`, phím tắt, focus order.
- Tách biệt UI tĩnh khỏi logic xử lý sự kiện qua các hàm callback props.

### Step 4: Component Testing (Kiểm thử Giao diện)

- Viết test file tương ứng `<ComponentName>.test.tsx`.
- Kiểm thử các trường hợp: Render thành công với mock data, hiển thị spinner khi loading, hiển thị thông báo lỗi khi API fail, kích hoạt callback khi bấm nút.

### Step 5: Linting & Verification (Kiểm tra Linter)

- Chạy ESLint trên file vừa tạo/sửa:
  `npx eslint <path-to-file> --fix`
- Đảm bảo không còn cảnh báo hoặc lỗi cú pháp.

## 5. Tools and Integrations

### Available Tools
- `read`: Đọc component mẫu và API schema.
- `write`: Tạo hoặc cập nhật file `.tsx`, `.ts`, `.test.tsx`.
- `shell`: Chạy lệnh `npm test` hoặc `npx eslint` mục tiêu.

## 6. Processing Rules and Guidelines

### General Rules
- Giữ component nhỏ gọn (dưới 150 dòng code); nếu component phình to, tách thành các sub-components.
- Tuyệt đối không dùng `dangerouslySetInnerHTML`.
- Xử lý mượt mà trạng thái bất đồng bộ: luôn có giao diện hiển thị khi dữ liệu đang tải hoặc trống (Empty state).

### Decision Rules
- Nếu state chỉ phục vụ đóng/mở modal trong component $\rightarrow$ Dùng `useState` cục bộ.
- Nếu state cần chia sẻ giữa nhiều trang không có quan hệ cha-con $\rightarrow$ Đưa vào Zustand store.
- Nếu là dữ liệu từ server $\rightarrow$ Bắt buộc dùng React Query; không lưu cache server vào Zustand.

## 7. Output and Artifacts

### Expected Outputs
- Tệp component React (`.tsx`) hoàn chỉnh, chuẩn Ant Design.
- Tệp bài kiểm thử component (`.test.tsx`) tương ứng.
- Custom Hook tương tác dữ liệu (nếu có).

## 8. Quality and Validation

- [ ] File `.tsx` không chứa bất kỳ từ khóa `any` nào.
- [ ] Vượt qua kiểm tra của ESLint mà không có lỗi (0 errors).
- [ ] Bài test component chạy thành công với React Testing Library.

## 9. Constraints and Safety

- Không lưu trữ credentials, access tokens trong `localStorage`.
- Không tự ý reformat toàn bộ codebase frontend; chỉ format file thay đổi.

## 10. Completion Criteria

- Component render đúng yêu cầu, xử lý đầy đủ các trạng thái loading/error, và đã vượt qua linter/test.

## 11. References and Resources

- [react-typescript-conventions.md](../../steering/react-typescript-conventions.md)
- [eslint-check/SKILL.md](../eslint-check/SKILL.md)
