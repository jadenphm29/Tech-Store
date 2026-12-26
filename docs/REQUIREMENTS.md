# TekoX — Requirements

Tài liệu đặc tả yêu cầu chức năng và quy tắc nghiệp vụ cho nền tảng **TekoX (Multi-tenant ERP & E-commerce)**, đồng bộ với [Brief](01-product/brief.md) và [PRD](01-product/prd.md).

---

## 1. Chức Năng Khách Hàng & Truy Cập Công Khai (`Guest` / `Customer`)

### Sản phẩm & Tồn kho theo chi nhánh (`Guest` & `Customer`)
- Xem trang chủ, danh sách và chi tiết sản phẩm (đồ điện tử: điện thoại, laptop, phụ kiện)
- Tìm kiếm, lọc theo danh mục, thương hiệu, khoảng giá, sắp xếp và phân trang
- Xem giá bán và **tồn kho khả dụng theo từng chi nhánh**
- Tìm kiếm sản phẩm tương đồng bằng hình ảnh qua AI Agent

### Xác thực, Tài khoản & Địa chỉ (`Customer`)
- Đăng ký, đăng nhập, đăng xuất, cập nhật hồ sơ, đổi mật khẩu
- CRUD địa chỉ giao hàng, đặt địa chỉ mặc định

### Giỏ Hàng & Giữ Chỗ (`Customer`)
- Thêm sản phẩm vào giỏ, cập nhật số lượng, xóa sản phẩm, tính tổng tiền
- **Giữ chỗ tồn kho tối đa `15 phút`** trong giỏ hàng (kèm đếm ngược; hết 15 phút tự động nhả tồn kho)

### Đơn Hàng, Bảo Hành & AI Agent (`Customer`)
- Đặt hàng, chờ thanh toán tối đa **`15 phút`** (COD, Chuyển khoản; quá hạn tự hủy và hoàn kho)
- Xem lịch sử đơn hàng, chi tiết đơn hàng, theo dõi vòng đời trạng thái (`CREATED` → `PENDING` → `PAID` → `SHIPPING` → `COMPLETED` / `CANCELLED` / `RETURNED`)
- Gửi yêu cầu bảo hành/đổi trả kèm ảnh/PDF hóa đơn để AI Agent (`PyMuPDF` / `OCR`) tra cứu ngày mua, nhân viên hỗ trợ và hạn bảo hành
- Trò chuyện với AI Agent hoặc yêu cầu chuyển tiếp sang **CSKH**

---

## 2. Chức Năng Vận Hành Nội Bộ Công Ty (Theo Tenant)

### Nhân viên CSKH (`CSKH`)
- Tiếp nhận phiên chat chuyển tiếp từ AI Agent (`HANDOFF_CSKH`)
- Xem đầy đủ lịch sử hội thoại trước đó, thông tin khách hàng, lịch sử đơn hàng, lịch sử bảo hành và kết quả OCR hóa đơn khách gửi

### Thủ kho (`Warehouse Keeper`)
- Xem và cập nhật tồn kho theo chi nhánh
- Tải lên ảnh/PDF hóa đơn nhập hàng để **Document Router (`PyMuPDF` / `OCR`)** trích xuất dữ liệu theo template ở trạng thái nháp (`DRAFT`)
- Đối chiếu ảnh gốc và form dữ liệu, chỉnh sửa và bấm **Xác nhận nhập kho (`CONFIRMED`)** để cộng tồn kho và gửi sang Kế toán
- Nhận cảnh báo tự động khi sản phẩm chạm ngưỡng đặt lại (`reorder_point`) để báo Admin

### Kế toán (`Accountant`)
- Xem danh sách hóa đơn nhập từ Thủ kho (`PENDING_RECONCILE`)
- Đối soát chênh lệch, duyệt (`RECONCILED`) hoặc từ chối kèm lý do bắt buộc (`REJECTED`)
- Theo dõi doanh thu tháng, giá trị nhập/xuất và báo cáo sức khỏe tài chính công ty

### Quản trị Công ty (`Admin`)
- Quản lý nhân viên, phân quyền nội bộ, chi nhánh, nhà cung cấp
- CRUD sản phẩm, danh mục, thương hiệu, biến thể (SKU), hình ảnh và template OCR
- Quản lý vòng đời đơn hàng, xử lý hủy/hoàn đơn (hoàn tồn kho về đúng chi nhánh)
- Xuất báo cáo CSV chuẩn UTF-8 (có BOM) cho đơn hàng, tồn kho, doanh thu
- Quản lý **API Key**, Secret ký `HMAC-SHA256`, cấu hình **Webhook URL** và xem `webhook_delivery_logs`

---

## 3. Chức Năng Quản Trị Nền Tảng (`SuperAdmin`)
- CRUD công ty thuê (`tenants`) và cấp/khóa tài khoản `Admin` đầu tiên của từng công ty
- Giám sát sức khỏe hệ thống (system health, lỗi đồng bộ, trạng thái dịch vụ)
- **Ràng buộc bảo mật:** Không truy cập dữ liệu nhân viên, đơn hàng, tồn kho hay nghiệp vụ nội bộ của từng tenant

---

## 4. Tích Hợp E-commerce Ngoài (Headless / Connector)
- Cung cấp REST API chuẩn (`POST /api/v1/integrations/orders`, tra cứu tồn kho/bảo hành) cho website E-commerce có sẵn của công ty
- Bắn **Webhook** cập nhật tồn kho và trạng thái đơn hàng từ ERP về web ngoài (kèm retry exponential backoff tối đa 5 lần)
- Cung cấp **AI Chat Widget** (JS snippet) nhúng trực tiếp vào web ngoài

---

## 5. Quy Tắc Nghiệp Vụ (Business Rules)

1. **Cô lập dữ liệu Multi-tenant:** Mọi truy vấn và thao tác nghiệp vụ đều gắn `tenant_id`; tuyệt đối không rò rỉ dữ liệu chéo giữa các công ty.
2. **ERP là Source of Truth:** Tồn kho thực tế theo chi nhánh, giá bán, chứng từ nhập/xuất, trạng thái đơn và bảo hành luôn lấy chuẩn từ TekoX ERP; luôn snapshot giá/tên/SKU tại thời điểm đặt hàng.
3. **Giữ chỗ & Hết hạn `15 phút`:** Giỏ hàng giữ chỗ tối đa `15 phút`; đơn `PENDING` chờ thanh toán tối đa `15 phút` — quá hạn hệ thống tự động hủy và hoàn tồn kho.
4. **Chống xung đột đồng thời (Race Condition):** Sử dụng khóa bi quan (`SELECT ... FOR UPDATE`) hoặc cập nhật nguyên tử (`available >= qty`) khi trừ/giữ tồn kho; request đến sau nhận `409 Conflict`.
5. **Chống trùng lặp (Idempotency):** Mọi request tạo đơn / trừ kho bắt buộc có `Idempotency-Key` (theo `tenant_id + endpoint + key`); 2 request giống nhau chỉ thực thi 1 lần.
6. **Xác thực chữ ký số (`HMAC-SHA256`):** Request tích hợp từ web ngoài và Webhook từ ERP gửi ra phải kèm `X-Signature` (`HMAC-SHA256`) và `X-Timestamp` (chống replay attack trong cửa sổ `±5 phút`).
7. **Deterministic trước – AI hỗ trợ sau:** Dữ liệu bóc tách từ OCR chỉ ở trạng thái nháp, bắt buộc có người dùng xác nhận trước khi ghi sổ tồn kho/kế toán. Mọi thao tác nhạy cảm đều ghi **Audit Log** bất biến.
