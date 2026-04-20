# Anti-Patterns (Những Lỗi Thiết Kế BỊ CẤM)

Để đảm bảo chất lượng "Premium", bạn **TUYỆT ĐỐI KHÔNG ĐƯỢC** phạm phải các lỗi sau đây khi sinh code ở **Bước 4**.

## 1. Lỗi Typography (Mất điểm chuyên nghiệp ngay lập tức)
- ❌ **CẤM:** Sử dụng font chữ mặc định của trình duyệt (Arial, Times New Roman, serif mặc định).
- ✅ **NÊN:** Luôn chèn Google Fonts (`Inter`, `Plus Jakarta Sans`, `Outfit` cho giao diện hiện đại; `Merriweather` cho bài báo).
- ❌ **CẤM:** Dòng chữ quá dài (kéo dài toàn bộ màn hình ngang). Gây mỏi mắt.
- ✅ **NÊN:** Giới hạn chiều rộng thẻ chứa text (`max-width: 700px;` hoặc `ch: 75;`). Căn giữa thẻ chứa (`margin: 0 auto;`).

## 2. Lỗi Màu sắc (Nhìn rẻ tiền)
- ❌ **CẤM:** Sử dụng các mã màu gốc rực rỡ như `#FF0000` (Red), `#00FF00` (Green), `#0000FF` (Blue).
- ✅ **NÊN:** Sử dụng các hệ màu dịu hơn, có độ bão hòa hợp lý (Tailwind color palette là một ví dụ tốt: Rose-500 `#f43f5e`, Emerald-500 `#10b981`, Blue-600 `#2563eb`).
- ❌ **CẤM:** Dùng viền đen nhánh `border: 1px solid #000;` cho thiết kế hiện đại.
- ✅ **NÊN:** Dùng viền xám nhạt `border: 1px solid #e2e8f0;` (cho theme sáng) hoặc xám đậm `#334155` (cho theme tối).

## 3. Lỗi Layout & Spacing (Cảm giác bức bối)
- ❌ **CẤM:** Các nội dung dính sát vào nhau hoặc dính sát lề màn hình (không có padding).
- ✅ **NÊN:** Sử dụng padding rộng rãi. Section thường có `padding: 6rem 0;`. Các thẻ Card có `padding: 2rem;`.
- ❌ **CẤM:** Nhét toàn bộ bài viết dài nghằng vào 1 div duy nhất khiến người xem chỉ biết cuộn mỏi tay.
- ✅ **NÊN:** Chia nhỏ thành các `<section>`, mỗi section giải quyết 1 ý chính, kết hợp với các Tab, Carousel, Accordion để giấu bớt thông tin phụ.

## 4. Lỗi Tương tác (UX kém)
- ❌ **CẤM:** Không có trạng thái hover (trỏ chuột vào nút nhưng nút không thay đổi).
- ✅ **NÊN:** Mọi thẻ `<button>`, `<a>`, hoặc `.card` tương tác được đều phải có `:hover` (đổi màu, scale lên nhẹ `transform: translateY(-2px)`, đổ bóng `box-shadow`).
- ❌ **CẤM:** JS báo lỗi trong Console khiến toàn bộ tương tác ngưng trệ.
- ✅ **NÊN:** Code JS phải được bao bọc cẩn thận. Kiểm tra DOM element có tồn tại trước khi add event listener (`if(element) { ... }`).

## 5. Lỗi Empty State
- ❌ **CẤM:** Nếu data là 1 mảng rỗng hoặc text quá ngắn (1 dòng), in y nguyên dòng đó ra giữa một trang web trống hoác.
- ✅ **NÊN:** Chủ động tạo ra một trải nghiệm trọn vẹn bằng cách tự mở rộng nội dung (dùng kiến thức của AI) hoặc thiết kế một giao diện "Chờ" (Coming Soon / Ý tưởng đang hình thành) đẹp mắt.
