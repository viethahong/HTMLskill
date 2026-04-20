# Interaction Library

Các thành phần tương tác giúp biến một trang web tĩnh thành một công cụ phân tích/học tập. Dưới đây là logic JS cơ bản cho các UI components thường dùng ở **Bước 3**.

## 1. Trình mô phỏng / Slider Calculator (Hay dùng cho Archetype: Landing Page / Infographic)
Cho phép người dùng thay đổi đầu vào và xem kết quả trực tiếp.

```javascript
// HTML: <input type="range" id="mySlider" min="0" max="100" value="50">
// HTML: <div id="result">Kết quả</div>

const slider = document.getElementById('mySlider');
const result = document.getElementById('result');

slider.addEventListener('input', (e) => {
    const val = parseInt(e.target.value);
    
    // Logic tính toán ở đây
    let output = "";
    if (val < 30) {
        output = "Rủi ro cao";
        result.style.color = "var(--danger)";
    } else {
        output = "An toàn";
        result.style.color = "var(--success)";
    }
    
    result.innerText = `Chỉ số: ${val} - Trạng thái: ${output}`;
});
```

## 2. Hệ thống Tabs Đa Lớp (Hay dùng cho Archetype: Codebase / Docs / Walkthrough)
Giúp tổ chức lượng thông tin lớn mà không làm rối màn hình.

```javascript
function openTab(tabId, element) {
    // 1. Ẩn tất cả nội dung
    document.querySelectorAll('.tab-content').forEach(tab => tab.style.display = 'none');
    // 2. Bỏ class active ở tất cả nút
    document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
    
    // 3. Hiển thị tab được chọn
    document.getElementById(tabId).style.display = 'block';
    element.classList.add('active');
}
```

## 3. Thẻ lật 3D - Flip Card (Hay dùng cho Archetype: Glossary / So sánh)
Tạo hiệu ứng "khám phá" thông tin.

```css
/* Chỉ cần CSS, không cần JS */
.flip-card { perspective: 1000px; cursor: pointer; }
.flip-card-inner { position: relative; transition: transform 0.6s; transform-style: preserve-3d; }
.flip-card:hover .flip-card-inner { transform: rotateY(180deg); }
.flip-card-front, .flip-card-back { position: absolute; backface-visibility: hidden; }
.flip-card-back { transform: rotateY(180deg); background: var(--accent-primary); }
```

## 4. Accordion / FAQ (Dùng cho mọi Archetype)
Giấu câu trả lời, click để mở.

```javascript
function toggleAccordion(element) {
    const content = element.nextElementSibling;
    const icon = element.querySelector('.icon');
    
    if (content.style.maxHeight) {
        // Đang mở -> Đóng lại
        content.style.maxHeight = null;
        icon.style.transform = "rotate(0deg)";
    } else {
        // Đang đóng -> Mở ra
        content.style.maxHeight = content.scrollHeight + "px";
        icon.style.transform = "rotate(180deg)";
    }
}
```

## 5. Cây quyết định / Mini Quiz
Cho phép người dùng tương tác để đi đến một kết luận (Dùng ở cuối các bài viết/Framework).
- Logic: Ẩn hiện các `<div class="quiz-step">` dựa trên nút người dùng bấm.
- Dùng `classList.remove('hidden')` và `classList.add('hidden')` để điều hướng mượt mà.
