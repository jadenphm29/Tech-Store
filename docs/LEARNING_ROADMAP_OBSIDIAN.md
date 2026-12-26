---
title: "TekoX — Lộ trình Java Backend, Docker CLI, PostgreSQL & Kubernetes (Thủ công)"
aliases:
  - TekoX Learning Roadmap
  - Java Backend Roadmap
tags:
  - java
  - spring-boot
  - spring-mvc
  - spring-data-jpa
  - postgresql
  - docker-cli
  - kubernetes
  - k8s
  - backend-roadmap
  - tekox
status: in-progress
created: 2026-12-25
stack:
  - Java 27
  - Spring Boot 4.1.2
  - Spring Security 6
  - Spring Data JPA
  - PostgreSQL 16
  - Redis
  - Docker CLI
  - Kubernetes (kubectl)
---

# 🚀 TekoX — Lộ Trình Học Java Backend & Hạ Tầng Thủ Công

> [!abstract] Mục tiêu tổng quan
> Xây dựng nền tảng **TekoX (Multi-tenant ERP & E-commerce)** từ mức cơ bản hiện tại lên chuẩn **Production**, thực hành **100% thủ công** qua CLI và code thuần để hiểu sâu bản chất:
> - **Backend:** Java 27, Spring Boot 4.1.2, Spring MVC, Spring Data JPA, Spring Security (JWT + RBAC 7 vai trò + `HMAC-SHA256`), RESTful API, `Idempotency-Key`, giữ chỗ/hết hạn `15 phút`.
> - **Database & Cache:** Chuyển từ MySQL sang **PostgreSQL** + **Flyway Migration** + **Redis** (TTL 15 phút & Idempotency).
> - **AI & Document Pipeline:** Kết nối AI Agent (CSKH, RAG, tìm ảnh) và Document Router (`PyMuPDF` / `OCR`).
> - **Infra & Orchestration:** Dùng **Docker CLI thủ công** (network, volume, `docker run`, `docker exec`, multi-stage `Dockerfile`) và **Kubernetes (`kubectl`) thủ công** (`Deployment`, `StatefulSet`, `Service`, `Ingress`, `ConfigMap`, `Secret`, `HPA`).

---

## 📊 1. Kiểm kê hiện trạng dự án (`TekoX`)

### Công nghệ đã có (`pom.xml`)
- [x] **Java 27** & **Spring Boot 4.1.2** (`Maven`)
- [x] **Spring Web MVC** (`spring-boot-starter-webmvc`)
- [x] **Spring Data JPA** (`spring-boot-starter-data-jpa`)
- [x] **Spring Security** (`spring-boot-starter-security` — mới cấu hình `httpBasic` + `BCryptPasswordEncoder`)
- [x] **Jakarta Validation** (`spring-boot-starter-validation`)
- [x] **Thymeleaf** (`spring-boot-starter-thymeleaf` — đã khai báo nhưng chưa có template/view)
- [ ] **PostgreSQL Driver** *(hiện đang dùng `mysql-connector-j` ở port `3307`)*

### Source Code & Docs hiện có
- **Entities (`4` bảng nền):** `User`, `Role`, `Category`, `Brand` *(cần mở rộng đầy đủ sang mô hình Multi-tenant ERP + E-commerce theo `docs/DATABASE_DESIGN.md`: `tenants`, `branches`, `branch_inventories`, `inventory_reservations`, `idempotency_keys`, `import_invoices`, `warranties`, `chat_sessions`, `audit_logs`,...)*.
- **Controllers:** `AuthController`, `UserApiController`, `CategoryApiController`.
- **Docs (`docs/`):** `PROJECT_OVERVIEW.md`, `REQUIREMENTS.md`, `TECH_STACK.md`, `DATABASE_DESIGN.md`.
- **Lưu ý kỹ thuật:** `DATABASE_DESIGN.md` thiết kế ID là `BIGINT AUTO_INCREMENT`, nhưng Controller/Service hiện tại đang dùng `UUID`. Cần thống nhất khi chuyển sang PostgreSQL.

---

## 🏗️ 2. Checklist Thư mục & Thành phần còn thiếu (Chuẩn Production)

> [!warning] Nguyên tắc
> Không dùng `spring.jpa.hibernate.ddl-auto=update` và không hardcode mật khẩu DB trong `application.properties` ở môi trường production.

### Root & Tài liệu
- [ ] `README.md` — Hướng dẫn tổng quan, kiến trúc, cách cài đặt & chạy dự án
- [ ] `.env.example` — Mẫu biến môi trường (`DB_URL`, `DB_USER`, `DB_PASS`, `JWT_SECRET`)
- [ ] `docs/API_SPEC.md` (hoặc tích hợp Swagger/OpenAPI)
- [ ] `docs/DEPLOYMENT.md` — Tài liệu vận hành, backup/restore DB

### Hạ tầng, Container & Kubernetes *(Build sau khi học xong CLI)*
- [ ] `Dockerfile` — Multi-stage build (Maven build → JRE Alpine non-root)
- [ ] `.dockerignore` — Loại trừ `target/`, `.git/`, `.idea/`
- [ ] `docker-compose.yml` — Gom các service sau khi đã thạo Docker CLI
- [ ] `k8s/` — Kubernetes manifests thủ công (`namespace.yaml`, `configmap.yaml`, `secret.yaml`, `postgres-statefulset.yaml`, `app-deployment.yaml`, `app-service.yaml`, `ingress.yaml`, `hpa.yaml`)
- [ ] `.github/workflows/ci.yml` — Tự động chạy test, build & push Docker image
- [ ] `infra/` — Nginx reverse proxy config, script backup/restore PostgreSQL, Prometheus/Grafana config

### Kiến trúc Code (`src/main/`)
- [ ] `exception/` — `GlobalExceptionHandler` (`@RestControllerAdvice`), custom exceptions
- [ ] `security/` — `JwtTokenProvider`, `JwtAuthenticationFilter`, `CustomUserDetailsService`
- [ ] `common/` — `ApiResponse<T>`, `PageResponse<T>`, `SlugUtil`
- [ ] `mapper/` — Chuyển đổi Entity ↔ DTO tách biệt
- [ ] `resources/db/migration/` — Flyway SQL scripts (`V1__...`, `V2__...`)
- [ ] `resources/application-dev.yml` & `application-prod.yml` — Tách profile môi trường
- [ ] `resources/logback-spring.xml` — Cấu hình log chuẩn production

### Kiểm thử (`src/test/`)
- [ ] `unit/` — Unit test tầng Service (JUnit 5 + Mockito)
- [ ] `integration/` — Integration test Controller (`MockMvc` + Testcontainers PostgreSQL)

---

## ⚖️ 3. So sánh Hiện trạng vs Chuẩn Production (Gap Analysis)

| Hạng mục | Hiện trạng (`Tech-Store`) | Chuẩn Production | Còn thiếu gì? |
|---|---|---|---|
| **Database & Migration** | MySQL, `ddl-auto=update`, hardcode `root/1234` | PostgreSQL, `ddl-auto=validate`, Flyway/Liquibase | Driver PostgreSQL, Flyway SQL scripts, tách secret ra Env/K8s Secret, backup (`pg_dump`), tuning `HikariCP` |
| **Security & Auth** | `httpBasic`, `permitAll` `/api/users/**`, `@CrossOrigin("*")` | Stateless JWT / OAuth2, RBAC, CORS whitelist, Rate Limit | `JwtFilter`, `JwtProvider`, `@PreAuthorize`, CORS strict, Rate Limiting (Bucket4j/Ingress), TLS/HTTPS |
| **API & Error Handling** | `try-catch` lặp lại ở từng Controller, chưa có Swagger | `GlobalExceptionHandler`, chuẩn RFC 7807 / `ApiResponse`, OpenAPI | `@RestControllerAdvice`, `PageResponse<T>`, Springdoc OpenAPI UI, API versioning (`/api/v1/...`) |
| **Observability** | `show-sql=true` ra console, chưa có healthcheck/metrics | Actuator probes, Structured JSON logs, Metrics & Alerting | `spring-boot-starter-actuator` (`/actuator/health/liveness`, `readiness`), `logback-spring.xml` JSON, Prometheus + Grafana |
| **Testing & CI/CD** | Chỉ có `contextLoads()`, chưa có CI/CD | Coverage Unit + Integration test tự động | JUnit 5 + Mockito, `MockMvc` + Testcontainers (PostgreSQL), GitHub Actions pipeline |
| **Container & Orchestration** | Chạy trực tiếp trên máy local (`localhost:8081`) | Docker multi-stage + Kubernetes (High Availability) | `Dockerfile` non-root, K8s `Deployment` (probes, resource limits, rolling update), `StatefulSet` + `PVC`, `Ingress`, `HPA` |
| **Resilience & Performance** | Chưa có graceful shutdown, cache, hay async | Graceful shutdown, Caching, Async queue | `server.shutdown=graceful`, Redis (cache/rate-limit), message queue cho email/đơn hàng |

---

## 🗺️ 4. Sơ đồ lộ trình học (Roadmap)

```mermaid
flowchart LR
    P1["Phase 1: Docker CLI & PostgreSQL Thủ công"] --> P2["Phase 2: Spring Boot Core & REST API"]
    P2 --> P3["Phase 3: Spring Data JPA & Flyway"]
    P3 --> P4["Phase 4: Spring Security & JWT"]
    P4 --> P5["Phase 5: Unit & Integration Testing"]
    P5 --> P6["Phase 6: Dockerize App"]
    P6 --> P7["Phase 7: Kubernetes (kubectl) Thủ công"]
```

---

## 📚 5. Chi tiết từng Phase thực hành thủ công

### Phase 1: Docker CLI Thủ công & PostgreSQL Thuần
> [!tip] Mục tiêu
> Hiểu cách container chạy độc lập, cách dữ liệu được giữ lại qua Volume, cách container giao tiếp qua Network, và sử dụng thành thạo `psql` CLI.

- [ ] **1.1. Tạo Network & Volume thủ công**
  ```bash
  docker network create techstore-net
  docker volume create techstore-pgdata
  docker network ls
  docker volume ls
  ```

- [ ] **1.2. Chạy PostgreSQL Container bằng `docker run`**
  ```bash
  docker run -d \
    --name techstore-pg \
    --network techstore-net \
    -e POSTGRES_USER=techstore_user \
    -e POSTGRES_PASSWORD=secret_pass \
    -e POSTGRES_DB=tech_store \
    -p 5432:5432 \
    -v techstore-pgdata:/var/lib/postgresql/data \
    postgres:16-alpine
  ```

- [ ] **1.3. Quản lý Container & Truy cập `psql` CLI**
  ```bash
  docker logs -f techstore-pg
  docker exec -it techstore-pg psql -U techstore_user -d tech_store
  ```

- [ ] **1.4. Lệnh `psql` & SQL PostgreSQL cốt lõi cần gõ tay**
  ```sql
  \l              -- Liệt kê tất cả databases
  \dt             -- Liệt kê các bảng trong database hiện tại
  \d users        -- Xem chi tiết cấu trúc bảng users
  \du             -- Xem danh sách user/role

  CREATE TABLE test_categories (
      id BIGSERIAL PRIMARY KEY,
      name VARCHAR(100) NOT NULL,
      slug VARCHAR(100) UNIQUE NOT NULL,
      created_at TIMESTAMPTZ DEFAULT NOW()
  );
  ```

---

### Phase 2: Spring Boot Core, Spring MVC & RESTful API Chuẩn
> [!info] Trọng tâm
> Nắm vững vòng đời HTTP Request trong Spring MVC và loại bỏ code lặp (`try-catch` trong Controller).

- [ ] **2.1. IoC Container & Dependency Injection**
  - Chuyển toàn bộ `@Autowired` trên field (như trong `UserApiController`) sang **Constructor Injection** (`private final`).
  - Phân biệt `@Component`, `@Service`, `@Repository`, `@Configuration`, `@Bean`.
- [ ] **2.2. Chuẩn hóa RESTful Controller**
  - Thiết kế đúng chuẩn HTTP Methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) & Status Codes (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`).
  - Thực hành `@PathVariable`, `@RequestParam` (filter/sort/paging), `@RequestBody` + `@Valid`.
- [ ] **2.3. Global Exception Handling (`exception/`)**
  - Tạo `@RestControllerAdvice` (`GlobalExceptionHandler`) để bắt `MethodArgumentNotValidException`, `ResourceNotFoundException`, `IllegalArgumentException` tại một nơi duy nhất.
  - Tạo wrapper chuẩn `ApiResponse<T>` và `PageResponse<T>` trong `common/`.

---

### Phase 3: Spring Data JPA, PostgreSQL & Flyway Migration
> [!info] Trọng tâm
> Chuyển hẳn dự án sang PostgreSQL, kiểm soát schema bằng SQL thuần qua Flyway và tối ưu truy vấn JPA.

- [ ] **3.1. Chuyển đổi cấu hình sang PostgreSQL**
  - Đổi dependency trong `pom.xml` từ `mysql-connector-j` sang `org.postgresql:postgresql`.
  - Tách cấu hình thành `application-dev.yml` và `application-prod.yml`, đọc thông tin nhạy cảm từ biến môi trường (`${DB_URL}`, `${DB_USER}`, `${DB_PASS}`).
- [ ] **3.2. Flyway Database Migration**
  - Thêm `flyway-core` và `flyway-database-postgresql` vào `pom.xml`.
  - Đổi `spring.jpa.hibernate.ddl-auto=validate`.
  - Tự viết tay file SQL trong `src/main/resources/db/migration/`:
    - `V1__init_tenants_users_roles.sql` (`tenants`, `tenant_api_keys`, `branches`, `suppliers`, `users`, `roles`, `user_roles`)
    - `V2__init_catalog_inventory_tables.sql` (`categories`, `brands`, `products`, `product_variants`, `product_images`, `branch_inventories`, `inventory_reservations`)
    - `V3__init_order_idempotency_tables.sql` (`carts`, `cart_items`, `addresses`, `orders`, `order_details`, `promotions`, `reviews`, `idempotency_keys`)
    - `V4__init_ocr_warranty_chat_audit.sql` (`ocr_templates`, `import_invoices`, `warranties`, `chat_sessions`, `chat_messages`, `webhook_delivery_logs`, `audit_logs`)
- [ ] **3.3. Spring Data JPA chuyên sâu**
  - Thiết kế đầy đủ Entity theo `docs/DATABASE_DESIGN.md` (gắn `tenant_id` trên mọi bảng nghiệp vụ).
  - Hiểu và xử lý **N+1 Query Problem** bằng `@EntityGraph` hoặc `JOIN FETCH`.
  - Viết phân trang & lọc động bằng `Pageable` + `JpaSpecificationExecutor`.
  - Áp dụng `@Transactional` + khóa bi quan (`SELECT ... FOR UPDATE`) cho luồng giữ chỗ `15 phút` và đặt hàng (kiểm tra `Idempotency-Key` → khóa tồn kho chi nhánh → trừ kho → tạo order snapshot → xóa giỏ hàng).

---

### Phase 4: Spring Security & JWT Authentication
> [!info] Trọng tâm
> Bảo vệ REST API theo chuẩn Stateless, phân quyền rõ ràng 7 vai trò (`ROLE_GUEST`, `ROLE_CUSTOMER`, `ROLE_CSKH`, `ROLE_WAREHOUSE_KEEPER`, `ROLE_ACCOUNTANT`, `ROLE_ADMIN`, `ROLE_SUPERADMIN`) và xác thực tích hợp `HMAC-SHA256`.

- [ ] **4.1. Hiểu kiến trúc Spring Security**
  - `SecurityFilterChain`, `AuthenticationManager`, `UserDetailsService`, `PasswordEncoder`.
- [ ] **4.2. Cài đặt JWT thủ công (`security/`)**
  - Tạo `JwtTokenProvider` (generate token, validate token, parse username/roles).
  - Viết `JwtAuthenticationFilter extends OncePerRequestFilter` đọc header `Authorization: Bearer <token>`.
  - Cấu hình `SessionCreationPolicy.STATELESS`.
- [ ] **4.3. Phân quyền (Authorization)**
  - Public: `GET /api/products/**`, `POST /api/auth/login`, `POST /api/auth/register`.
  - Customer: `/api/cart/**`, `/api/orders/**` (chỉ xem được đơn hàng của chính mình).
  - Admin: `POST/PUT/DELETE` trên `/api/products/**`, `/api/categories/**`, `/api/admin/**` (`@PreAuthorize("hasRole('ADMIN')")`).

---

### Phase 5: Testing Chuẩn Production
> [!info] Trọng tâm
> Đảm bảo logic nghiệp vụ chính xác tự động, không phụ thuộc test tay.

- [ ] **5.1. Unit Test (`unit/`)**
  - Dùng **JUnit 5** + **Mockito** test `CategoryServiceImpl`, `UserServiceImpl`, `OrderServiceImpl`.
- [ ] **5.2. Integration Test (`integration/`)**
  - Dùng `MockMvc` test API (HTTP status, JSON response, validation errors, 401/403).
  - Dùng **Testcontainers** (`org.testcontainers:postgresql`) để chạy test trên PostgreSQL thật trong Docker.

---

### Phase 6: Dockerize Ứng Dụng Java Thủ Công & Observability
> [!info] Trọng tâm
> Tự tay đóng gói file `.jar` thành Docker Image và kết nối với PostgreSQL container qua Docker CLI trước khi viết `docker-compose.yml`.

- [ ] **6.1. Viết `Dockerfile` (Multi-stage build)**
  ```dockerfile
  # Stage 1: Build JAR
  FROM maven:3.9.9-eclipse-temurin-27 AS build
  WORKDIR /app
  COPY pom.xml mvnw ./
  COPY .mvn .mvn
  RUN ./mvnw dependency:go-offline
  COPY src src
  RUN ./mvnw clean package -DskipTests

  # Stage 2: Runtime nhẹ, chạy với non-root user
  FROM eclipse-temurin:27-jre-alpine
  WORKDIR /app
  RUN addgroup -S spring && adduser -S spring -G spring
  USER spring:spring
  COPY --from=build /app/target/*.jar app.jar
  EXPOSE 8081
  ENTRYPOINT ["java", "-jar", "app.jar"]
  ```

- [ ] **6.2. Build & Chạy App Container kết nối PostgreSQL qua Docker CLI**
  ```bash
  docker build -t tech-store:1.0 .

  docker run -d \
    --name techstore-app \
    --network techstore-net \
    -p 8081:8081 \
    -e SPRING_PROFILES_ACTIVE=prod \
    -e DB_URL=jdbc:postgresql://techstore-pg:5432/tech_store \
    -e DB_USER=techstore_user \
    -e DB_PASS=secret_pass \
    tech-store:1.0

  docker logs -f techstore-app
  ```

- [ ] **6.3. Observability & Graceful Shutdown**
  - Bật `spring-boot-starter-actuator` (`/actuator/health/liveness`, `/actuator/health/readiness`, `/actuator/prometheus`).
  - Cấu hình `server.shutdown=graceful` trong `application-prod.yml`.
  - Sau khi chạy trơn tru bằng Docker CLI thủ công, gom cấu hình vào `docker-compose.yml`.

---

### Phase 7: Kubernetes (K8s) Thủ công bằng `kubectl`
> [!tip] Mục tiêu
> Hiểu cách triển khai `Tech-Store` lên Kubernetes cluster (Minikube / Kind / k3s) bằng tay qua `kubectl` và file YAML thuần, hiểu rõ Pod, Deployment, Service, StatefulSet, ConfigMap, Secret, Ingress và Probes.

- [ ] **7.1. Dựng Cluster Local & Làm quen `kubectl` CLI**
  ```bash
  # Khởi tạo cluster local (ví dụ với minikube hoặc kind)
  minikube start --driver=docker

  kubectl cluster-info
  kubectl get nodes
  kubectl create namespace tech-store
  ```

- [ ] **7.2. Cấu hình `ConfigMap` & `Secret` thủ công**
  - Tách cấu hình không nhạy cảm (`SPRING_PROFILES_ACTIVE=prod`, `SERVER_PORT=8081`) vào `k8s/configmap.yaml`.
  - Tách thông tin nhạy cảm (`DB_USER`, `DB_PASS`, `JWT_SECRET`) vào `k8s/secret.yaml` (base64).
  ```bash
  kubectl apply -f k8s/configmap.yaml -n tech-store
  kubectl apply -f k8s/secret.yaml -n tech-store
  ```

- [ ] **7.3. Triển khai PostgreSQL trên K8s (`StatefulSet` + `PVC`)**
  - Hiểu vì sao Database dùng `StatefulSet` + `PersistentVolumeClaim` (`PVC`) thay vì `Deployment` thông thường.
  - Tạo Service tên `techstore-pg` để Pod Java gọi qua DNS nội bộ: `jdbc:postgresql://techstore-pg:5432/tech_store`.

- [ ] **7.4. Triển khai Spring Boot App (`Deployment` + `Service` + `Ingress`)**
  - Viết `k8s/app-deployment.yaml` chuẩn Production:
    - `replicas: 2` (High Availability, zero-downtime).
    - `resources.requests` & `resources.limits` (CPU/Memory).
    - `livenessProbe` (`/actuator/health/liveness`) & `readinessProbe` (`/actuator/health/readiness`).
    - `strategy: RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`).
  - Viết `k8s/app-service.yaml` (`ClusterIP`) và `k8s/ingress.yaml` (routing HTTP + TLS).
  - Viết `k8s/hpa.yaml` (`HorizontalPodAutoscaler`) tự động scale số Pod khi CPU tăng.

- [ ] **7.5. Vận hành & Debug K8s bằng CLI**
  ```bash
  kubectl apply -f k8s/ -n tech-store
  kubectl get pods,svc,pvc,ingress -n tech-store
  kubectl logs -f deployment/techstore-app -n tech-store
  kubectl describe pod <pod-name> -n tech-store
  kubectl port-forward svc/techstore-app-svc 8081:8081 -n tech-store
  ```

---

## 📝 Nhật ký thực hành (Ghi chú cá nhân)
- **Ngày bắt đầu:** `2026-12-25`
- **Ghi chú lỗi gặp phải & cách xử lý:**
  - *Docker:* Khi kết nối từ container Java sang container Postgres, không dùng `localhost:5432` mà phải dùng `<tên_container_postgres>:5432` trong cùng Docker network.
  - *Kubernetes:* Trong K8s, các Pod giao tiếp qua **Service name** (VD: `techstore-pg:5432`), không dùng IP của Pod vì IP Pod thay đổi khi restart.
