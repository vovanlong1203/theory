# Bài 01 — MiniShop (Commerce thật)

> Giống module lõi của Shopee/Tiki/Shopify store: catalog + cart + checkout + order history.

**Độ khó:** ★☆☆  
**Thời gian gợi ý:** 60–90 phút  
**Lý thuyết:** 01–06, 08  

---

## Bối cảnh dự án

Startup bán hàng online tại VN. MVP phải lên trong 1 sprint. Bạn là người thiết kế DB. Stack mặc định: **PostgreSQL**. Có thể đề xuất Redis nếu biện minh được.

## Actors

- Khách (chưa login có thể xem catalog; đặt hàng cần tài khoản)
- Admin (quản lý sản phẩm — có thể mô tả ngắn, không cần full RBAC)

## Functional requirements

1. Catalog: category (cây 1 cấp parent đủ dùng), product (SKU, giá, tồn kho, thuộc 1 category).
2. Product có nhiều ảnh; một ảnh là primary.
3. User đăng ký bằng email unique; có địa chỉ giao hàng (một user nhiều địa chỉ; một địa chỉ mặc định).
4. Giỏ hàng: mỗi user một cart; cart có nhiều dòng (product + qty).
5. Checkout tạo **order** từ cart:
   - Snapshot tên SP, đơn giá tại lúc mua
   - Trừ tồn kho
   - Cart được xóa / đánh dấu đã checkout
6. Order status: `pending` → `paid` → `shipped` → `completed`, hoặc `cancelled` từ `pending`/`paid`.
7. Thanh toán giả lập: lưu `payments` với `idempotency_key` (client gửi khi bấm Pay).
8. User xem danh sách order của mình (mới nhất trước) + chi tiết order.

## Phi chức năng (MVP)

- ~5k DAU, ~200 order/ngày → một Postgres đủ.
- Không được bán âm kho.
- Pay retry không tạo 2 payment thành công cho cùng key.

## Queries / stories phải trả lời nhanh

1. Liệt kê product theo category, sort giá.
2. Chi tiết product + ảnh.
3. Cart hiện tại của user.
4. Orders của user, page theo thời gian.
5. Admin: product sắp hết hàng (`stock < 10`).

## Deliverables

Làm theo [`../_template.md`](../_template.md).  
Đặc biệt nhấn mạnh: schema trừ kho + idempotency.

## Gợi ý (chỉ đọc nếu bí)

<details>
<summary>Mở gợi ý nhẹ</summary>

- `order_items` cần snapshot; đừng chỉ FK sang `products.price`.
- Index FK `orders.user_id`, `order_items.order_id`.
- Cân nhắc soft delete product vs chặn xóa khi đã có order.

</details>

## Đáp án gợi ý

Chỉ mở sau khi tự làm: [`solution.md`](./solution.md)
