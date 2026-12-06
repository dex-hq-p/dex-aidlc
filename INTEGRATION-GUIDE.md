# Hướng Dẫn Tích Hợp `dex-aidlc` Vào Dự Án (20-Repo DDD)

Tài liệu hướng dẫn từng bước tích hợp `team-ai-engineering` và `project-ai-context` vào dự án thực tế gồm `aggregation`, `be-library`, các domain repo (`wage`, `tax`, `attendance`, `benefit`...) và cụm `jobs-*`, `flyway-*`.

---

## Bước 1: Chuẩn Bị Workspace Cho Từng Dev

1. Commit phiên bản chuẩn của `dex-aidlc` lên Git.
2. Mỗi dev tạo file `*.code-workspace` cục bộ (tham khảo [`dex-aidlc.code-workspace`](./dex-aidlc.code-workspace)) để mount **2 repo AI dùng chung + cụm repo domain mình phụ trách**:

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

- [ ] Mở workspace bằng Kiro IDE / VS Code.
- [ ] Xác nhận Kiro nhận `.kiro/` từ `team-ai-engineering/`.

---

## Bước 2: Nạp Tri Thức Thật Vào `project-ai-context/` (L0 → L1)

Sử dụng [`project-ai-context-bootstrap-prompt.md`](./project-ai-context/prompts/project-ai-context-bootstrap-prompt.md) (quét cuốn chiếu theo từng nhóm repo):

1. **L0 — Inventory 20 repos:**
   - Điền đủ 20 repo thật vào [`05-repositories/repository-catalog.yaml`](./project-ai-context/05-repositories/repository-catalog.yaml) (`repository_type`: `gateway`, `orchestration`, `domain-service`, `batch-job`, `db-migration`, `shared-library`, `api-contract`, `frontend`).
2. **L0 — `be-library` & `aggregation`:**
   - Điền danh sách module build-time vào [`module-catalog.yaml`](./project-ai-context/04-components/shared-libraries/be-library/module-catalog.yaml) và [`dependency-matrix.md`](./project-ai-context/05-repositories/dependency-matrix.md).
   - Verify luồng BFF orchestration tại [`04-components/aggregation/`](./project-ai-context/04-components/aggregation/CONTEXT.md).
3. **L1 — Giao cho từng Domain Owner điền & verify:**
   - Mỗi dev phụ trách domain nào (`wage`, `tax`, `attendance`, `benefit`...) cập nhật `03-domains/<domain>/`, `04-components/`, `06-integrations/`, `07-data/` (gắn schema ownership với `flyway-*`) và [`10-system-map/relationships.yaml`](./project-ai-context/10-system-map/relationships.yaml).
4. **Kiểm tra chất lượng:** Đối chiếu [`context-quality-checklist.md`](./project-ai-context/00-governance/context-quality-checklist.md).

- [ ] Đủ danh sách repo thật ở `05-repositories/repository-catalog.yaml`.
- [ ] `be-library` & `aggregation` đã được verify.
- [ ] Mỗi domain chính có tối thiểu `CONTEXT.md` + `domain-rules.md` với evidence rõ ràng.

---

## Bước 3: Đối Chiếu `team-ai-engineering/` Với Codebase Thật

1. **Verify Tech Stack & Build Commands:** Điền phiên bản thật từ `pom.xml` / `build.gradle` / `package.json` vào [`02-architecture/tech-stack.md`](./project-ai-context/02-architecture/tech-stack.md), sau đó đối chiếu [`spring-boot-conventions.md`](./team-ai-engineering/.kiro/steering/spring-boot-conventions.md), [`react-typescript-conventions.md`](./team-ai-engineering/.kiro/steering/react-typescript-conventions.md), [`database-design.md`](./team-ai-engineering/.kiro/steering/database-design.md):
   - Version Java / Spring Boot / React / Ant Design / PostgreSQL thực tế.
   - Lệnh test/lint (`mvn test` hay `./gradlew test`, `npm test` hay `pnpm test`, quy ước đặt tên Flyway `V{ver}__{desc}.sql`).
2. **Điền Team Profiles:** Cập nhật owner, repo sở hữu và quy ước riêng vào [`profiles/team-hr/README.md`](./team-ai-engineering/profiles/team-hr/README.md) và [`profiles/team-payment/README.md`](./team-ai-engineering/profiles/team-payment/README.md) (hoặc tạo profile mới từ `profiles/_profile-template/`).
3. **Bổ sung Template công ty (nếu có):** Đặt thêm mẫu vào [`.kiro/templates/analysis/`](./team-ai-engineering/.kiro/templates/analysis/README.md) và [`.kiro/templates/confluence/`](./team-ai-engineering/.kiro/templates/confluence/README.md).

- [ ] Steering rules khớp stack & lệnh test thật của công ty.
- [ ] Team profiles có owner và danh sách domain/repo rõ ràng.

---

## Bước 4: Cấu Hình MCP & Kiểm Thử Push Gate

1. **MCP Integrations (Jira / Confluence / Bitbucket):**
   - Khai báo server trong [`.kiro/settings/mcp.json`](./team-ai-engineering/.kiro/settings/mcp.json) hoặc user config của Kiro (chỉ dùng biến môi trường / secret manager, **không** lưu token vào repo).
   - Khi đã đặt tên server thật (vd: `@jira`, `@confluence`), thêm `@<server_name>` vào `tools` của [`task-coordinator.md`](./team-ai-engineering/.kiro/agents/task-coordinator.md) (và [`solution-architect.md`](./team-ai-engineering/.kiro/agents/solution-architect.md) nếu cần).
2. **Kiểm thử Push Hook trên Multi-Root Workspace:**
   - Thử chạy một lệnh `git push` khi chưa có `.kiro/local/push-approval.json` từ repo product (vd: `attendance/`) để kiểm tra Kiro có kích hoạt [`before-git-push.json`](./team-ai-engineering/.kiro/hooks/before-git-push.json) đúng CWD không.
   - Nếu Kiro chạy hook theo CWD của từng repo product, cài thêm hook push guard ở cấp user (`~/.kiro/hooks/`) và luôn bật branch protection trên Git server.

- [ ] MCP kết nối thành công và không lộ secret.
- [ ] Push gate hook chặn đúng lệnh `git push` chưa duyệt trên repo product.

---

## Bước 5: Chạy Pilot 1 Task Thực Tế

Chọn **1 task nhỏ** (bugfix hoặc feature đơn giản trên 1 domain) và chạy trọn luồng qua `orchestrator`:

1. Gửi input (text mô tả, hình ảnh hoặc Jira key).
2. Xác nhận chọn template phân tích (hoặc không) + thư mục lưu các bước làm.
3. Review bản phân tích $\rightarrow$ xác nhận có publish Confluence (kèm template) hay lưu offline.
4. Review giải pháp + **Code-Edit Preview** (file & đoạn code sẽ sửa) trước khi sửa code thật.
5. Chạy targeted test + review diff $\rightarrow$ duyệt commit và push riêng biệt.

- [ ] Hoàn thành 1 task pilot và tinh chỉnh lại những điểm chưa khớp thực tế trước khi nhân rộng toàn team.
