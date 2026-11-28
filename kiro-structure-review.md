# 📋 Review Cấu Trúc Kiro Docs — `dex-aidlc`

> **Ngày review:** 2026-11-28
> **So sánh chuẩn:** Kiro Official Docs (`kiro.dev/docs`)

---

## Tổng Quan Cấu Trúc Hiện Tại

```
dex-aidlc/
├── kiro-workspace.json          ⚠️ Non-standard (Kiro không nhận file này)
├── README.md                    ⚠️ Gần như trống
├── team-ai-engineering/
│   ├── .kiro/
│   │   ├── agents/              ✅ 9 agents
│   │   ├── steering/            ✅ 9 steering files
│   │   ├── skills/              ✅ 15 skills (1 stub)
│   │   ├── workflows/           ⚠️ 4 workflows (1 thư mục rỗng)
│   │   ├── hooks/               ✅ 2 hooks + guard script
│   │   ├── specs/               ✅ README placeholder
│   │   ├── settings/            ✅ mcp.json (rỗng)
│   │   └── templates/           ✅ 13 templates
│   ├── docs/                    ✅ project-design-overview
│   ├── integrations/            ✅ 4 integration docs
│   ├── notes/                   ✅ Gitignored task notes
│   └── profiles/                ⚠️ Chưa wire vào Kiro
└── project-ai-context/
    ├── _shared/                 ✅ 3 files (đều TBD)
    ├── _templates/              ✅ 13 templates chuẩn
    ├── domains/                 ✅ benefit + 4 sub-benefits
    ├── services/                ✅ aggregation
    ├── jobs/                    ✅ jobs-benefit
    ├── infrastructure/          ✅ Scaffold
    ├── governance/              ✅ 3 governance docs
    ├── system-map/              ✅ Schema + empty graph
    ├── repositories/            ✅ Empty catalog
    └── prompts/                 ✅ Bootstrap prompt
```

---

## 🏆 Đánh Giá Tổng Thể

| Tiêu chí | Điểm | Nhận xét |
|---|:---:|---|
| **Cấu trúc thư mục `.kiro/`** | ✅ 8/10 | Đúng chuẩn Kiro (agents, steering, skills, hooks, specs, settings, workflows) |
| **Agent definitions** | ⚠️ 7/10 | Frontmatter đúng chuẩn, nội dung chất lượng cao, nhưng có lỗi path + tool gaps |
| **Steering rules** | ⚠️ 7/10 | Inclusion mode đúng chuẩn, nội dung rất tốt, nhưng broken refs + token bloat |
| **Skills** | ⚠️ 7/10 | 14/15 skills đầy đủ 11 sections, 1 stub (`sonarqube-run`) |
| **Workflows** | 🔴 4/10 | Lỗi nghiêm trọng: agent IDs không tồn tại, step ordering sai, 1 folder rỗng |
| **Hooks** | ⚠️ 6/10 | Logic `require_push_approval.py` tốt, nhưng schema bug + CWD fragility |
| **Project AI Context** | ✅ 9/10 | Governance, templates, bootstrap prompt xuất sắc |
| **Workspace setup** | 🔴 3/10 | `kiro-workspace.json` không được Kiro nhận, root README trống |

---

## 🔴 LỖI NGHIÊM TRỌNG (Critical — Cần Fix Ngay)

### 1. Workflow `new-feature.workflow.yaml` — Step Ordering SAI

> [!CAUTION]
> Code được push (Step 5) **TRƯỚC KHI** review (Step 6)! Vi phạm trực tiếp `development-lifecycle-process.md` và approval policy.

```yaml
# Hiện tại (SAI):
Step 5: push_code    → git push
Step 6: final_review → code review  ← review SAU push???

# Phải sửa:
Step 5: final_review → code review
Step 6: push_code    → git push (sau khi review pass)
```

### 2. Workflow Agent IDs Không Tồn Tại

Các workflow sử dụng agent IDs **không phải built-in Kiro** và cũng **không có trong** `.kiro/agents/`:

| Agent ID dùng trong workflow | Tồn tại? | Ghi chú |
|---|---|---|
| `wf-planner` | ✅ | Kiro built-in |
| `wf-design-reviewer` | ✅ | Kiro built-in |
| `wf-review-aggregator` | ✅ | Kiro built-in |
| `wf-bug-detector` | ❌ | **Không tồn tại** |
| `wf-approver` | ❌ | **Không tồn tại** |
| `wf-implementer` | ❌ | **Không tồn tại** |
| `wf-pusher` | ❌ | **Không tồn tại** |
| `wf-reviewer` | ❌ | **Không tồn tại** |

> [!IMPORTANT]
> 9 custom agents trong `.kiro/agents/` (orchestrator, backend-engineer, etc.) **hoàn toàn không được connect** vào bất kỳ workflow nào!

### 3. `refactor/` Workflow — Thư Mục Rỗng

[`refactor/`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/workflows/refactor) trống hoàn toàn, nhưng được reference bởi `orchestrator.md` và `development-lifecycle-process.md`.

### 4. Workspace Config Không Chuẩn Kiro

[`kiro-workspace.json`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/kiro-workspace.json) **không phải format Kiro nhận**. Kiro dùng:
- `.code-workspace` (VS Code multi-root) hoặc
- Mở folder trực tiếp (`.kiro/` phải ở root)

Hiện tại mở `dex-aidlc/` → Kiro **sẽ không detect** `team-ai-engineering/.kiro/`.

---

## ⚠️ LỖI QUAN TRỌNG (Major — Nên Fix Sớm)

### 5. Hook Schema Bug — `timeout` Sai Vị Trí

Trong [`before-git-push.json`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/hooks/before-git-push.json), [`hook-template.json`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/templates/hook-template.json), và [`author-hook-prompt-template.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/templates/prompts/author-hook-prompt-template.md):

```jsonc
// ❌ Hiện tại (SAI) — timeout TRONG action:
{ "action": { "type": "command", "command": "...", "timeout": 10 } }

// ✅ Chuẩn Kiro — timeout ở NGOÀI action:
{ "action": { "type": "command", "command": "..." }, "timeout": 10 }
```

### 6. Confluent vs Confluence — Nhầm Tên Toàn Hệ Thống

| File | Dùng tên | Thực tế target |
|---|---|---|
| `skills/confluent-publish/SKILL.md` | Confluent | **Confluence** (Space Key, Page ID, Storage Format) |
| `integrations/confluent.md` | Confluent | **Kafka/Confluent** (topic, payload) |
| `approval-and-push-policy.md` | Lẫn cả hai | Ambiguous |
| `approval-protocol.md` | Confluent | Ambiguous |

> [!WARNING]
> Confluent = Apache Kafka platform. Confluence = Atlassian wiki/docs. Hai hệ thống hoàn toàn khác nhau!

**Đề xuất:** Rename `confluent-publish` → `confluence-publish` nếu target là Atlassian Confluence.

### 7. Broken Path References (20+ chỗ)

Hầu hết agents, steering, skills đều trỏ đến `templates/...` nhưng thực tế đã move vào `.kiro/templates/...`:

| File | Reference sai | Path đúng |
|---|---|---|
| `solution-architect.md` | `templates/analysis-template.md` | `.kiro/templates/custom/analysis-template.md` |
| `solution-architect.md` | `_shared/security-headers.md` | `_shared/security-standards.md` (**hoặc tạo file mới**) |
| `task-coordinator.md` | `templates/task-note-template.md` | `.kiro/templates/notes/task-note-template.md` |
| `development-lifecycle-process.md` | `../workflows/new-feature/01-analyze.md` | **File không tồn tại** |
| `approval-and-push-policy.md` | `../workflows/new-feature/05-push-code.md` | **File không tồn tại** |
| `hooks/README.md` | `../../templates/hook-template.json` | `../templates/hook-template.json` |
| `note-generator/SKILL.md` | `templates/task-note-template.md` | `.kiro/templates/notes/task-note-template.md` |
| `security-policy.md` (4 chỗ) | `_shared/security-headers.md` | `_shared/security-standards.md` |

Thêm vào đó, thư mục [`team-ai-engineering/templates/`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/templates) là **rỗng** (đã move xong nhưng chưa xóa).

### 8. Agent Tool/Resource Gaps

| Agent | Vấn đề |
|---|---|
| `task-coordinator.md` | `tools: ["@mcp"]` — Kiro yêu cầu `"@<server_name>"` hoặc `"*"` |
| `code-reviewer.md` | Chỉ có `tools: [read]`, không có `shell` → không thể chạy `git diff` |
| `solution-architect.md` | Thiếu `jira-fetch` và `note-generator` trong resources |
| `devops-engineer.md` | Thiếu `sonarqube-run` và `performance-check` skills |
| `frontend-engineer.md` | Thiếu `security-policy.md` trong resources |
| `orchestrator.md` | Có step "init `notes/<TASK-ID>/`" nhưng thiếu `write` tool |

### 9. Policy Conflict: ESLint `--fix`

| File | Hành vi |
|---|---|
| [`eslint-check/SKILL.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/skills/eslint-check/SKILL.md) | ❌ **CẤM** `--fix` nếu chưa có user approval |
| [`react/SKILL.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/skills/react/SKILL.md) | ✅ Chạy `npx eslint ... --fix` trực tiếp |
| [`frontend-engineer.md`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/.kiro/agents/frontend-engineer.md) | ✅ Chạy `npx eslint ... --fix` trực tiếp |

### 10. Steering Token Bloat

6 file `always` ≈ 44 KB (~7,000+ words) load **mỗi turn**:

| File | Mode | Ghi chú |
|---|---|---|
| `global-operating-rules.md` | `always` | ✅ Hợp lý |
| `security-policy.md` | `always` | ✅ Hợp lý |
| `code-quality-standards.md` | `always` | ⚠️ Cân nhắc `auto` |
| `development-lifecycle-process.md` | `always` | ⚠️ Cân nhắc `auto` |
| `context-loading-protocol.md` | `always` | ⚠️ Cân nhắc `auto` |
| `approval-and-push-policy.md` | `always` | ⚠️ Cân nhắc `auto` |

> [!TIP]
> Giữ 2–3 file core (`global-operating-rules`, `security-policy`) ở `always`, chuyển phần còn lại sang `auto` (Kiro tự include khi relevant dựa vào `name` + `description`).

---

## 📝 LỖI NHỎ / CẢI THIỆN (Minor)

### 11. `sonarqube-run/SKILL.md` — Stub 12 Dòng
Chỉ có 4 bullet points, không theo chuẩn 11-section `skill-template.md` như 14 skills khác.

### 12. `project-ai-context` Files Chưa Theo Template
`domains/benefit/*`, `services/aggregation/*`, `jobs/jobs-benefit/*` viết bằng prose, thiếu YAML frontmatter (`id`, `status`, `owner`, `last_verified`, `sources`) và Rule IDs (`BR-BENEFIT-001`) mà `_templates/` yêu cầu.

### 13. Mâu Thuẫn Verified vs TBD
`team-ai-engineering/.kiro/steering/` coi Java 17, Spring Boot 3.x, React 18, PostgreSQL 14+ là **confirmed facts**, trong khi `project-ai-context/` mark tất cả là `TBD`/`unknown`.

### 14. `specs/` vs `notes/` Chưa Giải Thích Quan Hệ
Hai hệ thống artifact song song:
- `.kiro/specs/<feature>/` → Kiro native (requirements.md, design.md, tasks.md)
- `notes/<TASK-ID>/` → AIDLC custom (01-analysis.md..04-push-log.md)

Chưa có doc nào giải thích khi nào dùng cái nào.

### 15. `profiles/` Chưa Wire Vào Kiro
[`profiles/team-hr/`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/profiles/team-hr) và [`profiles/team-payment/`](file:///Users/tranminhhieu/Downloads/dex-hq-p/dex-aidlc/team-ai-engineering/profiles/team-payment) không có cơ chế loading nào (không có steering ref, không có `AGENTS.md`).

### 16. Root `README.md` Trống
Chỉ có `# dex-aidlc` — không hướng dẫn setup multi-root workspace.

### 17. `IMPLEMENTATION-NOTES.md` — Numbered List Bắt Đầu Từ `2.`

### 18. `after-file-edit.json` Hook — Thiếu `.ts` Matcher
Matcher `\.(tsx|jsx)$` bỏ sót `.ts` files, trong khi `eslint-check/SKILL.md` cover `.ts/.tsx/.js/.jsx`.

---

## 🎯 Kế Hoạch Fix Theo Độ Ưu Tiên

### P0 — ~~Fix Ngay (Blocking)~~ ✅ ĐÃ FIX

1. ✅ **Fixed workflow step ordering** — Review (Step 5) giờ chạy TRƯỚC Push (Step 6)
2. ✅ **Fixed invalid workflow agent IDs** — Thay thế tất cả bằng Kiro built-in (`wf-planner`, `wf-design`, `wf-coder`, `wf-design-reviewer`, `wf-pr-submitter`)
3. ✅ **Tạo `refactor.workflow.yaml`** — 6 steps đầy đủ AIDLC
4. ✅ **Tạo `dex-aidlc.code-workspace`** + cập nhật root `README.md` với hướng dẫn setup

### P1 — Fix Sớm (Major Impact)
5. Fix `timeout` schema trong hooks + templates (3 files)
6. Resolve Confluent vs Confluence naming (5+ files)
7. Fix tất cả broken path references (20+ chỗ)
8. Fix agent tool/resource gaps (6 agents)
9. Thống nhất ESLint `--fix` policy

### P2 — Cải Thiện (Nice to Have)
10. Chuyển steering sang `auto` mode để giảm token
11. Expand `sonarqube-run/SKILL.md`
12. Align `project-ai-context` files với template format
13. Document `specs/` vs `notes/` relationship
14. Wire `profiles/` vào Kiro
15. Viết root `README.md` đầy đủ

---

## ✅ Điểm Tốt Cần Giữ

- 🏗️ **Cấu trúc tổng thể** rất rõ ràng, tách biệt rõ team config vs project knowledge
- 📝 **Template system** (`skill-template.md`, `agent-template.md`, `steering-template.md`) xuất sắc — đảm bảo tính nhất quán
- 🔒 **Security-first mindset** xuyên suốt (approval gates, push guard, PII redaction, tenant isolation)
- 📖 **`project-ai-context/` governance** (source-of-truth hierarchy, anti-hallucination, knowledge status) rất chặt chẽ
- 🤖 **Bootstrap prompt** (`project-ai-context-bootstrap-prompt.md`) thiết kế bài bản
- 🛡️ **`require_push_approval.py`** guard script logic rất tốt (anti-injection, time-bound, atomic unlink)
- 🎯 **Agent separation of concerns** rõ ràng (read-only reviewer, no-write architect, shell-restricted orchestrator)
