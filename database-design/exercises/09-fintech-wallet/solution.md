# Đáp án gợi ý — PayLite (double-entry)

## Ý tưởng

- Mỗi ví = 1 account.  
- Hệ còn account hệ thống: `cash_clearing`, `external_topup`, …  
- **Tổng debit = tổng credit** trên mỗi chứng từ.  
- `wallets.balance` cập nhật cùng transaction với ledger.

```sql
CREATE TABLE wallets (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL UNIQUE REFERENCES users(id),
  currency CHAR(3) NOT NULL DEFAULT 'VND',
  balance BIGINT NOT NULL DEFAULT 0 CHECK (balance >= 0), -- VND nhỏ nhất: đồng
  version INT NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE journal_transactions (
  id BIGSERIAL PRIMARY KEY,
  type VARCHAR(30) NOT NULL CHECK (type IN ('topup','transfer','withdraw')),
  status VARCHAR(20) NOT NULL CHECK (status IN ('pending','posted','failed','reversed')),
  idempotency_key VARCHAR(100) NOT NULL UNIQUE,
  description TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  posted_at TIMESTAMPTZ
);

CREATE TABLE ledger_entries (
  id BIGSERIAL PRIMARY KEY,
  journal_id BIGINT NOT NULL REFERENCES journal_transactions(id),
  wallet_id BIGINT NOT NULL REFERENCES wallets(id),
  direction CHAR(1) NOT NULL CHECK (direction IN ('D','C')), -- debit/credit
  amount BIGINT NOT NULL CHECK (amount > 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ledger_wallet_created ON ledger_entries(wallet_id, created_at DESC, id DESC);

-- Cho UI lịch sử thân thiện (optional projection)
CREATE TABLE transfer_receipts (
  journal_id BIGINT PRIMARY KEY REFERENCES journal_transactions(id),
  from_wallet_id BIGINT NOT NULL,
  to_wallet_id BIGINT NOT NULL,
  amount BIGINT NOT NULL
);
```

## Transfer A → B (posted)

Giả sử convention: **credit tăng balance ví user** (đơn giản hóa; kế toán thật có thể ngược tùy chart of accounts — quan trọng là nhất quán).

```text
# amount > 0; idempotency_key từ client

BEGIN
  -- 1) Idempotent
  INSERT journal_transactions(type, status, idempotency_key)
  VALUES ('transfer','pending', :key)
  ON CONFLICT (idempotency_key) DO NOTHING
  -- nếu đã tồn tại posted → return cũ

  -- 2) Lock 2 ví theo id tăng dần (chống deadlock)
  SELECT * FROM wallets
  WHERE id IN (:from, :to)
  ORDER BY id
  FOR UPDATE

  -- 3) Check balance from >= amount
  -- 4) Update balances
  UPDATE wallets SET balance = balance - amount, version = version + 1 WHERE id = :from
  UPDATE wallets SET balance = balance + amount, version = version + 1 WHERE id = :to

  -- 5) Double-entry
  INSERT ledger_entries (journal, from, 'D', amount)  -- hoặc convention bạn chọn
  INSERT ledger_entries (journal, to,   'C', amount)
  INSERT transfer_receipts …
  UPDATE journal SET status='posted', posted_at=now()
COMMIT
```

> Ghi chú convention: một số hệ debit ví khi tiền ra. Hãy **chọn 1 quy ước và giữ vững**; invariant kiểm tra theo quy ước đó.

## Invariants để test

1. Mọi `journal` posted: `SUM(debit amounts) = SUM(credit amounts)`.  
2. Với mỗi wallet: `balance` = f(ledger) theo quy ước (hoặc khớp từ snapshot + movements).  
3. `idempotency_key` trùng → không đổi balance lần 2.  
4. Không tồn tại `balance < 0`.

## Top-up

Credit user wallet + debit external/clearing account (có thể là wallet hệ thống không thuộc user).

## Vì sao không chỉ UPDATE balance

Không truy vết được; khó đối soát; khó reverse; không audit. Ledger là bắt buộc với tiền.
