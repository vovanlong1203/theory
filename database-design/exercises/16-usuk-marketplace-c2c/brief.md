# Bài 16 — SwapMarket (C2C Marketplace) · Hướng Mỹ/Anh

> Marketplace cá nhân–cá nhân kiểu eBay / Depop / Facebook Marketplace / Mercari US: listing, offer, order, chat, report.

**Track:** 🇺🇸🇬🇧 Mỹ/Anh  
**Độ khó:** ★★★  
**Thời gian:** 2 giờ  
**Liên quan:** 01, 03, 04, 08, 09  

---

## Bối cảnh

Buyer/seller là user thường. Platform giữ trạng thái đơn; thanh toán giả lập escrow đơn giản.

## Functional requirements

1. `users` (buyer và seller cùng bảng; có `rating_avg` denormalize nhẹ).
2. `listings`: seller, title, description, price_cents, category, city/region, status `draft|active|reserved|sold|removed`.
3. Nhiều ảnh listing; 1 primary.
4. `offers`: buyer trả giá; seller accept/reject; chỉ 1 offer `accepted` / listing.
5. Khi accept offer hoặc Buy Now → tạo `orders` + hold listing `reserved/sold`.
6. Escrow đơn giản: `payments` status `held` → `released` | `refunded`.
7. Chat thread **theo listing** (hoặc theo order — chọn 1).
8. Trust & safety: `reports` (listing/user), status review.
9. Search: filter category + region + price range + `active` (nêu index; full-text optional).

## Concurrency

- 2 buyer bấm Buy Now cùng lúc 1 listing → chỉ 1 order.  
- Idempotency khi tạo order từ client retry.

## Queries

1. Listings active theo category + price.  
2. Orders của buyer / seller.  
3. Unread messages trong inbox.  
4. Listings bị report đang mở.

## Đáp án

[`solution.md`](./solution.md)
