# Đáp án gợi ý — QuickBite

## Vai trò & bảng chính

```mermaid
erDiagram
  RESTAURANT ||--o{ MENU_CATEGORY : has
  MENU_CATEGORY ||--o{ MENU_ITEM : has
  MENU_ITEM ||--o{ MODIFIER_GROUP : has
  MODIFIER_GROUP ||--o{ MODIFIER_OPTION : has
  USER ||--o{ ORDER : places
  RESTAURANT ||--o{ ORDER : receives
  ORDER ||--o{ ORDER_ITEM : contains
  ORDER ||--o| DELIVERY : ships
  DRIVER ||--o{ DELIVERY : assigns
  COUPON ||--o{ ORDER : "applied on"
```

## Schema (rút gọn phần khó)

```sql
CREATE TABLE restaurants (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  address TEXT NOT NULL,
  lat DOUBLE PRECISION NOT NULL,
  lng DOUBLE PRECISION NOT NULL,
  is_open BOOLEAN NOT NULL DEFAULT true
);
-- Production: PostGIS geography(Point) + GiST index

CREATE TABLE menu_categories (
  id BIGSERIAL PRIMARY KEY,
  restaurant_id BIGINT NOT NULL REFERENCES restaurants(id),
  name VARCHAR(100) NOT NULL,
  sort_order INT NOT NULL DEFAULT 0
);

CREATE TABLE menu_items (
  id BIGSERIAL PRIMARY KEY,
  restaurant_id BIGINT NOT NULL REFERENCES restaurants(id),
  category_id BIGINT NOT NULL REFERENCES menu_categories(id),
  name VARCHAR(200) NOT NULL,
  price DECIMAL(12,2) NOT NULL CHECK (price >= 0),
  is_available BOOLEAN NOT NULL DEFAULT true
);
CREATE INDEX idx_menu_items_rest ON menu_items(restaurant_id, category_id);

CREATE TABLE modifier_groups (
  id BIGSERIAL PRIMARY KEY,
  menu_item_id BIGINT NOT NULL REFERENCES menu_items(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL, -- 'Size', 'Topping'
  min_select INT NOT NULL DEFAULT 0,
  max_select INT NOT NULL DEFAULT 1
);

CREATE TABLE modifier_options (
  id BIGSERIAL PRIMARY KEY,
  group_id BIGINT NOT NULL REFERENCES modifier_groups(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  price_delta DECIMAL(12,2) NOT NULL DEFAULT 0
);

CREATE TABLE coupons (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(40) NOT NULL UNIQUE,
  discount_type VARCHAR(20) NOT NULL CHECK (discount_type IN ('percent','fixed')),
  discount_value DECIMAL(12,2) NOT NULL,
  min_order_amount DECIMAL(12,2) NOT NULL DEFAULT 0,
  max_redemptions_per_user INT NOT NULL DEFAULT 1,
  starts_at TIMESTAMPTZ NOT NULL,
  ends_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE coupon_redemptions (
  id BIGSERIAL PRIMARY KEY,
  coupon_id BIGINT NOT NULL REFERENCES coupons(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  order_id BIGINT NOT NULL UNIQUE REFERENCES orders(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (coupon_id, user_id, order_id)
);
-- Giới hạn N lần: đếm redemptions trong transaction trước khi insert

CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  restaurant_id BIGINT NOT NULL REFERENCES restaurants(id),
  status VARCHAR(30) NOT NULL,
  subtotal DECIMAL(12,2) NOT NULL,
  discount_amount DECIMAL(12,2) NOT NULL DEFAULT 0,
  delivery_fee DECIMAL(12,2) NOT NULL DEFAULT 0,
  total DECIMAL(12,2) NOT NULL,
  coupon_id BIGINT REFERENCES coupons(id),
  -- snapshot address
  ship_line1 TEXT NOT NULL,
  ship_lat DOUBLE PRECISION,
  ship_lng DOUBLE PRECISION,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
CREATE INDEX idx_orders_rest_active ON orders(restaurant_id, status, created_at DESC);

CREATE TABLE order_items (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL REFERENCES orders(id),
  menu_item_id BIGINT REFERENCES menu_items(id),
  name_snapshot VARCHAR(200) NOT NULL,
  unit_price DECIMAL(12,2) NOT NULL,
  quantity INT NOT NULL CHECK (quantity > 0),
  modifiers_snapshot JSONB NOT NULL DEFAULT '[]'::jsonb
  -- [{ "group":"Size","option":"L","price_delta":10000 }]
);

CREATE TABLE drivers (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL UNIQUE REFERENCES users(id),
  is_online BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE deliveries (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL UNIQUE REFERENCES orders(id),
  driver_id BIGINT REFERENCES drivers(id),
  status VARCHAR(30) NOT NULL,
  assigned_at TIMESTAMPTZ,
  delivered_at TIMESTAMPTZ
);
```

## GPS tài xế

- Redis: `GEOADD drivers:geo lng lat driver_id` + heartbeat TTL.
- Postgres chỉ lưu last known thưa (phút) hoặc không lưu mỗi ping.

## Place order transaction

```text
BEGIN
  Lock/validate menu_items still available
  Validate coupon + COUNT redemptions FOR UPDATE coupon row or user-coupon
  INSERT order + items (snapshots)
  INSERT coupon_redemption
  INSERT payment intent / outbox event "order_placed"
COMMIT
```

Sold out: `menu_items.is_available` do merchant tắt — food ít dùng stock số như kho hàng; có thể thêm `daily_stock` nếu cần.

## Geo search

- Học tập: box filter lat/lng + Haversine trong app.
- Production: **PostGIS** `ST_DWithin` + index GIST.

## Status

Bảng `order_status_history` để khách/driver/merchant đồng bộ timeline; status hiện tại trên `orders.status`.
