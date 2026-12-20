# dex-aidlc

Kiến trúc cấu hình **AI-Driven Development Lifecycle (AIDLC)** cho hệ sinh thái nhiều repository theo mô hình DDD trên Kiro IDE/CLI.

## Kiến trúc tổng thể

```text
Kiro Multi-Root Workspace (*.code-workspace)
 ├── team-ai-engineering/   ──▶ Quy trình & AI Guardrails (.kiro/: agents, steering, skills, workflows, hooks)
 ├── project-ai-context/    ──▶ Tri thức hệ thống & nghiệp vụ (00-governance .. 12-open-questions)
 └── <product-repos>/       ──▶ Cụm repo dev phụ trách (vd: domain, jobs-<domain>, flyway-<domain>, aggregation)
```

- **Tách biệt Vai trò (Separation of Concerns):**
  - [`team-ai-engineering/`](./team-ai-engineering/README.md): **AI Engine** — định nghĩa *cách AI làm việc* (9 agents, 9 steering rules, 15 skills, 5 workflows, push guard hooks, analysis/Confluence templates).
  - [`project-ai-context/`](./project-ai-context/README.md): **Knowledge Base** — mô tả *hệ thống đang chạy gì* (tách riêng Bounded Context `03-domains/`, Component `04-components/`, Inventory `05-repositories/`, Contract `06-integrations/`, DB `07-data/`, và Graph `10-system-map/`).

## Quy trình vận hành (Human-in-the-Loop)

```text
Input (Text / Ảnh / Jira)
  └─▶ Hỏi chọn Analysis Template & Nơi lưu (output/ hoặc .kiro/specs/)
        └─▶ Phân tích ──▶ Hỏi publish Confluence (chọn template hoặc giữ offline)
              └─▶ Đề xuất Solution + Code-Edit Preview (file & đoạn sẽ sửa)
                    └─▶ Developer Duyệt ──▶ Code & Test ──▶ Review ──▶ Xin quyền Commit & Push riêng
```

## Khởi chạy nhanh

- Mở [`dex-aidlc.code-workspace`](./dex-aidlc.code-workspace) trong VS Code / Kiro IDE (hoặc mount thêm cụm repo domain `service` + `jobs-*` + `flyway-*` vào cùng workspace).
- Chi tiết: [Project Design Overview](./team-ai-engineering/docs/project-design-overview.md) · [Integration Guide](./INTEGRATION-GUIDE.md) · [Adoption & Migration Guide](./ADOPTION-AND-MIGRATION-GUIDE.md) · [Kiro Structure Review](./kiro-structure-review.md).
