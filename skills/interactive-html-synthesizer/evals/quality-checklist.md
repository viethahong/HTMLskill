# Bảng Kiểm Tra Chất Lượng (Quality Checklist)

Ở **Bước 5**, bạn KHÔNG ĐƯỢC bàn giao sản phẩm nếu chưa tự chấm điểm qua danh sách này. Nếu phát hiện vi phạm, phải tự động sửa code ngay lập tức.

## 1. Hiệu năng & Kỹ thuật (Performance & Tech)
- [ ] **File Size:** Tổng dung lượng file HTML sinh ra (không tính các link thư viện CDN ngoài) phải `< 500KB`.
- [ ] **Console Errors:** Kiểm tra xem code JS có khả năng sinh lỗi khi render không (Thiết lập biến an toàn, check `null` DOM elements).
- [ ] **Single File:** Đảm bảo toàn bộ HTML, CSS, JS nằm trọn trong 1 file `index.html`.

## 2. Thẩm mỹ & UI/UX (Aesthetics)
- [ ] **No Default Styling:** Không dùng font chữ mặc định, màu nút bấm mặc định (nút xám viền đen).
- [ ] **Contrast Ratio:** Chữ trên nền phải đạt tỷ lệ tương phản chuẩn (Text xám nhạt trên nền trắng sẽ rớt kiểm định).
- [ ] **Hover States:** Ít nhất 80% các phần tử có thể click được (links, buttons, cards) phải có hiệu ứng CSS `:hover`.
- [ ] **Mobile Responsive:** Mọi flex-container và grid phải có `@media (max-width: 768px)` để sắp xếp lại thành 1 cột trên điện thoại.

## 3. Độ sâu cấu trúc (Depth)
- [ ] **Section Count:** Phải có tối thiểu 5-7 `<section>` khác nhau (Ví dụ: Hero, Overview, Deep Dive, Simulation, FAQ, CTA). Không được gộp tất cả vào 1 cục.
- [ ] **Rich Elements:** File phải chứa ít nhất 3 trong số các elements sau:
    - [ ] SVG Diagram tự vẽ.
    - [ ] Hệ thống Tabs.
    - [ ] Interactive Slider/Trình mô phỏng.
    - [ ] Flip Cards / Accordion.

## 4. Tương tác (Interactions)
- [ ] **Motion:** Có sử dụng GSAP (ưu tiên) hoặc CSS Animation (`@keyframes`) cho ít nhất 1 khu vực (VD: Tiêu đề hoặc Scroll Reveal).
- [ ] **Smooth Scroll:** Đã bật `scroll-behavior: smooth;` ở `:root` hoặc `*`.
- [ ] **Theme Toggle:** (Khuyến khích) Có nút chuyển đổi Dark / Light mode (Bắt buộc với Archetype Codebase/Dashboard).

## Khắc phục lỗi (Error Boundary)
Nếu chạy tool Preview hoặc tự kiểm tra thấy lỗi:
- Chữ tràn lề ngang trên mobile -> Thêm `overflow-x: hidden;` cho `body` và `max-width: 100%;` cho ảnh/svg.
- GSAP không chạy -> Check xem link CDN có đúng `<script>` tag không, và đã đặt JS ở cuối thẻ `<body>` chưa.
