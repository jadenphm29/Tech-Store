# Kiến Trúc Hạ Tầng & Lộ Trình Tiến Hóa Hệ Thống (MVP → Giai Đoạn 4)

- **Dự án:** TekoX — Hệ thống ERP, OCR Phiếu Kho & Đối soát Kế Toán
- **Định hướng Hạ tầng chốt:** **Cloudflare (CDN, WAF, Zero Trust, Tunnel) + Cloudflare R2 (Object Storage) + Linux VMs (Self-hosted Kubernetes dựng bằng Terraform & Ansible)**
- **Môi trường bao phủ:** `Local Dev` / `MVP Single VM` / `Sandbox (Staging)` / `Production HA`
- **Phiên bản:** `v1.1` | **Cập nhật lần cuối:** `2026-12-26`
- **Tuân thủ quy chuẩn:** [INFRA_DIAGRAM_STANDARDS.md](../INFRA_DIAGRAM_STANDARDS.md)

---

## Chú Giải Ký Hiệu (Legend)

| Ký hiệu / Màu sắc | Ý nghĩa kỹ thuật | Ví dụ trong sơ đồ |
| :--- | :--- | :--- |
| **Nét liền (`───►`)** | Luồng kết nối **đồng bộ** (Synchronous Request/Response) kèm Protocol & Port | `HTTPS :443`, `TCP :5432` (PostgreSQL), `TCP :6379` (Redis) |
| **Nét đứt (`- - -►`)** | Luồng **bất đồng bộ** (Async Queue, Presigned PUT, Backup, Telemetry, Secret Inject) | `Kafka :9092`, `S3 PUT :443` (R2), `OTLP :4317`, `Vault :8200` |
| **Xám (`External`)** | Người dùng nghiệp vụ (`Thủ kho`, `Kế toán`), Client & 3rd-party AI Provider | Web Client, VLM/LLM Provider |
| **Cam / Đỏ (`Security & Edge`)** | Ranh giới bảo mật, tường lửa biên, Zero Trust & Quản lý khóa mật | Cloudflare WAF/Tunnel, HashiCorp Vault |
| **Xanh dương (`Compute & App`)** | Ingress, API Gateway, Microservices, Workers, Sandbox & AI/OCR Engine | Core Microservices (Go/Python), Background Workers, NGINX/Traefik |
| **Tím (`Data & Messaging`)** | Cơ sở dữ liệu, Bộ nhớ đệm, Hàng đợi tin nhắn & Lưu trữ tệp đối tượng | PostgreSQL HA, Redis Cluster, Kafka Cluster, MinIO / Cloudflare R2 |

---

## Bảng Đối Chiếu Tiến Hóa Theo Từng Giai Đoạn

| Tầng kiến trúc | 0. MVP (Single Linux VM) | 1. Giai đoạn 1 (Core & Data) | 2. Giai đoạn 2 (Async & Workers) | 3. Giai đoạn 3 (K8s Linux VM, IaC & CI/CD) | 4. Giai đoạn 4 (HA, Sandbox & Observability) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Edge & Network** | Cloudflare DNS/Proxy + Nginx trên 1 Linux VM | API Gateway (Local / Dev VM) | API Gateway + Cloudflare CDN cho R2 | **Cloudflare WAF, DDoS, Zero Trust, Tunnel** + **NGINX Ingress / Traefik** | Multi-node Ingress HA (Zero Public Inbound Ports trên VM) |
| **Object Storage** | **Cloudflare R2** (hoặc MinIO Local) | MinIO (`:9000` Local) / **Cloudflare R2** (S3 API) | **Cloudflare R2** + Custom Domain CDN (0 phí egress) | **Cloudflare R2** (tách bucket `raw-docs`) | **Cloudflare R2** (`raw-docs` + `pg-wal-backups`) |
| **Compute & App** | Monolith API (Go/Python + JWT) trên Docker Compose | **Core Microservices** (Go/Python + JWT) | Core Microservices đóng vai trò Event Producer | **Linux VMs chạy Self-hosted K8s** (`RKE2`/`kubeadm`), đóng gói **Helm Charts** | Multi-node K8s HPA + **Sandbox Namespace** cô lập |
| **Async & AI/OCR** | In-process Worker gọi trực tiếp OCR / VLM | Stub đồng bộ / hàng đợi nội bộ | **Kafka** (`:9092`) + **Background Workers** (OCR Local + VLM/LLM GW) + **Notification Service** | Worker Pods & Notification Pods quản lý qua Helm | **Kafka Cluster** (3 Brokers) + Auto-scale Workers theo lag |
| **Database & Cache** | PostgreSQL đơn (`:5432`) | **PostgreSQL** (`:5432`) + **Redis** (`:6379`) | Giữ nguyên GĐ 1 (Worker ghi kết quả OCR) | Stateful Services kết nối mật khẩu động từ Vault | **PostgreSQL HA (Master-Replica)** + **Redis Cluster** |
| **IaC, Sec & Obs** | `.env` + Docker Compose | JWT Secret tĩnh + Docker Compose | Log container cơ bản | **Terraform + Ansible**, **HashiCorp Vault**, **Jenkins + Bash** | **Prometheus + Grafana Loki + Jaeger ➔ Grafana** |

---

## 0. Kiến Trúc MVP (Minimum Viable Product — Single Linux VM + Cloudflare R2)

> **Mục tiêu:** Ra mắt nhanh nhất luồng nghiệp vụ cốt lõi (*Thủ kho tải phiếu PDF/ảnh ➔ OCR/VLM bóc tách nháp ➔ Kế toán kiểm tra mã nội bộ & tải CSV*) chỉ trên **01 Linux VM chạy Docker Compose** kết hợp **Cloudflare R2** để miễn phí băng thông tải ảnh/PDF.

```mermaid
flowchart TD
    classDef external fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef security fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef compute fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef storage fill:#faf5ff,stroke:#7c3aed,color:#4c1d95

    ThuKho["Thủ kho: Tải phiếu - OCR - Bàn giao"]:::external --> Client["Web Client"]:::external
    KeToan["Kế toán: Kiểm tra mã NB - Tải CSV"]:::external --> Client

    Client -. "1. Presigned PUT HTTPS :443" .-> R2[("Cloudflare R2 (PDF & Ảnh gốc)")]:::storage
    R2 -- "CDN HTTPS :443" --> Client

    Client -- "2. HTTPS :443 (JWT)" --> CF["Cloudflare DNS / Proxy"]:::security
    CF -- "HTTPS :443" --> Nginx["Nginx Reverse Proxy (:80/:443)"]:::compute

    subgraph LinuxVM ["Single Linux VM (Ubuntu LTS - Docker Compose)"]
        Nginx -- "HTTP :8080" --> CoreAPI["MVP Backend API (Go / Python Monolith + JWT)"]:::compute
        CoreAPI -- "TCP :5432" --> PG[("PostgreSQL (:5432 - Lịch sử, Quy tắc mã, Template)")]:::storage
        CoreAPI -. "3. In-app Job Queue" .-> SimpleWorker["In-process Worker (Tiền xử lý - Đọc - Chuẩn hóa)"]:::compute
        SimpleWorker -- "TCP :5432" --> PG
        SimpleWorker -- "HTTP :8001" --> OCR["OCR Local Container"]:::compute
    end

    SimpleWorker -. "S3 GET HTTPS :443" .-> R2
    SimpleWorker -- "HTTPS :443" --> VLM["VLM / LLM API Provider"]:::external
    Client -. "4. Polling kết quả & Tải CSV" .-> CF
```

### Sơ đồ ASCII (Bản MVP)
```text
   [ Thủ kho (Tải phiếu, Bàn giao) ]       [ Kế toán (Kiểm tra mã NB, Tải CSV) ]
                   │                                         │
                   └────────────────────┬────────────────────┘
                                        ▼
         ┌──────────────────────── [ Client ] ◄────────────────────────┐
         │ (Presigned PUT :443)         │ (HTTPS :443 + JWT / Polling) │ (CDN :443)
         ▼                              ▼                              │
  [ Cloudflare R2 ] ───────────► [ Cloudflare Proxy ] ─────────────────┘
   (PDF & Ảnh gốc)                      │
         ▲                              ▼
         │        ======= SINGLE LINUX VM (Docker Compose) =======
         │        │             [ Nginx Reverse Proxy ]          │
         │        │                     │ (:8080)                │
         │        │                     ▼                        │
         │        │       [ MVP Core API (Go/Python + JWT) ]     │
         │        │              │                 │ (:5432)     │
         │        │     (In-app) ▼                 ▼             │
         └────────┼──── [ Internal Worker ] ──► [ PostgreSQL ]   │
                  │       (Đọc & Chuẩn hóa)     (Lịch sử, Mã NB) │
                  │         │           │                        │
                  │         ▼           └──────┐                 │
                  │   [ OCR Local ]            │                 │
                  =============================│==================
                                               ▼ (:443)
                                      [ VLM / LLM API ]
```

---

## 1. Giai Đoạn 1: Core App & Data (Microservices, JWT, PG, Redis & MinIO/R2)

> **Mục tiêu:** Dựng chuẩn bộ ba lưu trữ (**PostgreSQL**, **Redis**, **MinIO ở Local / Cloudflare R2 trên Cloud**) và tách khung **Core Microservices bằng Go/Python** có xác thực **JWT** đứng sau **API Gateway**.

```mermaid
flowchart TD
    classDef external fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef compute fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef storage fill:#faf5ff,stroke:#7c3aed,color:#4c1d95

    ThuKho["Thủ kho: Tải phiếu - Bàn giao"]:::external --> Client["Web Client"]:::external
    KeToan["Kế toán: Kiểm tra mã NB - Tải CSV"]:::external --> Client

    Client -. "Presigned PUT (:9000 Local / :443 R2)" .-> ObjStore[("Object Storage: MinIO Local / Cloudflare R2")]:::storage
    ObjStore -- "GET PDF / Ảnh xem trước" --> Client

    Client -- "HTTPS :443 (Bearer JWT)" --> APIGW["API Gateway (Verify JWT & Rate Limit)"]:::compute

    subgraph DevEnv ["Môi trường Local / Dev Linux VM (Docker Compose)"]
        APIGW -- "TCP :6379" --> Redis[("Redis (:6379 - Cache, Session, Rate Limit)")]:::storage
        APIGW -- "HTTP/gRPC" --> AuthSvc["Auth Service (Go/Python - Cấp phát JWT & RBAC)"]:::compute
        APIGW -- "HTTP/gRPC" --> DocSvc["Voucher Service (Quản lý phiếu & Cấp Presigned URL)"]:::compute
        APIGW -- "HTTP/gRPC" --> AccSvc["Accounting Service (Quy tắc mã NB & Xuất CSV)"]:::compute

        AuthSvc -- "TCP :5432" --> PG[("PostgreSQL (:5432 - Lịch sử, Quy tắc mã, Template)")]:::storage
        DocSvc -- "TCP :5432" --> PG
        AccSvc -- "TCP :5432" --> PG
        AccSvc -- "TCP :6379" --> Redis
    end

    DocSvc -. "S3 SDK Sign URL" .-> ObjStore
```

---

## 2. Giai Đoạn 2: Async Pipeline, AI/OCR Workers & Notification Service

> **Mục tiêu:** Ghép **Kafka / Message Queue** tách rời hoàn toàn tác vụ đọc phiếu nặng. Xây dựng **Background Workers** chạy pipeline 4 bước (*Tiền xử lý ➔ Đọc phiếu ➔ Chuẩn hóa, kiểm tra ➔ Agent*) nối với **OCR Local + Gateway VLM/LLM**, và đẩy kết quả tức thì qua **Notification Service**.

```mermaid
flowchart TD
    classDef external fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef security fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef compute fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef storage fill:#faf5ff,stroke:#7c3aed,color:#4c1d95

    ThuKho["Thủ kho: Tải phiếu - OCR - Bàn giao"]:::external --> Client["Client"]:::external
    KeToan["Kế toán: Kiểm tra mã NB - Tải CSV"]:::external --> Client

    Client -. "Presigned PUT HTTPS :443" .-> R2[("Cloudflare R2 (PDF & Ảnh gốc)")]:::storage
    R2 -- "Cloudflare CDN :443" --> CDN["Cloudflare CDN"]:::security --> Client

    Client -- "HTTPS :443 (JWT)" --> APIGW["API Gateway"]:::compute
    APIGW -- "TCP :6379" --> Redis[("Redis (:6379)")]:::storage
    APIGW -- "HTTP/gRPC" --> CoreMS["Core Microservices (Go / Python + JWT)"]:::compute
    CoreMS -- "TCP :5432" --> PG[("PostgreSQL (:5432 - Lịch sử, Quy tắc mã, Template)")]:::storage

    CoreMS -. "Publish Event TCP :9092" .-> Kafka[("Kafka / Message Queue (:9092)")]:::storage

    subgraph AsyncPipeline ["Khối xử lý bất đồng bộ (Async OCR & Agent Pipeline)"]
        Kafka -. "Consume Job TCP :9092" .-> Worker["Background Workers (Tiền xử lý - Đọc phiếu - Chuẩn hóa - Agent)"]:::compute
    end

    Worker -. "1. S3 GET PDF/Ảnh :443" .-> R2
    Worker -- "2. gRPC/HTTP :8001" --> OCRLocal["OCR Local (PyMuPDF / PaddleOCR)"]:::compute
    Worker -- "3. HTTP :8002" --> VLMGW["Gateway VLM / LLM"]:::compute
    VLMGW -- "HTTPS :443" --> VLMProv["VLM / LLM Provider"]:::external
    Worker -- "4. Ghi bản nháp TCP :5432" --> PG
    Worker -. "5. Notify Event" .-> Notif["Notification Service (WebSocket / Email / Push)"]:::compute
    Notif -. "WSS :443 Realtime" .-> Client
```

---

## 3. Giai Đoạn 3: Self-hosted Kubernetes trên Linux VMs, IaC, Vault & CI/CD

> **Mục tiêu:** Dùng **Terraform + Ansible** dựng cụm **Kubernetes trên dàn Linux VMs**; khóa kín toàn bộ Inbound Public Port trên VM bằng cách nối **Cloudflare Tunnel (Gateway)** vào **NGINX Ingress / Traefik**; lưu file trên **Cloudflare R2**; cấp phát khóa mật động từ **HashiCorp Vault** và tự động hóa phát hành **Helm Charts** bằng **Jenkins + Bash**.

```mermaid
flowchart TD
    classDef external fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef security fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef compute fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef storage fill:#faf5ff,stroke:#7c3aed,color:#4c1d95

    Client["Client (Thủ kho & Kế toán)"]:::external -- "HTTPS / WSS :443" --> CF["Cloudflare Edge (CDN, WAF, DDoS & Zero Trust)"]:::security
    Client -. "Presigned PUT HTTPS :443" .-> R2[("Cloudflare R2 Bucket (PDF & Ảnh gốc)")]:::storage
    R2 -- "CDN Cache :443" --> CF

    subgraph LinuxCloud ["Hạ tầng Linux VMs (Provision bởi HashiCorp Terraform + Cấu hình OS/K8s bởi Ansible)"]
        subgraph K8sCluster ["Cụm Kubernetes trên Linux VMs (RKE2 / kubeadm - Đóng gói Helm Charts)"]
            Tunnel["cloudflared Connector Pods"]:::security -- "HTTP/HTTPS nội bộ" --> Ingress["NGINX Ingress Controller HOẶC Traefik"]:::compute
            Ingress -- "ClusterIP" --> CoreMS["Core Microservices Pods (Go / Python + JWT)"]:::compute
            CoreMS -- "TCP :6379" --> Redis[("Redis (:6379)")]:::storage
            CoreMS -- "TCP :5432" --> PG[("PostgreSQL (:5432)")]:::storage
            CoreMS -. "TCP :9092" .-> Kafka[("Kafka / MQ (:9092)")]:::storage
            Kafka -. "TCP :9092" .-> Worker["Background Worker Pods (OCR + Agent)"]:::compute
            Worker -. "Event" .-> Notif["Notification Pods (WS / Email / Push)"]:::compute
            Notif -- "WSS qua Ingress" --> Ingress
        end

        Vault["HashiCorp Vault (:8200 - JWT Keys, DB Pass, R2 & LLM Keys)"]:::security -. "Vault Agent / CSI Inject" .-> K8sCluster
        Jenkins["Jenkins + Bash Pipeline (Build, Test, Scan & Helm Upgrade)"]:::compute -. "Deploy :6443" .-> K8sCluster
        OCRLocal["OCR Local / GPU Linux Node (:8001)"]:::compute
        Worker -- "HTTP :8001" --> OCRLocal
    end

    CF -- "Cloudflare Tunnel (Outbound QUIC :7844 / HTTPS :443)" --> Tunnel
    Worker -. "S3 API HTTPS :443" .-> R2
    Worker -- "HTTPS :443" --> VLM["Gateway VLM/LLM ➔ Provider"]:::external
```

---

## 4. Giai Đoạn 4 (Kiến Trúc Đích): High Availability, Sandbox & Observability

### 4A. Sơ đồ Tổng Quan Kiến Trúc Production HA (High-level Overview)

> **Mục tiêu Giai đoạn 4:** Kích hoạt **Clustering & High Availability** trên toàn bộ tầng Compute & Data (**K8s Multi-node**, **PostgreSQL Primary–Replica** kèm backup WAL tự động lên **Cloudflare R2**, **Redis Cluster**, **Kafka Cluster**), bổ sung **Sandbox Namespace** cô lập thử nghiệm, và vận hành bộ tứ **Prometheus + Grafana Loki + Jaeger ➔ Grafana**.

```mermaid
flowchart TD
    classDef external fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef security fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef compute fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef storage fill:#faf5ff,stroke:#7c3aed,color:#4c1d95

    subgraph Actors ["Người dùng Nghiệp vụ"]
        ThuKho["Thủ kho: Tải phiếu - OCR - Bàn giao"]:::external
        KeToan["Kế toán: Kiểm tra mã NB - Tải CSV"]:::external
    end

    ThuKho --> Client["Web Client"]:::external
    KeToan --> Client

    Client -. "Presigned PUT HTTPS :443" .-> R2[("Cloudflare R2 (PDF, Ảnh gốc & Backup DB)")]:::storage
    R2 -- "Custom Domain CDN :443" --> CF["Cloudflare (CDN, WAF, DDoS, Edge & Zero Trust)"]:::security
    Client -- "HTTPS / WSS :443" --> CF

    subgraph LinuxInfra ["HẠ TẦNG LINUX VMs (Private VPC 10.10.0.0/16) | Tự động hóa bởi Terraform + Ansible"]
        subgraph K8sHA ["CỤM KUBERNETES MULTI-NODE (Self-hosted RKE2/kubeadm, Helm Charts)"]
            CF -- "Cloudflare Tunnel (QUIC/HTTPS)" --> Ingress["NGINX Ingress Controller HOẶC Traefik (HA DaemonSet)"]:::compute

            Ingress -- "Prod Traffic" --> CoreMS["Core Microservices (Go / Python + JWT | HPA 3-10 Pods)"]:::compute
            Ingress -- "Staging / Canary" --> Sandbox["Sandbox Namespace (Staging / Cô lập test OCR & Rule mới)"]:::compute

            CoreMS -- "TCP :6379" --> RedisCluster[("Redis Cluster (6 Nodes HA: Cache / Session / Rate Limit)")]:::storage
            CoreMS -- "Write :5432 / Read :5433" --> PGHA[("PostgreSQL HA (Primary - Read Replica: Lịch sử, Mã NB, Template)")]:::storage
            CoreMS -. "Publish TCP :9092" .-> KafkaCluster[("Kafka Cluster (3 Brokers HA Message Queue)")]:::storage

            KafkaCluster -. "Consume TCP :9092" .-> Workers["Background Workers (Tiền xử lý - Đọc - Chuẩn hóa - Agent)"]:::compute
            Workers -- "TCP :5432" --> PGHA
            Workers -. "Notify Event" .-> Notif["Notification Service (WebSocket / Email / SMS / Push)"]:::compute
        end

        PGHA -. "pgBackRest / WAL Archive HTTPS :443" .-> R2
        Workers -. "S3 GET HTTPS :443" .-> R2

        subgraph AINodes ["Tầng AI & Xử lý chứng từ"]
            OCRLocal["OCR Local Pool (Linux GPU/CPU Nodes :8001)"]:::compute
            VLMGW["Gateway VLM / LLM (:8002)"]:::compute
        end

        Workers -- "gRPC/HTTP :8001" --> OCRLocal
        Workers -- "HTTP :8002" --> VLMGW

        Vault["HashiCorp Vault HA (:8200 - JWT, DB Pass, R2 & LLM Keys)"]:::security -. "Dynamic Secrets" .-> K8sHA
        Jenkins["Jenkins + Bash CI/CD (Build, Test, Scan & Helm Deploy)"]:::compute -. "Deploy Sandbox ➔ Prod" .-> K8sHA

        subgraph Obs ["Observability Stack (Giám sát & Truy vết tập trung)"]
            Prom["Prometheus (:9090 - Metrics)"]:::compute --> Graf["Grafana (:3000 - Unified Dashboard & Alerting)"]:::compute
            Loki["Grafana Loki (:3100 - Centralized Logs)"]:::compute --> Graf
            Jaeger["Jaeger (:4317 OTLP - Distributed Tracing)"]:::compute --> Graf
        end

        K8sHA -. "Metrics / Logs / OTLP Traces" .-> Obs
    end

    VLMGW -- "HTTPS :443" --> VLMProv["VLM / LLM Provider"]:::external
    Notif -. "Realtime Event qua Tunnel" .-> CF
```

---

### 4B. Sơ đồ Phân Hoạch Mạng & Topology Linux VMs (Network & Security Topology)

> **Dành cho DevOps / SecOps:** Mô tả cách bố trí dải mạng nội bộ `10.10.0.0/16` trên các Linux VMs, cô lập tường lửa (Zero Public Inbound Ports — không mở port `80/443/22` ra Internet công cộng nhờ **Cloudflare Tunnel** và **Cloudflare Zero Trust SSH**).

```mermaid
flowchart TD
    classDef security fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    classDef compute fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    classDef storage fill:#faf5ff,stroke:#7c3aed,color:#4c1d95

    Internet["Internet Users & DevOps Engineers"] -- "HTTPS :443 / Zero Trust SSH" --> CFEdge["Cloudflare Edge (WAF, Tunnel Gateway, Access Zero Trust)"]:::security
    R2Cloud[("Cloudflare R2 Storage (S3 Endpoint :443)")]:::storage

    subgraph VPC ["Private Cloud Network / VPC (10.10.0.0/16) — Firewall: DENY ALL Inbound từ Internet"]
        subgraph SubMgmt ["Management & Security Subnet (10.10.10.0/24)"]
            VMOps["Linux VM: Jenkins + Ansible Runner (10.10.10.10)"]:::compute
            VMVault["Linux VMs: HashiCorp Vault HA (10.10.10.20-21 :8200)"]:::security
        end

        subgraph SubK8s ["Kubernetes Compute Subnet (10.10.20.0/24)"]
            K8sCP["3x Linux VMs: K8s Control Plane (10.10.20.11-13 :6443)"]:::compute
            K8sWork["3-6x Linux VMs: K8s App Workers - Prod & Sandbox NS (10.10.20.21+)"]:::compute
            K8sOCR["1-2x Linux VMs: OCR / GPU Worker Nodes (10.10.20.51+)"]:::compute
        end

        subgraph SubData ["Stateful Data HA Subnet (10.10.30.0/24)"]
            PGNodes["2x Linux VMs: PostgreSQL Primary + Replica + Patroni (10.10.30.11-12 :5432)"]:::storage
            RedisNodes["3x Linux VMs / StatefulPods: Redis Cluster + Kafka Brokers (10.10.30.21+ :6379/:9092)"]:::storage
        end

        subgraph SubObs ["Observability Subnet (10.10.40.0/24)"]
            VMObs["Linux VM: Prometheus + Loki + Jaeger + Grafana (10.10.40.10)"]:::compute
        end
    end

    CFEdge -- "Outbound Tunnel (cloudflared)" --> K8sWork
    CFEdge -. "Zero Trust SSH / UI" .-> VMOps
    CFEdge -. "Zero Trust Dashboard" .-> VMObs

    VMOps -. "SSH :22 / KubeAPI :6443" .-> K8sCP
    K8sWork -- "Secrets :8200" --> VMVault
    K8sWork -- "SQL :5432" --> PGNodes
    K8sWork -- "Cache :6379 / MQ :9092" --> RedisNodes
    K8sWork -- "OCR :8001" --> K8sOCR
    K8sWork -. "Telemetry :9090/:3100/:4317" .-> VMObs

    K8sWork -. "Outbound HTTPS :443 (S3 API)" .-> R2Cloud
    PGNodes -. "Outbound HTTPS :443 (WAL Backup)" .-> R2Cloud
```

---

### 4C. Sơ Đồ ASCII Tổng Thể Cuối Cùng (Cloudflare R2 + Linux VMs K8s)

```text
       [ Thủ kho: Tải phiếu - OCR - Bàn giao ]     [ Kế toán: Kiểm tra mã NB - Tải CSV ]
                          │                                           │
                          └─────────────────────┬─────────────────────┘
                                                ▼
                    ┌────────────────── [ Người dùng / Client ] ◄─────────────────┐
                    │ (Presigned PUT :443)      │ (HTTPS / WSS :443)              │
                    │                           ▼                                 │ (CDN :443 / WS)
                    │    ┌─────────────────────────────────────────────────────┐  │
                    │    │   CLOUDFLARE (CDN, WAF, DDoS, Edge & Zero Trust)    │──┘
                    │    └──────▲───────────────┬──────────────────────────────┘
                    ▼           │ (0đ Egress)   │ (Cloudflare Tunnel - Zero Public Port)
         [ CLOUDFLARE R2 ] ─────┘               ▼
          (PDF, Ảnh gốc &    ====== HẠ TẦNG LINUX VMs (VPC 10.10.0.0/16) ======
           Backup PG WAL)    │  Dựng tự động bởi: HashiCorp Terraform + Ansible│
             ▲        ▲      │                                                 │
             │        │      │  ┌─── CỤM KUBERNETES MULTI-NODE (Helm) ──────┐  │
             │        │      │  │                                           │  │
             │        │      │  │  [ NGINX Ingress Controller / Traefik ]   │  │
             │        │      │  │          │                      │         │  │
             │        │      │  │          ▼                      ▼         │  │
             │        │      │  │ [ Core Microservices ]  [ Sandbox NS ]    │  │
             │        │      │  │  (Go / Python + JWT)    (Staging/Cô lập)  │  │
             │        │      │  │   │      │       │                        │  │
             │        │      │  │   │      │       └───► [ Kafka Cluster ]  │  │
             │        │      │  │   │      ▼                     │ (:9092)  │  │
             │        │      │  │   │ [ Redis Cluster ]          ▼          │  │
             │        │      │  │   │ (Cache/Session)   [ Background Worker]│  │
             │        │      │  │   ▼  (:6379)          (Đọc/Chuẩn hóa/AI)  │  │
             │        │      │  │ [ PostgreSQL HA ] ◄────┤    │        │    │  │
             │        │      │  │ (Master - Replica      │    │        ▼    │  │
             │        │      │  │  :5432 - Mã NB/Lịch sử)│    │ [Notif Svc] │  │
             │        │      │  └──────────┬─────────────┼────┴────────┼────┘  │
             │        └──────┼─────────────┘ (Backup DB) │             │       │
             └───────────────┼───────────────────────────┘ (Đọc PDF)   └──► CF │
                             │                                                 │
                             │  [ OCR Local Linux Nodes ] ◄── Worker gọi :8001 │
                             │  [ Gateway VLM / LLM ]     ───► VLM Provider    │
                             │  [ HashiCorp Vault HA ]    ◄── JWT, DB, R2 Keys │
                             │  [ Jenkins + Bash CI/CD ]  ◄── Build/Scan/Helm  │
                             │  [ Observability Stack ]   ◄── Prom+Loki+Jaeger │
                             ======================================│============
                                                                   ▼
                                                           [ Grafana (:3000) ]
```
