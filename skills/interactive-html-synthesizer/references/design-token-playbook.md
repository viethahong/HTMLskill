# Design Token Playbook

File này hướng dẫn cách xây dựng nền tảng CSS vững chắc ở **Bước 2**. 

## Nguyên tắc cốt lõi: CSS Variables (`:root`)
Không bao giờ dùng mã màu hard-code trong các class. Toàn bộ thiết kế phải được kiểm soát từ `:root`.

```css
:root {
  /* Colors */
  --bg-primary: #ffffff;
  --bg-surface: #f8fafc;
  --text-main: #0f172a;
  --text-muted: #64748b;
  --accent-primary: #2563eb; /* Màu nhấn thương hiệu */
  --accent-hover: #1d4ed8;
  --danger: #ef4444;
  --success: #10b981;
  
  /* Typography */
  --font-sans: 'Inter', 'Plus Jakarta Sans', sans-serif;
  --font-serif: 'Merriweather', serif; /* Dùng cho Editorial */
  
  /* Spacing & Layout */
  --radius-sm: 8px;
  --radius-md: 16px;
  --radius-lg: 24px;
  --container-max: 1200px;
  
  /* Animation */
  --transition-smooth: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Dark mode toggle support */
[data-theme="dark"] {
  --bg-primary: #0a0a0a;
  --bg-surface: #141414;
  --text-main: #f8fafc;
  --text-muted: #94a3b8;
  --border-color: #262626;
}
```

## Chiến lược Trích xuất (Extraction Strategies)

Khi người dùng cung cấp URL để học hỏi style (ví dụ: "Tham khảo style từ apple.com"):

### Ưu tiên 1: Lệnh `dembrandt`
- Chạy: `npx -y dembrandt <url> --design-md`
- Phân tích file markdown trả về để lấy bảng màu và font chữ.

### Ưu tiên 2: Fallback bằng WebFetch
- Nếu lệnh `dembrandt` bị lỗi mạng, timeout, hoặc site chặn bot (403 Forbidden). **Không được hoảng loạn hay dừng quy trình.**
- Dùng công cụ `read_url_content` (hoặc cURL) để kéo HTML của trang web đó về.
- Tìm kiếm các thẻ `<style>`, thuộc tính `color:`, `background-color:`, và link Google Fonts trong thẻ `<head>`. Tự động suy luận Design Tokens từ đó.

### Ưu tiên 3: Fallback bằng AI Intuition (Trực giác AI)
- Nếu URL không thể truy cập hoàn toàn, hãy phân tích mô tả của người dùng hoặc tên thương hiệu.
- Tự động áp dụng một bộ màu chuyên nghiệp tương ứng với `Content Archetype`. (Ví dụ: Trang công nghệ -> Dark theme + Neon Cyan/Purple; Trang tài chính -> White + Navy Blue + Emerald Green).

## Xử lý Dark/Light Mode
Mọi thiết kế đều nên có khả năng chuyển đổi giao diện (đặc biệt là Archetype: Codebase/Technical).
- Thêm thuộc tính `data-theme="dark"` vào thẻ `<html>`.
- Viết một đoạn JS nhỏ để gán sự kiện click vào nút chuyển đổi theme (Toggle button).
