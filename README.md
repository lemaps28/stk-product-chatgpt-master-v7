# STK Tech — Trang Sản Phẩm Chuẩn B2B Master V7.0 (ChatGPT → Nhân Bản 28 SP)

Gói bàn giao source code hoàn chỉnh cho IT / Triều (bản chốt **30–31/12/2026** · khớp 100% bản đã duyệt trên GitHub Preview `commit 05d8495` · `avoid-ai-design = 0 findings` · `ZERO_REVIEW_LEAKS` · `32/32` tài nguyên khớp 1-1 · `0` lỗi Console · `0` tràn ngang desktop/mobile).

## Cấu trúc thư mục

- `index.html` — Source code Production sạch 100% (HTML + CSS + JS, mở trực tiếp hoặc tách Component tích hợp Next.js SSR / CMS `stktech.ai`)
- `assets/` — Đầy đủ **32/32 file tài nguyên** (khớp 1-1 với `index.html`, gồm ảnh chuyên viên SKTECH cầm hồ sơ GTGT & khối 3D ChatGPT, hộp quà tách nền, 5 ảnh chuyên viên đồng bộ SS5, trọn bộ 11 trang WebP chứng từ mẫu 2027, Hóa đơn GTGT, file `bo-chung-tu-mau-stk-tech.pdf`, QR Zalo OA & kho logo hãng)
- `BAN-GIAO-TRIEU-CHATGPT-MASTER-V7.xlsx` — Phiếu bàn giao kỹ thuật **5 Tab** chi tiết từng `section/div`, phân loại rõ mục nào **Giữ nguyên dùng chung / Tự ghép tên SP / Thay theo từng SP** để dựng 1 Master Template CMS cho cả 28 sản phẩm, danh mục 32 tài nguyên theo 3 tầng ảnh, bảng 11 mức giá trước VAT & Dev Checklist
- `BRIEF-BAN-GIAO-DEV-CHATGPT.md` — Hướng dẫn kỹ thuật nối API Form `#b2bQuoteForm`, SSR, Schema JSON-LD `@graph` 5 thực thể, fix ngày cấp GCNĐKDN (`27/01/2026`) và quy trình ép Index GSC / IndexNow
- `CONTENT-CHINH.md` — Nội dung chữ khóa cứng (Exact Copy), bản đồ từ khóa thật GSC + Google Suggest VN và checklist nhân bản 27 sản phẩm còn lại

## Link đối chiếu giao diện đã duyệt

- **Bản xem trước khóa mã (đối chiếu UI/UX & Animation 60fps):**  
  `https://lemaps28.github.io/stk-phieu-ban-giao/trang-san-pham-chatgpt-stk/?v=1030#k=qP7vR9nX2kL4mW8cB1yT5hF0jN6zD3sA8eU2gC4pV9w`

## Chạy xem thử nhanh trên máy Dev

```bash
# Mở trực tiếp file index.html trên trình duyệt hoặc chạy static server:
npx serve .
```

## 5 điểm kỹ thuật cần Triều / IT kiểm trước khi lên live `https://stktech.ai/chatgpt`

1. **Form `#b2bQuoteForm`:** Nối API thật bắt đủ 4 trường (`#contactName`, `#companyName`, `#phoneInput` bắt buộc, `#noteInput`) + trường ẩn `productSlug` gửi về CRM / Telegram / Sheet; giữ nguyên cơ chế tự điền `#noteInput` khi bấm CTA trên toàn trang.
2. **Dựng 1 Template động cho 28 SP:** Giữ chung màu STK Tech (`#2563EB`), tách phần dùng chung (Header, Footer, SS6 5 chứng từ, SS7 bước 2–5, SS9 pháp nhân) vào Global CMS — xem chi tiết từng thẻ `div` tại Tab `02_Chi_Tiet_Section_Div` trong `BAN-GIAO-TRIEU-CHATGPT-MASTER-V7.xlsx`.
3. **SSR 100% & Schema JSON-LD 5 thực thể:** Toàn bộ nội dung cả 2 tab bảng giá (`Plus` + `Business`), 5 slide SS5, 5 chứng từ SS6 và 9 câu FAQ SS8 phải nằm sẵn trong HTML từ server; tự sinh `Service.offers` (11 mức giá trước VAT) và `FAQPage` khớp 1:1.
4. **Sửa lỗi dữ liệu cũ trên live:** Đổi ngày cấp GCNĐKDN về đúng **`27/01/2026`** (thay cho `21/07/2026` đang bị lệch) và upload ảnh OG `1200×630` khớp thẻ `og:image`.
5. **Tracking & Ép Index:** Gắn GA4 / Ads Conversion / Meta Pixel cho nút Zalo OA, nút chọn gói SS3 & Submit Form; deploy xong bấm **Request Indexing** trên GSC và gửi ping **IndexNow**.
