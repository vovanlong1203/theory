# Bài 18 — i18n mini

**Lý thuyết:** 23 · **~60–90 phút**

## Yêu cầu

1. Hai file `messages/vi.json`, `messages/en.json` (keys: `cart.add`, `cart.items`, `home.title`).  
2. State/context `locale` (`vi` | `en`) + nút chuyển ngôn ngữ.  
3. Hàm `t(key, vars?)` thay `{count}`.  
4. Giá dùng `Intl.NumberFormat` theo locale (vi-VN / en-US + currency phù hợp — VND hoặc USD giả lập).  
5. Không hardcode chuỗi UI đã có trong dictionary.

## Đáp án

[`solution.md`](./solution.md)
