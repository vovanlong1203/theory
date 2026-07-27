# Đáp án gợi ý — MiniShop

> Một trong nhiều cách đúng. Quan trọng là integrity + access pattern + chống oversell/idempotency.

## ERD (rút gọn)

```mermaid
erDiagram
  USER ||--o{ ADDRESS : has
  USER ||--o| CART : has
  CART ||--o{ CART_ITEM : contains
  PRODUCT ||--o{ CART_ITEM : "in cart"
  CATEGORY ||--o{ PRODUCT : has
  CATEGORY ||--o| CATEGORY : parent
  PRODUCT ||--o{ PRODUCT_IMAGE : has
  USER ||--o{ ORDER : places
  ORDER ||--o{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : "sold as"
  ORDER ||--o{ PAYMENT : pays
```

## Schema cốt lõi

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  full_name VARCHAR(150) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE addresses (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  line1 TEXT NOT NULL,
  city VARCHAR(100) NOT NULL,
  phone VARCHAR(20) NOT NULL,
  is_default BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_addresses_user ON addresses(user_id);
-- App đảm bảo tối đa 1 default/user (hoặc partial unique nếu DB hỗ trợ pattern)

CREATE TABLE categories (
  id BIGSERIAL PRIMARY KEY,
  parent_id BIGINT REFERENCES categories(id),
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(120) NOT NULL UNIQUE
);

CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  category_id BIGINT NOT NULL REFERENCES categories(id),
  sku VARCHAR(64) NOT NULL UNIQUE,
  name VARCHAR(200) NOT NULL,
  description TEXT,
  price DECIMAL(12,2) NOT NULL CHECK (price >= 0),
  stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0),
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_products_category_price ON products(category_id, price);

CREATE TABLE product_images (
  id BIGSERIAL PRIMARY KEY,
  product_id BIGINT NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  is_primary BOOLEAN NOT NULL DEFAULT false,
  sort_order INT NOT NULL DEFAULT 0
);
CREATE INDEX idx_product_images_product ON product_images(product_id);

CREATE TABLE carts (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL UNIQUE REFERENCES users(id),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE cart_items (
  cart_id BIGINT NOT NULL REFERENCES carts(id) ON DELETE CASCADE,
  product_id BIGINT NOT NULL REFERENCES products(id),
  quantity INT NOT NULL CHECK (quantity > 0),
  PRIMARY KEY (cart_id, product_id)
);

CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  address_id BIGINT REFERENCES addresses(id), -- hoặc snapshot address_* columns
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'pending','paid','shipped','completed','cancelled'
  )),
  total_amount DECIMAL(12,2) NOT NULL CHECK (total_amount >= 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);

CREATE TABLE order_items (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL REFERENCES orders(id),
  product_id BIGINT NOT NULL REFERENCES products(id),
  product_name VARCHAR(200) NOT NULL,          -- snapshot
  unit_price DECIMAL(12,2) NOT NULL CHECK (unit_price >= 0),
  quantity INT NOT NULL CHECK (quantity > 0),
  UNIQUE (order_id, product_id)
);
CREATE INDEX idx_order_items_order ON order_items(order_id);

CREATE TABLE payments (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL REFERENCES orders(id),
  idempotency_key VARCHAR(100) NOT NULL UNIQUE,
  amount DECIMAL(12,2) NOT NULL CHECK (amount >= 0),
  status VARCHAR(20) NOT NULL CHECK (status IN ('pending','succeeded','failed')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payments_order ON payments(order_id);
```

## Checkout — transaction mindset

```text
BEGIN
  SELECT stock FROM products WHERE id = ? FOR UPDATE  (mỗi dòng)
  -- hoặc UPDATE ... WHERE stock >= qty RETURNING
  INSERT orders + order_items (snapshot)
  UPDATE products SET stock = stock - qty
  DELETE cart_items / clear cart
COMMIT
```

Pay:

```text
INSERT payments (idempotency_key=...) 
-- conflict unique → trả payment cũ
UPDATE orders SET status='paid' WHERE id=? AND status='pending'
```

## Index map

| Story | Index |
|-------|-------|
| Product theo category + giá | `(category_id, price)` |
| Orders user mới nhất | `(user_id, created_at DESC)` |
| Sắp hết hàng | `(stock) WHERE is_active` (partial) tùy chọn |
| Payment retry | `UNIQUE(idempotency_key)` |

## Trade-offs hay gặp

- Snapshot `product_name` + `unit_price`: đúng cho chứng từ.
- Address: FK `address_id` vs copy text vào order — production thường **snapshot địa chỉ** vì user sửa sau.
- Redis cart: chưa cần ở 200 order/ngày; Postgres đủ cho MVP.
