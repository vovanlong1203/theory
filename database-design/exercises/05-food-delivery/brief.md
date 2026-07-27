# Bài 05 — QuickBite (Food delivery)

> Gần GrabFood / ShopeeFood / Uber Eats: quán ăn, món, đơn, tài xế, trạng thái realtime.

**Độ khó:** ★★★  
**Thời gian:** 2 giờ  
**Lý thuyết:** 03–06, 08, 09  

---

## Bối cảnh

Marketplace 3 phía: **Khách – Nhà hàng – Tài xế**. Bạn thiết kế DB cho luồng đặt món đến giao xong.

## Functional requirements

1. `restaurants`: tên, địa chỉ, geo (lat/lng), giờ mở cửa (mô hình đơn giản OK), `is_open`.
2. Menu: `categories` trong quán + `menu_items` (giá, available).
3. Item có **modifiers** (size S/M/L, topping) — chọn 1 cách model.
4. User đặt `orders`:
   - Nhiều order items + note
   - Snapshot tên món + giá + modifier
   - Địa chỉ giao hàng snapshot
   - Status pipeline rõ ràng, ví dụ:  
     `placed → merchant_accepted → preparing → ready_for_pickup → picked_up → delivering → delivered`  
     (+ `cancelled` / `rejected`)
5. `drivers`: trạng thái online, vị trí gần nhất (cập nhật thường xuyên).
6. Gán tài xế: `deliveries` gắn order ↔ driver.
7. Thanh toán + mã giảm giá (`coupons`): % hoặc số tiền cố định; điều kiện min order; mỗi user dùng 1 coupon tối đa N lần (bạn định nghĩa).

## Real-time & scale notes (thiết kế, chưa code)

- Driver GPS cập nhật vài giây/lần → **không** nhất thiết ghi Postgres mỗi lần (nêu chỗ để Redis).
- Khách poll/subscribe status order.

## Queries quan trọng

1. Nhà hàng gần vị trí user (bán kính X km) — nêu cách (PostGIS hoặc xấp xỉ).
2. Menu của 1 restaurant.
3. Order active của user / của restaurant.
4. Driver online trong vùng để assign.

## Bắt buộc nêu trong bài

- Ai “own” stock/món sold out?
- Transaction khi place order + apply coupon + trừ lượt coupon.
- Vì sao snapshot món/modifier.

## Đáp án

[`solution.md`](./solution.md)
