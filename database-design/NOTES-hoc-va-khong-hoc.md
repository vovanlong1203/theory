# Note bên lề — Nên học / Không học (mục tiêu Mid)

> Doanh nghiệp cần: **giải quyết vấn đề + thiết kế hệ thống chạy được**.  
> Dùng file này để khỏi lệch hướng khi thấy course/topic mới.

Liên quan: [README](./README.md) · [Mid prep](./15-mid-level-prep/theory.md)

---

## Nên học (ưu tiên)

### Cốt lõi — bắt buộc

| Nội dung | Trong repo / hướng đi |
|----------|------------------------|
| Schema theo access pattern (entity, quan hệ, FK) | Ch.01–03, bài tập 01+ |
| 3NF + denormalize có chủ đích (snapshot, counter) | Ch.04 |
| Index, leftmost, covering, đọc EXPLAIN cơ bản | Ch.05, Lab 18 |
| Transaction, race (kho / booking / tiền), idempotency | Ch.06, 08, bài 09 |
| MySQL InnoDB + PostgreSQL đủ để thiết kế DDL đúng | Ch.10–13, Lab 18 |
| Soft delete, audit, outbox, money type | Ch.08 |
| Case design thật (commerce, SaaS, booking…) | `exercises/` |
| Trả lời PV: assumption → schema → TX → scale → trade-off | Ch.14–15 |

### Nên biết thêm (nhẹ, đủ dùng việc)

| Nội dung | Mức |
|----------|-----|
| Docker chạy MySQL + Postgres | Lab thực hành |
| 1 tool migration (Prisma / Flyway / Laravel / golang-migrate…) | Việc deploy |
| Redis: cache, session, GEO (không phải source of truth tiền/kho) | Ch.09 + bài 17 |
| Queue / webhook / outbox (khái niệm) | Ch.08, bài 15 |
| Slow query log, nghĩ về p95 latency | Debug thật |
| Boundary: TX trong service, không ôm HTTP dài trong TX | Design app↔DB |
| Expand → backfill → contract migration | Ch.13, interview J |

### Track theo hướng nghề (chọn, không học hết một lúc)

| Hướng | Bài nên làm |
|-------|-------------|
| Nhật / 業務 | 11 → 13 → 14 → 12 |
| Mỹ–Anh / SaaS–consumer | 15 → 16 → 17 |
| Dual mid PV | Lab 18 + MiniShop 2 DDL + mục P interview |

---

## Không học sớm (tạm gác)

| Nội dung | Lý do gác |
|----------|-----------|
| Thuộc lòng toàn bộ SQL hiếm / edge syntax | Tra docs khi cần; PV ít hỏi |
| Tuning sâu `shared_buffers`, `innodb_buffer_pool`, I/O kernel | Việc DBA trừ JD ghi rõ |
| Tự dựng HA: Patroni, Orchestrator, cluster tay | Ops chuyên sâu |
| Học song song Mongo + Cassandra + Neo4j + Dynamo “cho đủ bộ” | Chỉ khi job/đề đòi |
| Chuẩn hóa 4NF / 5NF / lý thuyết quan hệ dài | 3NF + denormalize thực tế đủ mid |
| Oracle / SQL Server (trừ JD corp/Nhật yêu cầu) | Đừng lo trước |
| ERD ký hiệu học thuật đầy đủ | Mermaid/chữ rõ quan hệ là đủ |
| Microservices + 2PC / saga phức tạp quá sớm | 1 DB + modular vẫn cover mid |
| Event sourcing full chuẩn | Audit + outbox đủ hầu hết |
| Chứng chỉ DBA trước khi làm được case design | Sai thứ tự ưu tiên |
| Tối ưu premature shard / “luôn cần Kafka” | Đo bottleneck rồi mới thêm |

---

## Quy tắc nhanh khi thấy topic mới

```text
Topic này có giúp mình:
  (1) thiết kế schema đúng bài toán, hoặc
  (2) tránh bug concurrency/tiền/kho, hoặc
  (3) fix chậm / migrate an toàn, hoặc
  (4) giải thích trade-off trong PV/design doc?
→ CÓ: học vừa đủ dùng
→ KHÔNG: note vào "Không học sớm", bỏ qua
```

---

## Thứ tự thực tế (đừng đảo)

```text
1. Lý thuyết 01–09 (nền)
2. Engine 10–13 + Lab 18
3. Bài tập dự án (ít nhưng làm kỹ) + DDL đúng 1–2 engine
4. Interview mục P + mock mid
5. Track JP hoặc USUK theo JD
6. (Sau) Redis/queue/migration tool khi làm project thật
```

---

## Không thêm vào repo lúc này

- Thêm 10 chương theory nữa mà chưa làm Lab 18  
- Sưu tầm course NoSQL đầy đủ  
- Viết note DBA tuning dài  

→ **Luyện bài + mock** mang lại việc/mid nhanh hơn thêm tài liệu.

## Solution & AI

Xem [HOC-TU-CODE.md](../HOC-TU-CODE.md): có `solution.md` để **đối chiếu sau**, không phải để copy trước. Tự thiết kế mới giải quyết được vấn đề khi AI phổ biến.
