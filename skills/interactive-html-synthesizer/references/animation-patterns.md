# Animation Patterns (GSAP)

Không lạm dụng animation. Hiệu ứng phải phục vụ cho mục đích điều hướng sự chú ý hoặc tăng tính "Wow" đúng lúc. Luôn chèn GSAP qua CDN.

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>
```

## 1. Hero Entry (Dùng cho mọi Archetype)
Khi vừa mở trang web, tiêu đề chính cần xuất hiện mượt mà.

```javascript
// Fade in up
gsap.from(".hero-title", { duration: 1.2, y: 50, opacity: 0, ease: "power4.out" });
gsap.from(".hero-desc", { duration: 1, y: 20, opacity: 0, ease: "power3.out", delay: 0.3 });
gsap.from(".hero-cta", { duration: 0.8, scale: 0.9, opacity: 0, ease: "back.out(1.5)", delay: 0.6 });
```

## 2. Scroll Reveal (Dùng nhiều cho Editorial/Landing Page)
Các section hiện dần ra khi người dùng cuộn chuột tới. Giúp nội dung không bị ngợp.

```javascript
gsap.registerPlugin(ScrollTrigger);

// Gắn class .reveal vào các section cần hiệu ứng
gsap.utils.toArray(".reveal").forEach((elem) => {
    gsap.from(elem, {
        scrollTrigger: {
            trigger: elem,
            start: "top 85%", // Kích hoạt khi top của element chạm 85% màn hình
        },
        duration: 1,
        y: 60,
        opacity: 0,
        ease: "power2.out"
    });
});
```

## 3. Parallax Scroll (Tạo chiều sâu)
Áp dụng cho các hình ảnh nền, khối trang trí SVG trôi với tốc độ chậm hơn tốc độ cuộn.

```javascript
gsap.to(".parallax-bg", {
    yPercent: 30, // Trôi xuống 30% chiều cao của nó
    ease: "none",
    scrollTrigger: {
        trigger: ".parallax-section",
        start: "top bottom", 
        end: "bottom top",
        scrub: true // Animation chạy đồng bộ với thanh cuộn
    }
});
```

## 4. Line Drawing (Tuyệt vời cho SVG Diagrams / Quy trình)
Giúp sơ đồ quy trình trông có vẻ "đang được vẽ" theo thời gian thực.

```javascript
// Đảm bảo SVG path có stroke-dasharray và stroke-dashoffset bằng tổng độ dài path
gsap.from(".svg-path", {
    scrollTrigger: ".diagram-container",
    strokeDashoffset: 1000, // Độ dài của path (cần tính toán bằng JS hoặc hardcode)
    duration: 2.5,
    ease: "power2.inOut"
});
```

## Lưu ý về Prefers-Reduced-Motion
Tôn trọng thiết lập của HĐH. Nếu người dùng không muốn thấy hiệu ứng, hãy tắt GSAP.
```javascript
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if (prefersReducedMotion) {
    gsap.config({ autoSleep: 60, force3D: false });
    // Tắt toàn bộ animation hoặc set duration = 0
}
```
