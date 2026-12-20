# Hướng Dẫn Tích Hợp `dex-aidlc` Vào Dự Án Công Ty (20-Repo DDD)

Tài liệu hướng dẫn từng bước đưa `team-ai-engineering` và `project-ai-context` vào dự án nội bộ gồm `aggregation`, `be-library`, các domain repo (`wage`, `tax`, `attendance`, `benefit`...) và cụm `jobs-*`, `flyway-*`.

---

## Bước 1: Đưa `dex-aidlc` Lên Git Nội Bộ Công Ty

1. Kiểm tra không có URL/IP nội bộ, token hoặc thông tin nhạy cảm nào bị commit.
2. Push `dex-aidlc` lên Git nội bộ công ty (hoặc tách thành 2 repo `team-ai-engineering` và `project-ai-context` nếu muốn phân quyền PR riêng — khi đó cập nhật lại `path` trong [`dex-aidlc.code-workspace`](./dex-aidlc.code-workspace)).

- [ ] Repo đã nằm trên Git nội bộ và sạch secret/PII.

---

## Bước 2: Gom Workspace Trên Máy (Chuẩn Bị Bootstrap)

Tổ chức 1 thư mục làm việc chung trên máy chứa `dex-aidlc` và các repo product:

```text
company-workspace/
├── dex-aidlc/                 (team-ai-engineering/ + project-ai-context/)
├── aggregation/
├── be-library/
├── benefit/
├── jobs-benefit/
├── flyway-benefit/
└── ... (các repo còn lại)
```

> [!TIP]
> Không nên mount cả 20 repo vào Kiro cùng một lúc vì nặng IDE và dễ tràn context. Hãy tạo tạm workspace mount `team-ai-engineering` + `project-ai-context` + **từng cụm 4–5 repo** để quét cuốn chiếu.

- [ ] Mở Kiro IDE qua [`dex-aidlc.code-workspace`](./dex-aidlc.code-workspace) (hoặc workspace tạm theo cụm repo).
- [ ] Xác nhận Kiro nhận `.kiro/` từ `team-ai-engineering/`.

---

## Bước 3: Điền Thông Tin Thật Của Công Ty (`tech-stack` + Steering + `project-ai-context`)

### 3.1. Xác minh Tech Stack, Lệnh Build & Templates
1. Mở `pom.xml` / `build.gradle` / `package.json` / `Dockerfile` của các repo thật để điền version chính xác vào [`02-architecture/tech-stack.md`](./project-ai-context/02-architecture/tech-stack.md).
2. Đối chiếu [`spring-boot-conventions.md`](./team-ai-engineering/.kiro/steering/spring-boot-conventions.md), [`react-typescript-conventions.md`](./team-ai-engineering/.kiro/steering/react-typescript-conventions.md), [`database-design.md`](./team-ai-engineering/.kiro/steering/database-design.md) với thực tế công ty (`mvn` vs `./gradlew`, `npm`/`pnpm`, Flyway naming `V{ver}__{desc}.sql`, cột `tenant_id`).
3. *(Tùy chọn)* Bổ sung mẫu tài liệu chuẩn công ty vào [`.kiro/templates/analysis/`](./team-ai-engineering/.kiro/templates/analysis/README.md) và [`.kiro/templates/confluence/`](./team-ai-engineering/.kiro/templates/confluence/README.md).
4. *(Chỉ làm nếu các team dùng tool/quy ước khác hẳn nhau)* Điền [`profiles/team-hr/README.md`](./team-ai-engineering/profiles/team-hr/README.md) và [`profiles/team-payment/README.md`](./team-ai-engineering/profiles/team-payment/README.md); nếu cả 20 repo dùng chung một chuẩn thì có thể bỏ qua `profiles/`.

### 3.2. Bootstrap `project-ai-context/` Theo 3 Đợt (L0 → L1)
Dùng prompt tại [`project-ai-context-bootstrap-prompt.md`](./project-ai-context/prompts/project-ai-context-bootstrap-prompt.md):

1. **Đợt 1 — Nền tảng (Tech Lead / Người dựng khung):**
   - Liệt kê đủ 20 repo thật vào [`05-repositories/repository-catalog.yaml`](./project-ai-context/05-repositories/repository-catalog.yaml) (`gateway`, `orchestration`, `domain-service`, `batch-job`, `db-migration`, `shared-library`, `api-contract`, `frontend`).
   - Quét `be-library` điền [`module-catalog.yaml`](./project-ai-context/04-components/shared-libraries/be-library/module-catalog.yaml) và [`dependency-matrix.md`](./project-ai-context/05-repositories/dependency-matrix.md).
   - Quét `aggregation` điền [`04-components/aggregation/`](./project-ai-context/04-components/aggregation/CONTEXT.md).
2. **Đợt 2 — Theo từng Domain Owner:**
   - Dev giữ domain nào (`wage`, `tax`, `attendance`, `benefit`...) mở cụm repo của mình (`<domain>` + `jobs-*` + `flyway-*`) và điền `03-domains/<domain>/`, `04-components/`, `06-integrations/`, `07-data/` (schema ownership) và [`10-system-map/relationships.yaml`](./project-ai-context/10-system-map/relationships.yaml).
3. **Đợt 3 — Review chất lượng:**
   - Kiểm tra bằng [`context-quality-checklist.md`](./project-ai-context/00-governance/context-quality-checklist.md); điểm chưa xác minh phải giữ `inferred`/`unknown` hoặc ghi vào `12-open-questions/`.

- [ ] `02-architecture/tech-stack.md` & steering rules khớp thực tế công ty.
- [ ] `05-repositories/repository-catalog.yaml`, `be-library`, `aggregation` và các domain chính đã có dữ liệu xác minh.

---

## Bước 4: Cấu Hình Công Cụ Nội Bộ (MCP & Push Gate)

1. **MCP (Jira / Confluence / Bitbucket):**
   - Khai báo server trong [`.kiro/settings/mcp.json`](./team-ai-engineering/.kiro/settings/mcp.json) hoặc user settings của Kiro (chỉ dùng biến môi trường / secret manager, **không** commit token).
   - Khi có tên server thật (vd: `@jira`, `@confluence`), thêm vào `tools` của [`task-coordinator.md`](./team-ai-engineering/.kiro/agents/task-coordinator.md) (và [`solution-architect.md`](./team-ai-engineering/.kiro/agents/solution-architect.md) nếu cần).
   - *(Nếu chưa có MCP ngay, vẫn chạy bình thường bằng copy/paste Jira + lưu offline tại `output/<TASK-ID>/`.)*
2. **Kiểm thử Hook Push Gate trên Multi-Root Workspace:**
   - Thử chạy một lệnh `git push` chưa có `.kiro/local/push-approval.json` khi đang làm ở repo product (vd: `attendance/`) để kiểm tra [`before-git-push.json`](./team-ai-engineering/.kiro/hooks/before-git-push.json) có chặn đúng CWD không.
   - Nếu Kiro chạy hook theo CWD của repo product, cài thêm hook push guard ở cấp user (`~/.kiro/hooks/`) và luôn bật **branch protection** trên Git server.

- [ ] MCP kết nối an toàn (hoặc xác nhận dùng fallback offline).
- [ ] Push gate hook chặn đúng lệnh `git push` chưa duyệt trên repo product.

---

## Bước 5: Chạy Pilot 1 Task Thực Tế

Chọn **1 task nhỏ có thật** (bugfix hoặc feature nhỏ trên 1 domain) và chạy trọn luồng qua `orchestrator`:

1. Gửi input (text mô tả, hình ảnh hoặc Jira key).
2. AI hỏi chọn template phân tích (`.kiro/templates/analysis/` hoặc không) + thư mục lưu các bước làm.
3. Review bản phân tích $\rightarrow$ AI hỏi publish Confluence (`.kiro/templates/confluence/` hoặc không) hay lưu offline.
4. Review giải pháp + **Code-Edit Preview** (file & đoạn code sẽ sửa) trước khi sửa code thật.
5. Chạy targeted test + review diff $\rightarrow$ duyệt commit và push riêng biệt.

- [ ] Hoàn thành task pilot và tinh chỉnh lại steering/template cho sát thực tế công ty.

---

## Bước 6: Bàn Giao Cho Các Dev Trong Team

Mỗi dev khi bắt đầu chỉ cần:
1. Pull `dex-aidlc` + các repo thuộc domain mình phụ trách.
2. Tạo file `<domain>-dev.code-workspace` cục bộ chỉ mount `team-ai-engineering` + `project-ai-context` + cụm repo của domain mình:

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

3. Mở workspace bằng Kiro IDE và cập nhật lại `project-ai-context/` mỗi khi thay đổi nghiệp vụ, API contract hoặc DB schema.
