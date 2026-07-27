# Đáp án gợi ý — TakuHai

```sql
CREATE TABLE hubs (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(20) NOT NULL UNIQUE,
  name VARCHAR(200) NOT NULL
);

CREATE TABLE couriers (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(30) NOT NULL UNIQUE,
  name VARCHAR(150) NOT NULL,
  home_hub_id BIGINT REFERENCES hubs(id),
  is_active BOOLEAN NOT NULL DEFAULT true
);

CREATE TABLE shipments (
  id BIGSERIAL PRIMARY KEY,
  tracking_no VARCHAR(32) NOT NULL UNIQUE,
  status VARCHAR(30) NOT NULL,
  -- snapshot sender/receiver
  sender_name VARCHAR(150) NOT NULL,
  sender_address TEXT NOT NULL,
  receiver_name VARCHAR(150) NOT NULL,
  receiver_address TEXT NOT NULL,
  receiver_phone VARCHAR(20) NOT NULL,
  weight_grams INT NOT NULL CHECK (weight_grams > 0),
  current_hub_id BIGINT REFERENCES hubs(id),
  promised_delivery_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  delivered_at TIMESTAMPTZ
);
CREATE INDEX idx_shipments_status ON shipments(status);
CREATE INDEX idx_shipments_hub ON shipments(current_hub_id, status);

CREATE TABLE tracking_events (
  id BIGSERIAL PRIMARY KEY,
  shipment_id BIGINT NOT NULL REFERENCES shipments(id),
  event_type VARCHAR(40) NOT NULL,
  hub_id BIGINT REFERENCES hubs(id),
  courier_id BIGINT REFERENCES couriers(id),
  operator_id BIGINT,
  scanned_at TIMESTAMPTZ NOT NULL,
  note TEXT,
  -- chống scan trùng từ thiết bị
  device_event_id VARCHAR(80) UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_events_shipment ON tracking_events(shipment_id, scanned_at, id);

CREATE TABLE delivery_assignments (
  id BIGSERIAL PRIMARY KEY,
  shipment_id BIGINT NOT NULL UNIQUE REFERENCES shipments(id),
  courier_id BIGINT NOT NULL REFERENCES couriers(id),
  assigned_date DATE NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN ('assigned','done','failed')),
  UNIQUE (courier_id, shipment_id)
);
CREATE INDEX idx_assign_courier_day ON delivery_assignments(courier_id, assigned_date);
```

## Status tổng

**Cột `shipments.status` + `current_hub_id` cập nhật trong cùng transaction khi insert event** — đọc nhanh cho list/SLA.  
Timeline vẫn lấy từ `tracking_events` (source chi tiết). Event không xóa; sửa bằng event mới.

## Scan idempotent

Máy scan gửi `device_event_id`.  
`INSERT … ON CONFLICT (device_event_id) DO NOTHING` → không nhân đôi event / không đẩy status 2 lần.

## Transaction scan hub

```text
BEGIN
  INSERT tracking_events (device_event_id=…)
  UPDATE shipments SET status='in_transit', current_hub_id=?
COMMIT
```

## SLA trễ

```sql
WHERE promised_delivery_at < now()
  AND status NOT IN ('delivered','returned','cancelled')
```

Index phụ: `(promised_delivery_at) WHERE status IN (…)`.
