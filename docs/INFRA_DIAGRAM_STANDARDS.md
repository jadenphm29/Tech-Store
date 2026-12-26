# Quy chuẩn vẽ Infrastructure Diagram (Sơ đồ hạ tầng)

Tài liệu tổng hợp các quy chuẩn, nguyên tắc bố cục và thực hành tốt nhất (best practices) khi thiết kế **Infrastructure Diagram** nhằm giúp đội ngũ kỹ thuật (Dev, Ops, Security) và quản lý đọc hiểu nhanh kiến trúc, luồng dữ liệu cũng như ranh giới bảo mật của hệ thống.

---

## 1. Chuẩn ký hiệu & Mô hình (Notations & Icons)

* **Sử dụng bộ icon chính thức của nhà cung cấp Cloud:** Khi vẽ hạ tầng trên AWS, GCP hoặc Azure, luôn dùng bộ icon chuẩn mới nhất của từng hãng (AWS Architecture Icons, Google Cloud Icons, Azure Icons) để đảm bảo tính đồng nhất và nhận diện nhanh.
* **C4 Model (Deployment Diagram):** Phù hợp khi cần liên kết giữa kiến trúc phần mềm và hạ tầng vật lý/cloud (phân tách rõ *Deployment Node*, *Container*, *Infrastructure Node*).
* **UML Deployment Diagram:** Dùng trong tài liệu kỹ thuật truyền thống (thể hiện *Node* bằng hình hộp 3D, *Artifact*, và đường truyền kết nối).

---

## 2. Bố cục & Phân vùng ranh giới (Layout & Boundaries)

* **Hướng luồng nhất quán:** Chỉ chọn **1 hướng chính** cho toàn bộ sơ đồ:
  * **Trái → Phải:** Thể hiện luồng request đi từ người dùng → tầng xử lý → cơ sở dữ liệu.
  * **Trên → Dưới:** Thể hiện phân tầng kiến trúc từ ngoài vào trong (*Edge → Compute → Data*).
* **Phân tầng rõ ràng (Tiering):** Sắp xếp các thành phần theo lớp logic:
  1. *External / Users* (Người dùng, hệ thống bên thứ 3)
  2. *Edge* (DNS, CDN, WAF)
  3. *Ingress / Load Balancer* (API Gateway, Reverse Proxy, ALB/NLB)
  4. *Compute* (VM, Kubernetes/Containers, Serverless)
  5. *Data & Messaging* (Database, Cache, Message Queue, Object Storage)
  6. *Shared Services* (Monitoring, Logging, CI/CD, IAM, Secrets Manager)
* **Khung bao ranh giới (Grouping / Boundaries):** Sử dụng khung viền nét đứt hoặc nền màu nhạt để phân định rõ ranh giới mạng và bảo mật:
  * `Cloud Provider / Region` → `Availability Zone (AZ)` → `VPC` → `Public Subnet / Private Subnet / Isolated Subnet` → `Security Group / K8s Namespace`.

---

## 3. Quy chuẩn đường nối & Luồng dữ liệu (Connectors & Arrows)

* **Loại nét vẽ:**
  * **Nét liền (`───►`):** Luồng dữ liệu chính, kết nối đồng bộ (synchronous request/response).
  * **Nét đứt (`- - -►`):** Luồng bất đồng bộ (async/event), sao lưu/đồng bộ dữ liệu (backup/replication), giám sát (monitoring/logs) hoặc luồng điều khiển (control plane).
* **Nhãn trên đường nối (Edge Labels):** Ghi rõ **Protocol + Port** hoặc mục đích tại các điểm giao tiếp quan trọng (ví dụ: `HTTPS :443`, `gRPC :50051`, `TCP :5432`, `Replication`).
* **Hướng mũi tên:** Thể hiện rõ bên khởi tạo kết nối (ai gọi ai). Tránh lạm dụng mũi tên hai đầu, trừ khi hai bên thực sự chủ động giao tiếp độc lập.
* **Hạn chế cắt chéo:** Sắp xếp vị trí các khối để giảm tối đa đường nối cắt nhau; nếu bắt buộc phải cắt, hãy sử dụng ký hiệu nhảy cầu (*line jump*).

---

## 4. Màu sắc & Thông tin kỹ thuật (Colors & Metadata)

* **Màu sắc có ngữ nghĩa (Semantic Colors):** Quy ước màu thống nhất trên toàn bản vẽ (ví dụ theo chuẩn Cloud phổ biến):
  * **Xanh lá / Xanh dương:** Public Subnet, Compute, Network.
  * **Tím / Xanh đậm:** Database, Storage.
  * **Đỏ / Cam:** Security, Firewall, WAF, KMS hoặc thành phần cần cảnh báo.
  * **Xám:** Hệ thống bên ngoài (3rd-party), người dùng hoặc dịch vụ phụ trợ.
* **Thông số hạ tầng cốt lõi cần ghi chú:**
  * Dải IP CIDR của VPC và các Subnet (ví dụ: `10.0.1.0/24`).
  * Trạng thái HA / Scaling (ví dụ: `Multi-AZ`, `Primary / Read-Replica`, `Auto Scaling 2-10 nodes`).
* **Metadata bắt buộc trên bản vẽ:**
  * **Tiêu đề (Title)** và **Môi trường** (Production / Staging / Dev).
  * **Legend (Chú giải):** Giải thích ý nghĩa màu sắc, nét đứt/nét liền, ký hiệu viết tắt.
  * **Version & Ngày cập nhật (Last Updated):** Giúp xác định sơ đồ còn khớp với hạ tầng thực tế hay không.

---

## 5. Nguyên tắc "Đúng mức độ chi tiết" (Abstraction)

* **1 Sơ đồ = 1 Mục đích:** Tránh nhồi nhét toàn bộ Network topology, CI/CD pipeline và Monitoring vào cùng một hình vẽ gây rối mắt. Nên tách thành các sơ đồ chuyên biệt:
  1. *High-level Infra Overview* (Tổng quan kiến trúc cho Tech Lead / PM).
  2. *Network & Security Topology* (Chi tiết CIDR, Route Table, NAT Gateway, Firewall cho DevOps / SecOps).
  3. *Disaster Recovery / Failover Diagram* (Kịch bản chuyển đổi dự phòng cho vận hành).

---

## 6. Công cụ vẽ phổ biến

* **Kéo thả trực quan (GUI):**
  * **Draw.io (diagrams.net):** Miễn phí, tích hợp sẵn bộ icon AWS/GCP/Azure/K8s, hỗ trợ lưu file XML/SVG vào Git.
  * **Excalidraw:** Nhanh, trực quan theo phong cách phác thảo, phù hợp cho brainstorming và tài liệu nội bộ.
  * **Lucidchart / Eraser.io / Cloudcraft:** Hỗ trợ cộng tác nhóm và dựng sơ đồ cloud chuyên sâu.
* **Diagram as Code (Khuyên dùng khi lưu trữ cùng mã nguồn trên Git):**
  * **Mermaid / D2:** Viết dạng text ngắn gọn, dễ nhúng trực tiếp vào Markdown.
  * **Python `diagrams`:** Viết code Python để tự động sinh ảnh sơ đồ kèm icon chuẩn AWS/GCP/Azure/K8s.
  * **PlantUML / Structurizr:** Mạnh mẽ cho C4 Model và các hệ thống lớn.

---

## 7. Checklist rà soát trước khi xuất bản sơ đồ

- [ ] Đã có **Title**, **Môi trường**, **Version / Last Updated** và **Legend** chưa?
- [ ] Luồng dữ liệu đi theo **1 hướng nhất quán** (Trái → Phải hoặc Trên → Dưới) chưa?
- [ ] Các ranh giới mạng (**VPC, Public/Private Subnet, Security Group**) đã được đóng khung rõ ràng chưa?
- [ ] Đường nối đã phân biệt rõ **nét liền (sync)** / **nét đứt (async/monitoring)** và ghi **Protocol/Port** chưa?
- [ ] Đã loại bỏ các đường cắt chéo không cần thiết và đảm bảo đúng mức độ chi tiết cho đối tượng người đọc chưa?

---

## 8. Sơ đồ tham chiếu TekoX (Áp dụng quy chuẩn)

> **Title:** TekoX Multi-tenant ERP & E-commerce — High-Level Infra Overview | **Environment:** Production Target | **Version:** v1.0 (`2026-12-26`)  
> **Legend:** Nét liền (`───►`) = Đồng bộ (Sync HTTPS/TCP) | Nét đứt (`- - -►`) = Bất đồng bộ (Async Webhook / TTL / AI Pipeline)

```mermaid
flowchart LR
    subgraph External["External / Users"]
        U["Guest / Customer / Staff"]
        ExtWeb["External E-commerce Web"]
    end

    subgraph Edge["Edge & Ingress"]
        GW["Ingress / API Gateway<br/>TLS :443 · Rate Limit · HMAC-SHA256"]
    end

    subgraph Compute["Compute Tier (Private Subnet)"]
        App["TekoX ERP Core (Spring Boot)<br/>Multi-tenant · RBAC · Idempotency · 15m TTL"]
        AI["AI & Document Service<br/>Agent · PyMuPDF · OCR · RAG"]
        Worker["Scheduler & Webhook Worker<br/>15m Expire · Retry Backoff"]
    end

    subgraph Data["Data & Storage Tier (Isolated Subnet)"]
        DB[("PostgreSQL / MySQL<br/>tenant_id · Row Lock · Audit Log")]
        Redis[("Redis<br/>15m Cart/Order TTL · Idempotency")]
        Obj[("Object Storage<br/>Invoices · Product Images")]
    end

    U -- "HTTPS :443" --> GW
    ExtWeb -- "HTTPS :443 (API Key + HMAC)" --> GW
    GW --> App
    App -- "TCP :5432 / :3306" --> DB
    App -- "TCP :6379" --> Redis
    App -. "Async / HTTP" .-> AI
    AI -. "Read/Write" .-> Obj
    Worker -- "Release 15m" --> DB
    Worker -. "Webhook (HMAC-SHA256)" .-> ExtWeb
```
