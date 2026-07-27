# Đáp án gợi ý — GoRide

## Phân tầng lưu trữ

| Dữ liệu | Nơi |
|---------|-----|
| Users, trips, payments, ratings | PostgreSQL |
| Driver online geo, heartbeat | Redis GEO + TTL |
| Trip status push | Pub/Sub / WS service |

## Schema Postgres

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  full_name VARCHAR(150) NOT NULL,
  role VARCHAR(20) NOT NULL CHECK (role IN ('rider','driver','both'))
);

CREATE TABLE driver_profiles (
  user_id BIGINT PRIMARY KEY REFERENCES users(id),
  is_online BOOLEAN NOT NULL DEFAULT false,
  vehicle_plate VARCHAR(20) NOT NULL,
  vehicle_make VARCHAR(60),
  rating_avg NUMERIC(3,2) NOT NULL DEFAULT 5.0
);

CREATE TABLE trips (
  id BIGSERIAL PRIMARY KEY,
  rider_id BIGINT NOT NULL REFERENCES users(id),
  driver_id BIGINT REFERENCES users(id),
  status VARCHAR(30) NOT NULL CHECK (status IN (
    'requested','offered','accepted','arrived',
    'in_progress','completed','cancelled'
  )),
  pickup_lat DOUBLE PRECISION NOT NULL,
  pickup_lng DOUBLE PRECISION NOT NULL,
  pickup_address TEXT NOT NULL,
  dropoff_lat DOUBLE PRECISION NOT NULL,
  dropoff_lng DOUBLE PRECISION NOT NULL,
  dropoff_address TEXT NOT NULL,
  estimate_cents INT,
  final_cents INT,
  surge_multiplier NUMERIC(4,2) NOT NULL DEFAULT 1.0,
  requested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  accepted_at TIMESTAMPTZ,
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  cancel_reason VARCHAR(40),
  client_request_id VARCHAR(100) NOT NULL,
  UNIQUE (rider_id, client_request_id)
);
CREATE INDEX idx_trips_rider ON trips(rider_id, requested_at DESC);
CREATE INDEX idx_trips_driver_active ON trips(driver_id, status)
  WHERE status IN ('accepted','arrived','in_progress');

CREATE TABLE trip_offers (
  id BIGSERIAL PRIMARY KEY,
  trip_id BIGINT NOT NULL REFERENCES trips(id),
  driver_id BIGINT NOT NULL REFERENCES users(id),
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'sent','accepted','declined','expired','lost'
  )),
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (trip_id, driver_id)
);
CREATE INDEX idx_offers_driver ON trip_offers(driver_id, status)
  WHERE status = 'sent';

CREATE TABLE trip_payments (
  id BIGSERIAL PRIMARY KEY,
  trip_id BIGINT NOT NULL UNIQUE REFERENCES trips(id),
  amount_cents INT NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN ('pending','succeeded','failed')),
  idempotency_key VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE trip_ratings (
  trip_id BIGINT NOT NULL REFERENCES trips(id),
  from_user_id BIGINT NOT NULL REFERENCES users(id),
  to_user_id BIGINT NOT NULL REFERENCES users(id),
  score SMALLINT NOT NULL CHECK (score BETWEEN 1 AND 5),
  comment TEXT,
  PRIMARY KEY (trip_id, from_user_id)
);
```

## Accept chống đua

```text
BEGIN
  UPDATE trips
  SET status='accepted', driver_id=:driver, accepted_at=now()
  WHERE id=:trip AND status IN ('requested','offered') AND driver_id IS NULL
  -- 0 row → thua

  UPDATE trip_offers SET status='accepted'
  WHERE trip_id=:trip AND driver_id=:driver AND status='sent'

  UPDATE trip_offers SET status='lost'
  WHERE trip_id=:trip AND driver_id <> :driver AND status='sent'
COMMIT
```

Hoặc `UNIQUE` partial: chỉ một trip active / driver.

## Matching flow

1. Rider tạo trip (`client_request_id`).  
2. Worker đọc Redis `GEORADIUS` → insert `trip_offers` cho K driver.  
3. Driver accept → transaction trên.  
4. Location realtime không ghi Postgres mỗi giây.

## Fare snapshot

`estimate_cents` lúc request; `final_cents` + `surge_multiplier` lúc complete — không sửa lại về giá “hiện tại” của bảng config.
