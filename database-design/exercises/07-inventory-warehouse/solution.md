# Đáp án gợi ý — Stockly

## Nguyên tắc

- **Ledger (movements)** = source of truth lịch sử (append-only).  
- **`warehouse_stocks.quantity`** = số dư cache, cập nhật **trong cùng transaction** với movement.

## Schema

```sql
CREATE TABLE warehouses (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(20) NOT NULL UNIQUE,
  name VARCHAR(200) NOT NULL
);

CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  sku VARCHAR(64) NOT NULL UNIQUE,
  name VARCHAR(200) NOT NULL
);

CREATE TABLE warehouse_stocks (
  warehouse_id BIGINT NOT NULL REFERENCES warehouses(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  quantity INT NOT NULL DEFAULT 0 CHECK (quantity >= 0),
  reserved INT NOT NULL DEFAULT 0 CHECK (reserved >= 0),
  CHECK (reserved <= quantity),
  PRIMARY KEY (warehouse_id, product_id)
);

CREATE TABLE stock_documents (
  id BIGSERIAL PRIMARY KEY,
  doc_type VARCHAR(30) NOT NULL CHECK (doc_type IN (
    'receipt','issue','transfer','adjust'
  )),
  status VARCHAR(20) NOT NULL CHECK (status IN ('draft','posted','cancelled')),
  from_warehouse_id BIGINT REFERENCES warehouses(id),
  to_warehouse_id BIGINT REFERENCES warehouses(id),
  note TEXT,
  created_by BIGINT,
  posted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE stock_document_lines (
  id BIGSERIAL PRIMARY KEY,
  document_id BIGINT NOT NULL REFERENCES stock_documents(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  quantity INT NOT NULL CHECK (quantity > 0)
);

CREATE TABLE stock_movements (
  id BIGSERIAL PRIMARY KEY,
  warehouse_id BIGINT NOT NULL REFERENCES warehouses(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  document_id BIGINT NOT NULL REFERENCES stock_documents(id),
  delta INT NOT NULL, -- + nhập, - xuất
  balance_after INT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_movements_sku_wh ON stock_movements(warehouse_id, product_id, created_at DESC);

CREATE TABLE stock_reservations (
  id BIGSERIAL PRIMARY KEY,
  warehouse_id BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  order_id BIGINT NOT NULL,
  quantity INT NOT NULL CHECK (quantity > 0),
  status VARCHAR(20) NOT NULL CHECK (status IN ('active','released','consumed')),
  UNIQUE (order_id, product_id)
);
```

## Post transfer (atomic)

```text
BEGIN
  Lock warehouse_stocks (A, product) FOR UPDATE
  Lock warehouse_stocks (B, product) FOR UPDATE  -- thứ tự warehouse_id tăng dần tránh deadlock
  Check A.quantity - A.reserved >= qty
  UPDATE A.quantity -= qty
  UPDATE B.quantity += qty  -- upsert row nếu chưa có
  INSERT stock_movements (-qty at A), (+qty at B)
  SET document status = posted
COMMIT
```

## Concurrency

Luôn `SELECT … FOR UPDATE` trên đúng hàng stock trước khi trừ.  
`CHECK (quantity >= 0)` là lưới an toàn cuối.

## Available to sell

```text
available = quantity - reserved
```

Reserve khi order `paid`; `consumed` khi xuất kho ship; `released` khi cancel.
