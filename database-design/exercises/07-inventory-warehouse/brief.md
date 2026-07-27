# Bài 07 — Stockly (Kho hàng / ERP nhỏ)

> Gần module inventory của Shopify + warehouse nội bộ: nhập/xuất/chuyển kho, không âm tồn, có lịch sử.

**Độ khó:** ★★★  
**Thời gian:** 2 giờ  
**Lý thuyết:** 04–06, 08  

---

## Bối cảnh

Công ty có **nhiều kho**. Sản phẩm có SKU. Mọi thay đổi tồn phải truy vết được (audit). Đây là kiểu bài rất hay gặp khi làm backend nội bộ.

## Functional requirements

1. `warehouses`, `products` (SKU unique), tồn theo từng kho: `warehouse_stocks (warehouse_id, product_id, quantity)`.
2. Không lưu “tồn chỉ là một số” mà không có chứng từ — cần **stock movements** / documents:
   - Phiếu nhập (`goods_receipt`) từ NCC
   - Phiếu xuất bán / xuất hủy
   - Phiếu chuyển kho (`transfer`): xuất kho A + nhập kho B atomic
3. Mỗi movement có dòng chi tiết (product, qty).
4. `quantity` trên `warehouse_stocks` phải khớp tổng movements (hoặc giải thích controlled denormalize + cách đảm bảo).
5. Optional: `reservations` khi tạo order chưa ship (giữ hàng).
6. Báo cáo: tồn hiện tại; lịch sử xuất nhập 1 SKU tại 1 kho.

## Ràng buộc cứng

- Không cho tồn âm.
- Transfer không được nhập B nếu xuất A fail.
- Hai người xuất cùng lúc cùng SKU cùng kho → an toàn concurrency.

## Deliverables

- Schema + mô tả transaction cho: nhập, xuất, chuyển kho.
- Nêu append-only ledger vs update số dư.

## Đáp án

[`solution.md`](./solution.md)
