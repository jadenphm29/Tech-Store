# PRD (Product Requirements Document) — TekoX

## 1. Bối cảnh và mục tiêu

- **Bối cảnh:** TekoX là nền tảng **ERP SaaS đa công ty (Multi-tenant)** tích hợp linh hoạt với **E-commerce**, phục vụ các doanh nghiệp bán lẻ (trọng tâm phiên bản đầu là ngành hàng đồ điện tử: điện thoại, laptop, phụ kiện theo chi nhánh). Doanh nghiệp thuê ERP có thể dùng Storefront E-commerce của TekoX hoặc kết nối website E-commerce có sẵn qua REST API, Webhook và AI Chat Widget nhúng.
- **Mục tiêu phiên bản MVP:**
  - Cô lập dữ liệu hoàn toàn giữa các công ty thuê (tenant), phân quyền chặt chẽ theo 7 vai trò.
  - Đảm bảo **TekoX ERP là Source of Truth** cho tồn kho thực tế theo chi nhánh, chứng từ nhập/xuất, trạng thái đơn hàng và bảo hành.
  - Tự động hóa tối đa thao tác thủ công bằng **AI Agent** (tư vấn mua sắm, tra tồn kho chi nhánh, tra cứu hóa đơn/bảo hành từ ảnh khách gửi, tìm sản phẩm tương đồng theo ảnh, chuyển tiếp CSKH) và **Document Routing + OCR** (nhập kho theo template cho thủ kho).
- **Ngoài phạm vi MVP:** Xem chi tiết tại [Brief — Mục 5](brief.md#5-ngoài-phạm-vi-mvp) (chưa làm plugin riêng cho từng nền tảng bên thứ 3, chưa custom schema theo từng tenant, chưa tích hợp cổng thanh toán thật/hóa đơn điện tử thuế, chưa làm mobile app).

## 2. Người dùng và quyền hạn

| Vai trò | Trách nhiệm và quyền |
| :---: | :--- |
| **Guest** | Xem danh mục, giá sản phẩm, tồn kho khả dụng theo chi nhánh, thông tin bảo hành; trò chuyện với AI Agent / gửi yêu cầu gặp CSKH. |
| **Customer** | Đăng ký/đăng nhập, quản lý giỏ hàng, đặt hàng, xem lịch sử đơn, gửi yêu cầu bảo hành/đổi trả (kèm ảnh hóa đơn), chat với AI Agent/CSKH. |
| **CSKH** | Nhận các phiên hội thoại chuyển tiếp từ AI Agent; xem hồ sơ khách hàng, lịch sử mua hàng/bảo hành, kết quả OCR hóa đơn khách gửi để phản hồi trực tiếp. |
| **Thủ kho** | Quản lý nhập/xuất tồn kho theo chi nhánh; tải lên hóa đơn nhập để OCR bóc tách theo template, kiểm tra/chỉnh sửa và xác nhận nhập kho; nhận cảnh báo hàng chạm ngưỡng đặt lại (`reorder_point`) để báo Admin. |
| **Kế toán** | Xem và đối soát hóa đơn nhập do thủ kho gửi; theo dõi doanh thu tháng, công nợ/giá trị nhập-xuất và xuất báo cáo tài chính/vận hành của công ty. |
| **Admin (Công ty)** | Quản trị toàn bộ dữ liệu trong phạm vi công ty: nhân viên, phân quyền, chi nhánh, nhà cung cấp, template OCR, mã hàng, vòng đời đơn hàng, xuất CSV báo cáo và quản lý API Key / Webhook tích hợp web ngoài. |
| **SuperAdmin** | Quản trị toàn hệ thống: theo dõi system health, CRUD công ty thuê (tenant) và tài khoản Admin công ty; **không** được xem dữ liệu nhân viên, đơn hàng hay nghiệp vụ nội bộ của từng công ty. |

## 3. User stories và tiêu chí nghiệm thu

| Mã | Ưu tiên | Nhu cầu | Điều kiện nghiệm thu |
| :---: | :---: | :--- | :--- |
| **US-01** | P0 | Là **SuperAdmin**, tôi muốn tạo/khóa công ty thuê và cấp tài khoản Admin đầu tiên mà không thấy dữ liệu nội bộ của họ. | Tạo tenant mới sinh `tenant_id` riêng; mọi truy vấn của nhân viên chỉ trả dữ liệu thuộc `tenant_id` đó; SuperAdmin không có endpoint xem danh sách nhân viên/đơn hàng của tenant. |
| **US-02** | P0 | Là **Customer / Guest**, tôi muốn hỏi AI Agent về sản phẩm, tồn kho tại chi nhánh, chính sách đổi trả hoặc tìm sản phẩm tương đồng bằng ảnh. | Agent trả lời đúng tồn kho từ ERP theo chi nhánh, gợi ý sản phẩm tương đồng khi gửi ảnh, phản hồi ≤ 3 giây và hiển thị nút chuyển CSKH khi không giải quyết được. |
| **US-03** | P0 | Là **Customer**, tôi muốn gửi ảnh/PDF hóa đơn cho Agent để tra cứu nhanh ngày mua, nhân viên hỗ trợ và hạn bảo hành. | Hệ thống phân loại file (`PyMuPDF` cho PDF text, `OCR` cho ảnh/scan), trích xuất mã hóa đơn/serial, đối chiếu DB và trả về đúng thông tin đơn hàng & thời hạn bảo hành. |
| **US-04** | P0 | Là **Customer / Web ngoài**, tôi muốn đặt hàng từ Storefront TekoX hoặc qua API tích hợp để đơn được đồng bộ về ERP và giữ tồn kho. | Giữ chỗ giỏ hàng tối đa `15 phút`; tạo đơn `PENDING` chờ thanh toán tối đa `15 phút` (quá hạn tự hủy & nhả kho); 2 request trùng `Idempotency-Key` chỉ xử lý 1; request tích hợp bắt buộc hợp lệ chữ ký `HMAC-SHA256`; đồng bộ `< 2 giây`. |
| **US-05** | P0 | Là **Thủ kho**, tôi muốn upload hóa đơn nhập hàng để OCR điền sẵn vào template và xác nhận nhập kho. | OCR bóc tách các trường chính (NCC, mã hàng, số lượng, đơn giá, ngày) ≥ 90% độ chính xác; dữ liệu ở trạng thái nháp cho phép Thủ kho sửa trước khi bấm "Xác nhận nhập kho" và chuyển Kế toán đối soát. |
| **US-06** | P1 | Là **Thủ kho / Admin**, tôi muốn hệ thống tự cảnh báo khi tồn kho sản phẩm xuống dưới ngưỡng đặt lại. | Khi tồn kho ≤ `reorder_point` sau giao dịch xuất/bán, hệ thống tự động tạo thông báo cho Thủ kho và Admin trong vòng 1 phút. |
| **US-07** | P1 | Là **CSKH**, tôi muốn tiếp nhận cuộc hội thoại từ AI Agent kèm toàn bộ lịch sử chat và thông tin khách hàng. | Khi bấm chuyển CSKH, phiên chat đổi trạng thái sang `HANDOFF_CSKH`, hiển thị đầy đủ lịch sử hội thoại, thông tin khách và lịch sử đơn/bảo hành trên màn hình CSKH. |
| **US-08** | P1 | Là **Kế toán / Admin**, tôi muốn đối soát hóa đơn nhập, theo dõi doanh thu tháng và xuất báo cáo CSV. | Kế toán duyệt/từ chối hóa đơn nhập từ Thủ kho; Admin xuất được file CSV đơn hàng/tồn kho/doanh thu đúng dữ liệu theo bộ lọc thời gian và chi nhánh. |

## 4. Luồng chính và trạng thái

### 4.1. Vòng đời đơn hàng (Order State Machine) & Cơ chế giữ chỗ
`CREATED` → `PENDING` *(giữ chỗ chờ thanh toán tối đa 15 phút)* → `PAID` → `SHIPPING` → `COMPLETED`  
*(Nhánh ngoại lệ: `CREATED` / `PENDING` → `CANCELLED` khi khách hủy hoặc quá hạn 15 phút chưa thanh toán; `COMPLETED` → `RETURNED`)*

- **Giữ chỗ giỏ hàng (Cart Reservation):** Sản phẩm trong giỏ hàng được giữ chỗ tồn kho tối đa **15 phút** (kèm đồng hồ đếm ngược). Hết 15 phút không checkout, hệ thống tự động giải phóng số lượng giữ chỗ về tồn kho khả dụng.
- **Chờ thanh toán (Payment Timeout):** Đơn ở trạng thái `PENDING` có hạn thanh toán **15 phút**. Quá hạn chưa nhận xác nhận thanh toán, job tự động chuyển đơn sang `CANCELLED` và hoàn tồn kho.

### 4.2. Luồng xử lý tài liệu & OCR nhập kho
1. Người dùng tải lên tài liệu (Ảnh / PDF).
2. **Document Router** kiểm tra định dạng & lớp văn bản: PDF có text → dùng `PyMuPDF`; ảnh hoặc PDF scan → dùng `OCR`.
3. Trích xuất trường dữ liệu theo template → lưu bản **Nháp (`DRAFT`)**.
4. **Thủ kho** kiểm tra/chỉnh sửa → bấm **Xác nhận (`CONFIRMED`)** → hệ thống cộng tồn kho (deterministic) và đẩy sang **Kế toán** ở trạng thái `PENDING_RECONCILE` → Kế toán duyệt (`RECONCILED`) hoặc trả lại (`REJECTED`).

### 4.3. Luồng tích hợp E-commerce ngoài (Headless / Connector)
- Web ngoài gọi `POST /api/v1/integrations/orders` kèm `X-API-Key`, `Idempotency-Key`, `X-Timestamp` và chữ ký **`X-Signature` (HMAC-SHA256)** ký bằng secret của tenant → ERP xác thực chữ ký & chống replay (`X-Timestamp` lệch quá 5 phút bị từ chối), kiểm tra `Idempotency-Key`, trừ tồn kho atomic và giữ hàng → bắn **Webhook** (kèm chữ ký `X-Signature` của ERP) cập nhật tồn kho mới & trạng thái đơn về lại web ngoài.

### Điều kiện chuyển trạng thái / bàn giao

| Kết quả kiểm tra | Ví dụ và xử lý |
| :---: | :--- |
| **Lỗi chặn** | Hết tồn kho tại chi nhánh khi đặt đơn; sai/thiếu `X-API-Key`, sai chữ ký `X-Signature` hoặc `X-Timestamp` quá hạn; thiếu/sai `tenant_id`; file upload sai định dạng hoặc vượt dung lượng; hóa đơn OCR thiếu mã hàng/số lượng âm → **Chặn thao tác**, trả mã lỗi rõ ràng, không ghi DB. |
| **Lưu ý vẫn được tiếp tục** | OCR đọc mờ 1-2 trường (confidence < ngưỡng cảnh báo); sản phẩm chạm ngưỡng `reorder_point` sau khi trừ kho → **Cho phép đi tiếp**, đánh dấu highlight vàng để Thủ kho kiểm tra tay hoặc gửi cảnh báo bổ sung hàng. |
| **Hợp lệ theo tình huống** | AI Agent không chắc chắn hoặc khách yêu cầu gặp người thật → Bàn giao sang `HANDOFF_CSKH` kèm ngữ cảnh; khách gửi hóa đơn hợp lệ trong hạn bảo hành → Mở phiếu tiếp nhận bảo hành. |

## 5. Điểm xác nhận và xử lý ngoại lệ

| Thao tác | Điều người dùng cần thấy |
| :--- | :--- |
| **Thủ kho xác nhận phiếu OCR** | Màn hình đối chiếu song song (ảnh hóa đơn gốc bên trái – form dữ liệu OCR bên phải), tô sáng các trường có độ tin cậy thấp, nút "Xác nhận nhập kho" chỉ kích hoạt sau khi đủ trường bắt buộc. |
| **Kế toán đối soát hóa đơn** | Chi tiết chênh lệch (nếu có) giữa phiếu nhập kho và hóa đơn NCC; nút "Duyệt" hoặc "Yêu cầu sửa" kèm ô nhập lý do bắt buộc khi từ chối. |
| **Chuyển tiếp AI Agent → CSKH** | Khách hàng thấy thông báo *"Đang kết nối nhân viên hỗ trợ..."*; CSKH thấy thẻ tóm tắt ngữ cảnh (ý định khách, mã đơn/sản phẩm liên quan, lịch sử mua). |
| **Cập nhật trạng thái đơn hàng** | Hộp thoại xác nhận trước khi hủy đơn (`CANCELLED`) hoặc hoàn trả (`RETURNED`), tự động hoàn lại tồn kho về chi nhánh tương ứng nếu đơn chưa xuất kho/đã nhận hàng hoàn. |

## 6. Xử lý lỗi và giới hạn

| Tình huống | Hành vi |
| :--- | :--- |
| **AI Agent / LLM timeout hoặc lỗi API** | Timeout sau 8 giây; tự động fallback sang thông báo xin lỗi ngắn gọn và hiển thị ngay nút chuyển sang **CSKH** hoặc form để lại lời nhắn. |
| **OCR không đọc được ảnh (mờ, lóa, sai template)** | Trả thông báo *"Không thể nhận diện tự động hóa đơn"*, cho phép tải lại ảnh khác hoặc chuyển sang nhập liệu thủ công theo form. |
| **2 khách đặt cùng 1 sản phẩm cuối (Race condition)** | Dùng khóa bi quan (`SELECT ... FOR UPDATE`) hoặc cập nhật nguyên tử có điều kiện (`available >= qty`) ở tầng DB khi giữ chỗ/trừ kho; chỉ 1 giao dịch thành công, giao dịch đến sau nhận `409 Conflict — Hết hàng tại chi nhánh`. |
| **2 request đặt hàng giống nhau (Double-submit / Retry)** | Bắt buộc gửi kèm `Idempotency-Key` (lưu theo `tenant_id + endpoint + key`); hệ thống chỉ thực thi request đầu tiên, các request trùng lặp trả về đúng kết quả của request đầu tiên (không tạo đơn thứ 2, không trừ kho 2 lần). |
| **Chữ ký không hợp lệ / Replay attack** | Request tích hợp hoặc Webhook có `X-Signature` (HMAC-SHA256) sai hoặc `X-Timestamp` quá cửa sổ `±5 phút` bị từ chối ngay với mã `401 Unauthorized`. |
| **Hết hạn giữ chỗ giỏ hàng / chờ thanh toán (15 phút)** | Scheduler/TTL job tự động nhả tồn kho giữ chỗ trong giỏ hoặc chuyển đơn `PENDING` quá 15 phút sang `CANCELLED` và hoàn kho; nếu khách thanh toán muộn sau khi đơn đã hủy, hệ thống ghi nhận ngoại lệ hoàn tiền/xử lý thủ công. |
| **Webhook gửi về web ngoài thất bại** | Thử lại theo cơ chế exponential backoff (tối đa 5 lần); ghi log lỗi vào bảng `webhook_delivery_logs` để Admin công ty kiểm tra và bấm gửi lại thủ công. |
| **Giới hạn tải lên & Rate limit** | Ảnh/PDF tối đa `10 MB`/file; giới hạn rate limit cho API tích hợp và khung chat Guest/Customer theo IP/API Key để tránh spam chi phí AI. |

## 7. Dữ liệu và truy vết

- **Cô lập Multi-tenant:** Mọi bảng nghiệp vụ lõi (`products`, `branches`, `inventory`, `orders`, `invoices`, `warranties`, `employees`, `chat_sessions`) bắt buộc có cột `tenant_id` và được kiểm soát ở tầng ứng dụng/truy vấn.
- **Audit Log:** Ghi nhận bất biến (`who`, `role`, `tenant_id`, `action`, `entity_id`, `old_value`, `new_value`, `timestamp`) cho mọi thao tác nhạy cảm: sửa tồn kho, xác nhận OCR, duyệt kế toán, đổi trạng thái đơn, tạo/thu hồi API Key, CRUD công ty.
- **Lưu vết AI & OCR:** Lưu bản gốc file hóa đơn (object storage), kết quả JSON thô của OCR/PyMuPDF, phiên bản đã được người dùng chỉnh sửa, và log hội thoại AI Agent để phục vụ đánh giá chất lượng.
- **Định dạng xuất:** Hỗ trợ xuất CSV chuẩn UTF-8 (có BOM để mở đúng tiếng Việt trên Excel) cho báo cáo đơn hàng, tồn kho, doanh thu.

## 8. Đo chất lượng và kiểm thử tải

| Nhóm đo | Cách đo |
| :--- | :--- |
| **Độ chính xác OCR & Routing** | Kiểm thử trên bộ mẫu hóa đơn nhập & hóa đơn bán lẻ (PDF text, PDF scan, ảnh chụp điện thoại); đo tỷ lệ chọn đúng luồng (`PyMuPDF` vs `OCR`) và tỷ lệ trích xuất đúng từng trường (field-level accuracy). |
| **Chất lượng AI Agent** | Đánh giá trên tập câu hỏi mẫu (tồn kho chi nhánh, bảo hành, đổi trả, tìm ảnh tương đồng) theo tỷ lệ trả lời đúng căn cứ DB/RAG và không bịa thông tin (hallucination rate). |
| **Tính toàn vẹn giao dịch & Multi-tenant** | Kiểm thử tích hợp (Integration Test) và kiểm thử tải đồng thời (Concurrency Test) với nhiều request đặt chung 1 SKU cuối cùng; kiểm thử bảo mật truy cập chéo `tenant_id`. |
| **Hiệu năng & Đồng bộ tích hợp** | Đo thời gian phản hồi API, độ trễ đồng bộ Webhook khi tạo đơn từ web ngoài và độ trễ phản hồi của AI Agent. |

| Chỉ số | Độ chính xác OCR | Tỷ lệ tự xử lý Agent | Độ trễ đồng bộ ERP–Web | Lỗi rò rỉ Multi-tenant |
| :---: | :---: | :---: | :---: | :---: |
| **Ngưỡng mục tiêu MVP** | `≥ 90%` trường chính | `≥ 60%` câu hỏi thường gặp | `< 2 giây` (p95) | `0` sự cố |

## 9. Kỹ thuật tham chiếu và điểm sẽ chốt tiếp

- **Tài liệu tham chiếu:**
  - [Brief](brief.md)
  - [Wireframe / UI Flow](wireframe-ui-flow.md)
  - [Software Architecture Document (SAD)](../02-architecture/sad.md)
  - [Database Design](../DATABASE_DESIGN.md) & [Tech Stack](../TECH_STACK.md)
- **Các điểm cần chốt tiếp ở giai đoạn SAD / Design:**
  1. Chiến lược cô lập dữ liệu Multi-tenant (Shared DB + `tenant_id` discriminator hay Schema-per-tenant trên MySQL).
  2. Công nghệ cụ thể cho OCR / Vision model, Embedding model và Vector Store phục vụ RAG & tìm kiếm ảnh tương đồng.
  3. Chuẩn payload chi tiết cho REST API & chữ ký bảo mật (HMAC signature) cho Webhook khi tích hợp web E-commerce bên ngoài.
  4. Cấu trúc template hóa đơn nhập hàng chuẩn cho Thủ kho ở phiên bản MVP.
