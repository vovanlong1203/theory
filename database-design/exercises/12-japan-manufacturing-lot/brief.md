# Bài 12 — LotTrace (工場ロットトレース) · Hướng Nhật

> Truy xuất lot linh kiện → thành phẩm — mảng 製造/品質 rất đặc trưng dự án Nhật (ô tô, điện tử, thực phẩm).

**Track:** 🇯🇵 Nhật  
**Độ khó:** ★★★★  
**Thời gian:** 2–3 giờ  
**Liên quan:** 04, 06, 07, 08  

---

## Bối cảnh

Nhà máy lắp ráp. Khi có recall, phải trả lời trong giờ: **thành phẩm nào dùng lot linh kiện X?** và ngược lại.

## Functional requirements

1. `items`: mã hàng (`item_code`), loại `raw` | `wip` | `finished`.
2. `lots`: mỗi lần nhập/sản xuất tạo lot (`lot_no` unique theo item hoặc global — bạn chọn).
3. Nhập kho NVL từ NCC: `receipts` + dòng (item, lot, qty, supplier).
4. Lệnh sản xuất `work_orders`: sản xuất thành phẩm, tiêu hao NVL theo BOM.
5. **BOM** (`bill_of_materials`): thành phẩm → danh sách linh kiện + qty định mức.
6. Khi hoàn thành WO:
   - Trừ lot NVL (chỉ định lot hoặc FEFO — nêu cách)
   - Tạo lot thành phẩm mới
   - Ghi **genealogy**: lot thành phẩm được tạo từ những lot con nào (qty)
7. Tồn theo `(warehouse, item, lot)`.
8. Truy vấn recall:
   - Forward: lot NVL → mọi finished lots / serial bị ảnh hưởng  
   - Backward: finished lot → toàn bộ lot NVL cấu thành  

## Ràng buộc

- Không xuất vượt qty lot.
- Một WO posted không sửa dòng tiêu hao lung tung (append + reverse document nếu sai).
- Optional: `serials` cho thành phẩm (1 serial ∈ 1 finished lot).

## Queries bắt buộc thiết kế được

1. Tồn hiện tại theo lot.  
2. Forward trace 1 `lot_no`.  
3. Backward trace 1 finished lot.  
4. WO đang mở của 1 line/factory.

## Deliverables

ERD genealogy rõ + transaction “complete WO” + giải thích mô hình edge (parent_lot → child_lot).

## Đáp án

[`solution.md`](./solution.md)
