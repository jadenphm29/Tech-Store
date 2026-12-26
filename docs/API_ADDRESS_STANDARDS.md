# Quy chuẩn API Address & Endpoint — TekoX

Tài liệu quy định chuẩn đặt địa chỉ API (URL/URI), phân nhóm route theo 7 vai trò, versioning, headers bảo mật và định dạng phản hồi cho toàn bộ hệ thống **TekoX (Multi-tenant ERP & E-commerce)**.

---

## 1. Cấu trúc Base URL & Versioning

```text
https://{domain}/api/v{major}/{scope}/{resource}
```

- **Môi trường:**
  - Local Dev: `http://localhost:8081/api/v1/...`
  - Staging: `https://staging-api.tekox.vn/api/v1/...`
  - Production: `https://api.tekox.vn/api/v1/...`
- **Versioning:** Dùng URI versioning (`/api/v1/...`). Chỉ tăng lên `/api/v2/...` khi có breaking change (thay đổi/xóa field bắt buộc hoặc đổi cấu trúc response).

---

## 2. Quy tắc đặt tên URI (Naming Conventions)

1. **Chữ thường & `kebab-case`:** Dùng chữ thường và dấu gạch ngang `-` (VD: `/api/v1/erp/warehouse/import-invoices`, không dùng `camelCase` hay `snake_case` trên URL).
2. **Danh từ số nhiều cho tài nguyên:** VD: `/products`, `/orders`, `/branches`, `/tenants`, `/warranties`.
3. **Không đặt động từ trong URI thông thường:** Dùng HTTP Method để thể hiện hành động (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
   - *Ngoại lệ (Action sub-resource):* Chỉ dùng động từ ở cuối path cho chuyển đổi trạng thái nghiệp vụ rõ ràng, VD:
     - `POST /api/v1/customer/orders/{orderId}/cancel`
     - `POST /api/v1/erp/warehouse/import-invoices/{invoiceId}/confirm`
     - `POST /api/v1/erp/accounting/import-invoices/{invoiceId}/reconcile`
     - `POST /api/v1/chat/sessions/{sessionId}/handoff`
4. **Không có dấu `/` ở cuối (No trailing slash):** Dùng `/api/v1/public/products`, không dùng `/api/v1/public/products/`.
5. **Lồng tối đa 2 cấp:** VD: `/api/v1/public/products/{productId}/variants` hoặc `/api/v1/erp/admin/branches/{branchId}/inventories`.
6. **Lọc, tìm kiếm, phân trang qua Query Params:**
   - `GET /api/v1/public/products?category=laptop&branchId=2&minPrice=10000000&page=0&size=20&sort=price,asc`

---

## 3. Phân nhóm Route theo Vai trò & Kênh truy cập (`Scope`)

| Scope Prefix | Đối tượng sử dụng | Yêu cầu xác thực | Mục đích chính |
| :--- | :--- | :--- | :--- |
| `/api/v1/auth/**` | Tất cả | Public / JWT | Đăng ký, đăng nhập, refresh token, đổi mật khẩu |
| `/api/v1/public/**` | `Guest`, `Customer` | Public (`X-Tenant-Code`) | Xem sản phẩm, giá, tồn kho theo chi nhánh, chính sách |
| `/api/v1/customer/**` | `Customer` | JWT (`ROLE_CUSTOMER`) | Giỏ hàng (giữ chỗ 15p), địa chỉ, đặt đơn, bảo hành/đổi trả |
| `/api/v1/chat/**` | `Guest`, `Customer`, `CSKH` | Public/JWT + `CSKH` | AI Agent, tìm ảnh tương đồng, OCR hóa đơn bảo hành, handoff CSKH |
| `/api/v1/erp/cskh/**` | `CSKH` | JWT (`ROLE_CSKH`) | Tiếp nhận phiên chat `HANDOFF_CSKH`, xem hồ sơ & lịch sử khách |
| `/api/v1/erp/warehouse/**` | `Thủ kho` | JWT (`ROLE_WAREHOUSE_KEEPER`) | Cập nhật tồn kho, upload OCR hóa đơn nhập, xác nhận nhập kho |
| `/api/v1/erp/accounting/**` | `Kế toán` | JWT (`ROLE_ACCOUNTANT`) | Đối soát hóa đơn nhập, báo cáo doanh thu tháng, sức khỏe tài chính |
| `/api/v1/erp/admin/**` | `Admin` (Công ty) | JWT (`ROLE_ADMIN`) | CRUD nhân viên, chi nhánh, NCC, sản phẩm, đơn hàng, CSV, API Key/Webhook |
| `/api/v1/integrations/**` | Web E-commerce ngoài | `X-API-Key` + `HMAC-SHA256` | Đồng bộ đơn hàng, giữ tồn kho, tra bảo hành từ web ngoài về ERP |
| `/api/v1/platform/**` | `SuperAdmin` | JWT (`ROLE_SUPERADMIN`) | CRUD `tenants`, cấp Admin công ty, xem system health *(không có route dữ liệu nội bộ tenant)* |
| `/actuator/health/**` | Infra / K8s | Internal network | `liveness` & `readiness` probes |

---

## 4. Quy chuẩn Headers bắt buộc & Bảo mật

### 4.1. API nội bộ & Storefront
- `Authorization: Bearer <access_token>` (JWT chứa `userId`, `tenantId`, `roles`).
- `X-Tenant-Code: <tenant_code>` (dùng cho các endpoint `/api/v1/public/**` và `/api/v1/auth/login` khi chưa có JWT).
- `Idempotency-Key: <uuid-v4>` — **Bắt buộc** với các request tạo đơn / giữ chỗ / thanh toán (`POST /api/v1/customer/orders`, `POST /api/v1/integrations/orders`) để đảm bảo 2 request giống nhau chỉ xử lý 1 lần.

### 4.2. API Tích hợp Web ngoài (`/api/v1/integrations/**`) & Webhook
- `X-API-Key: <tenant_api_key>` — Định danh công ty thuê.
- `X-Timestamp: <unix_epoch_seconds>` — Chống replay attack (chỉ hợp lệ trong cửa sổ `±5 phút`).
- `X-Signature: <hex_hmac_sha256>` — Chữ ký tính theo công thức:
  ```text
  HMAC_SHA256(hmac_secret, "{X-Timestamp}.{HTTP_METHOD}.{REQUEST_PATH}.{RAW_BODY}")
  ```
- `Idempotency-Key: <uuid-v4>` — Bắt buộc cho `POST /api/v1/integrations/orders`.

---

## 5. Chuẩn HTTP Status Codes & Response Envelope

### 5.1. HTTP Status Codes chuẩn
| Code | Ý nghĩa & Tình huống áp dụng tại TekoX |
| :---: | :--- |
| `200 OK` | Truy vấn, cập nhật, hoặc request trùng `Idempotency-Key` trả lại kết quả cũ |
| `201 Created` | Tạo mới tài nguyên thành công (đơn hàng, sản phẩm, tenant, phiếu nhập) |
| `204 No Content` | Xóa thành công không cần body |
| `400 Bad Request` | Lỗi validation đầu vào, thiếu `Idempotency-Key`, file OCR sai định dạng/quá `10 MB` |
| `401 Unauthorized` | Thiếu/sai JWT, sai `X-API-Key`, sai chữ ký `X-Signature`, hoặc `X-Timestamp` quá hạn `±5 phút` |
| `403 Forbidden` | Sai vai trò RBAC hoặc cố truy cập dữ liệu khác `tenant_id` |
| `404 Not Found` | Không tìm thấy tài nguyên thuộc `tenant_id` hiện tại |
| `409 Conflict` | Hết tồn kho chi nhánh khi đặt hàng (race condition), xung đột chuyển trạng thái đơn |
| `429 Too Many Requests` | Vượt rate limit (AI Chat hoặc Integration API) |
| `504 Gateway Timeout` | AI Agent / OCR xử lý quá ngưỡng timeout |

### 5.2. Cấu trúc JSON Response thống nhất
```json
{
  "success": true,
  "code": "OK",
  "message": "Thành công",
  "data": {},
  "timestamp": "2026-12-27T00:00:00+07:00",
  "traceId": "req-8f3a12c9"
}
```
*(Với danh sách phân trang, `data` dùng cấu trúc `PageResponse<T>`: `{ items, page, size, totalElements, totalPages }`.)*

---

## 6. Checklist rà soát trước khi thêm API mới

- [ ] URL đã đúng prefix `/api/v1/{scope}/...`, chữ thường, `kebab-case`, không có trailing slash chưa?
- [ ] Endpoint đã kiểm tra `tenant_id` (từ JWT hoặc `X-API-Key`) để chống rò rỉ dữ liệu cross-tenant chưa?
- [ ] Endpoint `SuperAdmin` (`/api/v1/platform/**`) đã đảm bảo **không** lộ dữ liệu nhân viên/đơn hàng của tenant chưa?
- [ ] Các API tạo đơn/trừ kho đã bắt buộc `Idempotency-Key` chưa?
- [ ] Các API `/api/v1/integrations/**` đã kiểm tra `X-Signature` (`HMAC-SHA256`) và `X-Timestamp` chưa?
