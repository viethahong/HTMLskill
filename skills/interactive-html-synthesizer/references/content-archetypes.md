# Content Archetypes & UI Matrix

Bí quyết để tạo ra giao diện xuất sắc là không nhồi nhét mọi thứ vào chung một khuôn mẫu. Khi phân tích input của người dùng ở **Bước 1**, hãy xác định nó thuộc Archetype nào dưới đây để chọn UI Pattern tương ứng.

## Ma trận Phân loại

| Input Type (Dữ liệu đầu vào) | Phân tích tính chất | UI Archetype (Khuôn mẫu Giao diện) | Elements bắt buộc phải có |
| :--- | :--- | :--- | :--- |
| **Ý tưởng / Business Pitch** | Ngắn gọn, cần sức thuyết phục cao, hướng tới hành động. | **Landing Page + Interactive Simulation** | Hero Banner bùng nổ, Bảng định giá (Pricing), Trình mô phỏng ROI/Tương lai, Nút Call-to-Action (CTA) lớn, Hiệu ứng Glassmorphism. |
| **Bài viết dài / Knowledge** | Triết lý, nghiên cứu sâu, nhiều chữ. Cần giữ chân người đọc. | **Editorial Explainer (Scroll-telling)** | Layout giống báo mạng cao cấp (NYT, The Verge). Có Timeline, Dropcap, SVG Diagram giải thích khái niệm, Chế độ Focus Mode (Reader), và Scroll Reveal nhẹ nhàng. |
| **Codebase / Technical** | Dữ liệu kỹ thuật, API, hướng dẫn sử dụng phần mềm. | **Technical Dashboard / Docs** | Giao diện Dark mode (như IDE). Sidebar điều hướng, Tabs chuyển đổi ngôn ngữ/module, Code blocks có nút Copy, Bảng thông số (Tables) gọn gàng. |
| **Data / Số liệu thống kê** | Các con số khô khan, báo cáo tài chính, biểu đồ. | **Data Infographic** | Các con số tự động chạy (Counters), Biểu đồ tương tác (SVG/Canvas), Thanh tiến trình (Progress bars), Card lật (Flip cards) để giải thích số liệu. |
| **Quy trình / Framework** | Các bước thực hiện (step-by-step), công thức (như 4T, ABC). | **Interactive Walkthrough** | Vertical/Horizontal Timeline, Tabs đa lớp, Cây quyết định (Decision tree) hoặc Quiz trắc nghiệm ở cuối để kiểm tra kiến thức. |

## Quy tắc xử lý Empty State (Trường hợp dữ liệu dị biệt)

- **Input quá ngắn (< 3 câu):** Không được sinh ra một trang web cụt lủn. Bạn **phải** sử dụng AI knowledge base của mình để mở rộng ý tưởng đó ra thành một Landing Page hoàn chỉnh (tự nghĩ ra tính năng, lợi ích, FAQ).
- **Input lộn xộn/Không cấu trúc:** Tự động quy về dạng **Quy trình/Framework**, cố gắng phân tách đống lộn xộn đó thành các bước 1, 2, 3 rõ ràng bằng UI Timeline.
