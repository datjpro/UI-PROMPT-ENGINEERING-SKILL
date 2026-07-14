# Nguyên lý cốt lõi — Tại sao cần prompt chi tiết?

## Vấn đề với prompt mơ hồ

Khi bạn nói "làm hero section đẹp, tối màu, mượt" — AI coding tool phải tự quyết định:
- "Đẹp" = palette màu nào?
- "Tối" = `#0a0a0a`? `hsl(220, 30%, 8%)`? `#1a1a2e`?
- "Mượt" = animation 0.3s? 0.8s? có easing gì?
- Font nào? Bao nhiêu breakpoint? Glass effect hay solid?

Mỗi chỗ AI "tự đoán" là 1 lần kết quả có thể lệch ý bạn. Với 10 câu hỏi trong 1 prompt, xác suất AI làm đúng 100% là rất thấp.

## 7 nguyên lý (áp dụng cho mọi prompt UI)

### 1. Giá trị cụ thể, không tính từ mơ hồ

| ❌ Mơ hồ | ✅ Cụ thể |
|----------|-----------|
| "màu tối" | `background: hsl(220, 30%, 8%)` |
| "animation mượt" | `0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94)` |
| "font đẹp" | `'Inter', weight 400/600/700, from Google Fonts` |
| "có hiệu ứng glass" | Copy nguyên block CSS (xem resources/css-snippets.md) |
| "responsive" | `mobile < 640px, tablet 640–1024px, desktop ≥ 1024px` |

### 2. Tech stack khai báo cứng ngay đầu

Nếu không khai báo, AI sẽ tự chọn — đôi khi chọn Next.js khi bạn muốn Vite, chọn Tailwind v3 khi bạn đang dùng v4, hoặc chọn thư viện animation bạn chưa cài.

```
React 18 + Vite 5 + TypeScript + Tailwind CSS 3.4
+ Framer Motion 11 + lucide-react
```

### 3. Hiệu ứng lặp = class/component riêng

Nếu glass effect xuất hiện ở nav, card, modal → viết 1 lần thành `.liquid-glass`, dùng lại.  
Đừng mô tả bằng lời 3 lần — AI sẽ implement 3 kiểu khác nhau.

### 4. Animation luôn có đủ 4 thông số

```
from { opacity: 0; transform: translateY(24px); }
to   { opacity: 1; transform: translateY(0); }
duration: 0.8s | delay: 0.15s | easing: ease-out
```

Nếu viết "có fade-in animation" mà không có 4 thông số này → AI tự đặt giá trị → kết quả trông rẻ.

### 5. Layout theo lớp z-index + section

Mô tả từng section: kích thước, flex/grid, vị trí từng con phần tử, z-index khi có lớp chồng.  
Không mô tả "tổng thể trông như này" rồi để AI tự sắp xếp.

### 6. Logic tương tác = công thức/pseudo-code

```js
// Lerp smoothing cho cursor follow
current = current + (target - current) * 0.08

// Video scrub theo scroll
progress = clamp(0, 1, (scrollY - sectionTop) / sectionHeight)
videoEl.currentTime = progress * videoDuration
```

Viết pseudo-code bằng lời → AI interpret sai ~50% trường hợp.  
Viết công thức toán → AI implement đúng ~95%.

### 7. Asset URL thật, không placeholder

```
❌ "your hero image here"
✅ https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=1920
```

Placeholder → AI sẽ tạo `<img src="placeholder.jpg">` → bạn phải fix sau.

## Kết luận

Khi viết prompt, **mỗi mục không điền được số/giá trị cụ thể = ý tưởng chưa đủ rõ**.  
Lúc đó: tự quyết định 1 giá trị hợp lý theo vibe đã nêu, đánh dấu là "giả định" để review sau.  
Đừng để trống — để trống = cho AI đoán.
