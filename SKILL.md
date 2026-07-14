---
name: ui-prompt-engineering
description: >
  Kỹ năng chuyển đổi ý tưởng UI thô (kể cả chỉ 1 câu) thành prompt chi tiết,
  đầy đủ số liệu để AI coding tools (Claude Code, Cursor, Codex, Gemini) code
  đúng ngay lần đầu mà không cần đoán. Kích hoạt skill này khi người dùng muốn
  viết prompt UI, thiết kế landing page, hero section, portfolio, hoặc bất kỳ
  giao diện web nào và cần AI coding tool thực thi chính xác.
---

# UI Prompt Engineering Skill

## Khi nào kích hoạt skill này?

Kích hoạt khi người dùng:
- Có ý tưởng UI/UX (dù chỉ 1 câu mô tả mơ hồ)
- Muốn tạo prompt để đưa vào AI coding tool (Claude Code, Cursor, Codex, v.v.)
- Muốn build landing page, hero section, portfolio, app UI
- Muốn tránh tình trạng AI "tự sáng tạo" lệch ý

## Quy trình thực thi (bắt buộc theo thứ tự)

1. **Đọc nguyên lý cốt lõi**: [references/core-principles.md](references/core-principles.md)
2. **Áp dụng khung cấu trúc chuẩn**: [references/prompt-framework.md](references/prompt-framework.md)
3. **Lấy snippet tái sử dụng** (nếu cần glass/glow/animation): [resources/css-snippets.md](resources/css-snippets.md)
4. **Xem ví dụ thực tế** để hiệu chỉnh mức độ chi tiết: [examples/](examples/)
5. **Chạy checklist** trước khi gửi prompt: [references/checklist.md](references/checklist.md)

## Tóm tắt nguyên lý (cho agent không muốn đọc toàn bộ)

> **AI code đúng khi không phải đoán bất kỳ con số hay quyết định nào.**

- Dùng **giá trị cụ thể** (hex, HSL, px, giây, ease curve) — không dùng tính từ mơ hồ
- Khai báo **tech stack + version** ngay đầu prompt
- Mọi **animation** phải có: `from → to + duration + delay + easing`
- Mọi **hiệu ứng lặp** phải tách thành CSS class/component riêng
- **Logic tương tác phức tạp** (parallax, cursor, scroll) phải viết bằng công thức/pseudo-code
- **Asset URL thật** — không placeholder
- Liệt kê **breakpoint** đủ mọi màn hình (mobile/tablet/desktop)

## Cấu trúc thư mục skill này

```
UI-PROMPT-ENGINEERING-SKILL/
├── SKILL.md                    ← File này (entry point cho agent)
├── references/
│   ├── core-principles.md      ← Nguyên lý & lý do tại sao
│   ├── prompt-framework.md     ← Khung 11 mục đầy đủ (2.0 → 2.11)
│   └── checklist.md            ← Checklist nhanh trước khi gửi prompt
├── examples/
│   └── sample-prompts.md       ← Ví dụ prompt mẫu thực tế
└── resources/
    └── css-snippets.md         ← Snippet bank: glass, glow, animation sẵn có
```
