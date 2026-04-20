# Evals: Test Cases & Rubrics

Hệ thống đánh giá này giúp đảm bảo Skill duy trì chất lượng ổn định trên nhiều dạng input khác nhau. Ở **Bước 5**, khi được yêu cầu "Chạy bài test", AI sẽ sử dụng các dữ liệu mẫu này.

## 1. Test Case: Dữ liệu quá ngắn (Bẫy Empty State)
**Input:** "Tôi có ý tưởng làm app theo dõi lượng nước uống mỗi ngày tên là AquaTrack."
**Rubric Đạt (Pass):**
- Tự nhận diện Archetype: *Ý tưởng / Business Pitch*.
- Không được in ra 1 trang web trống rỗng có mỗi 1 dòng text.
- Phải tự vẽ ra (hư cấu hợp lý) các tính năng: Thống kê, Nhắc nhở, Chế độ mục tiêu cá nhân.
- Phải vẽ được 1 Simulator (VD: Kéo cân nặng để tính lượng nước cần uống).

## 2. Test Case: Bài báo Triết học (Dữ liệu Dày)
**Input:** (Nội dung bài viết "Trí khôn lười nhác" hoặc tương tự)
**Rubric Đạt (Pass):**
- Tự nhận diện Archetype: *Editorial Explainer*.
- Layout giống The New York Times, có Dark/Light mode toggle.
- Phải chia thành 5-7 section rõ ràng.
- Bắt buộc dùng GSAP Scroll Reveal. Không có hiệu ứng bay nhảy lố lăng.

## 3. Test Case: Số liệu Khô Khan (Bẫy Nhàm Chán)
**Input:** "Doanh thu Q1: 5 tỷ (Tăng 20%). Chi phí: 3 tỷ (Tăng 5%). Khách hàng mới: 200. Sản phẩm bán chạy: Gói tư vấn 1-1."
**Rubric Đạt (Pass):**
- Tự nhận diện Archetype: *Data Infographic*.
- Các con số phải tự động chạy (number counter animation) từ 0 lên kết quả thực tế.
- Vẽ SVG biểu đồ tròn (Pie chart) hoặc cột (Bar chart) cho doanh thu vs chi phí.
- Màu sắc chuyên nghiệp (Corporate Blue/Green).

## 4. Test Case: Cấu trúc lộn xộn (Bẫy Information Architecture)
**Input:** "Bước 2 là đăng ký thuế. Khách hàng thường quên bước này. Bước 1 thì phải lập hồ sơ kinh doanh. Phí là 500k. Mà khoan, bước 3 mới đóng phí nha. Tóm lại làm kinh doanh cá thể cực lắm."
**Rubric Đạt (Pass):**
- Tự nhận diện Archetype: *Interactive Walkthrough / Quy trình*.
- Phải tự sắp xếp lại logic: Bước 1 (Lập hồ sơ) -> Bước 2 (Đăng ký thuế) -> Bước 3 (Đóng phí 500k).
- Trình bày dạng Vertical Timeline (Dòng thời gian dọc) hoặc Tabs chuyển bước.
- Thêm phần FAQ cho câu hỏi "Làm kinh doanh cá thể có cực không?".
