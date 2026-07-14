# 🎨 UI Prompt Engineering Skill

> **Biến ý tưởng UI mơ hồ thành prompt "code ngay lần đầu" cho AI coding tools.**

---

## Đây là gì?

Đây là một **AI Skill** — bộ hướng dẫn có cấu trúc để AI agents (Antigravity, Claude Code, Cursor, Gemini CLI...) tự động học cách viết prompt UI chuyên nghiệp.

Skill này được rút ra từ kinh nghiệm thực tế: phân tích hàng chục prompt UI thành công (Velorah, Serene, Leon Fashion, Leon 3D Creator, Measured, Prisma...) để tìm ra **công thức chung** — tại sao một số prompt khiến AI code đúng ngay lần đầu trong khi những prompt khác phải sửa 5–10 lần.

---

## Vấn đề nó giải quyết

Khi bạn nói với AI coding tool:

> *"Làm hero section đẹp, tối màu, mượt"*

AI phải **tự quyết định** hàng chục thứ:
- "Tối" là `#0a0a0a` hay `hsl(220,30%,8%)`?
- Font nào? Weight bao nhiêu?
- Animation "mượt" = 0.3s hay 0.8s? Easing gì?
- Responsive như thế nào ở mobile?

Mỗi chỗ AI đoán là một rủi ro lệch ý. Với 20 câu hỏi trong 1 prompt phức tạp → xác suất AI làm đúng 100% rất thấp.

**Skill này giải quyết bằng cách**: cung cấp khung cấu trúc 11 mục giúp bạn (hoặc AI agent hỗ trợ) điền đủ mọi giá trị cụ thể trước khi gửi cho AI coding tool.

---

## Giúp được gì cho người dùng AI?

### 1. 🚀 Giảm số lần revise từ 5–10 xuống còn 1–2

Thay vì gửi prompt → nhận output sai → sửa → gửi lại → sai nữa... bạn đầu tư thêm 10–15 phút vào prompt để AI code đúng ngay lần đầu. Tiết kiệm hàng giờ revise.

### 2. 🧠 AI agent tự động mở rộng ý tưởng của bạn

Nếu bạn dùng Antigravity, Claude Code, hay Gemini CLI với skill này được cài — agent sẽ **tự động hỏi bạn các câu đúng chỗ** và giúp điền đầy đủ khung 11 mục, thay vì bạn phải tự biết cần ghi gì.

### 3. 📦 Snippet bank sẵn có — không cần viết lại từ đầu

Các hiệu ứng phổ biến (liquid glass, text glow, noise texture, cursor follow, scroll parallax...) đã được code sẵn trong `resources/css-snippets.md`. Copy-paste thẳng vào prompt mới trong vài giây.

### 4. ✅ Checklist ngăn bạn bỏ sót chi tiết quan trọng

Trước khi gửi prompt, chạy checklist 10 điểm trong `references/checklist.md` — phát hiện ngay nếu thiếu font weight, thiếu easing animation, hay còn placeholder URL.

### 5. 🔄 Tái sử dụng được giữa nhiều project

Prompt framework này không gắn với một project cụ thể. Dùng được cho bất kỳ landing page, portfolio, hero section, app UI nào — chỉ cần thay đổi màu sắc, font, asset URL.

---

## Cấu trúc Skill

```
UI-PROMPT-ENGINEERING-SKILL/
│
├── SKILL.md                        ← Entry point cho AI agent đọc trước
│                                      (có YAML frontmatter, trigger conditions,
│                                       quy trình thực thi)
│
├── references/
│   ├── core-principles.md          ← 7 nguyên lý cốt lõi
│   │                                  Giải thích TẠI SAO cần cụ thể, kèm bảng
│   │                                  so sánh ví dụ mơ hồ vs đúng.
│   │
│   ├── prompt-framework.md         ← Khung 11 mục đầy đủ (2.0 → 2.11)
│   │                                  Template điền vào cho từng loại UI:
│   │                                  tech stack, fonts, colors, assets,
│   │                                  CSS effects, sections, animations,
│   │                                  interaction logic, breakpoints, guardrails.
│   │
│   └── checklist.md                ← Checklist 10 điểm trước khi gửi prompt
│                                      + dấu hiệu nhận biết prompt cần làm lại
│                                      + thang tự đánh giá mức độ hoàn chỉnh
│
├── examples/
│   └── sample-prompts.md           ← 2 prompt mẫu hoàn chỉnh thực tế:
│                                      1. Dark hero section cho fashion brand
│                                      2. Scroll-driven portfolio cho 3D studio
│                                      + template rút gọn cho UI đơn giản
│
└── resources/
    └── css-snippets.md             ← Snippet bank copy-paste sẵn:
                                       • Liquid Glass effect
                                       • Text Glow
                                       • Noise Texture Overlay
                                       • Animation Keyframes (fade-rise, scale-in,
                                         blur-in, slide, stagger delays)
                                       • Gradient Button
                                       • Cursor Follower (JS + CSS)
                                       • Scroll Progress Formula (lerp, parallax,
                                         video scrub)
                                       • Marquee/Infinite Scroll Text
```

---

## Cách cài vào AI Agent

### Antigravity (Antigravity CLI / Antigravity IDE)

1. Clone repo này về máy
2. Trong Antigravity settings → Skills → Add skill path
3. Trỏ tới thư mục chứa `SKILL.md`
4. Agent sẽ tự nhận diện và kích hoạt khi bạn hỏi về UI/prompt

### Cursor / Windsurf / Cline

Thêm nội dung `SKILL.md` vào `AGENTS.md` hoặc `.cursorrules` của project:

```markdown
## UI Prompt Engineering
When user wants to write UI prompts or build landing pages, follow the framework at:
[đường dẫn tới skill]/references/prompt-framework.md
Use snippets from: [đường dẫn tới skill]/resources/css-snippets.md
Run checklist from: [đường dẫn tới skill]/references/checklist.md
```

### Claude Code / Gemini CLI

```bash
# Thêm vào CLAUDE.md hoặc GEMINI.md ở root project
cat SKILL.md >> CLAUDE.md
```

---

## Quy trình sử dụng (3 bước)

```
Ý tưởng thô (1 câu)
       ↓
[AI Agent + Skill] → Hỏi clarifying questions → Điền khung 11 mục
       ↓
Prompt hoàn chỉnh → Gửi cho AI coding tool → Code đúng ngay lần đầu
```

**Bước 1**: Nói với agent ý tưởng UI của bạn (dù chỉ 1 câu)

**Bước 2**: Agent dùng `references/prompt-framework.md` hỏi thêm các chi tiết còn thiếu, lấy snippet phù hợp từ `resources/css-snippets.md`

**Bước 3**: Chạy `references/checklist.md`, gửi prompt cho Claude Code / Cursor / Codex

---

## Nguyên lý cốt lõi (tóm tắt)

> **AI code đúng khi không phải đoán bất kỳ con số hay quyết định nào.**

| ❌ Prompt mơ hồ | ✅ Prompt với skill này |
|----------------|----------------------|
| "màu tối đẹp" | `background: hsl(220, 30%, 8%)` |
| "animation mượt" | `0.8s cubic-bezier(0.16, 1, 0.3, 1)` |
| "có hiệu ứng glass" | Nguyên block CSS 20 dòng copy-paste |
| "responsive" | `mobile < 640px, tablet 640–1024px, desktop ≥ 1024px` |
| "scroll animation" | `progress = clamp(0,1,(scrollY-top)/height)` |

---

## Tác giả & Đóng góp

Skill được xây dựng từ kinh nghiệm thực chiến với các AI coding tools.  
Nếu bạn có snippet CSS/JS hiệu quả muốn thêm vào snippet bank, mở Pull Request vào `resources/css-snippets.md`.
