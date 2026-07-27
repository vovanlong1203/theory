# Hai hướng luyện đề: Nhật Bản vs Mỹ / Anh

Dùng file này để chọn bài theo mục tiêu nghề nghiệp. Mỗi bài vẫn nằm trong thư mục số `11`–`17`.

## Hướng Nhật (業務・ものづくり・社会インフラ)

| # | Bài | Gần với | Skill DB chính |
|---|-----|---------|----------------|
| [11](./11-japan-attendance-workflow/) | KintaiFlow — chấm công + phê duyệt | 勤怠・ワークフロー nội bộ | State machine, approval chain, PII nhẹ |
| [12](./12-japan-manufacturing-lot/) | LotTrace — nhà máy / truy xuất lot | 工場・品質トレース | Lot/serial, genealogy, recall |
| [13](./13-japan-retail-pos/) | KonbiniPOS — bán lẻ đa cửa hàng | 小売・POS・在庫店舗 | Store stock, ca thu ngân, promotion |
| [14](./14-japan-logistics/) | TakuHai — vận đơn / giao hàng | 物流・宅配 | Tracking events, hub scan, SLA |

**Thứ tự Nhật đề xuất:** 11 → 13 → 14 → 12 (12 khó nhất về mô hình dữ liệu).

Đặc trưng cần thể hiện trong bài làm:

- Mã master (`employee_code`, `item_code`, `tracking_no`)
- Audit / ai duyệt lúc nào
- Soft delete, không mất lịch sử chứng từ
- Ít “viral scale”, nhiều “đúng luật nghiệp vụ”

## Hướng Mỹ / Anh (SaaS · Marketplace · Consumer scale)

| # | Bài | Gần với | Skill DB chính |
|---|-----|---------|----------------|
| [15](./15-usuk-subscription-billing/) | BillStripe — subscription + usage | Stripe / SaaS billing | Webhook idempotent, invoice, metered usage |
| [16](./16-usuk-marketplace-c2c/) | SwapMarket — C2C marketplace | eBay / Depop / Facebook MP | Listing, offer, chat, trust & safety |
| [17](./17-usuk-ride-hailing/) | GoRide — gọi xe | Uber / Lyft | Matching, trip state, geo, fare snapshot |

**Thứ tự Mỹ/Anh đề xuất:** 15 → 16 → 17.

Đặc trưng cần thể hiện:

- Multi-tenant / 2–3 phía user
- Idempotency webhook thanh toán
- Eventual consistency chỗ phù hợp (noti, search)
- Nói rõ cache / realtime khi đọc nóng

## Lộ trình kết hợp (VN outsource hay gặp cả hai)

```
Nền chung: 01, 02, 03, 07, 09
    ↓
Nhật: 11 → 13 → 14 → 12
    ↓
Mỹ/Anh: 15 → 16 → 17
    ↓
Capstone 10 (chọn đề sát JD bạn apply)
```

## Map nhanh JD → bài

| Trong JD thấy chữ… | Làm bài |
|--------------------|---------|
| 勤怠, workflow, approval, 稟議 | 11 |
| ロット, MES, traceability, 製造 | 12 |
| POS, 店舗, retail inventory | 13 |
| 配送, tracking, WMS, last mile | 14 |
| Stripe, subscription, invoice, metering | 15 |
| marketplace, listing, escrow | 16 |
| ride-hailing, dispatch, geospatial | 17 |
