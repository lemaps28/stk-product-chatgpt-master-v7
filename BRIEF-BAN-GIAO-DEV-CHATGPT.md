# BRIEF BÀN GIAO DEV / IT — TRANG SẢN PHẨM CHATGPT DOANH NGHIỆP (MASTER V7.0)

> **Dự án:** `M-4 · Audit 7 SP cũ trên live & Lên nháp 21 SP mới` — **Mẫu chuẩn Master V7.0** (làm khung nhân bản cho cả 28 sản phẩm B2B STK Tech)  
> **URL Production mục tiêu:** `https://stktech.ai/chatgpt`  
> **Ngày đóng gói:** `30/12/2026` · **Bản duyệt chốt:** GitHub Preview `commit 05d8495`  
> **Trạng thái kiểm định:** `avoid-ai-design = 0 findings (P0 0 · P1 0 · P2 0)` · `ZERO_REVIEW_LEAKS` · `overflow = 0` (`1536px` & `390px`) · `32/32 assets` đầy đủ.

---

## 1. Thành Phần Gói Bàn Giao Trong Thư Mục Này
1. **`index.html`** — Mã nguồn giao diện Production sạch 100% *(đã gỡ toàn bộ Review Mode, `@anti`, cổng `4198`, giữ nguyên toàn bộ CSS/JS chuyển động 60fps, bảng giá trước VAT, sân khấu 5 chứng từ 2 cột & Schema JSON-LD 5 thực thể)*.
2. **`assets/`** — Đủ **`32` tệp ảnh & PDF thật** (ảnh chuyên viên tách nền cầm hồ sơ GTGT & khối 3D ChatGPT, ảnh hộp quà trắng nơ đỏ tách nền `hero-gift-box.png`, 5 ảnh tình huống SS5, trọn bộ `11` trang WebP chứng từ mẫu 2027 từ Drive, Hóa đơn GTGT thật, file `bo-chung-tu-mau-stk-tech.pdf`, QR Zalo OA, logo thương hiệu).
3. **`CONTENT-CHINH.md`** — Bản đối chiếu nội dung chữ 1:1, bản đồ từ khóa thật GSC + 104 từ khóa Google Suggest VN, bảng 11 mức giá trước VAT từ Sheet B2B và Checklist nhân bản 27 sản phẩm còn lại.
4. **`BAN-GIAO-TRIEU-CHATGPT-MASTER-V7.xlsx`** — Phiếu bàn giao kỹ thuật 5 Tab đúng chuẩn mẫu đã làm cho Triều (`01_Tong_Quan` · `02_Chi_Tiet_Section_Div` rõ từng mã khối `SEO-01 → FT-01`, từng thẻ `section/div`, phân loại Dùng chung / Tự ghép tên SP / Thay theo SP · `03_Danh_Muc_32_Assets` quét thật kích thước/dung lượng + 3 tầng ảnh · `04_Link_CTA_Va_Gia` đủ 11 mức giá trước VAT · `05_Dev_Checklist`).

---

## 2. Yêu Cầu Kỹ Thuật Bắt Buộc Khi Đưa Lên `https://stktech.ai/chatgpt`

### 2.1. Nối API Biểu Mẫu & Bảo Toàn Bảng Giá Trước VAT
- **Form báo giá (`SS9 · #b2bQuoteForm`):** Giữ đúng 4 trường (`Họ và tên`, `Tên doanh nghiệp`, `Số điện thoại / Zalo *`, `Nhu cầu ngắn` tự động điền theo gói khách bấm ở `SS3`/`SS5`/`SS6`/`SS10`) và nối thẳng endpoint tiếp nhận Lead B2B thật của STK Tech.
- **Bảng giá (`SS3`):** Giữ mặc định mở tab **`ChatGPT Plus`** trước, **`ChatGPT Business`** theo sau; toàn bộ **11 mức giá** là giá **trước VAT** khớp Sheet B2B chính thức (không đổi sang giá đã gồm VAT nếu chưa có cập nhật mới).
- **Nút tải PDF (`SS9`):** Trỏ đúng về `assets/bo-chung-tu-mau-stk-tech.pdf` *(Trọn bộ 4 chứng từ mẫu chuẩn 2027)*.

### 2.2. SEO / GEO / Bot Crawl & 2 Điểm Cần IT Xử Lý Khi Up Live
1. **Render SSR 100%:** Đảm bảo toàn bộ chữ trong `SS3` (cả 2 tab Plus/Business), `SS5` (5 slide), `SS6` (5 chứng từ) và `SS8` (9 câu FAQ) nằm sẵn trong HTML trả về từ server để `Googlebot`, `OAI-SearchBot`, `PerplexityBot` và `ClaudeBot` đọc đủ không cần chạy JS.
2. **Schema JSON-LD `@graph` (`5` thực thể):** Giữ nguyên khối `<script type="application/ld+json">` gồm `Organization` (`MST 0319648130`), `WebPage`, `BreadcrumbList`, `Service` (`11` offer `valueAddedTaxIncluded: false`) và `FAQPage` (`9` câu khớp 1:1 `SS8`).
3. **Upload ảnh OG (`1200×630`):** Tạo/upload ảnh bìa `https://stktech.ai/images/chatgpt/og-chatgpt-doanh-nghiep-vat.webp` khớp thẻ `og:image` & `twitter:image` đã khai báo sẵn trong `<head>`.
4. **Rà lỗi ngày cấp GCNĐKDN trên live:** Sửa ngày cấp trên production về đúng **`27/01/2026`** *(theo hồ sơ pháp nhân V3 đã chốt, thay cho ngày `21/07/2026` bị lệch trên bản cũ)*.

### 2.3. Quy Trình Ép Index Ngay Sau Khi Deploy Production
1. Kiểm tra `HTTP 200`, `robots = index, follow, max-image-preview:large`, kiểm tra Schema sạch lỗi qua Rich Results Test / Schema Validator.
2. Vào **Google Search Console (`sc-domain:stktech.ai`)** → Kiểm tra URL `https://stktech.ai/chatgpt` → bấm **Yêu cầu lập chỉ mục (Request Indexing)**.
3. Gửi ping **Bing IndexNow** cho `https://stktech.ai/chatgpt` để tăng tốc cập nhật trên ChatGPT Search & Copilot.
4. Theo dõi CTR & vị trí cụm **Striking Distance** đang đứng Top `6,7–10,0` (`tài khoản chatgpt business`, `mua chatgpt business`, `mua tài khoản chatgpt cho doanh nghiệp`, `đăng ký chatgpt plus`) sau `7–14` ngày.
