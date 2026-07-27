# Database Design — Lý thuyết vững + Bài tập dự án thật

Bộ tài liệu học **thiết kế database** theo hướng System Design: nắm vững lý thuyết, rồi luyện bằng brief giống dự án thực tế — có tách **track Nhật** và **track Mỹ/Anh**.

> **Note bên lề:** [Nên học / Không học](./NOTES-hoc-va-khong-hoc.md) — giữ hướng mid: giải quyết vấn đề + thiết kế hệ thống.

## Cách học

1. Đọc lý thuyết nền **01–09**.
2. Đọc sâu engine **10–13** (MySQL / PostgreSQL) — bắt buộc nếu muốn thiết kế/làm thật.
3. Làm [drills](./exercises/00-drills/brief.md) + [lab engine 18](./exercises/18-mysql-postgres-lab/brief.md).
4. Làm bài dự án trong [`exercises/`](./exercises/README.md) — tự làm trước, mới mở `solution.md`.
5. Chọn hướng thị trường: [`TRACKS-JP-USUK.md`](./exercises/TRACKS-JP-USUK.md).

## Phần A — Lý thuyết nền

| # | Chương | Mục tiêu |
|---|--------|----------|
| 01 | [Nền tảng](./01-fundamentals/theory.md) | Data model, bảng, hàng, cột, DBMS |
| 02 | [Keys & Constraints](./02-keys-constraints/theory.md) | PK, FK, UNIQUE, CHECK, NOT NULL |
| 03 | [Relationships](./03-relationships/theory.md) | 1-1, 1-N, N-N, cardinality |
| 04 | [Normalization](./04-normalization/theory.md) | 1NF → 3NF → BCNF, khi nào denormalize |
| 05 | [Indexing](./05-indexing/theory.md) | B-Tree, selectivity, EXPLAIN mindset |
| 06 | [Transactions](./06-transactions/theory.md) | ACID, isolation levels, anomalies |
| 07 | [NoSQL](./07-nosql/theory.md) | Document, KV, Wide-column, Graph |
| 08 | [Schema Patterns](./08-schema-patterns/theory.md) | Soft delete, audit, status, outbox… |
| 09 | [System Design × DB](./09-system-design-db/theory.md) | Chọn DB, scale, consistency trade-off |

## Phần A2 — MySQL & PostgreSQL (hiểu sâu để thiết kế)

| # | Chương | Mục tiêu |
|---|--------|----------|
| 10 | [MySQL vs Postgres](./10-mysql-vs-postgres/theory.md) | Khác biệt ảnh hưởng schema |
| 11 | [PostgreSQL sâu](./11-postgresql-deep/theory.md) | Kiểu, EXCLUDE, partial index, MVCC, JSONB |
| 12 | [MySQL InnoDB sâu](./12-mysql-deep/theory.md) | Clustered PK, charset, gap lock, generated |
| 13 | [Chọn engine](./13-engine-design-choices/theory.md) | Quyết định + portable design |
| 14 | [Interview Q&A](./14-interview-qa/theory.md) · [Full bank ~180 câu](./14-interview-qa/full-question-bank.md) | Câu hỏi PV + đáp án |
| 15 | [Mid-level prep](./15-mid-level-prep/theory.md) | Lộ trình mid · dual MySQL+PG · mock script |
| 18 | [Lab 2 engine](./exercises/18-mysql-postgres-lab/brief.md) | Viết DDL Postgres + MySQL song song |

## Phần B — Bài tập

### Nền chung

| # | Dự án | Độ khó |
|---|--------|--------|
| 00 | [Drills](./exercises/00-drills/brief.md) | ★☆☆ |
| 01–10 | [Commerce → Capstone](./exercises/README.md) | ★→★★★★ |

### 🇯🇵 Track Nhật

| # | Dự án | Mảng |
|---|--------|------|
| 11 | [KintaiFlow](./exercises/11-japan-attendance-workflow/brief.md) | 勤怠 + workflow duyệt |
| 12 | [LotTrace](./exercises/12-japan-manufacturing-lot/brief.md) | 工場 lot / recall |
| 13 | [KonbiniPOS](./exercises/13-japan-retail-pos/brief.md) | 小売 POS đa cửa hàng |
| 14 | [TakuHai](./exercises/14-japan-logistics/brief.md) | 物流 tracking |

### 🇺🇸🇬🇧 Track Mỹ / Anh

| # | Dự án | Mảng |
|---|--------|------|
| 15 | [BillStripe](./exercises/15-usuk-subscription-billing/brief.md) | SaaS subscription + usage |
| 16 | [SwapMarket](./exercises/16-usuk-marketplace-c2c/brief.md) | C2C marketplace |
| 17 | [GoRide](./exercises/17-usuk-ride-hailing/brief.md) | Ride-hailing |

## Tiến độ gợi ý

| Tuần | Việc |
|------|------|
| 1 | Lý thuyết 01–04 + drills |
| 2 | Lý thuyết 05–09 + bài 01, 02 |
| 3 | **Engine 10–13 + Lab 18** (MySQL/Postgres) |
| 4 | Bài 03, 07, 09 — viết DDL đúng engine đã chọn |
| 5 | Track Nhật **hoặc** Mỹ/Anh |
| 6 | Capstone 10 |

Làm xong một bài: gửi `my-answer.md` để review.
