# Bài 17 — GoRide (Ride-hailing) · Hướng Mỹ/Anh

> Gọi xe kiểu Uber/Lyft: rider, driver, trip state machine, matching, giá snapshot, realtime location.

**Track:** 🇺🇸🇬🇧 Mỹ/Anh  
**Độ khó:** ★★★★  
**Thời gian:** 2–3 giờ  
**Liên quan:** 05, 06, 07, 08, 09  

---

## Bối cảnh

Marketplace 2 phía rider–driver. Matching trong thành phố. GPS cập nhật dày đặc.

## Functional requirements

1. `riders`, `drivers` (có thể mở rộng từ `users` + role).
2. Driver: `is_online`, vehicle info, last location (xem note Redis).
3. `trip_requests`: điểm đón/trả (lat/lng + address snapshot), `requested_at`, status.
4. `trips`:
   - State: `requested` → `accepted` → `arrived` → `in_progress` → `completed` | `cancelled`
   - `driver_id`, `rider_id`
   - Fare: `estimate_cents`, `final_cents` (snapshot surge/factor lúc hoàn tất)
5. Matching: khi request, hệ thống đề xuất/offer tới N driver gần; **chỉ 1 driver accept thành công**.
6. `trip_offers` (optional nhưng khuyến nghị): driver nhận offer, expire_at.
7. Thanh toán sau trip + idempotency.
8. Rating 2 chiều sau completed.

## Realtime

- Location driver vài giây/lần → **Redis GEO** (hoặc tương đương); Postgres lưu sparse/history nếu cần.
- Nêu rõ gì ở Postgres vs Redis.

## Concurrency bắt buộc

- 2 driver accept cùng trip → 1 thắng.  
- Rider cancel khi đang matching.

## Queries

1. Driver online trong bán kính X km (thiết kế mức logic).  
2. Trip active của driver/rider.  
3. Lịch sử trip rider.  
4. Cancel rate theo khung giờ (aggregate note).

## Đáp án

[`solution.md`](./solution.md)
