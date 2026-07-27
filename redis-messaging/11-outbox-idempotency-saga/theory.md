# 11 — Outbox · Idempotency · Saga (nối DB)

Liên quan mạnh [database-design ch.08](../../database-design/08-schema-patterns/theory.md).

---

## 1. Vấn đề dual-write

```text
COMMIT order trong DB
PUBLISH event → fail  ⇒ hệ thống lệch
```

hoặc publish trước rồi DB rollback → event giả.

---

## 2. Outbox

Trong **cùng transaction** với nghiệp vụ:

```sql
INSERT INTO orders ...;
INSERT INTO outbox (id, type, payload, created_at) VALUES (...);
COMMIT;
```

**Relay** (worker): đọc outbox → publish Kafka/queue → đánh dấu `published_at`.

---

## 3. Idempotency consumer

```sql
CREATE TABLE processed_events (
  event_id VARCHAR PRIMARY KEY,
  processed_at TIMESTAMPTZ NOT NULL
);
```

```text
BEGIN
  INSERT processed_events — conflict → skip
  -- business update
COMMIT
```

---

## 4. Saga (ý)

Nhiều service: không 1 ACID xuyên suốt → từng bước + bù trừ (compensating).  
Ví dụ: reserve stock → charge pay → confirm; fail pay → release stock.

Outbox/choreography hoặc orchestrator — mid biết **vấn đề** + outbox trước khi saga phức tạp.

---

## Checklist

- [ ] Giải thích dual-write  
- [ ] Outbox + relay  
- [ ] Consumer idempotent  

→ [12 — Chọn stack](../12-choosing-stack/theory.md)
