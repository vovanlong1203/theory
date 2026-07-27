# 14 — Interview Q&A · System Design

> [full-question-bank.md](./full-question-bank.md)

**Horizontal vs vertical?** Scale thêm máy vs máy mạnh hơn; prefer horizontal cho app stateless.

**Cache invalidation?** TTL + del khi ghi; chấp nhận stale ngắn hoặc version key.

**SQL vs NoSQL?** TX/quan hệ → SQL; document/key-value scale đơn giản theo access → NoSQL; thường SQL + Redis đủ mid.

**Strong vs eventual?** Tiền/stock mạnh; đếm view/feed eventual.

**Kafka vs queue?** Nhiều consumer + retention vs task 1 lần.

**SPOF?** Single DB primary, single Redis không replica, 1 AZ — nêu và giảm.

→ [15](../15-mid-level-prep/theory.md)
