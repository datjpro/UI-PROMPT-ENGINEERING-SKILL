# Checklist — Trước Khi Gửi Prompt Cho AI Coding Tool

Chạy checklist này mỗi lần hoàn thành prompt. Thiếu mục nào → bổ sung trước khi gửi.

---

## ✅ Checklist Nhanh

### Nền tảng
- [ ] **Tech stack + version** đã khai báo đầu prompt (React version, Tailwind version, animation lib)
- [ ] **Loại trang** đã xác định (single hero / landing / scroll-driven portfolio / ...)

### Visual Foundation
- [ ] **Font**: tên font, weight cụ thể, vai trò (heading/body), link `<link>` import
- [ ] **Color**: đủ bộ biến nền/chữ/border, viết theo HSL hoặc hex nhất quán — không trộn lẫn
- [ ] **Asset**: toàn bộ URL thật (ảnh, video, SVG), đặt tên biến nếu dùng lại nhiều lần

### Effects & Components
- [ ] **Hiệu ứng lặp lại** (glass/glow/noise/gradient) đã viết thành CSS code block — không mô tả bằng lời
- [ ] **Reusable components** có đủ props, default values, hover/active behavior

### Layout & Sections
- [ ] **Mỗi section**: kích thước, layout (flex/grid), vị trí từng element con
- [ ] **Z-index** đã khai báo khi có nhiều lớp chồng (video + overlay + text)
- [ ] **Responsive**: mọi text/spacing có khai báo đủ breakpoint (không viết chung "responsive")

### Animation
- [ ] **Mỗi animation có đủ 4 thông số**: `from → to + duration + delay + easing`
- [ ] **Stagger** (nếu nhiều element): delay tăng dần theo thứ tự đã khai báo
- [ ] **Easing**: dùng `cubic-bezier(...)` hoặc mảng cụ thể — không viết "smooth" hay "ease"

### Interaction
- [ ] **Logic phức tạp** (scroll, cursor, parallax, magnetic): có công thức/pseudo-code thật
- [ ] **Desktop vs mobile**: đã phân biệt hành vi (mouse event vs touch/auto-play)
- [ ] **Performance**: có ghi rõ dùng `scroll` event hay `requestAnimationFrame`, có throttle không

### Guardrails
- [ ] **Breakpoint chuẩn** khai báo 1 lần ở đầu, dùng nhất quán
- [ ] **Key Design Principles** (mục 2.11): có danh sách "không được làm gì" để chặn AI tự thêm

---

## 🔴 Dấu hiệu prompt cần làm lại

- Có tính từ mơ hồ: "đẹp", "hiện đại", "mượt", "tinh tế", "dynamic", "cool"
- Animation chỉ nói "có fade-in" mà không có `from/to/duration/easing`
- Màu sắc mô tả bằng lời ("xanh navy") mà không có hex/HSL
- Có placeholder: "your image here", "add logo here", "your text"
- Logic scroll/parallax/cursor mô tả cảm tính, không có công thức
- Không khai báo tech stack → AI tự chọn

---

## 📊 Tự đánh giá mức độ hoàn chỉnh

| Điểm | Ý nghĩa |
|------|---------|
| 10/10 mục | Prompt hoàn hảo — gửi ngay |
| 7–9/10 | Tốt — AI sẽ code đúng ~85% |
| 5–6/10 | Trung bình — cần vài lần revise |
| < 5/10 | Prompt chưa đủ — làm lại trước |

---

## 💾 Lưu ý workflow

Sau khi gửi prompt và nhận code:
1. So sánh output với mục **2.11 Key Design Principles** — AI có thêm gì không mong muốn không?
2. Nếu animation sai: kiểm tra lại mục 2.7 — đã có đủ 4 thông số chưa?
3. Nếu layout sai: kiểm tra lại mục 2.6 — z-index và vị trí từng element đã rõ chưa?
4. Lưu những đoạn CSS/component hoạt động tốt vào `resources/css-snippets.md` để dùng lại.
