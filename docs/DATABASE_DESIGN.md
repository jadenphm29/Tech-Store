# Database Design — TekoX (Multi-tenant ERP & E-commerce)

## Database Name
`tekox` *(Multi-tenant dùng chung schema với cột phân tách `tenant_id`)*

---

## 1. Nhóm Bảng Nền Tảng & Multi-tenant

### 1.1. `tenants`
Lưu thông tin công ty thuê hệ thống ERP (`SuperAdmin` quản lý)

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| code | VARCHAR(50) | UNIQUE, NOT NULL | Mã định danh tenant |
| name | VARCHAR(255) | NOT NULL | Tên công ty |
| status | ENUM | DEFAULT 'ACTIVE' | ACTIVE, SUSPENDED |
| created_at | TIMESTAMP | DEFAULT NOW() | |
| updated_at | TIMESTAMP | DEFAULT NOW() | |

### 1.2. `tenant_api_keys`
Quản lý kết nối Headless E-commerce ngoài (`Admin` công ty quản lý)

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| tenant_id | BIGINT | FK → tenants.id, NOT NULL | |
| api_key | VARCHAR(128) | UNIQUE, NOT NULL | Header `X-API-Key` |
| hmac_secret | VARCHAR(255) | NOT NULL | Bí mật ký `HMAC-SHA256` (mã hóa) |
| webhook_url | VARCHAR(500) | | Endpoint nhận cập nhật từ ERP |
| status | ENUM | DEFAULT 'ACTIVE' | ACTIVE, REVOKED |
| created_at | TIMESTAMP | DEFAULT NOW() | |

### 1.3. `branches`
Chi nhánh / Kho hàng của từng công ty

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| tenant_id | BIGINT | FK → tenants.id, NOT NULL | |
| code | VARCHAR(50) | NOT NULL | UNIQUE theo `tenant_id` |
| name | VARCHAR(255) | NOT NULL | |
| address | VARCHAR(255) | | |
| status | ENUM | DEFAULT 'ACTIVE' | ACTIVE, INACTIVE |

### 1.4. `suppliers`
Nhà cung cấp hàng hóa

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| tenant_id | BIGINT | FK → tenants.id, NOT NULL | |
| name | VARCHAR(255) | NOT NULL | |
| tax_code | VARCHAR(50) | | |
| phone | VARCHAR(20) | | |
| email | VARCHAR(255) | | |

---

## 2. Nhóm Bảng Người Dùng & Phân Quyền (RBAC)

### 2.1. `users`
| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| tenant_id | BIGINT | FK → tenants.id, NULLABLE | `NULL` chỉ dành cho `SuperAdmin` |
| branch_id | BIGINT | FK → branches.id, NULLABLE | Chi nhánh làm việc (nếu là nhân viên) |
| full_name | VARCHAR(255) | NOT NULL | |
| email | VARCHAR(255) | NOT NULL | UNIQUE theo `(tenant_id, email)` |
| password | VARCHAR(255) | NOT NULL | BCrypt |
| phone | VARCHAR(20) | | |
| status | ENUM | DEFAULT 'ACTIVE' | ACTIVE, INACTIVE |
| created_at | TIMESTAMP | DEFAULT NOW() | |
| updated_at | TIMESTAMP | DEFAULT NOW() | |

### 2.2. `roles` & `user_roles`
- `roles (id, name)`: `ROLE_GUEST`, `ROLE_CUSTOMER`, `ROLE_CSKH`, `ROLE_WAREHOUSE_KEEPER`, `ROLE_ACCOUNTANT`, `ROLE_ADMIN`, `ROLE_SUPERADMIN`
- `user_roles (user_id PK/FK, role_id PK/FK)`

---

## 3. Nhóm Bảng Sản Phẩm & Tồn Kho Theo Chi Nhánh

### 3.1. `categories`, `brands`, `products`, `product_variants`, `product_images`
Tất cả đều bổ sung cột `tenant_id BIGINT NOT NULL FK → tenants.id` để cô lập danh mục giữa các công ty:
- `categories (id, tenant_id, name, slug, description, status)`
- `brands (id, tenant_id, name, description, logo_url)`
- `products (id, tenant_id, name, slug, description, category_id, brand_id, thumbnail, warranty_months, status, created_at, updated_at)`
- `product_variants (id, tenant_id, product_id, sku, color, storage, ram, price, original_price, status)`
- `product_images (id, product_id, image_url, display_order)`

### 3.2. `branch_inventories`
Tồn kho thực tế theo từng chi nhánh (ERP Source of Truth)

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| tenant_id | BIGINT | FK → tenants.id, NOT NULL | |
| branch_id | BIGINT | FK → branches.id, NOT NULL | |
| variant_id | BIGINT | FK → product_variants.id, NOT NULL | UNIQUE `(branch_id, variant_id)` |
| available_quantity | INT | NOT NULL, DEFAULT 0 | Số lượng khả dụng để bán |
| reserved_quantity | INT | NOT NULL, DEFAULT 0 | Đang giữ chỗ (giỏ hàng / chờ thanh toán) |
| reorder_point | INT | NOT NULL, DEFAULT 5 | Ngưỡng cảnh báo đặt lại hàng |
| updated_at | TIMESTAMP | DEFAULT NOW() | |

### 3.3. `inventory_reservations`
Quản lý giữ chỗ tồn kho tối đa `15 phút` cho giỏ hàng & đơn chờ thanh toán

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| tenant_id | BIGINT | FK → tenants.id, NOT NULL | |
| branch_id | BIGINT | FK → branches.id, NOT NULL | |
| variant_id | BIGINT | FK → product_variants.id, NOT NULL | |
| cart_id | BIGINT | FK → carts.id, NULLABLE | |
| order_id | BIGINT | FK → orders.id, NULLABLE | |
| quantity | INT | NOT NULL | |
| status | ENUM | DEFAULT 'ACTIVE' | ACTIVE, CONVERTED, RELEASED |
| expires_at | TIMESTAMP | NOT NULL | `created_at + 15 phút` |

---

## 4. Nhóm Bảng Giỏ Hàng, Đơn Hàng & Idempotency

### 4.1. `carts`, `cart_items`, `addresses`, `promotions`, `reviews`
- `carts (id, tenant_id, user_id, created_at, updated_at)`
- `cart_items (id, cart_id, branch_id, variant_id, quantity)`
- `addresses (id, tenant_id, user_id, recipient_name, phone, address_line, ward, district, city, is_default)`
- `promotions (id, tenant_id, code, discount_type, discount_value, start_date, end_date, minimum_order_amount, usage_limit, status)`
- `reviews (id, tenant_id, user_id, product_id, rating, comment, created_at)`

### 4.2. `orders` & `order_details`
- `orders`:
  - `id BIGINT PK`, `tenant_id BIGINT FK`, `branch_id BIGINT FK`, `user_id BIGINT FK (NULLABLE cho khách web ngoài)`, `address_id BIGINT FK`
  - `order_code VARCHAR(50) UNIQUE`, `source_channel ENUM('STOREFRONT', 'EXTERNAL_API')`
  - `total_amount DECIMAL(12,2)`, `shipping_fee DECIMAL(12,2)`, `discount_amount DECIMAL(12,2)`, `final_amount DECIMAL(12,2)`
  - `payment_method ENUM('COD', 'BANK_TRANSFER')`, `payment_status ENUM('PENDING', 'PAID', 'FAILED')`
  - `order_status ENUM('CREATED', 'PENDING', 'PAID', 'SHIPPING', 'COMPLETED', 'CANCELLED', 'RETURNED')`
  - `payment_expires_at TIMESTAMP` *(Hạn thanh toán `15 phút` cho đơn `PENDING`)*
  - `created_at`, `updated_at`
- `order_details (id, order_id, variant_id, product_name_snapshot, sku_snapshot, unit_price, quantity, subtotal)`

### 4.3. `idempotency_keys`
Chống xử lý trùng lặp khi nhận 2 request giống nhau (`Idempotency-Key`)

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| id | BIGINT | PK, AUTO_INCREMENT | |
| tenant_id | BIGINT | FK → tenants.id, NOT NULL | |
| idempotency_key | VARCHAR(128) | NOT NULL | UNIQUE `(tenant_id, endpoint, idempotency_key)` |
| endpoint | VARCHAR(255) | NOT NULL | |
| response_status | INT | NOT NULL | |
| response_body | JSON | | Trả lại cho request trùng lặp |
| expires_at | TIMESTAMP | NOT NULL | |

---

## 5. Nhóm Bảng OCR Nhập Kho, Bảo Hành, AI Chat & Truy Vết

- `ocr_templates (id, tenant_id, name, field_mapping_json, status)` — Mẫu bóc tách hóa đơn cho Thủ kho
- `import_invoices (id, tenant_id, branch_id, supplier_id, created_by, reconciled_by, file_url, raw_ocr_json, confirmed_json, total_amount, status, reject_reason, created_at)` — Trạng thái: `DRAFT`, `CONFIRMED`, `PENDING_RECONCILE`, `RECONCILED`, `REJECTED`
- `warranties (id, tenant_id, order_detail_id, serial_number, customer_id, start_date, end_date, status)` — Tra cứu hạn bảo hành
- `chat_sessions (id, tenant_id, customer_id, assigned_cskh_id, status, context_summary, created_at)` — Trạng thái: `AI_ACTIVE`, `HANDOFF_CSKH`, `CLOSED`
- `chat_messages (id, session_id, sender_type, content, attachment_url, created_at)` — `sender_type`: `GUEST`, `CUSTOMER`, `AI_AGENT`, `CSKH`
- `webhook_delivery_logs (id, tenant_id, event_type, target_url, payload_json, attempt_count, http_status, error_message, next_retry_at, status)`
- `audit_logs (id, tenant_id, actor_id, actor_role, action, entity_type, entity_id, old_value_json, new_value_json, created_at)`

---

## ERD — Entity Relationship Diagram

```mermaid
erDiagram
    TENANTS ||--o{ TENANT_API_KEYS : configures
    TENANTS ||--o{ BRANCHES : operates
    TENANTS ||--o{ USERS : employs_or_serves
    TENANTS ||--o{ PRODUCTS : owns
    TENANTS ||--o{ ORDERS : receives
    TENANTS ||--o{ IMPORT_INVOICES : records
    TENANTS ||--o{ AUDIT_LOGS : tracks

    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : maps
    USERS ||--o{ CARTS : owns
    USERS ||--o{ ORDERS : places
    USERS ||--o{ CHAT_SESSIONS : starts

    CATEGORIES ||--o{ PRODUCTS : contains
    BRANDS ||--o{ PRODUCTS : manufactures
    PRODUCTS ||--o{ PRODUCT_VARIANTS : has
    BRANCHES ||--o{ BRANCH_INVENTORIES : stocks
    PRODUCT_VARIANTS ||--o{ BRANCH_INVENTORIES : tracked_in
    BRANCHES ||--o{ INVENTORY_RESERVATIONS : reserves
    PRODUCT_VARIANTS ||--o{ INVENTORY_RESERVATIONS : locked_by

    CARTS ||--o{ CART_ITEMS : contains
    ORDERS ||--o{ ORDER_DETAILS : contains
    ORDER_DETAILS ||--o{ WARRANTIES : covers
    SUPPLIERS ||--o{ IMPORT_INVOICES : issues
    BRANCHES ||--o{ IMPORT_INVOICES : receives
```

---

## Ràng Buộc & Nguyên Tắc Thiết Kế Chính

1. **Cô lập Multi-tenant:** Mọi bảng nghiệp vụ có `tenant_id` (kèm composite index bắt đầu bằng `tenant_id`).
2. **Tiền tệ chính xác:** Dùng `DECIMAL(12,2)`, không dùng `FLOAT/DOUBLE`.
3. **Khóa tồn kho nguyên tử:** Dùng `SELECT ... FOR UPDATE` hoặc cập nhật có điều kiện trên `branch_inventories` khi giữ chỗ/trừ kho.
4. **Snapshot lịch sử:** `order_details` lưu snapshot tên, SKU, đơn giá tại thời điểm đặt hàng; không xóa cứng đơn hàng hoặc `audit_logs`.
5. **Giải phóng giữ chỗ & Hết hạn thanh toán:** Scheduler quét `inventory_reservations.expires_at` và `orders.payment_expires_at` (`15 phút`) để hoàn `reserved_quantity` về `available_quantity`.
