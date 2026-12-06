# dex-aidlc

Hệ sinh thái AI-Driven Lifecycle Configuration cho các dự án DEX-HQ.

## Cấu trúc

| Thư mục | Mô tả |
|---|---|
| `team-ai-engineering/` | Cấu hình `.kiro/` (agents, steering, skills, workflows, hooks) dùng chung cho team AI Engineering. |
| `project-ai-context/` | Kho tri thức dự án: domain rules, architecture, glossary, governance — dùng làm ngữ cảnh cho AI agents. |

## Mở Workspace

> [!IMPORTANT]
> Kiro yêu cầu `.kiro/` ở root của workspace folder. Repo này sử dụng **multi-root workspace** để Kiro nhận được `.kiro/` trong `team-ai-engineering/`.

### Cách 1: Mở file `.code-workspace` (Khuyến nghị)

```bash
# Mở bằng VS Code / Kiro IDE
code dex-aidlc.code-workspace
```

### Cách 2: Thêm folders thủ công

1. Mở `team-ai-engineering/` trong VS Code / Kiro IDE.
2. `File > Add Folder to Workspace...` → chọn `project-ai-context/`.

### Cách 3: Workspace cho Dev nhận cụm Domain (20-repo setup)

Mỗi dev chỉ cần mount `team-ai-engineering` + `project-ai-context` + cụm repo của domain mình phụ trách (service, batch job, flyway migration):

```json
{
  "folders": [
    { "name": "team-ai-engineering", "path": "../dex-aidlc/team-ai-engineering" },
    { "name": "project-ai-context",  "path": "../dex-aidlc/project-ai-context" },
    { "name": "attendance",          "path": "../attendance" },
    { "name": "job-attendance",      "path": "../job-attendance" },
    { "name": "flyway-attendance",   "path": "../flyway-attendance" }
  ]
}
```

## Tài liệu

- [Tổng quan thiết kế](./team-ai-engineering/docs/project-design-overview.md)
- [Hướng dẫn team-ai-engineering](./team-ai-engineering/README.md)
- [Hướng dẫn project-ai-context](./project-ai-context/README.md)