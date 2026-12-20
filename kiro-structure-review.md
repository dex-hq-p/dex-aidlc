# 📋 Review Cấu Trúc Kiro Docs — `dex-aidlc`

> **Cập nhật lần cuối:** 2026-12-20
> **So sánh chuẩn:** Kiro Official Docs (`kiro.dev/docs`) & Nguyên tắc Single Source of Truth

---

## Tổng Quan Cấu Trúc Hiện Tại

```text
dex-aidlc/
├── dex-aidlc.code-workspace          ✅ Multi-root workspace chuẩn Kiro
├── README.md                         ✅ Hướng dẫn kiến trúc, luồng AIDLC & quickstart
├── INTEGRATION-GUIDE.md              ✅ Hướng dẫn tích hợp vào 20-repo DDD
├── ADOPTION-AND-MIGRATION-GUIDE.md   ✅ Hướng dẫn adopt & migrate
├── kiro-structure-review.md          📄 Tài liệu review & theo dõi cải tiến
├── team-ai-engineering/              ✅ 80 files — AI Engine (100% tiếng Anh súc tích)
│   ├── .kiro/
│   │   ├── agents/                   ✅ 9 agents (tech-stack agnostic, trỏ về project-ai-context/)
│   │   ├── steering/                 ✅ 9 steering files (3 always, 3 auto, 3 fileMatch)
│   │   ├── skills/                   ✅ 15 skills + README (đều trỏ về tech-stack.md)
│   │   ├── workflows/                ✅ 5 workflows + 2 shared docs (7 files)
│   │   ├── hooks/                    ✅ 2 hooks + require_push_approval.py + README
│   │   ├── specs/                    ✅ README (phân định .kiro/specs/ vs output/<TASK-ID>/)
│   │   ├── settings/                 ✅ mcp.json (rỗng, không chứa secret)
│   │   └── templates/                ✅ 19 templates (analysis/, confluence/, custom/, notes/, prompts/, steering/)
│   ├── docs/                         ✅ project-design-overview.md
│   ├── integrations/                 ✅ 4 integration docs (bitbucket, confluence, jira, sonarqube)
│   ├── output/                       ✅ Unified gitignored task & skill output dir (README.md)
│   └── profiles/                     ✅ profiles/README.md, _profile-template/, team-hr/, team-payment/
└── project-ai-context/               ✅ 111 files — Knowledge Base cấu trúc 00..12
    ├── 00-governance/                ✅ 8 governance & evidence docs
    ├── 01-project-overview/          ✅ Summary, business-context, glossary, stakeholders, scope
    ├── 02-architecture/              ✅ 9 architecture docs (tech-stack.md là Single Source of Truth)
    ├── 03-domains/                   ✅ benefit/ đã có frontmatter & đăng ký vào domain-catalog.yaml
    ├── 04-components/                ✅ aggregation/, jobs-benefit/, be-library/ đã đăng ký catalog
    ├── 05-repositories/              ✅ repository-catalog.yaml (hỗ trợ override technologies theo repo)
    ├── 06-integrations/              ✅ REST & Kafka catalogs
    ├── 07-data/                      ✅ Ownership, database & entity catalogs
    ├── 08-business-flows/            ✅ flow-catalog.yaml
    ├── 09-infrastructure/            ✅ AWS, DevOps pipeline, known issues
    ├── 10-system-map/                ✅ Schema, graph & views
    ├── 11-architecture-decisions/    ✅ ADRs README
    ├── 12-open-questions/            ✅ Assumptions, unknowns, verification backlog
    ├── _shared/                      ✅ security-standards.md
    ├── _templates/                   ✅ _templates/README.md phân biệt single-file vs multi-file
    └── prompts/                      ✅ bootstrap-prompt đã đồng bộ path 00..12 & graph-schema.yaml
```

---

## 🏆 Đánh Giá Hiện Trạng (Cập Nhật 2026-12-20)

| Tiêu chí | Đợt trước (2026-12-06) | Hiện tại (2026-12-20) | Nhận xét |
|---|:---:|:---:|---|
| **Cấu trúc thư mục `.kiro/`** | 9.5/10 | ✅ **9.5/10** | Đúng chuẩn Kiro (`agents`, `steering`, `skills`, `hooks`, `specs`, `settings`, `workflows`, `templates`) |
| **Agent definitions** | 9/10 | ✅ **9.5/10** | Đã gỡ toàn bộ tech stack/version hardcode (hết lệch Java 21 vs Java 17); tất cả resource paths (`file://`, `skill://`) đều tồn tại thực tế |
| **Steering rules** | 9/10 | ✅ **9.5/10** | 3 `always` + 3 `auto` + 3 `fileMatch`; đã bỏ version ghim cứng (`Java 17`, `React 18`, `PostgreSQL 14+`) để đọc từ `tech-stack.md` |
| **Skills** | 9.5/10 | ✅ **9.5/10** | 15/15 skills + README; `spring-boot`, `react`, `query-analyzer`, `sql-optimization` đã đồng bộ trỏ về `tech-stack.md` |
| **Workflows** | 8.5/10 | ✅ **9/10** | Review trước Push, data handoffs đầy đủ, `_shared/context-loading.md` đã bổ sung `tech-stack.md` & `repository-catalog.yaml` |
| **Hooks & Output** | 8.5/10 | ✅ **9/10** | Push guard hook + `after-file-edit` ESLint hook chuẩn; gộp output vào `output/<TASK-ID>/` (gitignored, có `output/README.md`) |
| **Project AI Context** | 9.5/10 | ✅ **9.5/10** | Khung `00..12` đồng bộ; `02-architecture/tech-stack.md` là nguồn chuẩn duy nhất cho công nghệ, version & build/test commands |
| **Workspace setup** | 9/10 | ✅ **9/10** | Multi-root `dex-aidlc.code-workspace` sạch sẽ, tách rõ AI Engine và Knowledge Base |

---

## ✅ Các Hạng Mục Đã Fix Xong

### Đợt 2026-12-06 (P0 / P1 / P2)
1. ✅ **Workflow ordering & built-in IDs:** `code_review` trước `push_code`, dùng `wf-*` chuẩn, bổ sung `refactor.workflow.yaml` và prompt hỏi template/lưu trữ.
2. ✅ **Hook schema & lint consent:** Đưa `timeout` ra cấp item ở [`before-git-push.json`](./team-ai-engineering/.kiro/hooks/before-git-push.json), mở rộng matcher `.ts/.tsx/.js/.jsx` ở [`after-file-edit.json`](./team-ai-engineering/.kiro/hooks/after-file-edit.json), yêu cầu xác nhận trước khi `--fix`.
3. ✅ **Confluence & broken paths:** Sửa Confluent $\rightarrow$ Confluence, xóa path/thư mục rỗng cũ, đồng bộ đường dẫn sang `project-ai-context/` (`00..12`).
4. ✅ **Tối ưu token & chuẩn hóa tiếng Anh:** 100% instruction/context viết tiếng Anh súc tích; chỉ giữ 3 steering files ở chế độ `always`.

### Đợt 2026-12-20 (Tách Tech Stack về `project-ai-context/` & Unified `output/`)
5. ✅ **Chuẩn hóa Unified `output/`:** Thay thư mục `notes/` cũ bằng [`team-ai-engineering/output/README.md`](./team-ai-engineering/output/README.md) (gitignored trong `.gitignore`), đồng bộ với [`.kiro/specs/README.md`](./team-ai-engineering/.kiro/specs/README.md).
6. ✅ **Đưa Tech Stack về 1 nguồn duy nhất ([`tech-stack.md`](./project-ai-context/02-architecture/tech-stack.md)):**
   - Bổ sung cột `Build / Test / Lint Command`, `Migration / Schema Repo`, `Config / Context Reference` và bỏ các giả định công nghệ đặt sẵn trong ngoặc.
   - Ghi rõ mọi subagent không tự định nghĩa công nghệ mà đọc từ `02-architecture/tech-stack.md` (+ override theo repo ở [`repository-catalog.yaml`](./project-ai-context/05-repositories/repository-catalog.yaml) và chi tiết hạ tầng ở `09-infrastructure/`).
7. ✅ **Refactor 8/9 Subagents sang tech-stack agnostic:**
   - Gỡ toàn bộ stack & version hardcode (`Java 21`, `Java 17`, `Spring Boot 3.5.x`, `React 18`, `Ant Design`, `React Query`, `Zustand`, `PostgreSQL 14+`, `Flyway`, `Bitbucket Pipelines`, `AWS CodePipeline`, `ECS Fargate`, `Maven`, `JUnit 5/Mockito`, v.v.) khỏi `backend-engineer.md`, `frontend-engineer.md`, `full-stack-engineer.md`, `dba.md`, `devops-engineer.md`, `solution-architect.md`, `code-reviewer.md`, `orchestrator.md`.
   - Khắc phục triệt để mâu thuẫn `Java 21` (`backend-engineer`) vs `Java 17` (`full-stack-engineer`), đồng thời gắn `context-loading-protocol.md` cho các subagent triển khai.
8. ✅ **Đồng bộ Steering, Skills, Workflows & Templates:**
   - Bỏ version ghim cứng trong `spring-boot-conventions.md`, `react-typescript-conventions.md`, `database-design.md`, `code-quality-standards.md` và 4 skills (`spring-boot`, `react`, `query-analyzer`, `sql-optimization`), trỏ đầu vào về `tech-stack.md`.
   - Cập nhật [`context-loading.md`](./team-ai-engineering/.kiro/workflows/_shared/context-loading.md), [`agent-template.md`](./team-ai-engineering/.kiro/templates/agent-template.md) và [`author-agent-prompt-template.md`](./team-ai-engineering/.kiro/templates/prompts/author-agent-prompt-template.md) để agent tạo mới không lặp lại lỗi hardcode tech stack.
   - Đã verify không còn pattern version ghim cứng (`Java 17/21`, `Spring Boot 3.x`, `React 18`, `PostgreSQL 14+`) trong `.kiro/` và 100% resource URI trong `.kiro/agents/*.md` đều tồn tại.

---

## 📌 Điểm Cần Lưu Ý & Việc Tiếp Theo

1. **Điền dữ liệu thật cho `project-ai-context/` (L0 $\rightarrow$ L1):**
   - Hiện [`tech-stack.md`](./project-ai-context/02-architecture/tech-stack.md), [`repository-catalog.yaml`](./project-ai-context/05-repositories/repository-catalog.yaml) và `09-infrastructure/` vẫn ở trạng thái `draft` / `TBD` / `unknown` — cần chạy bootstrap trên 20 repo thực tế để điền dữ liệu `verified`.
   - Nếu một số repo dùng stack khác với Spring Boot / React / SQL (vd Python, Go, Vue...), chỉ cần khai báo trong `tech-stack.md` / `repository-catalog.yaml` và bổ sung steering `fileMatch` + skill tương ứng vào `.kiro/` (các subagent đã sẵn sàng đọc động).
2. **Cập nhật `CHANGELOG.md` & `VERSION` khi phát hành:**
   - [`team-ai-engineering/VERSION`](./team-ai-engineering/VERSION) và [`team-ai-engineering/CHANGELOG.md`](./team-ai-engineering/CHANGELOG.md) hiện vẫn ở `v1.0.0` (còn nhắc `offline task notes`); nên cập nhật khi chốt tag/release nội bộ tiếp theo.
3. **Kiểm thử Hook Push Gate trên Multi-Root Workspace:**
   - Vẫn cần test thực tế lệnh `git push` từ CWD của repo product (vd `attendance/`) để xác nhận [`before-git-push.json`](./team-ai-engineering/.kiro/hooks/before-git-push.json) chặn đúng trên Kiro IDE khi chạy multi-root.

---

## ✅ Điểm Tốt Đang Duy Trì

- 🏗️ **Separation of Concerns triệt để:** `team-ai-engineering/` giữ vai trò, quy trình và guardrails tái sử dụng được; `project-ai-context/` là Single Source of Truth duy nhất cho công nghệ, kiến trúc, nghiệp vụ và hạ tầng.
- 🔒 **Cơ chế an toàn nhiều lớp:** Code-Edit Preview trước khi sửa code, tách quyền commit vs push, `require_push_approval.py` chặn push khi thiếu approval token.
- 💰 **Tối ưu chi phí token:** Tiếng Anh súc tích, chỉ 3 steering `always`, tải context theo từng bước của `context-loading-protocol.md`.
