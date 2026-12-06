# 📋 Review Cấu Trúc Kiro Docs — `dex-aidlc`

> **Cập nhật lần cuối:** 2026-12-06
> **So sánh chuẩn:** Kiro Official Docs (`kiro.dev/docs`)

---

## Tổng Quan Cấu Trúc Hiện Tại

```text
dex-aidlc/
├── dex-aidlc.code-workspace          ✅ Multi-root workspace chuẩn Kiro
├── README.md                         ✅ Đã bổ sung hướng dẫn setup & liên kết
├── kiro-structure-review.md          📄 Tài liệu review & theo dõi cải tiến
├── team-ai-engineering/              ✅ 78 files — 100% tiếng Anh súc tích
│   ├── .kiro/
│   │   ├── agents/                   ✅ 9 agents
│   │   ├── steering/                 ✅ 9 steering files (3 always, 3 auto, 3 fileMatch)
│   │   ├── skills/                   ✅ 15 skills + README (đều đủ 11 sections chuẩn)
│   │   ├── workflows/                ✅ 5 workflows + 2 shared docs (7 files)
│   │   ├── hooks/                    ✅ 2 hooks + require_push_approval.py + README
│   │   ├── specs/                    ✅ README + giải thích rõ specs/ vs notes/
│   │   ├── settings/                 ✅ mcp.json (rỗng, không chứa secret)
│   │   └── templates/                ✅ 18 templates (gồm analysis/, confluence/, custom/, notes/, prompts/, steering/)
│   ├── docs/                         ✅ project-design-overview.md
│   ├── integrations/                 ✅ 4 integration docs (bitbucket, confluence, jira, sonarqube)
│   ├── notes/                        ✅ Gitignored offline task notes
│   └── profiles/                     ✅ Đã có profiles/README.md & liên kết vào context-loading
└── project-ai-context/               ✅ 110 files — 100% tiếng Anh, cấu trúc 00..12
    ├── 00-governance/                ✅ 8 governance & evidence docs (đã đồng bộ 10-system-map/)
    ├── 01-project-overview/          ✅ Summary, business-context, glossary, stakeholders, scope
    ├── 02-architecture/              ✅ Đã đồng bộ link sang 10-system-map/ & 09-infrastructure/
    ├── 03-domains/                   ✅ benefit/ đã có frontmatter & đăng ký vào domain-catalog.yaml
    ├── 04-components/                ✅ aggregation/, jobs-benefit/, be-library/ đã đăng ký catalog
    ├── 05-repositories/              ✅ Gộp còn 1 repository-catalog.yaml chuẩn (có db-migration cho flyway-*)
    ├── 06-integrations/              ✅ REST & Kafka catalogs
    ├── 07-data/                      ✅ Ownership, database & entity catalogs
    ├── 08-business-flows/            ✅ flow-catalog.yaml
    ├── 09-infrastructure/            ✅ AWS, DevOps pipeline, known issues
    ├── 10-system-map/                ✅ Schema, empty graph & views
    ├── 11-architecture-decisions/    ✅ ADRs README
    ├── 12-open-questions/            ✅ Assumptions, unknowns, verification backlog
    ├── _shared/                      ✅ security-standards.md
    ├── _templates/                   ✅ Đã bổ sung _templates/README.md phân biệt 2 bộ template
    └── prompts/                      ✅ bootstrap-prompt đã đồng bộ path 00..12 & graph-schema.yaml
```

---

## 🏆 Đánh Giá Hiện Trạng (Sau Các Đợt Fix)

| Tiêu chí | Trước (2026-11-28) | Hiện tại (2026-12-06) | Nhận xét |
|---|:---:|:---:|---|
| **Cấu trúc thư mục `.kiro/`** | 8/10 | ✅ **9.5/10** | Đúng chuẩn Kiro (`agents`, `steering`, `skills`, `hooks`, `specs`, `settings`, `workflows`, `templates`) |
| **Agent definitions** | 7/10 | ✅ **9/10** | Tool/resource đầy đủ, hỗ trợ Code-Edit Preview, nhận biết `flyway-*` & `jobs-*` |
| **Steering rules** | 7/10 | ✅ **9/10** | Giảm xuống còn 3 `always` + 3 `auto` + 3 `fileMatch`; đồng bộ path sang `project-ai-context/` mới |
| **Skills** | 7/10 | ✅ **9.5/10** | 15/15 skills đủ 11 sections, chuẩn hóa Confluence & ESLint `--fix` consent |
| **Workflows** | 4/10 | ✅ **8.5/10** | Sửa step ordering (Review trước Push), dùng built-in `wf-*`, có `refactor.workflow.yaml` & hỏi template/lưu trữ |
| **Hooks** | 6/10 | ✅ **8.5/10** | Đã sửa `timeout` ra ngoài `action`, hỗ trợ `.ts/.tsx/.js/.jsx`; cần lưu ý CWD khi mở nhiều repo |
| **Project AI Context** | 9/10 | ✅ **9.5/10** | Khung `00..12` đồng bộ hoàn chỉnh cho 20 repo DDD; sẵn sàng chạy bootstrap |
| **Workspace setup** | 3/10 | ✅ **9/10** | Đã có `dex-aidlc.code-workspace`, xóa `kiro-workspace.json`, root `README.md` rõ ràng |

---

## ✅ Các Hạng Mục Đã Fix Xong

### P0 — Critical (Đã hoàn thành)
1. ✅ **Workflow step ordering:** Trong `new-feature.workflow.yaml`, bước `code_review` (Step 5) đã chuyển lên **trước** `push_code` (Step 6) và bổ sung data handoffs `{{step_id.output}}`.
2. ✅ **Workflow agent IDs:** Thay toàn bộ agent ID không tồn tại (`wf-bug-detector`, `wf-approver`, `wf-implementer`, `wf-pusher`, `wf-reviewer`) bằng Kiro built-in (`wf-planner`, `wf-design`, `wf-coder`, `wf-design-reviewer`, `wf-pr-submitter`).
3. ✅ **Tạo `refactor.workflow.yaml`:** Đủ 6 bước AIDLC, đồng bộ data handoffs.
4. ✅ **Workspace config:** Tạo [`dex-aidlc.code-workspace`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/dex-aidlc.code-workspace), cập nhật [`README.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/README.md), và xóa `kiro-workspace.json` không chuẩn.

### P1 — Major (Đã hoàn thành)
5. ✅ **Hook schema:** Đưa `"timeout"` ra cấp item trong `hooks[]` ở [`before-git-push.json`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/hooks/before-git-push.json), [`hook-template.json`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/templates/hook-template.json) và [`author-hook-prompt-template.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/templates/prompts/author-hook-prompt-template.md).
6. ✅ **Confluent → Confluence:** Đổi [`confluence-publish/SKILL.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/skills/confluence-publish/SKILL.md), [`integrations/confluence.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/integrations/confluence.md) và đồng bộ toàn bộ steering, agents, workflows, docs.
7. ✅ **Broken paths & thư mục rỗng:** Xóa `team-ai-engineering/templates/` rỗng; sửa toàn bộ đường dẫn `templates/...` → `.kiro/templates/...`, `_shared/security-headers.md` → `project-ai-context/_shared/security-standards.md`, và đồng bộ path sang cấu trúc `00..12` mới của `project-ai-context/`.
8. ✅ **Agent tool/resource gaps:** Bỏ `"@mcp"` không hợp lệ ở `task-coordinator.md`; bổ sung skills/steering cho `solution-architect.md`, `devops-engineer.md`, `frontend-engineer.md`; làm rõ read-only ở `code-reviewer.md`; ủy quyền tạo note ở `orchestrator.md`.
9. ✅ **Thống nhất ESLint `--fix`:** Toàn bộ agent/skill/hook liên quan đều chạy lint check trước và hỏi xác nhận người dùng trước khi `--fix`.

### P2 & Cải Tiến Mở Rộng (Đã hoàn thành)
10. ✅ **Giảm token steering:** Chuyển `code-quality-standards.md`, `development-lifecycle-process.md`, `context-loading-protocol.md` sang `inclusion: auto` (giữ 3 file an toàn cốt lõi ở `always`).
11. ✅ **Hoàn thiện `sonarqube-run/SKILL.md`:** Mở rộng từ stub 12 dòng thành đủ 11 sections chuẩn.
12. ✅ **Cập nhật `after-file-edit.json`:** Matcher mở rộng thành `\.(ts|tsx|js|jsx)$`.
13. ✅ **Nâng cấp workflow tương tác thực tế:**
    - Hỗ trợ input đa dạng (text, hình ảnh, trao đổi miệng).
    - Hỏi chọn template phân tích trong [`.kiro/templates/analysis/`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/templates/analysis/README.md) (hoặc không dùng template) và hỏi nơi lưu các bước làm.
    - Sau khi user duyệt phân tích, hỏi publish Confluence kèm chọn template trong [`.kiro/templates/confluence/`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/templates/confluence/README.md) (hoặc không dùng template).
    - Yêu cầu **Code-Edit Preview** (liệt kê file + đoạn code sẽ sửa) để user review trước khi chỉnh sửa mã nguồn.
14. ✅ **Chuyển 100% sang tiếng Anh súc tích:** Cả `team-ai-engineering/` (78 files, giảm ~44.5% số từ) và `project-ai-context/` (110 files) đều không còn tiếng Việt trong instruction/context, trong khi vẫn giữ quy tắc AI giao tiếp với developer bằng tiếng Việt.

15. ✅ **Dọn & đồng bộ `project-ai-context/`:**
    - Gộp `05-repositories/` còn 1 file [`repository-catalog.yaml`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/project-ai-context/05-repositories/repository-catalog.yaml) (bổ sung `db-migration` cho `flyway-*`), sửa `repository-matrix.md`.
    - Đồng bộ toàn bộ path cũ trong `bootstrap-prompt.md`, `README.md`, `02-architecture/architecture-overview.md`, `00-governance/documentation-standards.md`, `_templates/`.
    - Thêm [`_templates/README.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/project-ai-context/_templates/README.md) phân định rõ single-file vs multi-file templates.
    - Bổ sung YAML frontmatter (`status: draft`) cho `03-domains/benefit/*` & `04-components/{aggregation,jobs-benefit}/*` và đăng ký vào `domain-catalog.yaml` / `component-catalog.yaml`.
16. ✅ **Hoàn thiện `team-ai-engineering/` & Root:**
    - Làm rõ `.kiro/specs/` vs `notes/<TASK-ID>/` trong [`.kiro/specs/README.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/specs/README.md).
    - Thêm [`profiles/README.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/profiles/README.md) và nối vào `context-loading-protocol.md` + `orchestrator.md`.
    - Bổ sung mẫu `.code-workspace` cho cụm repo theo domain (`<domain>`, `jobs-<domain>`, `flyway-<domain>`) trong [`README.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/README.md).

---

## 📌 Việc Tiếp Theo (Khi Triển Khai Với 20 Repo Thật)

- **Chạy Bootstrap `project-ai-context/`:** Nạp dữ liệu L0/L1 thật từ 20 repo (`aggregation`, `be-library`, `wage`, `tax`, `attendance`, `benefit`, `jobs-*`, `flyway-*`) vào `05-repositories/repository-catalog.yaml`, `03-domains/`, `04-components/`, `10-system-map/` để chuyển trạng thái từ `draft`/`unknown` sang `verified`.
- **Đối chiếu Steering vs Thực tế:** Xác minh lại các giả định tech stack trong `.kiro/steering/` (`spring-boot-conventions`, `react-typescript-conventions`, `database-design`) khớp với 20 repo thực tế.

---

## ✅ Điểm Tốt Đang Duy Trì

- 🏗️ Kiến trúc tách `team-ai-engineering/` (quy trình/agent) và `project-ai-context/` (`00..12`, tách `03-domains/` – `04-components/` – `05-repositories/` – `10-system-map/`).
- 🔒 Cơ chế an toàn nhiều lớp: Code-Edit Preview trước khi sửa code, tách quyền commit vs push, `require_push_approval.py` chặn push khi thiếu approval token.
- 💰 Tối ưu chi phí token: 100% file hệ thống viết tiếng Anh súc tích, chỉ giữ 3 steering files ở chế độ `always`.
