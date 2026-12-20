---
inclusion: fileMatch
fileMatchPattern: "**/*.{ts,tsx}"
---

# React TypeScript Conventions

## 1. Purpose

Define React and TypeScript standards ensuring strict static typing, clean UI/data separation, render performance, and frontend security (see `project-ai-context/02-architecture/tech-stack.md` for pinned versions).

## 2. Scope

- **Applies to:** All TypeScript and React files (`**/*.{ts,tsx}`).
- **Covers:** Component design, hooks, Zustand & React Query state, Ant Design, form validation, and component tests.
- **Excludes:** Backend Java code or CI/CD configs.
- **Dependencies:** `.kiro/hooks/after-file-edit.json` and `.kiro/skills/react/SKILL.md`.

## 3. Context

Frontend web apps using React and TypeScript Strict Mode (see `project-ai-context/02-architecture/tech-stack.md` for pinned React, bundler, UI component library, and state management versions) act as a presentation layer consuming Aggregation BFF APIs—never duplicating backend business rules.

## 4. Principles

- **Strict Static Typing:** Zero `any`; define explicit interfaces/types for all props, state, and API contracts.
- **Server vs Client State:** Use TanStack React Query for server state and Zustand for shared client state.
- **Modularity:** Separate custom hooks (data/behavior) from presentational components.
- **Security-First:** Prevent XSS (no `dangerouslySetInnerHTML`) and never store tokens in `localStorage`.

## 5. Rules and Standards

### 5.1 TypeScript Typing

- **MUST:** Enforce `strict: true` and `noImplicitAny: true`.
- **MUST NOT:** Use `any`; use `unknown` with Type Guards or Zod schemas when shape is uncertain.
- **MUST:** Define `readonly` props interfaces for all functional components:
  ```typescript
  interface BenefitCardProps {
    readonly id: string;
    readonly title: string;
    readonly amount: number;
    readonly onSelect: (id: string) => void;
  }
  ```

### 5.2 State Management & API Calls

- **MUST:** Use React Query (`useQuery`, `useMutation`) for all server data fetching/mutations.
- **MUST:** Use Zustand for shared global UI state; avoid excessive Context re-renders.
- **MUST NOT:** Compute monetary amounts or core domain eligibility rules in frontend code; render backend-calculated values only.

### 5.3 Ant Design & UI Structure

- **MUST:** Use Ant Design (`antd`) components consistently.
- **MUST:** Validate forms via Ant Design Form or React Hook Form + Zod.
- **SHOULD:** Wrap async/heavy UI sections in `React.Suspense` and Error Boundaries.

## 6. Implementation Guidelines

- **Render Performance:** Use `useCallback` for callbacks passed to `React.memo` children, and `useMemo` for expensive list transforms.
- **Centralized HTTP Client:** Attach auth/security headers and centralized 401/403 handling via shared client interceptors.
- **Testing:** Use Vitest/Jest + React Testing Library testing user-visible behavior, not internal implementation details.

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

export const BenefitItem: FC<BenefitItemProps> = ({ id, name, maxAmount, onApply }) => (
  <Card title={name} extra={<Button type="primary" onClick={() => onApply(id)}>Apply</Button>}>
    <Typography.Text type="secondary">
      Max: {maxAmount.toLocaleString('vi-VN')} VND
    </Typography.Text>
  </Card>
);
```

### 7.2 Bad Example

```tsx
export default function BenefitItem(props: any) { // bad: any
  return (
    <div onClick={() => props.apply()}>
      <span dangerouslySetInnerHTML={{ __html: props.description }} /> // bad: XSS risk
    </div>
  );
}
```

## 8. Constraints and Restrictions

- Never use `dangerouslySetInnerHTML` without approved sanitization (e.g., DOMPurify) and security sign-off.
- Never store Access/Refresh tokens in `localStorage` or `sessionStorage` (use HttpOnly cookies).
- Never add third-party UI component libraries alongside Ant Design without approval.

## 9. Validation Checklist

- [ ] Zero `any` occurrences in `.ts` and `.tsx` files.
- [ ] Explicit `readonly` props interfaces defined.
- [ ] Server state handled via React Query hooks.
- [ ] Targeted ESLint passes with 0 errors.
- [ ] Zero XSS vectors or client-side token leaks.

## 10. References

- [tech-stack.md](../../../project-ai-context/02-architecture/tech-stack.md)
- [react skill](../skills/react/SKILL.md)
- [eslint-check skill](../skills/eslint-check/SKILL.md)
- [security-policy.md](./security-policy.md)
