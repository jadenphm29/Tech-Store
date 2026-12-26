# TekoX — Project Overview

## Tên Dự Án
**TekoX** — Nền tảng **ERP SaaS đa công ty (Multi-tenant)** tích hợp linh hoạt với **E-commerce** (trọng tâm phiên bản đầu: ngành hàng đồ điện tử như điện thoại, laptop, phụ kiện theo chi nhánh).

## Mục Đích
Xây dựng lõi **TekoX ERP** cho phép nhiều doanh nghiệp thuê và vận hành tách biệt dữ liệu, hỗ trợ 2 chế độ bán hàng:
1. **All-in-one:** Sử dụng trực tiếp Storefront E-commerce do TekoX cung cấp.
2. **Headless / Connector:** Kết nối website E-commerce có sẵn của doanh nghiệp vào TekoX ERP thông qua **REST API + Webhook** (bảo mật `HMAC-SHA256` + `Idempotency-Key`) và **AI Chat Widget** nhúng.

*Nguyên tắc cốt lõi:* **TekoX ERP là Source of Truth** cho tồn kho thực tế theo chi nhánh, chứng từ nhập/xuất, trạng thái đơn hàng và bảo hành.

## Người Dùng Chính (7 Vai Trò)

1. **Guest:** Xem sản phẩm, giá, tồn kho chi nhánh, bảo hành và trò chuyện với AI Agent / CSKH.
2. **Customer:** Đăng nhập, giỏ hàng (giữ chỗ `15 phút`), đặt hàng (chờ thanh toán `15 phút`), theo dõi đơn, yêu cầu bảo hành/đổi trả, chat AI Agent/CSKH.
3. **Nhân viên CSKH:** Tiếp nhận chuyển tiếp từ AI Agent kèm lịch sử hội thoại, hồ sơ khách hàng, lịch sử mua/bảo hành và kết quả OCR hóa đơn khách gửi.
4. **Thủ kho:** Cập nhật tồn kho chi nhánh, dùng **OCR / PyMuPDF** quét hóa đơn nhập hàng theo template, xác nhận nhập kho và nhận cảnh báo chạm ngưỡng đặt lại (`reorder_point`).
5. **Kế toán:** Đối soát hóa đơn nhập từ thủ kho, theo dõi doanh thu tháng và báo cáo sức khỏe tài chính công ty.
6. **Admin (Công ty):** Quản lý nhân viên, chi nhánh, nhà cung cấp, mã hàng, vòng đời đơn hàng, template OCR, xuất CSV và quản lý API Key / Webhook tích hợp web ngoài.
7. **SuperAdmin (Hệ thống):** Giám sát system health, CRUD công ty thuê (tenant) và tài khoản Admin công ty (không truy cập dữ liệu nội bộ của từng tenant).

## Công Nghệ Chính
- **Backend Core:** Java 27, Spring Boot 4.1.2, Spring Data JPA, Spring Security (JWT + RBAC + HMAC-SHA256), Jakarta Validation
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Thymeleaf (Storefront & ERP Portal) + Embeddable AI Chat Widget
- **Database & Cache:** MySQL 8.0 (hiện tại) / PostgreSQL 16 (mục tiêu Production + Flyway), Redis (TTL giữ chỗ 15 phút & Idempotency-Key)
- **AI & Document Pipeline:** AI Agent (RAG + Image Similarity), Document Router (`PyMuPDF` cho PDF text, `OCR` cho ảnh/scan), Embedding Model
- **Build & Infra:** Maven 3.9+, Docker, Kubernetes

## Tài Liệu Liên Quan
- [Brief](01-product/brief.md)
- [PRD](01-product/prd.md)
- [Database Design](DATABASE_DESIGN.md)
- [Requirements](REQUIREMENTS.md)
- [Tech Stack](TECH_STACK.md)
