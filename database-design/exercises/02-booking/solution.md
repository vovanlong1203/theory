# Đáp án gợi ý — StayBook

## Chọn mô hình inventory

**Khuyến nghị MVP rõ ràng:** gắn booking với **room vật lý** + chống chồng lịch bằng constraint theo khoảng ngày.

(Cách “chỉ room_type + đếm số phòng” cũng đúng nếu dùng bảng `inventory_count` theo ngày — phức tạp hơn một chút.)

## ERD rút gọn

```mermaid
erDiagram
  HOTEL ||--o{ ROOM_TYPE : has
  ROOM_TYPE ||--o{ ROOM : has
  USER ||--o{ BOOKING : makes
  ROOM ||--o{ BOOKING : reserved
  ROOM_TYPE ||--o{ DAILY_RATE : priced
  BOOKING ||--o| PAYMENT : pays
```

## Schema trọng tâm

```sql
CREATE TABLE hotels (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  city VARCHAR(100) NOT NULL,
  address TEXT NOT NULL,
  timezone VARCHAR(64) NOT NULL DEFAULT 'Asia/Ho_Chi_Minh'
);
CREATE INDEX idx_hotels_city ON hotels(city);

CREATE TABLE room_types (
  id BIGSERIAL PRIMARY KEY,
  hotel_id BIGINT NOT NULL REFERENCES hotels(id),
  name VARCHAR(100) NOT NULL,
  capacity INT NOT NULL CHECK (capacity > 0),
  base_price DECIMAL(12,2) NOT NULL CHECK (base_price >= 0),
  UNIQUE (hotel_id, name)
);

CREATE TABLE rooms (
  id BIGSERIAL PRIMARY KEY,
  room_type_id BIGINT NOT NULL REFERENCES room_types(id),
  room_number VARCHAR(20) NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT true,
  UNIQUE (room_type_id, room_number)
);

CREATE TABLE daily_rates (
  room_type_id BIGINT NOT NULL REFERENCES room_types(id),
  stay_date DATE NOT NULL,
  price DECIMAL(12,2) NOT NULL CHECK (price >= 0),
  PRIMARY KEY (room_type_id, stay_date)
);

CREATE TABLE bookings (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  room_id BIGINT NOT NULL REFERENCES rooms(id),
  check_in DATE NOT NULL,
  check_out DATE NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'pending','confirmed','checked_in','checked_out','cancelled'
  )),
  guests INT NOT NULL CHECK (guests > 0),
  total_amount DECIMAL(12,2) NOT NULL CHECK (total_amount >= 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (check_out > check_in)
);

CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);
CREATE INDEX idx_bookings_room_dates ON bookings(room_id, check_in, check_out)
  WHERE status IN ('pending','confirmed','checked_in');
```

### Chống chồng lịch (PostgreSQL)

Dùng range + exclusion (cần extension `btree_gist`):

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE bookings
ADD CONSTRAINT bookings_no_overlap
EXCLUDE USING gist (
  room_id WITH =,
  daterange(check_in, check_out, '[)') WITH &&
)
WHERE (status IN ('pending','confirmed','checked_in'));
```

`[)` = gồm check_in, không gồm check_out → đúng chuẩn đêm khách sạn.

## Search availability (ý tưởng)

1. Lọc hotels theo `city`.
2. Lọc room_types theo `capacity >= guests`.
3. Với mỗi room: không tồn tại booking active giao với `[check_in, check_out)`.
4. Aggregate còn bao nhiêu room trống / room_type.

Index `bookings(room_id, check_in, check_out)` hỗ trợ kiểm tra overlap.

## Concurrency

- Hai transaction insert booking chồng nhau → exclusion constraint fail một bên → app trả “hết phòng”.
- Hoặc `SELECT room FOR UPDATE` trong pool phòng trống rồi insert.

## Payments

Giống MiniShop: `payments.idempotency_key UNIQUE`.

## Trade-offs

| Cách | Khi nào |
|------|---------|
| Room vật lý + exclusion | Khách sạn nhỏ, gán phòng sớm |
| Inventory theo ngày (`room_type_id, date, available`) | OTA lớn, chưa gán phòng tới gần check-in |

Calendar manager: query bookings theo `hotel_id` qua join room → room_type, filter date overlap.
