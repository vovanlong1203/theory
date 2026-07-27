# Đáp án gợi ý — KonbiniPOS

```sql
CREATE TABLE stores (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(20) NOT NULL UNIQUE,
  name VARCHAR(200) NOT NULL
);

CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  jan_code VARCHAR(32) NOT NULL UNIQUE,
  name VARCHAR(200) NOT NULL,
  default_price DECIMAL(12,2) NOT NULL CHECK (default_price >= 0),
  is_active BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE store_product_prices (
  store_id BIGINT NOT NULL REFERENCES stores(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  price DECIMAL(12,2) NOT NULL CHECK (price >= 0),
  PRIMARY KEY (store_id, product_id)
);

CREATE TABLE store_stocks (
  store_id BIGINT NOT NULL REFERENCES stores(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  qty INT NOT NULL DEFAULT 0 CHECK (qty >= 0),
  PRIMARY KEY (store_id, product_id)
);

CREATE TABLE employees (
  id BIGSERIAL PRIMARY KEY,
  store_id BIGINT NOT NULL REFERENCES stores(id),
  code VARCHAR(30) NOT NULL UNIQUE,
  name VARCHAR(150) NOT NULL
);

CREATE TABLE pos_sessions (
  id BIGSERIAL PRIMARY KEY,
  store_id BIGINT NOT NULL REFERENCES stores(id),
  cashier_id BIGINT NOT NULL REFERENCES employees(id),
  opened_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  closed_at TIMESTAMPTZ,
  opening_cash DECIMAL(12,2) NOT NULL DEFAULT 0,
  cash_counted DECIMAL(12,2),
  status VARCHAR(20) NOT NULL CHECK (status IN ('open','closed'))
);
CREATE INDEX idx_sessions_store_open ON pos_sessions(store_id) WHERE status='open';

CREATE TABLE promotions (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  discount_type VARCHAR(20) NOT NULL CHECK (discount_type IN ('percent','fixed')),
  discount_value DECIMAL(12,2) NOT NULL,
  starts_at TIMESTAMPTZ NOT NULL,
  ends_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE promotion_products (
  promotion_id BIGINT NOT NULL REFERENCES promotions(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  PRIMARY KEY (promotion_id, product_id)
);

CREATE TABLE sales (
  id BIGSERIAL PRIMARY KEY,
  store_id BIGINT NOT NULL REFERENCES stores(id),
  session_id BIGINT NOT NULL REFERENCES pos_sessions(id),
  sold_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  pay_method VARCHAR(20) NOT NULL CHECK (pay_method IN ('cash','ic_card','qr')),
  total_amount DECIMAL(12,2) NOT NULL,
  receipt_no VARCHAR(40) NOT NULL,
  UNIQUE (store_id, receipt_no)
);
CREATE INDEX idx_sales_store_day ON sales(store_id, sold_at);

CREATE TABLE sale_lines (
  id BIGSERIAL PRIMARY KEY,
  sale_id BIGINT NOT NULL REFERENCES sales(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  product_name VARCHAR(200) NOT NULL,
  unit_price DECIMAL(12,2) NOT NULL,
  quantity INT NOT NULL CHECK (quantity > 0),
  discount_amount DECIMAL(12,2) NOT NULL DEFAULT 0,
  line_total DECIMAL(12,2) NOT NULL
);
```

## Giá hiệu lực

```sql
COALESCE(store_product_prices.price, products.default_price)
```

## Bán 1 bill (transaction)

```text
BEGIN
  Assert session open + belongs store
  FOR each line:
    SELECT stock FOR UPDATE
    UPDATE stock qty = qty - q
    Apply promotion → discount_amount snapshot
  INSERT sales + sale_lines
COMMIT
```

Hai POS cùng SKU: row lock trên `store_stocks` → tuần tự, không âm nhờ `CHECK` + điều kiện `WHERE qty >= q`.

## Đóng ca

Cập nhật `cash_counted`, `closed_at`, `status=closed`. Báo cáo kỳ vọng = opening + cash sales − refunds (nếu có module hoàn).
