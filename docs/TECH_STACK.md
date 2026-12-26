# Tech Stack — TekoX (Multi-tenant ERP & E-commerce Platform)

## Backend (ERP Core & Storefront)
- **Language:** Java 27
- **Framework:** Spring Boot 4.1.2
- **ORM:** Spring Data JPA / Hibernate
- **Security:** Spring Security 6 (JWT Stateless + RBAC 7 vai trò + `HMAC-SHA256` & `X-Timestamp` cho API/Webhook tích hợp)
- **Concurrency & Reliability:** Database Pessimistic/Atomic Lock (`SELECT ... FOR UPDATE`), `Idempotency-Key` chống trùng request, Scheduled Jobs (hủy đơn/nhả giữ chỗ sau `15 phút`, retry Webhook exponential backoff)
- **Validation:** Jakarta Validation
- **Build Tool:** Maven 3.9+

## Frontend
- **Markup & Styling:** HTML5, CSS3, Vanilla JavaScript
- **Template Engine:** Thymeleaf (Storefront mặc định & ERP Portal)
- **Integration Widget:** Embeddable AI Chat Widget (JS snippet nhúng cho web E-commerce bên ngoài)

## Database, Cache & Storage
- **Relational DB:** MySQL 8.0.46 (hiện tại trên `pom.xml`) / PostgreSQL 16 + Flyway Migration (mục tiêu Production)
- **Cache & TTL:** Redis (lưu `Idempotency-Key`, phiên giữ chỗ giỏ hàng `15 phút`, rate limiting)
- **Object Storage:** Lưu trữ ảnh sản phẩm, ảnh/PDF hóa đơn gốc của Thủ kho & Khách hàng

## AI & Document Pipeline
- **AI Agent (CSKH & Mua sắm):** LLM Agent kết nối tool truy xuất ERP (tồn kho chi nhánh, bảo hành, đơn hàng) + chuyển tiếp `HANDOFF_CSKH`
- **Document Router:** Phân loại tài liệu đầu vào — `PyMuPDF` cho PDF văn bản thuần, `OCR` cho ảnh chụp/PDF scan hóa đơn
- **Search & RAG:** Embedding Model + Vector Store phục vụ tìm kiếm chính sách (RAG) và tìm sản phẩm tương đồng bằng hình ảnh

## Testing & Observability
- **Unit & Integration Testing:** JUnit 5, Mockito, Spring Boot Test, MockMvc, Testcontainers
- **API Testing:** Postman / OpenAPI
- **Observability:** Spring Boot Actuator (`/actuator/health`), Audit Log bất biến, `webhook_delivery_logs`

## Infrastructure & Deployment
- **Containerization:** Docker (Multi-stage build)
- **Orchestration:** Kubernetes (`Deployment`, `StatefulSet`, `Ingress`, `ConfigMap`, `Secret`, `HPA`)
- **Version Control:** Git / GitHub

## Architecture
- **Pattern:** Multi-tenant Modular Monolith / Layered Architecture (Controller → Service → Repository → Entity/DTO) kết hợp AI/OCR Service và Headless Integration Layer (REST API + Webhook).
