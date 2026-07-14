# Khung Prompt Chuẩn — 11 Mục (2.0 → 2.11)

Copy khung này, điền theo thứ tự. Mục nào không áp dụng thì bỏ.  
**Thứ tự ưu tiên điền**: tech stack → fonts → color → assets → từng section → animation → interaction.

---

## 2.0 Câu mở đầu (1 dòng, bắt buộc)

```
Build a [loại trang] for [tên brand/sản phẩm] — [mô tả vibe 1 cụm từ].
Use [tech stack đầy đủ].
```

**Loại trang ví dụ**: `single-page hero`, `2-section landing`, `scroll-driven portfolio`,  
`multi-section marketing page`, `full-screen app UI`

**Vibe ví dụ**: `luxury beauty brand`, `3D creator portfolio`, `wearable health device`,  
`dark techno SaaS`, `minimalist fashion editorial`

---

## 2.1 Tech Stack (khai báo cứng)

```
React [version] + Vite [version] + TypeScript
+ Tailwind CSS [version]
+ [animation lib: Framer Motion [ver] / GSAP [ver] + ScrollTrigger / Motion]
+ [thư viện phụ: lucide-react, shadcn/ui, @react-three/fiber, ...]
```

**Lưu ý**:
- Nếu dùng GSAP: ghi rõ plugin (`ScrollTrigger`, `Flip`, ...) + version
- Nếu dùng component library: ghi rõ có dùng shadcn/ui hay tự viết thuần Tailwind
- Nếu không cần framework: `Vanilla HTML + CSS + JS (no build tool)`

---

## 2.2 Fonts

Với **mỗi** font, khai báo đủ 5 thông tin:

```
Font 1: [Tên] — [nguồn: Google Fonts / self-hosted]
  Weights: [400, 600, 700] (hoặc ital@0;1)
  Vai trò: [display/heading / body / accent / mono]
  Import: <link href="https://fonts.googleapis.com/css2?family=..." rel="stylesheet">
  CSS var: --font-display: '[Tên]', sans-serif;

Font 2: ...
```

---

## 2.3 Color System / Theme

**Cách 1 — HSL CSS Variables** (khuyên dùng với shadcn/Tailwind):

```css
:root {
  --background:    220 30% 8%;    /* deep navy */
  --foreground:    0 0% 95%;      /* near white */
  --primary:       262 83% 70%;   /* soft violet */
  --muted:         220 20% 15%;   /* card bg */
  --muted-foreground: 220 10% 60%; /* subtle text */
  --border:        220 20% 20%;   /* divider */
  --accent:        330 80% 65%;   /* pink highlight */
}
```

**Cách 2 — Hex trong Tailwind config**:

```js
colors: {
  primary:   '#DEDBC8',  // warm cream — dùng cho text chính
  surface:   '#0F0F0F',  // deep black — nền tổng thể
  card:      '#1A1A1A',  // card bg
  border:    '#2A2A2A',  // divider
  accent:    '#C8A882',  // warm gold — CTA, highlight
}
```

**Luôn nêu rõ**: nền tổng thể màu gì, text chính màu gì, có mấy tầng nền phụ.

---

## 2.4 Asset URLs

```
[HERO_VIDEO]    = https://...mp4
[BG_IMAGE_1]   = https://images.unsplash.com/photo-xxx?w=1920&q=80
[BG_IMAGE_2]   = https://...
[LOGO_SVG]     = https://...
[GALLERY_1]    = https://...
[GALLERY_2]    = https://...
```

- Đặt tên biến (`BG_IMAGE_1`) rồi tham chiếu tên đó trong các section sau
- Không dán URL lặp lại nhiều lần
- Không dùng placeholder — phải là URL thật hoặc Unsplash có kích thước cụ thể

---

## 2.5 Reusable CSS/Component Effects

Với hiệu ứng dùng nhiều lần: viết **nguyên khối code**, không mô tả bằng lời.

**Ví dụ — Liquid Glass** (xem thêm trong `resources/css-snippets.md`):

```css
.liquid-glass {
  background: rgba(255,255,255,0.01);
  backdrop-filter: blur(4px) saturate(180%);
  -webkit-backdrop-filter: blur(4px) saturate(180%);
  border: none;
  box-shadow: inset 0 1px 1px rgba(255,255,255,0.1);
  position: relative;
  overflow: hidden;
}
.liquid-glass::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1.4px;
  background: linear-gradient(180deg,
    rgba(255,255,255,0.45) 0%, rgba(255,255,255,0.15) 20%,
    rgba(255,255,255,0) 40%,  rgba(255,255,255,0) 60%,
    rgba(255,255,255,0.15) 80%, rgba(255,255,255,0.45) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```

→ Lưu snippet hay dùng vào `resources/css-snippets.md` để copy-paste cho prompt sau.

---

## 2.6 Section-by-Section Breakdown

Với **mỗi section**, điền theo template:

```
### [Tên Section] (ví dụ: Hero Section)

Kích thước: h-screen | min-h-[900px] | padding: 0 5vw
Layout: flex flex-col items-center justify-center | grid grid-cols-2 gap-8
Z-index layers:
  z-0: [BG_VIDEO] — absolute inset-0, object-fit: cover
  z-10: overlay — bg-black/40
  z-20: content wrapper

Elements:
  [Eyebrow label]
    Text: "COLLECTION 2025"
    Class: text-[11px] tracking-[0.3em] uppercase text-white/50 font-medium
    Position: static, mb-6
    Animation: fade-rise, delay 0s

  [Headline]  
    Text: "Worn by Few,\nRemembered by All"
    Class: text-[clamp(48px,8vw,120px)] font-bold leading-[0.9] tracking-[-0.02em] text-white
    Position: static
    Animation: fade-rise, delay 0.15s

  [CTA Button]
    Text: "Explore Collection →"
    Class: px-8 py-4 bg-white text-black text-sm font-semibold rounded-full
    Hover: bg-white/90, scale(1.03), transition 0.25s ease
    Animation: fade-rise, delay 0.3s
```

**Quy tắc**: mọi responsive text phải khai báo đủ breakpoint, không viết chung chung "responsive text".

---

## 2.7 Animation Specs

Với mỗi animation, ghi đủ **4 thông số**: giá trị bắt đầu, kết thúc, duration, delay/easing.

```css
/* Fade + rise lên */
@keyframes fade-rise {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
.animate-fade-rise { animation: fade-rise 0.8s ease-out both; }

/* Scale in */
@keyframes scale-in {
  from { opacity: 0; transform: scale(0.92); }
  to   { opacity: 1; transform: scale(1); }
}
.animate-scale-in { animation: scale-in 0.6s cubic-bezier(0.34,1.56,0.64,1) both; }
```

**Stagger** (nhiều phần tử nối tiếp):
```
logo:    delay 0s
nav:     delay 0.15s
caption: delay 0.3s
CTA:     delay 0.45s
```

**Easing custom**: dùng `cubic-bezier(a,b,c,d)` hoặc mảng Framer Motion `[0.25,0.1,0.25,1]`.  
Không viết "smooth ease" — không có nghĩa với AI.

---

## 2.8 Interactive / Scroll-driven Logic

Đây là phần AI hay làm sai nhất — **bắt buộc dùng công thức/pseudo-code**.

```js
// Scroll progress
progress = clamp(0, 1, (scrollY - sectionTop) / sectionHeight)

// Lerp smoothing (cursor follow, parallax)
current = current + (target - current) * lerpFactor  // lerpFactor = 0.08

// Video scrub
videoEl.currentTime = progress * videoEl.duration

// Parallax
element.style.transform = `translateY(${progress * -80}px)`

// Scale on scroll
scale = Math.min(1, (viewportHeight - rect.top) / (viewportHeight * 0.6))

// Magnetic hover
dx = mouseX - btnCenterX
dy = mouseY - btnCenterY
btn.style.transform = `translate(${dx * 0.3}px, ${dy * 0.3}px)`
```

**Ghi rõ**:
- Dùng `scroll` event hay `requestAnimationFrame`?
- Có cần throttle/debounce? (vd "throttled 80ms")
- Desktop (mouse) vs mobile/touch: hành vi khác nhau không?

---

## 2.9 Reusable Components

Với mỗi component dùng nhiều lần (`<FadeIn>`, `<MagnetButton>`, `<AnimatedText>`...):

```
Component: <FadeIn>
Props:
  - delay: number (default 0)
  - duration: number (default 0.8)
  - direction: 'up' | 'down' | 'left' | 'right' (default 'up')
  - distance: number (default 24, đơn vị px)
Behavior: wrap children, animate vào khi vào viewport (IntersectionObserver)
Style: overflow: hidden (nếu clip), position: relative
```

---

## 2.10 Responsive Breakpoints

Khai báo 1 lần, dùng nhất quán toàn bộ prompt:

```
Mobile:  < 640px   (sm: breakpoint)
Tablet:  640–1024px (md: breakpoint)
Desktop: ≥ 1024px  (lg: breakpoint)
Large:   ≥ 1280px  (xl: breakpoint)
```

---

## 2.11 Key Design & Constraint Principles

Danh sách quy tắc ngắn — chặn AI tự thêm chi tiết không mong muốn:

```
- No decorative blobs, radial gradients, hay overlay ngoài những gì đã liệt kê
- Toàn bộ text overlay dùng mix-blend-mode: exclusion để luôn đọc được
- pointer-events: none cho mọi UI overlay không cần click
- Không thêm border-radius ngoài những gì đã ghi
- Tuân thủ prefers-reduced-motion (disable animation nếu user bật)
- Không tự thêm section, element, hay màu sắc không có trong spec
- Mọi hover state phải có transition duration rõ ràng
```
