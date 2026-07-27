# Bài 14 — TakuHai (物流・宅配トラッキング) · Hướng Nhật

> Vận đơn, quét hub, giao cuối — gần Yamato/Sagawa-style tracking; hay gặp trong hệ thống 物流 Nhật.

**Track:** 🇯🇵 Nhật  
**Độ khó:** ★★★  
**Thời gian:** 2 giờ  
**Liên quan:** 03, 05, 08, 09  

---

## Bối cảnh

Công ty chuyển phát. Khách tạo shipment; kiện đi qua các hub; shipper giao tận nơi. Customer tra cứu bằng mã vận đơn.

## Functional requirements

1. `customers` (người gửi / người nhận có thể là snapshot trên shipment).
2. `shipments`:
   - `tracking_no` unique
   - Địa chỉ lấy / giao (snapshot)
   - Weight, size class
   - Status tổng: `created` → `picked_up` → `in_transit` → `out_for_delivery` → `delivered` | `failed` | `returned`
3. `hubs` (trung tâm phân loại).
4. **Tracking events** append-only: mỗi lần scan (`arrived_hub`, `departed_hub`, `with_courier`, `delivered`…) kèm `hub_id`/`courier_id`, `scanned_at`, `operator_id`.
5. `couriers` gắn hub hoặc khu vực.
6. Gán courier cho chặng last-mile (`delivery_assignments`).
7. SLA: `promised_delivery_at`; cờ/late tính từ events (có thể derived).
8. Không xóa event; sửa sai bằng event `correction` mới.

## Queries

1. Tra cứu public theo `tracking_no` + timeline events.  
2. Kiện đang ở hub X chưa xuất.  
3. Danh sách giao hôm nay của courier.  
4. Shipments trễ SLA.

## Bắt buộc nêu

- Status tổng derive từ event cuối hay cột update kèm event?  
- Idempotency khi máy scan gửi trùng 1 mã scan.  
- Vì sao địa chỉ snapshot.

## Đáp án

[`solution.md`](./solution.md)
