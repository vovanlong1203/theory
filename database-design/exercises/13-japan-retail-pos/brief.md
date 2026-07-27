# Bài 13 — KonbiniPOS (小売・多店舗POS) · Hướng Nhật

> Chuỗi cửa hàng tiện lợi / retail: master hàng hóa, tồn theo cửa hàng, ca thu ngân, khuyến mãi — brief hay gặp khi làm 流通・小売 cho Nhật.

**Track:** 🇯🇵 Nhật  
**Độ khó:** ★★★  
**Thời gian:** 2 giờ  
**Liên quan:** 02–06, 07, 08  

---

## Bối cảnh

Chuỗi 50 cửa hàng. Mỗi store bán hàng offline (POS). HQ quản lý master giá & khuyến mãi.

## Functional requirements

1. `stores`, `products` (`jan_code` / barcode unique), giá bán có thể **override theo store**.
2. Tồn `store_stocks(store_id, product_id, qty)` — không âm khi bán.
3. `cashiers` / nhân viên gắn store.
4. **Ca làm việc** `pos_sessions`: mở ca → đóng ca; mọi bán hàng thuộc 1 session.
5. `sales` + `sale_lines`: snapshot tên, giá, qty; phương thức `cash` | `ic_card` | `qr`.
6. Khuyến mãi `promotions`: % hoặc cố định; áp dụng theo thời gian; có thể giới hạn product/category.
7. Nhập hàng từ kho trung tâm → tăng `store_stocks` (phiếu `store_receipts`).
8. Báo cáo: doanh thu theo store theo ngày; top SP bán chạy.

## Ràng buộc

- Không bán khi session đã đóng.
- Không bán vượt tồn (trừ khi bạn thiết kế `allow_negative` — phải nói rõ, mặc định **không**).
- Đóng ca: lưu tổng tiền mặt kỳ vọng vs thực đếm (`cash_counted`).

## Queries

1. Giá hiệu lực của product tại store (override hoặc default).  
2. Bill theo session.  
3. Tồn thấp theo store (`qty < threshold`).  
4. Doanh thu store theo ngày.

## Bắt buộc nêu

- Giá store override model thế nào.  
- Promotion áp vào line: lưu `discount_amount` snapshot.  
- Concurrency 2 POS cùng store bán cùng SKU.

## Đáp án

[`solution.md`](./solution.md)
