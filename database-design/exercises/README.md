# Bài tập thiết kế Database — theo dự án thực tế

Mỗi bài mô phỏng brief của product/tech lead khi bắt đầu một module thật. Bạn thiết kế schema như đang làm việc trong team, không chỉ “vẽ cho đẹp”.

> **Bắt buộc:** [HOC-TU-CODE.md](../../HOC-TU-CODE.md)  
> Tự thiết kế/SQL trước → **có draft rồi mới** mở `solution.md`.  
> AI gợi ý OK **sau** khi bạn đã có hướng; không prompt “làm giúp cả bài”.

**Hai hướng thị trường:** xem [`TRACKS-JP-USUK.md`](./TRACKS-JP-USUK.md) (🇯🇵 Nhật · 🇺🇸🇬🇧 Mỹ/Anh).

Copy [`_template.md`](./_template.md) → `my-answer.md`.

## Cách làm mỗi bài (bắt buộc theo thứ tự)

Trong `my-answer.md` theo khung (rút gọn — đủ field trong template):

```markdown
## 1. Entities & Relationships
- Liệt kê thực thể + cardinality (1:1, 1:N, N:N)

## 2. ERD (chữ hoặc mermaid)
```

```mermaid
erDiagram
  USER ||--o{ ORDER : places
```

```markdown
## 3. Schema SQL (PostgreSQL mindset)
- CREATE TABLE + PK/FK/UNIQUE/CHECK

## 4. Access patterns → Indexes
- Top 5 query của hệ thống → index tương ứng

## 5. Consistency & Transactions
- Luồng nào cần transaction / lock / idempotency

## 6. Trade-offs
- Chỗ nào normalize / denormalize / snapshot / JSONB
- Chọn SQL vs bổ sung Redis/NoSQL nếu cần

## 7. Scale notes (ngắn)
- Khi nào replica / cache / partition — chưa cần implement
```

## Quy tắc “giống dự án thật”

1. **Viết theo yêu cầu đã cho** — đừng thêm tính năng “cho vui” trừ khi ghi rõ giả định.
2. **Mọi bảng phải trả lời được câu hỏi nghiệp vụ** trong mục “User stories / Queries”.
3. **Tiền, kho, ghế, số dư** → phải nói rõ chống race condition.
4. **Lịch sử chứng từ** (order, payment, booking) → snapshot khi cần.
5. Sau khi có draft tự làm mới mở `solution.md` — đối chiếu, không copy (xem HOC-TU-CODE).

## Lộ trình bài tập — nền chung

| # | Dự án (thực tế gần với) | Độ khó | Lý thuyết liên quan |
|---|-------------------------|--------|---------------------|
| [00](./00-drills/) | 10 drills ngắn (khởi động) | ★☆☆ | 02–09 |
| [01](./01-minishop/) | Shopee/Tiki thu nhỏ — commerce | ★☆☆ | 01–06, 08 |
| [02](./02-booking/) | Booking.com / đặt phòng khách sạn | ★★☆ | 03–06, 08 |
| [03](./03-saas-multi-tenant/) | SaaS B2B (Notion/Jira-ish) | ★★☆ | 02, 05, 08, 09 |
| [04](./04-social-feed/) | Instagram/Twitter feed | ★★★ | 04, 05, 07, 09 |
| [05](./05-food-delivery/) | Grab Food / ShopeeFood | ★★★ | 03–06, 08, 09 |
| [06](./06-learning-platform/) | Udemy / Coursera | ★★☆ | 03, 04, 08 |
| [07](./07-inventory-warehouse/) | Kho hàng / ERP nhỏ | ★★★ | 04–06, 08 |
| [08](./08-chat-messaging/) | Slack / Messenger | ★★★ | 05, 07, 09 |
| [09](./09-fintech-wallet/) | Ví điện tử / transfer | ★★★★ | 06, 08, 09 |
| [10](./10-capstone/) | Capstone: chọn 1 đề end-to-end | ★★★★ | Tất cả |
| [18](./18-mysql-postgres-lab/) | Lab MySQL × PostgreSQL (DDL 2 phía) | ★★★ | 10–13 |

## Track 🇯🇵 Nhật — 業務・ものづくり・物流

| # | Dự án | Gần với | Độ khó |
|---|-------|---------|--------|
| [11](./11-japan-attendance-workflow/) | KintaiFlow | 勤怠 + phê duyệt | ★★☆ |
| [12](./12-japan-manufacturing-lot/) | LotTrace | 工場 lot / recall | ★★★★ |
| [13](./13-japan-retail-pos/) | KonbiniPOS | 小売 POS đa cửa hàng | ★★★ |
| [14](./14-japan-logistics/) | TakuHai | 宅配 tracking | ★★★ |

**Thứ tự Nhật:** 11 → 13 → 14 → 12

## Track 🇺🇸🇬🇧 Mỹ/Anh — SaaS · Marketplace · Consumer

| # | Dự án | Gần với | Độ khó |
|---|-------|---------|--------|
| [15](./15-usuk-subscription-billing/) | BillStripe | Stripe subscription + usage | ★★★★ |
| [16](./16-usuk-marketplace-c2c/) | SwapMarket | eBay / C2C marketplace | ★★★ |
| [17](./17-usuk-ride-hailing/) | GoRide | Uber / Lyft | ★★★★ |

**Thứ tự Mỹ/Anh:** 15 → 16 → 17

## Gợi ý lộ trình tổng

```
00 → 01 → 02
        ↓
 lý thuyết engine 10–13 → Lab 18
        ↓
 03 → 07 → 09  (DDL theo đúng 1 engine)
        ↓
   Nhật: 11 → 13 → 14 → 12
        ↓
   Mỹ/Anh: 15 → 16 → 17
        ↓
      Capstone 10
```

Chi tiết chọn bài theo JD: [`TRACKS-JP-USUK.md`](./TRACKS-JP-USUK.md).

## Chấm điểm tự đánh giá (mỗi bài / 10)

| Tiêu chí | Điểm |
|----------|------|
| Đủ entity, đúng quan hệ | 0–2 |
| Constraint & integrity | 0–2 |
| Index khớp access pattern | 0–2 |
| Xử lý concurrency / money / inventory đúng chỗ | 0–2 |
| Trade-off giải thích rõ, giống production | 0–2 |

## Template nhanh

Copy từ [`_template.md`](./_template.md).
