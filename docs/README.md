# Bộ tài liệu dự án TekoX (Docs)

Cấu trúc thư mục tài liệu được thiết kế theo form chuẩn (không bao gồm tài liệu AI Log).

## Tài liệu tổng quan & Tham chiếu kỹ thuật (`docs/`)
- [Project Overview](PROJECT_OVERVIEW.md) — Tổng quan nền tảng TekoX (Multi-tenant ERP & E-commerce)
- [Requirements](REQUIREMENTS.md) — Yêu cầu chức năng theo 7 vai trò & quy tắc nghiệp vụ
- [Tech Stack](TECH_STACK.md) — Công nghệ Backend, Frontend, Database, Cache, AI/OCR & Hạ tầng
- [Database Design](DATABASE_DESIGN.md) — Thiết kế CSDL Multi-tenant & sơ đồ ERD
- [API Address Standards](API_ADDRESS_STANDARDS.md) — Quy chuẩn URL/URI, route theo vai trò, `HMAC-SHA256` & `Idempotency-Key`
- [Infra Diagram Standards](INFRA_DIAGRAM_STANDARDS.md) — Quy chuẩn vẽ sơ đồ hạ tầng & sơ đồ tham chiếu TekoX
- [Learning Roadmap (Obsidian)](LEARNING_ROADMAP_OBSIDIAN.md) — Lộ trình triển khai Backend, PostgreSQL, Docker & Kubernetes

## Cấu trúc thư mục chi tiết

### 01. Product (`01-product/`)
- [Brief](01-product/brief.md)
- [PRD](01-product/prd.md)
- [Wireframe / UI Flow](01-product/wireframe-ui-flow.md)

### 02. Architecture (`02-architecture/`)
- [Software Architecture Document (SAD)](02-architecture/sad.md)

### 03. Deployment & MVP Deliverables (`03-deployment-and-demo/`)
- [Deployed Production URL & Test Accounts](03-deployment-and-demo/deployment-and-accounts.md)
- [MVP Demo & Deliverables](03-deployment-and-demo/mvp-deliverables.md)

### 04. Quality & Evaluation (`04-quality-and-eval/`)
- [Evaluation Metrics](04-quality-and-eval/evaluation-metrics.md)
- [Eval Evidence](04-quality-and-eval/eval-evidence.md)
- [Guardrails & Safety](04-quality-and-eval/guardrails-and-safety.md)
- [Reliability](04-quality-and-eval/reliability.md)
- [Cost & Performance](04-quality-and-eval/cost-and-performance.md)

### 05. Testing & Pilot (`05-testing-and-pilot/`)
- [Kịch bản kiểm thử End-to-End (UAT)](05-testing-and-pilot/uat-e2e-scenarios.md)
- [Báo cáo kết quả thử nghiệm (Pilot Report)](05-testing-and-pilot/pilot-report.md)
