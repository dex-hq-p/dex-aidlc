# Hướng Dẫn Tái Sử Dụng & Chuyển Đổi `dex-aidlc` Cho Dự Án Khác

Tài liệu hướng dẫn cách bê bộ khung `dex-aidlc` sang một **dự án mới**, **kiến trúc / tech stack khác**, hoặc **công cụ AI khác (Claude Code thay cho Kiro)**.

---

## 1. Phần Giữ Lại vs Phần Cần Thay

| Thành phần | Tái sử dụng | Hành động khi mang sang dự án khác |
|---|:---:|---|
| Khung `project-ai-context/` (`00-governance/` .. `12-open-questions/`, `_templates/`, `prompts/`) | ✅ 100% | Giữ nguyên cấu trúc; xóa dữ liệu mẫu DEX rồi bootstrap lại theo code mới. |
| Quy trình cốt lõi (`global-operating-rules`, `security-policy`, `approval-and-push-policy`, `development-lifecycle-process`, `context-loading-protocol`, `code-quality-standards`) | ✅ ~95% | Giữ nguyên quy trình HITL, Code-Edit Preview, Focused Bug Triage, Push Gate; sửa ngôn ngữ trả lời nếu không dùng tiếng Việt. |
| `output/`, `.kiro/templates/` (`analysis/`, `confluence/`, `custom/`, `prompts/`) | ✅ 100% | Giữ nguyên (hoặc chỉnh template Confluence/Analysis theo chuẩn công ty mới). |
| Dữ liệu mẫu DEX (`03-domains/benefit/`, `04-components/{aggregation,jobs-benefit,shared-libraries/be-library}/`, `02-architecture/current-project-validation.md`) | ❌ 0% | **Xóa bỏ** và reset catalogs về `[]`. |
| Conventions & Skills theo stack (`spring-boot-conventions`, `react-typescript-conventions`, `database-design`, `spring-boot`, `react`, `query-analyzer`, `sql-optimization`, `dba`) | ⚠️ Tùy stack | Giữ nếu dùng Java/Spring + React/TS + PostgreSQL; **thay thế** nếu dùng stack khác. |
| `profiles/` (`team-hr/`, `team-payment/`) | ⚠️ Tùy team | Đổi thành team của dự án mới hoặc bỏ qua nếu cả team dùng chung 1 chuẩn. |

---

## 2. Bước 1: Tẩy Trắng Dữ Liệu Dự Án Cũ (`project-ai-context/`)

1. Xóa các ví dụ riêng của hệ thống DEX:
   - `project-ai-context/03-domains/benefit/`
   - `project-ai-context/04-components/aggregation/`
   - `project-ai-context/04-components/jobs-benefit/`
   - `project-ai-context/04-components/shared-libraries/be-library/`
   - `project-ai-context/02-architecture/current-project-validation.md`
2. Reset về mảng rỗng (`[]`) tại:
   - [`project-ai-context/03-domains/domain-catalog.yaml`](./project-ai-context/03-domains/domain-catalog.yaml) (`domains: []`)
   - [`project-ai-context/04-components/component-catalog.yaml`](./project-ai-context/04-components/component-catalog.yaml) (`components: []`)
   - [`project-ai-context/05-repositories/repository-catalog.yaml`](./project-ai-context/05-repositories/repository-catalog.yaml) (`repositories: []`)
3. Xóa các file ghi chép riêng của `dex-aidlc` nếu không cần giữ (vd: [`kiro-structure-review.md`](./kiro-structure-review.md)).

---

## 3. Bước 2: Chuyển Đổi Khi Kiến Trúc Code & Tech Stack Khác

### 3.1. Điều chỉnh `project-ai-context/` theo kiến trúc mới
- **Monolith (1 repo lớn):** Không cần `aggregation`, `be-library`, `flyway-*`; liệt kê 1 repo trong `05-repositories/repository-catalog.yaml` và chia sâu theo từng module/package trong `04-components/` + bounded context trong `03-domains/`.
- **Microservices / Event-Driven / Serverless:** Dùng đúng `06-integrations/rest/` và `06-integrations/kafka/` (hoặc queue/broker tương ứng), gắn `10-system-map/relationships.yaml` tách riêng `runtime` vs `build-time`.
- **Cập nhật Stack & Phiên bản:** Điền tech stack thật vào [`project-ai-context/02-architecture/tech-stack.md`](./project-ai-context/02-architecture/tech-stack.md) và cập nhật [`architecture-overview.md`](./project-ai-context/02-architecture/architecture-overview.md).
- **Bootstrap lại tri thức:** Chạy [`project-ai-context-bootstrap-prompt.md`](./project-ai-context/prompts/project-ai-context-bootstrap-prompt.md) quét codebase mới ở mức L0 → L1.

### 3.2. Thay Convention & Skill kỹ thuật trong `team-ai-engineering/`
1. Thay 3 file `inclusion: fileMatch` trong `.kiro/steering/` theo ngôn ngữ mới:
   - Backend (vd: `nestjs-conventions.md` với `**/*.ts`, `go-conventions.md` với `**/*.go`, `python-fastapi.md` với `**/*.py`).
   - Frontend (vd: `nextjs-conventions.md`, `vue-conventions.md`).
   - Database (vd: `mysql-design.md`, `mongodb-design.md`, hoặc giữ `database-design.md` nếu vẫn là PostgreSQL).
2. Cập nhật hoặc thay thế các skill/agent liên quan (`spring-boot`, `react`, `query-analyzer`, `sql-optimization`, `backend-engineer`, `frontend-engineer`, `dba`).
3. **Đổi công cụ quản lý nếu cần:**
   - Nếu không dùng Jira/Confluence: thay `jira-fetch` / `confluence-publish` và `integrations/` thành công cụ thực tế (GitHub Issues, Linear, Notion, GitLab Wiki...).
4. **Đổi ngôn ngữ giao tiếp (nếu team không dùng tiếng Việt):** Sửa quy tắc *"communicate in Vietnamese"* trong [`global-operating-rules.md`](./team-ai-engineering/.kiro/steering/global-operating-rules.md) và các `.kiro/agents/*.md`.

---

## 4. Bước 3: Chuyển Đổi Sang Claude Code (Nếu Không Dùng Kiro)

`project-ai-context/`, `output/<TASK-ID>/`, và các template Markdown dùng chung được cho **mọi AI tool**. Nếu team chuyển sang **Claude Code**, giữ nguyên 2 thư mục đó và map `.kiro/` sang cấu trúc `.claude/` như sau:

| Thành phần Kiro (`team-ai-engineering/.kiro/`) | Tương đương trong Claude Code | Cách chuyển đổi |
|---|---|---|
| `steering/` (`inclusion: always`) | `CLAUDE.md` ở root workspace | Rút gọn rule cốt lõi (bảo mật, HITL, Code-Edit Preview, Focused Bug Triage, push gate) vào `CLAUDE.md`. |
| `steering/` (`inclusion: auto` / `fileMatch`) | `.claude/rules/*.md` | Copy nội dung; với `fileMatchPattern` đổi frontmatter sang `paths: ["**/*.java"]` theo chuẩn Claude Code. |
| `agents/*.md` | `.claude/agents/*.md` | Giữ nguyên 10 section Markdown; chỉnh YAML frontmatter (`name`, `description`, `tools`, `model`) theo spec subagent của Claude Code. |
| `skills/<name>/SKILL.md` | `.claude/skills/<name>/SKILL.md` | Cùng chuẩn `SKILL.md` (Progressive Disclosure) — copy sang và cập nhật path tham chiếu `.claude/` nếu có. |
| `workflows/*.workflow.yaml` | `.claude/commands/*.md` hoặc Skills | Claude Code không đọc `.workflow.yaml`; chuyển từng workflow thành slash command (vd: `/new-feature`, `/bug-triage`) gọi theo từng pha. |
| `hooks/before-git-push.json` + `require_push_approval.py` | `.claude/settings.json` (`hooks.PreToolUse`) | Khai báo `PreToolUse` matcher `Bash` trong `.claude/settings.json`; kiểm tra lại cấu trúc JSON `stdin` của Claude Code trong `require_push_approval.py` (vd: `tool_input.command`). |
| `settings/mcp.json` | `.mcp.json` ở root workspace | Đổi định dạng/vị trí sang `.mcp.json` của Claude Code (vẫn giữ secrets ngoài repo qua `${ENV_VAR}`). |
| `templates/` & `output/` | Giữ nguyên ở root hoặc `.claude/` | Trỏ đường dẫn trong `CLAUDE.md` / skills tới đúng vị trí đã đặt. |

---

## 5. Checklist Trước Khi Bàn Giao Cho Team Mới

- [ ] Đã xóa sạch domain/component mẫu của dự án cũ và reset catalogs về `[]`.
- [ ] Đã điền `02-architecture/tech-stack.md` và đối chiếu steering/rules khớp ngôn ngữ + kiến trúc mới.
- [ ] Đã cấu hình workspace (`.code-workspace` cho Kiro hoặc `CLAUDE.md` + `.claude/` cho Claude Code).
- [ ] Đã test 1 lệnh `git push` chưa duyệt để xác nhận Push Gate Hook hoạt động đúng với tool đang dùng.
- [ ] Đã chạy pilot 1 task nhỏ từ đầu đến cuối (`Analysis -> Confluence/Offline -> Code-Edit Preview -> Approve -> Implement -> Review -> Push`).
