# Đáp án gợi ý — SwapMarket

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  display_name VARCHAR(100) NOT NULL,
  rating_avg NUMERIC(3,2) NOT NULL DEFAULT 0,
  rating_count INT NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE categories (
  id BIGSERIAL PRIMARY KEY,
  slug VARCHAR(80) NOT NULL UNIQUE,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE listings (
  id BIGSERIAL PRIMARY KEY,
  seller_id BIGINT NOT NULL REFERENCES users(id),
  category_id BIGINT NOT NULL REFERENCES categories(id),
  title VARCHAR(200) NOT NULL,
  description TEXT NOT NULL,
  price_cents INT NOT NULL CHECK (price_cents >= 0),
  region VARCHAR(80) NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'draft','active','reserved','sold','removed'
  )),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_listings_search ON listings(status, category_id, region, price_cents);

CREATE TABLE listing_images (
  id BIGSERIAL PRIMARY KEY,
  listing_id BIGINT NOT NULL REFERENCES listings(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  is_primary BOOLEAN NOT NULL DEFAULT false,
  sort_order INT NOT NULL DEFAULT 0
);

CREATE TABLE offers (
  id BIGSERIAL PRIMARY KEY,
  listing_id BIGINT NOT NULL REFERENCES listings(id),
  buyer_id BIGINT NOT NULL REFERENCES users(id),
  amount_cents INT NOT NULL CHECK (amount_cents > 0),
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'pending','accepted','rejected','withdrawn'
  )),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ux_one_accepted_offer
  ON offers(listing_id) WHERE status = 'accepted';

CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  listing_id BIGINT NOT NULL UNIQUE REFERENCES listings(id),
  buyer_id BIGINT NOT NULL REFERENCES users(id),
  seller_id BIGINT NOT NULL REFERENCES users(id),
  amount_cents INT NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'pending_payment','paid_held','completed','cancelled','refunded'
  )),
  client_request_id VARCHAR(100) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (buyer_id, client_request_id)
);

CREATE TABLE payments (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL UNIQUE REFERENCES orders(id),
  status VARCHAR(20) NOT NULL CHECK (status IN ('held','released','refunded')),
  provider_ref VARCHAR(100) UNIQUE,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE conversations (
  id BIGSERIAL PRIMARY KEY,
  listing_id BIGINT NOT NULL REFERENCES listings(id),
  buyer_id BIGINT NOT NULL REFERENCES users(id),
  seller_id BIGINT NOT NULL REFERENCES users(id),
  UNIQUE (listing_id, buyer_id)
);

CREATE TABLE messages (
  id BIGSERIAL PRIMARY KEY,
  conversation_id BIGINT NOT NULL REFERENCES conversations(id),
  sender_id BIGINT NOT NULL REFERENCES users(id),
  body TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  read_at TIMESTAMPTZ
);
CREATE INDEX idx_messages_conv ON messages(conversation_id, created_at);

CREATE TABLE reports (
  id BIGSERIAL PRIMARY KEY,
  reporter_id BIGINT NOT NULL REFERENCES users(id),
  target_type VARCHAR(20) NOT NULL CHECK (target_type IN ('listing','user')),
  target_id BIGINT NOT NULL,
  reason VARCHAR(40) NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'open',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_reports_open ON reports(status, created_at) WHERE status='open';
```

## Buy Now chống đua

```text
BEGIN
  UPDATE listings SET status='reserved'
  WHERE id=? AND status='active'   -- 0 row → sold out
  INSERT orders (client_request_id=…)
  INSERT payments status='held'
COMMIT
```

Retry cùng `client_request_id` → UNIQUE trả order cũ.

## Chat

1 conversation / (listing, buyer) — đủ MVP C2C; tránh polymorphic phức tạp.
