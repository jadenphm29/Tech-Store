# Brief — TekoX (Multi-tenant ERP & E-commerce Platform)

## 1. Bài toán
Các doanh nghiệp bán lẻ hiện nay thường dùng website E-commerce tách rời với hệ thống ERP, dẫn đến lệch tồn kho giữa web và kho thực tế, xử lý đơn chậm và nhiều thao tác thủ công ở khâu nhập hóa đơn kho, đối soát kế toán và tra cứu bảo hành cho CSKH. Đồng thời, những công ty đã có sẵn website E-commerce lại ngại thay đổi toàn bộ nền tảng chỉ để dùng một hệ thống ERP mới. **TekoX** giải quyết bài toán này bằng một lõi ERP cho thuê (multi-tenant) dễ tích hợp, kết hợp AI và OCR để giảm tối đa thao tác thủ công.

## 2. Người dùng mục tiêu
- **Guest:** Xem sản phẩm, giá, thông tin bảo hành và trò chuyện với CSKH/Agent.
- **Customer:** Đăng nhập, quản lý giỏ hàng, đặt hàng, xem lịch sử đơn, yêu cầu bảo hành/đổi trả, liên hệ CSKH.
- **Nhân viên CSKH:** Tiếp nhận các ca chuyển tiếp từ AI Agent kèm sẵn thông tin khách hàng, lịch sử mua/bảo hành và nội dung hội thoại trước đó.
- **Thủ kho:** Cập nhật số lượng tồn kho, dùng OCR quét hóa đơn nhập hàng theo template, nhận cảnh báo khi hàng chạm ngưỡng đặt lại để báo cáo Admin.
- **Kế toán:** Kiểm tra/đối soát hóa đơn thủ kho gửi, theo dõi doanh thu tháng và báo cáo sức khỏe tài chính công ty.
- **Admin (cấp công ty):** Quản lý nhân viên, nhà cung cấp, tồn kho, mã hàng, vòng đời đơn hàng (`CREATED` → `PENDING` → `PAID` → `SHIPPING` → `COMPLETED` / `CANCELLED` / `RETURNED`), xuất CSV báo cáo và quản lý API key kết nối web ngoài.
- **SuperAdmin (cấp hệ thống):** Giám sát toàn hệ thống (system health), CRUD công ty thuê (tenant) và tài khoản Admin công ty; **không** xem dữ liệu nhân viên/nghiệp vụ nội bộ của từng công ty để đảm bảo bảo mật.

## 3. Giải pháp
Xây dựng **TekoX** theo kiến trúc **ERP SaaS đa công ty (Multi-tenant) tách rời kênh bán hàng**, cho phép mỗi công ty thuê vận hành theo 1 trong 2 chế độ:
1. **All-in-one:** Dùng trực tiếp Storefront E-commerce do TekoX thiết kế sẵn.
2. **Tích hợp web có sẵn:** Kết nối website E-commerce hiện hữu của công ty vào TekoX ERP thông qua **REST API + Webhook** (đồng bộ đơn hàng, tồn kho, bảo hành) và **AI Chat Widget** nhúng.

*Nguyên tắc nguồn chuẩn (Source of Truth):* **TekoX ERP** giữ chuẩn tồn kho thực tế, chứng từ nhập/xuất, trạng thái đơn và bảo hành; kênh E-commerce đẩy đơn hàng về ERP và nhận cập nhật tồn kho.

## 4. Vai trò của AI và phần mềm
- **Phần AI / ML (hỗ trợ thông minh, không tự ý ghi dữ liệu):**
  - **AI Agent (CSKH & mua sắm):** Hỗ trợ tra cứu tồn kho, bảo hành, chính sách đổi trả, hướng dẫn đặt hàng, tìm sản phẩm tương đồng qua hình ảnh, điều hướng và bàn giao cho nhân viên CSKH khi cần.
  - **Document Routing & OCR:** Bộ phân loại tài liệu đầu vào để chọn công cụ phù hợp (`PyMuPDF` cho PDF văn bản thuần, `OCR` cho ảnh/tài liệu scan hóa đơn); kết hợp **Embedding (RAG)** để tìm kiếm ngữ nghĩa trong tài liệu và chính sách.
- **Phần mềm Deterministic (quy tắc cứng, đảm bảo chính xác):**
  - Cộng/trừ tồn kho, tính tiền/chiết khấu, chuyển trạng thái đơn hàng, kiểm tra phân quyền (RBAC), cô lập dữ liệu giữa các công ty (tenant isolation), ghi audit log và kích hoạt cảnh báo ngưỡng tồn kho.
  - Dữ liệu bóc tách từ OCR chỉ ở trạng thái nháp, bắt buộc có xác nhận của Thủ kho/Kế toán trước khi ghi sổ.

## 5. Ngoài phạm vi (MVP)
- Chưa viết plugin đóng gói riêng cho từng nền tảng bên thứ 3 (Shopify, WooCommerce, Haravan…), chỉ cung cấp bộ OpenAPI & Webhook chuẩn (kèm 1 demo tích hợp).
- Chưa hỗ trợ tùy biến cấu trúc dữ liệu/quy trình ERP riêng cho từng công ty (các tenant dùng chung schema chuẩn).
- Chưa tích hợp cổng thanh toán trực tuyến thật, xuất hóa đơn điện tử cơ quan thuế, hay kế toán thuế/bảng lương phức tạp.
- Chưa phát triển ứng dụng di động (mobile app).

## 6. Đo thành công
- **Cô lập dữ liệu Multi-tenant:** 100% không rò rỉ dữ liệu chéo giữa các công ty thuê.
- **Tốc độ đồng bộ tích hợp:** Độ trễ đồng bộ đơn hàng và trừ tồn kho giữa Storefront/web ngoài và ERP `< 2 giây`.
- **Hiệu quả OCR & Kho:** Độ chính xác trích xuất các trường chính trên hóa đơn nhập `≥ 90%`; giảm tối thiểu `50%` thời gian nhập liệu thủ công.
- **Hiệu quả AI Agent:** Tự xử lý `≥ 60%` câu hỏi tra cứu thường gặp (tồn kho, bảo hành, chính sách) không cần chuyển CSKH; thời gian phản hồi `≤ 3 giây`.
