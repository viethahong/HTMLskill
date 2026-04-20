# Accessibility & SEO Rules

Sự khác biệt giữa một "bản nháp" và một sản phẩm "Premium" nằm ở khả năng tiếp cận (Accessibility - a11y) và nền tảng SEO. Bắt buộc tuân thủ các quy tắc này ở **Bước 3** và **Bước 4**.

## 1. Meta Tags (SEO & Social Sharing)
Mọi trang HTML sinh ra đều phải có đầy đủ bộ meta tags chuẩn trong thẻ `<head>`.

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="[Mô tả ngắn gọn, súc tích 150 ký tự]">
<!-- Open Graph cho Social Media -->
<meta property="og:title" content="[Tiêu đề hấp dẫn]">
<meta property="og:description" content="[Mô tả]">
<meta property="og:type" content="article">
<title>[Tiêu đề chính] | Antigravity</title>
```

## 2. Semantic HTML
Sử dụng thẻ đúng mục đích. Không dùng `<div>` cho mọi thứ.
- Dùng `<header>`, `<main>`, `<section>`, `<footer>`, `<article>`, `<aside>`, `<nav>`.
- **Tuyệt đối:** Chỉ có duy nhất một thẻ `<h1>` trên toàn trang. Dùng `<h2>`, `<h3>` theo đúng thứ bậc (Hierarchy).

## 3. Keyboard Navigation (Điều hướng bằng phím)
- Các nút tương tác (Tabs, Accordion, Slider) phải sử dụng thẻ `<button>` hoặc `<input>`, KHÔNG dùng `<div onclick="...">`.
- Nút bấm và links phải có CSS `:focus` hoặc `:focus-visible` rõ ràng.

```css
button:focus-visible, a:focus-visible {
    outline: 2px solid var(--accent-primary);
    outline-offset: 2px;
}
```

## 4. ARIA Attributes
- Nếu làm Tabs, phải dùng `role="tablist"`, `role="tab"`, `aria-selected="true/false"`.
- Nếu làm Accordion, dùng `aria-expanded="true/false"`.

## 5. Màu sắc & Độ tương phản (Contrast Ratio)
- Độ tương phản giữa màu chữ và màu nền tối thiểu phải đạt **4.5:1** (Chuẩn WCAG AA).
- Không dùng text màu xám nhạt (VD: `#ccc`, `#999`) trên nền trắng. Thay vào đó dùng `#64748b` hoặc đậm hơn.
- Không dùng text màu đen `#000000` trên nền tối, hãy dùng chữ màu trắng `#ffffff` hoặc `#f8fafc`.

## 6. Xử lý ảnh và SVG
- Nếu tự vẽ SVG inline, không cần nguồn.
- Nếu dùng ảnh (qua URL Placeholder như Unsplash), **bắt buộc** phải có thuộc tính `alt="Mô tả ảnh"`.
- Tránh dùng SVG quá phức tạp làm chậm quá trình render trang. Dùng SVG để vẽ biểu đồ logic (Diagrams) thay vì vẽ nghệ thuật.
