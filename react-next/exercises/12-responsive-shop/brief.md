# Bài 12 — Responsive MiniShop layout

**Lý thuyết:** 15 · **~90 phút**

## Yêu cầu

Tiếp bài 11 (hoặc Shop bài 06):

1. Mobile-first:  
   - `< 768px`: grid **1 cột**, header stack hoặc wrap nav  
   - `≥ 768px`: grid **2 cột**  
   - `≥ 1024px`: grid **3 cột**  
2. `.container { width: min(100% - 2rem, 1100px); margin-inline: auto; }`  
3. Ảnh không tràn; nút dễ bấm trên mobile.  
4. Kiểm tra DevTools: 375 / 768 / 1280 — **không** horizontal scroll.

## Acceptance

- [ ] 375px dùng được  
- [ ] Không `grid-template-columns: repeat(3)` cứng trên mobile  

## Đáp án

[`solution.md`](./solution.md)
