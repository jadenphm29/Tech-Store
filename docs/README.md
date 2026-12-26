# Hi there, I'm Quan Pham Ngoc Trung (`quanpnt`) 👋

**Software Engineering Student | Backend Developer, DevOps & Applied AI**

I build scalable **Multi-tenant SaaS** backends, **AI-assisted document processing** pipelines, **3D Neural Rendering** workflows, and **Cloud / Kubernetes** infrastructure with automated CI/CD, security hardening, and observability.

- 💼 **Experience:**
  - **Intern @ VinFast** *(Dec 2026 – Present · Hanoi)* — *Autonomous Driving R&D*: Designed and built an end-to-end PoC pipeline for **3D Neural Rendering & Safety-Critical Scenario Generation**, reconstructing real-world driving logs into editable 3D neural scenes (`Computer Vision`, `3D Reconstruction`).
- 🎓 **Education:**
  - **VinUniversity** — *Artificial Intelligence* *(Nov 2026 – Feb 2027)*: Hands-on AI training program collaborating on real-world enterprise projects in an English-speaking environment.
  - **FPT University** — *Computer Software Engineering* *(2022 – Present)*

---

### 🚀 Featured Projects

- **[TekoX — Multi-tenant ERP & E-commerce Platform](https://github.com/quanpnt/TekoX---Multi-tenant-ERP-and-E-commerce-Platform)**
  - **Architecture:** Multi-tenant Modular Monolith / Layered Architecture (`Controller → Service → Repository → Entity/DTO`) combined with AI/OCR Services and a Headless Integration Layer (**REST API + Webhook**).
  - **Core & Security:** Java 27, Spring Boot 4.1.2, Spring Security 6 (`JWT Stateless`, 7-role `RBAC`, `HMAC-SHA256` + `X-Timestamp` verification).
  - **Concurrency & Reliability:** DB Pessimistic Locking (`SELECT ... FOR UPDATE`), Redis `Idempotency-Key` & 15-min TTL reservation, rate limiting, and scheduled jobs with exponential backoff webhook retries.
  - **AI & Document Pipeline:** LLM Agent with ERP tool-calling & `HANDOFF_CSKH`, Document Router (`PyMuPDF` for text PDFs, `OCR` for scanned invoices), and RAG + Image Similarity search.
  - **Testing & Observability:** JUnit 5, Mockito, MockMvc, Testcontainers, Spring Boot Actuator, immutable audit logs & `webhook_delivery_logs`.

- **Dockly — AI-Assisted Delivery Note Processing** *(Private Project • VinAI Learning Project)*
  - Application converting supplier delivery notes into structured line-item data via automated extraction, code-based validation, and human review.
  - **Cloud & DevSecOps:** Configured separate **AWS** (`EC2`, `S3`, `SQS`, `Lambda`) dev/prod environments with **GitHub Actions** & **Vercel** CI/CD; implemented upload quarantine & malware scanning (`AWS Lambda` + `ClamAV`) and fixed cross-tenant document validation vulnerabilities.
  - **AI & Fullstack:** Built role-based **Next.js** admin dashboards (VN/EN i18n, pagination), rule-based **Claude API** extraction prompts, image preprocessing, and metadata-only AI tracing + cost monitoring with **Langfuse**.
  - **Impact:** Achieved **95.8% exact row accuracy** across 3,955 labeled rows (200 synthetic delivery notes) and **36 docs/min** throughput in dev load testing.

---

### 🛠️ Tech Stack

**Backend & Core**
![Java](https://img.shields.io/badge/Java_27-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security_6-6DB33F?style=flat-square&logo=spring-security&logoColor=white)
![Hibernate](https://img.shields.io/badge/JPA_/_Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![Maven](https://img.shields.io/badge/Maven_3.9+-C71A36?style=flat-square&logo=apache-maven&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Cloud, DevOps & SecOps**
![AWS](https://img.shields.io/badge/AWS_(EC2/S3/SQS/Lambda)-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes_(RKE2)-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Vault](https://img.shields.io/badge/HashiCorp_Vault-000000?style=flat-square&logo=vault&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Edge, Storage & Streaming**
![Cloudflare](https://img.shields.io/badge/Cloudflare_R2_/_Zero_Trust-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx_/_Traefik-009639?style=flat-square&logo=nginx&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**Database, Cache & Migration**
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**AI, Computer Vision, Testing & Observability**
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-000000?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision_&_3D_Reconstruction-5C3EE8?style=flat-square)
![JUnit5](https://img.shields.io/badge/JUnit_5_&_Mockito-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana_&_Loki-F46800?style=flat-square&logo=grafana&logoColor=white)
![Jaeger](https://img.shields.io/badge/Jaeger-60D0E4?style=flat-square&logo=jaeger&logoColor=black)

**Frontend**
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

---

### 📊 GitHub Stats

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=quanpnt&show_icons=true&theme=tokyonight" alt="quanpnt's GitHub stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=quanpnt&layout=compact&theme=tokyonight" alt="Top Languages" height="165" />
</p>

---

### 📫 Connect with me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/quan-pnt)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/quanpnt)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/your-x-handle)
[![Outlook](https://img.shields.io/badge/Outlook-0078D4?style=flat-square&logo=microsoft-outlook&logoColor=white)](mailto:quan.pnt@outlook.com)
[![Gmail](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:your-email@gmail.com)
