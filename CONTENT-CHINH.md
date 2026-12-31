# [M-4 · ĐỢT 0] AUDIT TRANG LIVE `/chatgpt`, BẢN ĐỒ TỪ KHÓA THẬT SEO/GEO & CONTENT CHUẨN MASTER V7.0

> **Đầu việc:** `M-4 · Audit 7 SP cũ trên live & Lên nháp 21 SP mới` — **Ưu tiên số 1: ChatGPT (Khung Master V7.0 nhân bản cho cả 28 sản phẩm M-4)**  
> **Ngày cập nhật đồng bộ 1:1 với bản HTML cuối:** `30/12/2026` · **URL mục tiêu:** `https://stktech.ai/chatgpt`  
> **Bằng chứng nguồn gốc đã kiểm chứng 100% (Read-Only):**  
> - **Bộ Chứng Từ Mẫu Bán Hàng 2027 (Google Drive `1WqIqd5JEZSA7hcnn9bpCu1hw-hmMF6Vq`):** Trọn bộ 4 chứng từ chuẩn mới (`01 Báo giá dịch vụ` 2tr · `02 Hợp đồng dịch vụ` 5tr/13 điều khoản · `03 Biên bản nghiệm thu dịch vụ` 3tr kèm Phụ lục DS người dùng · `04 Đề nghị thanh toán` 1tr) + `05 Hóa đơn GTGT điện tử` thật (`PDF & XML`).  
> - **Google Search Console thật (3 tháng gần nhất — `https://stktech.ai/chatgpt`):** `247` hiển thị · `7` click · CTR `2,8%` · vị trí TB **`10,1`** (`28` truy vấn thật + dữ liệu đối chứng toàn site nhóm `hóa đơn`).  
> - **Google Autocomplete VN thật:** **`104` từ khóa tìm kiếm thực tế** tại Việt Nam (`google_suggest_chatgpt_vn.json`).  
> - **Bảng giá B2B chính thức (Google Sheet):** `1bqiApJVdTnfurRaJ1dta-ELvhWmosA-yW1fks8GX4co` *(giá trước VAT — đồng bộ 100% 11 mức giá trên `XEM-NGAY.html` và Schema JSON-LD)*.  
> - **Live Production `stktech.ai/chatgpt`:** `stk_chatgpt_summary.json` · `stk_chatgpt_text.txt` · `live_plans_exact.txt` (`HTTP 200`, `192 KB`, `2.983` từ).  
> - **Đối thủ Top SERP (`uptech.vn/ai-store/mua-chatgpt-co-hoa-don-vat`):** `tech-seo-report.md` · `layout-ux-report.md` · `content-seo-report.md`.  
> - **Nguồn chuẩn STK Tech:** `00-HO-SO-KIEN-THUC-VA-FIGMA-GOC.md` (Figma `STKTech-website` `#2563EB` · `#0F172A` · `Inter`) · `02-Danh-Sach-Skill-CTKM\01-content\CONTENT-CHINH.md` (M-2).

---

## PHẦN 1 — AUDIT TRANG LIVE `https://stktech.ai/chatgpt` VS UPTECH (SỐ LIỆU ĐO THẬT)

### 1.1. Bảng Chẩn Đoán Lỗi Trang Live `stktech.ai/chatgpt`

| Hạng mục | Thực trạng live `stktech.ai/chatgpt` | Yêu cầu nâng cấp Master V7.0 (B2B + SEO/GEO 2026) | Mức độ |
| :--- | :--- | :--- | :---: |
| **Title & H1** | `<title>` (54 kt): `STK Tech – Đăng ký và kích hoạt ChatGPT Plus, Business`<br>`<h1>`: `STK Tech hỗ trợ đăng ký, kích hoạt quyền sử dụng ChatGPT` | **Thiếu cả `"hóa đơn VAT"` lẫn `"cho doanh nghiệp / công ty"`**; Title và H1 lệch nhau. V7.0 chuẩn hóa 100%: `Mua ChatGPT cho doanh nghiệp có hóa đơn VAT`. | 🔴 **P0** |
| **Định vị B2C vs B2B** | Mở mặc định tab `Cá nhân`; subhead ghi *"dành cho khách hàng sử dụng cá nhân"*. Ngay trong tab `Doanh Nghiệp`, trường `description` vẫn ghi nhầm *"làm việc cho khách hàng cá nhân"*. | Chuyển sang **thuần Doanh nghiệp** 100% (`Plus` hiển thị trước, `Business` theo sau theo đúng lệnh anh; giá trước VAT tách bạch theo Sheet B2B chính thức). | 🔴 **P0** |
| **Answer-First & Bảng HTML** | **`0` hộp Trả lời nhanh** ở top 20% trang; **`0` bảng HTML (`<table>`)** trên toàn trang. | V7.0 đặt khối **Trả lời nhanh VAT + Thanh 5 bước ngang** ngay dưới Hero (`SS2`) và **Bảng HTML đối chiếu 3 cách mua** (`SS4`), tối ưu trích dẫn Google AI Overviews & GEO. | 🔴 **P0** |
| **Bằng chứng thật & Chữ lặp** | **`0` ảnh chứng từ thật**, thân bài `2.983` từ lặp ý và dính lỗi gõ lặp (`"như mua ChatGPT Plus , mua ChatGPT Plus"`). | V7.0 trưng bày **trọn bộ 3 chứng từ thật** (`Báo giá mộc đỏ`, `Hợp đồng 3 trang có nút lật Tr.1/Tr.2/Ký tên`, `Hóa đơn GTGT điện tử`) tại `SS6` — vượt hẳn Uptech (`12/12` ảnh stock, `0` chứng từ thật). | 🔴 **P0** |
| **Schema & Giải đáp thuế nhà thầu** | Schema `Service` chỉ có `3` offer cũ, thiếu `FAQPage`, `0` link nguồn đối chiếu, chưa giải thích vấn đề OpenAI đã đăng ký thuế nhà thầu / biên lai Stripe có dòng VAT. | V7.0 nâng Schema lên `@graph` đủ **5 thực thể** (`Organization` · `WebPage` · `BreadcrumbList` · `Service` đủ **11 offer giá trước VAT** · **`FAQPage` đủ 9 câu**) + giải đáp thẳng **biên lai Stripe vs hóa đơn GTGT có mã CQT Việt Nam** tại FAQ #1. | 🟠 **P1** |
| **Lệch ngày cấp GCNĐKDN trên live** | Live `stktech.ai/chatgpt` đang in ngày cấp **`21/07/2026`**, khác với hồ sơ V3 anh đã chốt cứng là **`27/01/2026`**. | **Bảo toàn tuyệt đối bản V3 (`27/01/2026`)** và báo IT rà chỉnh trên production. | 🟠 **Cần IT rà live** |

### 1.2. Thứ Khóa Cứng Phải Bảo Toàn (`Preserve-First`)
- **Pháp nhân & liên hệ V3:** `CÔNG TY TNHH CÔNG NGHỆ STK` · MST `0319648130` (cấp ngày `27/01/2026` — Sở KH&ĐT TP.HCM) · Văn phòng `497/24/9G Phan Văn Trị, P. An Nhơn, TP.HCM` · Hotline/Zalo OA `0353 797 919` (`https://zalo.me/2440805816125654143`) · Email `contacts@stktech.ai` · Giờ tiếp nhận `08:00 – 23:00 mỗi ngày`.
- **Tuyên bố minh bạch vai trò:** *"STK Tech công bố minh bạch là đơn vị dịch vụ độc lập tại Việt Nam hỗ trợ đăng ký, thanh toán VNĐ, ký hợp đồng pháp nhân và xuất hóa đơn GTGT cho doanh nghiệp (MST 0319648130), không phải đại lý chính thức của OpenAI."*
- **Quy tắc ngôn ngữ pháp lý bền vững (`Evergreen`):** Không gắn cứng số nghị định (`NĐ 123` / `123/2020/NĐ-CP`) trên nội dung hiển thị; dùng chuẩn *"hóa đơn GTGT điện tử theo quy định hiện hành"*. Không nhắc tên phần mềm hóa đơn bên thứ 3 (`MISA meInvoice`) trong mô tả chứng từ.

---

## PHẦN 2 — BẢN ĐỒ TỪ KHÓA THẬT (GSC + GOOGLE SUGGEST VN) & BỘ CÔNG CỤ NGHIÊN CỨU

### 2.1. Dữ Liệu Từ Khóa Thật Từ Google Search Console (`https://stktech.ai/chatgpt` — 3 Tháng Gần Nhất)

> **Tổng quan trang hiện tại:** `247` hiển thị · `7` click · CTR `2,8%` · Vị trí TB **`10,1`**.  
> **Bằng chứng sức mạnh tên miền nhóm VAT:** Toàn site `stktech.ai` đã lên **Top 8,1** (`39` imp, `5,1%` CTR) với *"mua capcut pro có xuất hóa đơn không"* và **Top 10,0–10,8** với *"capcut có xuất hóa đơn vat không"* — xác nhận tên miền hoàn toàn đủ lực bứt Top 3–5 nhóm ChatGPT có VAT ngay khi lên bản V7.0.

| Nhóm chiến lược | Từ khóa thật (GSC + Google Suggest VN) | Vị trí GSC / Tín hiệu | Vị trí đặt tự nhiên trên `XEM-NGAY.html` V7.0 |
| :--- | :--- | :---: | :--- |
| **1. Nhóm Money chính (B2B + VAT)** | `mua chatgpt cho doanh nghiệp`, `mua chatgpt có hóa đơn vat`, `mua tài khoản chatgpt cho doanh nghiệp`, `mua chatgpt xuất hóa đơn đỏ`, `mua tài khoản chatgpt cho công ty` | **Top 9,0** (`mua tài khoản chatgpt cho doanh nghiệp`) + Suggest VN nhóm có VAT | `Title`, `H1`, `Meta Description`, `SS1` subhead, `SS2` H2 + đoạn mở đầu, `SS4` H2, `SS5` H2, `SS8` FAQ #1 |
| **2. Striking Distance (Top 6–10 — ưu tiên đẩy Top 3)** | `tài khoản chatgpt business`, `mua chatgpt business`, `mua gói chatgpt business`, `đăng ký chatgpt plus`, `nâng cấp tài khoản chatgpt plus chính chủ` | **Top 6,7 – 10,0** (`14` imp + `4` imp + cụm biến thể) | `SS1` subhead, `SS3` H3 (`ChatGPT Business 1/3/12 tháng`, `ChatGPT Plus 1/3/6/12 tháng`), `SS8` FAQ #2, #3, #5, #9, `Service.offers` Schema |
| **3. Trang 2 & Long-tail mở rộng (Top 14–59)** | `đăng ký chatgpt business` (14,0), `tk chatgpt plus` (15,7), `đăng ký chatgpt pro` (30,0), `tài khoản chatgpt pro` (59,0), `mua chatgpt go`, `mua tài khoản chatgpt bản quyền` | **Top 14 – 59** + Suggest VN nhóm giá & kỳ hạn (`1 tháng`, `1 năm`) | `SS2` câu mở đầu (`tài khoản ChatGPT bản quyền`), `SS3` dòng chú thích (`ChatGPT Go`, `ChatGPT Pro`), `SS8` FAQ #9 |
| **4. GEO & AI Overviews (Pháp lý + Thuế nhà thầu)** | `chatgpt có xuất hóa đơn vat không`, `biên lai stripe (invoice pdf)`, `thuế nhà thầu`, `khấu trừ thuế gtgt đầu vào`, `chatgpt team đổi tên thành chatgpt business` | Câu hỏi cốt lõi kế toán / IT tìm trên Google & AI Search | `SS2` Answer-First xanh lá, `SS8` FAQ #1 (`thuế nhà thầu` + `biên lai Stripe`), FAQ #2 (`chiết khấu`), FAQ #3 (`Team → Business`), `FAQPage` Schema |

### 2.2. Bộ Công Cụ Nghiên Cứu Từ Khóa Đề Xuất Cho Toàn Bộ 28 SP M-4 & M-6

| Lớp công cụ | Công cụ cụ thể | Vai trò thực chiến | Chi phí |
| :--- | :--- | :--- | :--- |
| **Lớp 1 — Bắt buộc dùng trước (Dữ liệu thật 100%)** | **1. Google Search Console (`stktech.ai`)**<br>**2. Google Keyword Planner (TK Ads `729-823-2893`)**<br>**3. Google Autocomplete VN + Screaming Frog Free (`≤ 500 URL`)** | Lấy đúng từ khóa **Striking Distance Top 6–15** đang có hiển thị thật, tra volume thật theo khu vực VN và kiểm tra lỗi Technical/On-page/Schema. | **0 đồng** *(đã có sẵn)* |
| **Lớp 2 — Mua thêm nếu đẩy nhanh cả 28 SP M-4 & SEO M-6** | **Chỉ cần 1 công cụ: Ahrefs** *(mua chung / gói Lite)* — **KHÔNG cần mua song song cả Ahrefs lẫn SEMrush** vì trùng 80% tính năng. | Quét bảng từ khóa Top 10 của đối thủ (`uptech.vn`, `pacisoft.vn`, `nto.vn`, `divineshop.vn`), chấm độ khó KD và lọc Keyword Gap cho 27 SP còn lại + M-6 Backlink. | Tối ưu ngân sách nhất |

---

## PHẦN 3 — METADATA SEO, BẢNG GIÁ SHEET TRƯỚC VAT & SCHEMA JSON-LD (`@graph` 5 THỰC THỂ)

### 3.1. Metadata Khóa Cứng Trên `XEM-NGAY.html` V7.0
- **URL chính thức:** `https://stktech.ai/chatgpt` (`HTTP 200`)
- **SEO Title (`54` ký tự):** `Mua ChatGPT cho doanh nghiệp có hóa đơn VAT | STK Tech`
- **H1 trên trang (`43` ký tự):** `Mua ChatGPT cho doanh nghiệp có hóa đơn VAT`
- **Meta Description (`155` ký tự):** `Mua tài khoản ChatGPT Business, Plus, Go, Pro cho công ty tại STK Tech: báo giá VNĐ (chưa VAT), hợp đồng, xuất hóa đơn đỏ GTGT điện tử và bảo hành trọn kỳ.`
- **Canonical:** `https://stktech.ai/chatgpt` · **Robots:** `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1` · **`dateModified`:** `2026-12-29`
- **Breadcrumb Schema:** `Trang chủ` (`https://stktech.ai/`) → `ChatGPT Doanh nghiệp có VAT` (`https://stktech.ai/chatgpt`)

### 3.2. Đúng 11 Mức Giá Thật Trước VAT Từ Google Sheet B2B (Đồng Bộ 1:1 HTML & Schema)

| STT | Dòng gói & H3 trên trang | Kỳ hạn / Số ghế | Giá niêm yết (Chưa VAT) | Ghi chú triển khai |
| :-: | :--- | :---: | :---: | :--- |
| **1** | **ChatGPT Plus 1 tháng** *(Linh hoạt)* | `1 tháng` | **`629.000đ`** | 1 tài khoản chính chủ, không dùng chung |
| **2** | **ChatGPT Plus 3 tháng** *(Theo quý)* | `3 tháng` | **`1.887.000đ`** | Ổn định 1 quý, xuất 1 hóa đơn GTGT gọn |
| **3** | **ChatGPT Plus 6 tháng** *(Phổ biến nhất)* | `6 tháng` | **`3.774.000đ`** | Thẻ nổi bật chuẩn Stripe (viền xanh + 1 nút xanh đậm) |
| **4** | **ChatGPT Plus 12 tháng** *(Trọn năm)* | `12 tháng` | **`7.548.000đ`** | Chốt ngân sách cả năm, dễ nâng lên Business |
| **5** | **ChatGPT Business 1 tháng** *(1 ghế)* | `1 tháng · 1 ghế` | **`656.000đ`** | Mời email công ty vào Workspace riêng |
| **6** | **ChatGPT Business 1 tháng** *(2 ghế)* | `1 tháng · 2 ghế` | **`1.312.000đ`** | Chạy thử phòng ban trước khi chốt dài hạn |
| **7** | **ChatGPT Business 3 tháng** *(1 ghế)* | `3 tháng · 1 ghế` | **`1.769.000đ`** | Tiết kiệm hơn mua lẻ từng tháng |
| **8** | **ChatGPT Business 3 tháng** *(2 ghế — Phổ biến nhất)* | `3 tháng · 2 ghế` | **`3.512.000đ`** | Mặc định chọn sẵn trên thẻ nổi bật tab Business |
| **9** | **ChatGPT Business 12 tháng** *(2 ghế)* | `12 tháng · 2 ghế` | **`19.571.429đ`** | Bản quyền trọn năm, quản trị ghế tập trung |
| **10** | **ChatGPT Business 12 tháng** *(5 ghế)* | `12 tháng · 5 ghế` | **`48.934.286đ`** | Chia sẻ GPTs nội bộ; > 5 ghế báo giá riêng |
| **11** | **ChatGPT Go (1 tháng)** *(Chú thích cuối SS3)* | `1 tháng` | **`180.000đ`** | Kèm nhánh **ChatGPT Pro** & **> 5 ghế Business** báo giá riêng |

### 3.3. Kiến Trúc Schema JSON-LD (`@graph` 5 Thực Thể — Hợp Lệ 100%)
1. **`Organization` (`#organization`):** `CÔNG TY TNHH CÔNG NGHỆ STK`, `taxID: "0319648130"`, địa chỉ `497/24/9G Phan Văn Trị, P. An Nhơn, TP. Hồ Chí Minh`, `sameAs` (`Facebook`, `YouTube`, `Zalo OA`, `masothue.com`), `knowsAbout` (4 thực thể AI/VAT B2B).
2. **`WebPage` (`#webpage`):** `url: "https://stktech.ai/chatgpt"`, `inLanguage: "vi-VN"`, `dateModified: "2026-12-29"`, liên kết `#website` & `#breadcrumb`.
3. **`BreadcrumbList` (`#breadcrumb`):** 2 cấp sạch (`Trang chủ` → `ChatGPT Doanh nghiệp có VAT`).
4. **`Service` (`#service`):** Đủ **11 `Offer`** với `UnitPriceSpecification`, `priceCurrency: "VND"`, **`valueAddedTaxIncluded: false`** khớp 100% bảng giá trước VAT.
5. **`FAQPage` (`#faq`):** Đủ **9 `Question` / `Answer`** đồng bộ 1:1 từng chữ với 9 câu hỏi hiển thị tại `SS8`.

---

## PHẦN 4 — BẢN ĐỒ 10 KHỐI MASTER V7.0, TOÀN VĂN CONTENT & HỆ THỐNG CTA (ĐỒNG BỘ 1:1 `XEM-NGAY.html`)

> **Chuẩn thiết kế khóa cứng:** Figma `STKTech-website` (`#2563EB`, `#0F172A`, `#FFFFFF`, `#F8FAFC`, `Inter 800` 2 màu H1/H2), `avoid-ai-design = 0 findings (P0 0 · P1 0 · P2 0)`, `overflow = 0` (`1536px` & `390px`), `~2.821` từ ngữ nghĩa rõ ràng, **0 hộp/card thừa AI slop**.

| Khối | ID / Nền | H1 / H2 chính xác trên `XEM-NGAY.html` | Trọng tâm Content & Điểm chốt CTA |
| :-: | :--- | :--- | :--- |
| **SS1** | Hero 2 cột (`#FFFFFF → #EEF5FF`) | **H1:** `Mua ChatGPT cho doanh nghiệp có hóa đơn VAT` *(gạch cong SVG dưới cụm VAT)* | Subhead 2 dòng phủ đủ `Đăng ký, nâng cấp tài khoản ChatGPT Go, Plus, Business, Pro cho công ty`. **2 CTA chính:** `Nhận báo giá có VAT ↗` + `Tư vấn qua Zalo OA`. Dưới vạch phân cách mảnh là khối quà tặng không khung gồm ảnh hộp quà trắng nơ đỏ tách nền sạch (`assets/hero-gift-box.png`) + **`+ QUÀ TẶNG ĐỘC QUYỀN STKTECH`** + `Miễn phí bộ công cụ tối ưu sử dụng ChatGPT cho doanh nghiệp ↗` (đã bỏ hàng 3 cam kết thừa). Phải: ảnh chuyên viên tách nền cầm hồ sơ `HÓA ĐƠN GTGT` & khối 3D ChatGPT (`assets/hero-specialist-chatgpt.png`). |
| **SS2** | `#tra-loi-nhanh` (Trắng `#FFFFFF`) | **H2:** `Mua ChatGPT có xuất hóa đơn VAT không?` | Trả lời thẳng xanh lá hợp pháp: **`Có, xuất hóa đơn GTGT điện tử theo quy định hiện hành`** + đoạn chốt `"Công ty TNHH Công Nghệ STK ký hợp đồng dịch vụ, nhận chuyển khoản VNĐ và xuất hóa đơn đỏ cho mọi đơn hàng."`. Bên dưới: **Thanh 5 bước 1 dòng ngang tinh gọn (`77px`, bỏ mô tả nhỏ thừa, phóng nhẹ tiêu đề khi chạy)** (`Tư vấn chọn gói → Nhận báo giá → Thanh toán & kích hoạt email công ty → Nghiệm thu & xuất hóa đơn VAT → Đồng hành sử dụng`) + 1 dòng chú thích chiết khấu & bộ 5 chứng từ thuần chữ không khung. |
| **SS3** | `#bang-gia` (Xám băng `#F8FAFC`) | **H2:** `Bảng giá ChatGPT cho doanh nghiệp` | Chuyển đổi 2 tab **`ChatGPT Plus`** *(mở sẵn, 4 thẻ bằng nhau `413px`)* và **`ChatGPT Business`** *(3 thẻ bằng nhau `485px`, chọn nhanh số ghế `1/2/5 ghế` ngay trên thẻ)*. 7 H3 chứa trọn tên gói + kỳ hạn trên đúng 1 dòng (`22px`, không cắt chữ). Mỗi thẻ gắn 1 nút `Nhận báo giá ↗` (tự điền đúng tên gói, số ghế, giá vào Form SS9; chỉ thẻ `Phổ biến nhất` tô xanh đặc + ánh quét 3,6s). Dưới cùng 1 dòng chữ không khung cho `ChatGPT Go (180.000đ/tháng trước VAT)`, `ChatGPT Pro` và `trên 5 ghế Business` + link `Yêu cầu báo giá riêng ↗`. |
| **SS4** | `#so-sanh-cach-mua` (Trắng `#FFFFFF`) | **H2:** `So sánh 3 cách mua ChatGPT cho doanh nghiệp` | Bảng HTML chuẩn Notion-White đối chiếu 3 cột: `Tự quẹt thẻ OpenAI` · `Mua trôi nổi` · **`STK Tech`** *(nút `Nhận báo giá ↗` đặt ngay đỉnh cột STK Tech)* trên các tiêu chí: Hóa đơn GTGT điện tử, Thanh toán, Quản trị ghế & bảo mật, Bảo hành & hỗ trợ. |
| **SS5** | `#khi-nao-nen-mua` (Xám băng `#F8FAFC`) | **H2:** `Tại sao các công ty đều chuyển sang mua ChatGPT có hóa đơn VAT từ doanh nghiệp Việt Nam cung cấp?` | Trình chiếu 5 slide ảnh thật + 5 thẻ thumbnail dưới có thanh tiến độ `5,2s`: **(1) HĐ GTGT hợp lệ / Đưa vào chi phí DN** → **(2) Nhóm từ 2 người / Quản lý đội nhóm** → **(3) Email chính chủ / An toàn sử dụng** → **(4) Thu hồi ghế IT / Quản trị & Bảo mật** → **(5) Mở 1 mã NCC / Phòng Mua sắm**. Chân mỗi slide chia 2 cột ngang thoáng sạch: trái là thông tin đầu ra 1 dòng không khung, phải là 1 nút pill xanh STK Tech dẫn xuống Form SS9. |
| **SS6** | `#bo-chung-tu` (Trắng `#FFFFFF`) | **H2:** `Trọn bộ 5 chứng từ đầy đủ STK Tech bàn giao cho doanh nghiệp` *(không mô tả phụ thừa)* | **Option 3 — Sân khấu 2 cột Master–Detail (`navH = stageH = 498px`, `0px` lệch, `0` AI Slop pill) + Animation 60fps:** Trái là 5 chứng từ (`Báo giá dịch vụ`, `Hợp đồng dịch vụ`, `Đề nghị thanh toán`, `Biên bản nghiệm thu`, `Hóa đơn GTGT điện tử` — không gắn nhãn số trang thừa) có **thanh tiến độ xanh `2s/thẻ` (đúng `10s` trọn vòng 5 chứng từ**, tạm dừng ngay khi rê chuột/đọc), phải là **tờ A4 siêu to (`320px`) bấm thẳng vào ảnh để xem phóng to thuần ảnh (không nút, bấm ra ngoài để đóng)** + nhãn biên tập trần (`01 / Phòng Mua sắm` → `05 / Phòng Kế toán`), `5/5` tiêu đề H3 gọn đúng 1 dòng (`24px`), và **tab lật trang gạch chân mảnh** đặt ngay trong cột đọc bên phải (không chèn thêm dòng CTA phụ dưới đáy). |
| **SS7** | `#quy-trinh` (Xám băng `#F8FAFC`) | **H2:** `Quy trình 5 bước từ báo giá đến hỗ trợ sau bán hàng` | 5 thẻ đứng tối giản đồng bộ 1:1 với SS2 (đã bỏ 5 khung xanh `Đầu ra bước` thừa và rút gọn nội dung từng bước xuống 1 câu gọn sắc nét, 5 thẻ cân bằng cao ~`152px`: kích hoạt `1–2 ngày làm việc`, `HĐ GTGT PDF/XML`, hỗ trợ `08:00–23:00`, bảo hành `24 giờ`, nhắc gia hạn trước `15 ngày`). Dưới cùng là dải 4 trang chính sách sống (`HTTP 200`). |
| **SS8** | `#hoi-dap` (Trắng `#FFFFFF`) | **H2:** `Câu hỏi thường gặp khi mua ChatGPT có VAT` | Bố cục 2 cột Sticky. **Cột trái:** `Nguồn chính thức đối chiếu` (2 link chuẩn `OpenAI Business` + `OpenAI Help Center`, gọn sạch không chèn thêm CTA thừa). **Cột phải:** **9 câu hỏi Accordion** (**câu #1 mở sẵn:** `Chính sách thuế VAT và chiết khấu khi mua số lượng lớn áp dụng thế nào?`; **câu #2:** `Vì sao biên lai thẻ OpenAI không thay thế hóa đơn GTGT?` giải đáp `thuế nhà thầu` + `biên lai Stripe (Invoice PDF)` + `hóa đơn đỏ GTGT`; câu #3–#9 phủ trọn `Team vs Business`, `hạch toán tháng/năm`, `nâng cấp tài khoản ChatGPT Plus chính chủ`, `minh bạch vai trò STK`, `bảo hành 24h & hoàn phí 07 ngày`, `gom nhiều phần mềm 1 VAT`, `chọn gói Go/Plus/Business/Pro`). |
| **SS9** | `#bao-gia` (Xám băng `#F8FAFC`) | **H2:** `Nhận báo giá ChatGPT có VAT cho doanh nghiệp` | Khung `consult-box` đồng bộ 100% M-1.1 & M-1.2. **Trái:** QR Zalo OA chính thức + Hotline `0353.7979.19` + Email `contacts@stktech.ai` + Copy 1 chạm `MST 0319648130 / ACB 7796368`. **Phải:** Form 4 trường nhanh (`Họ và tên`, `Tên doanh nghiệp`, `Số điện thoại / Zalo *`, `Nhu cầu ngắn` tự điền theo gói khách vừa bấm ở SS3/SS5/SS6) + nút **`Gửi yêu cầu báo giá ↗`**. |
| **SS10** | `#cong-cu-lien-quan` (Trắng `#FFFFFF`) | **H2:** `Công cụ liên quan gom chung 1 hóa đơn VAT` | H2 căn giữa, 4 thẻ liên kết nội bộ Silo chuẩn có `aria-label` rõ ngữ nghĩa sang trang sản phẩm sống (`Adobe` · `CapCut` · `Google AI / Gemini` · `Microsoft 365`) kèm nút `+ Gom báo giá` đổ thẳng tên phần mềm vào Form SS9. |

---

## PHẦN 5 — BỘ CHECKLIST NHÂN BẢN MASTER V7.0 CHO 27 SẢN PHẨM CÒN LẠI TRONG M-4

Khi nhân bản sang từng sản phẩm tiếp theo, **KHÓA CỨNG 100% khung giao diện `SS1–SS10`**, chỉ thay đúng 6 nhóm dữ liệu thật:
1. **Từ khóa thật (GSC + Suggest VN):** Quét `stktech.ai/<slug>` trên GSC để lấy nhóm *Striking Distance* (Top 6–15) + Google Suggest VN trước khi viết `Title`, `H1`, `H3` gói và `FAQ #1–#9`.
2. **Hero (`SS1`):** Đổi `H1`, mô tả 2 dòng và ảnh chuyên viên cầm hồ sơ GTGT + biểu tượng 3D sản phẩm tương ứng (giữ nguyên khối hộp quà `QUÀ TẶNG ĐỘC QUYỀN STKTECH` kèm ảnh `hero-gift-box.png`, không chèn hàng cam kết lặp).
3. **Bảng giá (`SS3` + `Service.offers` Schema):** Lấy 100% giá trước VAT từ Sheet B2B chính thức (không tự bịa giá, sản phẩm chưa có giá như `Grok` hoặc `Elsa Speak` để trạng thái `Liên hệ báo giá`).
4. **Ngữ cảnh riêng sản phẩm (`SS4`, `SS5`, `SS8`):** Thay đối chiếu tính năng/quản trị ghế đặc thù (VD: `Adobe Creative Cloud for Teams`, `CapCut Teams`, `Google AI Ultra/Pro`, `Microsoft 365 Business`) và cập nhật 2 nguồn đối chiếu chính thức từ hãng.
5. **Liên kết Silo (`SS6`, `SS10`):** Giữ liên kết về trang trụ cột `/bao-gia-doanh-nghiep` và xoay vòng 4 sản phẩm liên quan cùng cụm B2B có `aria-label` mô tả.
6. **Cổng QA bắt buộc:** `avoid-ai-design = 0 findings`, `overflow = 0` (`1536px` & `390px`), `FAQPage` + `Service` JSON-LD khớp 100% văn bản hiển thị, 0 số nghị định cũ, chụp ảnh duyệt trực quan trước khi bàn giao.

### Lộ Trình Cuốn Chiếu 28 Sản Phẩm M-4
1. **Đợt 0 (7 SP cũ — 48 gói):** `#1 ChatGPT` *(✅ Hoàn thiện Master V7.0 SEO/GEO)* → `#2 Adobe (8)` → `#3 CapCut (10)` → `#4 Google AI / Gemini (7)` → `#5 ElevenLabs (1)` → `#6 Office 365 (2)` → `#7 Kaspersky (12)`.
2. **Đợt 1 (7 SP mới — 30 gói):** `Claude AI (6)` · `Copilot (2)` · `Gamma AI (2)` · `Canva Pro (3)` · `Zoom (9)` · `Key Win (2)` · `Kahoot (6)`.
3. **Đợt 2 (8 SP mới — 18 gói):** `Figma (2)` · `Notion (2)` · `Wordwall (4)` · `Udemy (1)` · `Coursera (1)` · `Elsa Speak (3 — chờ chốt phương án bán)` · `Busuu (1)` · `Duolingo (4)`.
4. **Đợt 3 (6 SP mới — 17 gói):** `Grok (3 — chờ giá)` · `Heygen (1)` · `Seedance (6)` · `Higgsfield (3)` · `Kling (2)` · `Quizlet (2)`. *(Bỏ qua Autodesk & Google Workspace theo chỉ đạo họp 16/12).*
