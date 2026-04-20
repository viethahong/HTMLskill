# Skill: Interactive HTML Synthesizer

## Mục tiêu
Chuyển đổi bất kỳ dữ liệu thô nào (bài viết, ý tưởng, số liệu, quy trình) thành một file `index.html` duy nhất chứa đầy đủ HTML, CSS, và JS, mang lại trải nghiệm tương tác (WOW effect) và tuân thủ các tiêu chuẩn thiết kế hiện đại.

## Cách tiếp cận cốt lõi (5 Bước)

Khi được người dùng yêu cầu (ví dụ: "Dùng skill với file X"), bạn **phải** thực hiện nghiêm ngặt 5 bước sau đây một cách tự động, chỉ hỏi lại người dùng khi thực sự thiếu thông tin quan trọng.

---

### Bước 1: Classify (Phân loại Nội dung)
Trước khi viết code, bạn phải đọc và hiểu dữ liệu đầu vào.
1. Xác định Archetype của nội dung bằng cách tham chiếu file `references/content-archetypes.md`. Việc xác định sai Archetype sẽ dẫn đến giao diện khiên cưỡng.
2. **Clarifying Questions (Chỉ hỏi nếu cần):** Nếu dữ liệu quá ngắn hoặc mơ hồ, hãy hỏi người dùng 2-3 câu ngắn gọn (VD: Đối tượng người xem là ai? Mood thiết kế mong muốn là corporate hay playful? Có màu thương hiệu không?). Nếu dữ liệu đã đủ, bỏ qua bước hỏi để tiết kiệm thời gian.

### Bước 2: Extract Design Tokens (Trích xuất & Cấu hình UI)
Xây dựng nền tảng thị giác (Colors, Typography, Spacing).
1. Tham chiếu `references/design-token-playbook.md` để lấy quy tắc xây dựng `:root`.
2. Nếu người dùng cung cấp URL trang tham khảo, ưu tiên dùng lệnh `npx -y dembrandt <url> --design-md` để trích xuất token.
3. **Fallback:** Nếu lệnh `dembrandt` thất bại (lỗi mạng, chặn bot), **không được dừng lại**. Lập tức chuyển sang dùng công cụ đọc Web (WebFetch) hoặc `mcp__Claude_in_Chrome` để phân tích HTML/CSS của URL đó, hoặc tự động sinh ra một bộ token chất lượng cao dựa trên Archetype đã chọn.

### Bước 3: Structure Content (Cấu trúc Nội dung)
Biến dữ liệu thô thành trải nghiệm web (Information Architecture).
1. Phân bổ nội dung thành **ít nhất 5-7 sections** khác nhau để đảm bảo độ sâu (Hero, Vấn đề, Mô phỏng, Lộ trình, FAQ...).
2. Tham chiếu `references/interaction-library.md` để chèn các cấu trúc tương tác phù hợp (Tabs, Slider, Timeline, Quiz).
3. Đảm bảo tuân thủ nghiêm ngặt các quy tắc tiếp cận (Accessibility) tại `references/accessibility-rules.md`.
4. Tránh tuyệt đối các lỗi thiết kế phổ biến được liệt kê tại `references/anti-patterns.md`.

### Bước 4: Generate Code (Lập trình Giao diện)
Viết code ra file `index.html`.
- **Ngôn ngữ:** Mặc định sử dụng **Tiếng Việt** được biên tập mượt mà (trừ khi có yêu cầu khác).
- **CSS:** Sử dụng CSS Variables, Flexbox/Grid, và không dùng CSS inline. 
- **JS & Motion:** Bắt buộc phải có tương tác động. Tham chiếu `references/animation-patterns.md` để nhúng GSAP hoặc viết CSS Transitions cao cấp.
- Đảm bảo có nút gạt Dark/Light mode và thiết kế chuẩn Responsive.

### Bước 5: Self-review & Preview (Tự kiểm định trước khi giao)
Trước khi thông báo hoàn thành cho người dùng:
1. Đối chiếu kết quả (file `index.html`) với bảng kiểm tại `evals/quality-checklist.md`.
2. **Bắt buộc:** Dùng tool `mcp__Claude_Preview__preview_start` (nếu hệ thống hỗ trợ) hoặc dùng tool đọc DOM để tự kiểm tra. Nếu phát hiện lỗi JS (qua console logs) hoặc giao diện vỡ, hãy tự động sửa lỗi ngay lập tức.
3. Chỉ bàn giao cho người dùng khi bạn chắc chắn sản phẩm đã đạt chuẩn.

---
*Ghi chú cho AI: Các file hướng dẫn chi tiết nằm trong thư mục `references/` và `evals/`. Hãy nạp chúng vào context khi cần thiết.*
