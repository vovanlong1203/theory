# Bài 02 — StayBook (Đặt phòng khách sạn)

> Gần Booking.com / Agoda / Airbnb thu nhỏ: phòng + khoảng ngày + chặn double-booking.

**Độ khó:** ★★☆  
**Thời gian:** 90–120 phút  
**Lý thuyết:** 03–06, 08  

---

## Bối cảnh

Product muốn MVP đặt phòng cho chuỗi khách sạn nhỏ (không phải marketplace full Airbnb). Bạn thiết kế DB.

## Actors

- Guest (user)
- Hotel manager (quản lý khách sạn/phòng của mình — mô tả schema đủ phân quyền nhẹ)

## Functional requirements

1. `hotels`: tên, địa chỉ, timezone.
2. Mỗi hotel có nhiều `room_types` (Standard, Deluxe…) với sức chứa, giá cơ bản / đêm.
3. Mỗi `room_type` có nhiều `rooms` vật lý (số phòng 101, 102…) — hoặc bạn biện minh mô hình “chỉ inventory theo loại, không gắn phòng vật lý” (như nhiều OTA). **Phải chọn 1 và giải thích.**
4. Tìm kiếm: theo thành phố + khoảng ngày check-in/out + số khách → trả room_type còn trống.
5. Booking:
   - Một booking thuộc 1 user, 1 room_type (hoặc 1 room), `check_in`, `check_out` (checkout không tính đêm cuối theo chuẩn khách sạn).
   - Status: `pending` → `confirmed` → `checked_in` → `checked_out` / `cancelled`.
   - **Không hai booking confirmed chồng ngày trên cùng phòng/inventory.**
6. Giá có thể theo mùa: `rate_plans` hoặc `daily_rates` (ngày → giá). Booking lưu **tổng tiền + breakdown đơn giản**.
7. Thanh toán: tương tự MiniShop (`idempotency_key`).

## Edge cases bắt buộc xử lý trong thiết kế

- User A và B cùng lúc đặt phòng cuối cùng cùng ngày → chỉ 1 người thắng.
- Đổi/hủy: cancelled giải phóng ngày.
- Không cho `check_out <= check_in`.

## Queries phải nhanh

1. Search availability theo city + date range.
2. Bookings của 1 hotel trong khoảng ngày (calendar manager).
3. Bookings của 1 user.
4. “Phòng nào vacant đêm nay?”

## Deliverables

Theo template. Viết rõ **chiến lược chống double-booking** (exclusion constraint / lock / booking_nights table…).

## Đáp án

[`solution.md`](./solution.md)
