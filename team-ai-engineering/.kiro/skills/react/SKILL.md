---
name: react
description: >
  Build and test React + TypeScript UIs (pinned versions and UI/state libraries in
  project-ai-context/02-architecture/tech-stack.md) without client-side business logic.
---

# React Development

## 1. Purpose

Standardize React / TypeScript component development, type safety, server/client state separation, and component testing according to pinned libraries/versions in `project-ai-context/02-architecture/tech-stack.md`.

## 2. Scope and Boundaries

### In Scope
- Functional components with Ant Design (`antd`) and `readonly` TypeScript props.
- Server state via TanStack React Query (`useQuery`, `useMutation`); global client state via Zustand.
- Form validation (Ant Design Form or React Hook Form + Zod) and RTL component tests.

### Out of Scope
- Core business calculations (backend/domain responsibility).
- Installing alternative UI frameworks or autonomous git commit/push.

## 3. Inputs and Preconditions

- UI spec/wireframe, BFF/Backend API contract, Task ID, `project-ai-context/02-architecture/tech-stack.md`, and `react-typescript-conventions.md`.

## 4. Execution Workflow

### Step 1: TypeScript Interfaces
Define `readonly` props and API response interfaces with zero `any`.

### Step 2: Data Layer (React Query)
Create custom hooks with structured query keys (e.g., `['benefits', tenantId, employeeId]`) handling `isLoading`, `isError`, `data`.

### Step 3: UI Implementation
Build clean Ant Design UI (`Card`, `Table`, `Form`, `Button`, `Modal`) with accessibility (`aria-label`) and callback props.

### Step 4: Component Tests
Write `<ComponentName>.test.tsx` covering render, loading, error, and user interaction callbacks.

### Step 5: Lint Check
Run ESLint without `--fix`: `npx eslint <path-to-file>`. If fixable issues appear, ask user (in Vietnamese) for explicit confirmation before running `--fix` per `eslint-check`.

## 5. Tools and Integrations

- `read`, `write`, `shell` (`npm test`, `npx eslint`).

## 6. Processing Rules and Guidelines

- Keep components < 150 lines; never use `dangerouslySetInnerHTML`; handle loading/empty/error states.
- Local UI modal state -> `useState`; cross-page UI state -> Zustand; server data -> React Query.

## 7. Output and Artifacts

- `.tsx` component, `.test.tsx` spec, and custom hooks if needed.

## 8. Quality and Validation

- [ ] Zero `any`; ESLint 0 errors; RTL tests pass.

## 9. Constraints and Safety

- Never store tokens in `localStorage`; never bulk-reformat unrelated frontend files.

## 10. Completion Criteria

Component meets UI contract, handles async states, and passes lint/tests.

## 11. References and Resources

- [react-typescript-conventions.md](../../steering/react-typescript-conventions.md)
- [eslint-check/SKILL.md](../eslint-check/SKILL.md)
