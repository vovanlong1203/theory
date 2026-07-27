# Đáp án gợi ý — LotTrace

## Ý tưởng genealogy

Bảng cạnh `lot_links` (hoặc `lot_consumptions`):

```text
parent_lot_id (thành phẩm)  ←──  child/consumed ──→  component_lot_id (NVL)
                               qty_used
```

Forward recall: từ component lot tìm mọi parent (recursive).  
Backward: từ parent xuống component.

## Schema rút gọn

```sql
CREATE TABLE items (
  id BIGSERIAL PRIMARY KEY,
  item_code VARCHAR(40) NOT NULL UNIQUE,
  name VARCHAR(200) NOT NULL,
  kind VARCHAR(20) NOT NULL CHECK (kind IN ('raw','wip','finished'))
);

CREATE TABLE warehouses (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(20) NOT NULL UNIQUE
);

CREATE TABLE lots (
  id BIGSERIAL PRIMARY KEY,
  item_id BIGINT NOT NULL REFERENCES items(id),
  lot_no VARCHAR(64) NOT NULL,
  manufactured_at TIMESTAMPTZ,
  expires_at DATE,
  UNIQUE (item_id, lot_no)
);

CREATE TABLE lot_balances (
  warehouse_id BIGINT NOT NULL REFERENCES warehouses(id),
  lot_id BIGINT NOT NULL REFERENCES lots(id),
  qty NUMERIC(18,3) NOT NULL CHECK (qty >= 0),
  PRIMARY KEY (warehouse_id, lot_id)
);

CREATE TABLE bom_headers (
  id BIGSERIAL PRIMARY KEY,
  parent_item_id BIGINT NOT NULL UNIQUE REFERENCES items(id) -- finished/wip
);

CREATE TABLE bom_lines (
  id BIGSERIAL PRIMARY KEY,
  bom_id BIGINT NOT NULL REFERENCES bom_headers(id),
  component_item_id BIGINT NOT NULL REFERENCES items(id),
  qty_per NUMERIC(18,3) NOT NULL CHECK (qty_per > 0),
  UNIQUE (bom_id, component_item_id)
);

CREATE TABLE work_orders (
  id BIGSERIAL PRIMARY KEY,
  wo_no VARCHAR(40) NOT NULL UNIQUE,
  finished_item_id BIGINT NOT NULL REFERENCES items(id),
  planned_qty NUMERIC(18,3) NOT NULL CHECK (planned_qty > 0),
  status VARCHAR(20) NOT NULL CHECK (status IN ('open','posted','cancelled')),
  warehouse_id BIGINT NOT NULL REFERENCES warehouses(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE wo_issues ( -- tiêu hao NVL khi post
  id BIGSERIAL PRIMARY KEY,
  work_order_id BIGINT NOT NULL REFERENCES work_orders(id),
  component_lot_id BIGINT NOT NULL REFERENCES lots(id),
  qty NUMERIC(18,3) NOT NULL CHECK (qty > 0)
);

CREATE TABLE wo_outputs (
  id BIGSERIAL PRIMARY KEY,
  work_order_id BIGINT NOT NULL REFERENCES work_orders(id),
  output_lot_id BIGINT NOT NULL UNIQUE REFERENCES lots(id),
  qty NUMERIC(18,3) NOT NULL CHECK (qty > 0)
);

-- Genealogy edges
CREATE TABLE lot_genealogy (
  parent_lot_id BIGINT NOT NULL REFERENCES lots(id),    -- thành phẩm
  component_lot_id BIGINT NOT NULL REFERENCES lots(id), -- NVL
  work_order_id BIGINT NOT NULL REFERENCES work_orders(id),
  qty_used NUMERIC(18,3) NOT NULL CHECK (qty_used > 0),
  PRIMARY KEY (parent_lot_id, component_lot_id, work_order_id)
);
CREATE INDEX idx_gene_component ON lot_genealogy(component_lot_id);
CREATE INDEX idx_gene_parent ON lot_genealogy(parent_lot_id);

CREATE TABLE serials (
  id BIGSERIAL PRIMARY KEY,
  lot_id BIGINT NOT NULL REFERENCES lots(id),
  serial_no VARCHAR(64) NOT NULL UNIQUE
);
```

## Complete WO (transaction)

```text
BEGIN
  Lock WO WHERE status='open'
  Lock lot_balances FOR UPDATE for each component lot (ordered by lot_id)
  Validate BOM qty * planned vs issues
  Subtract balances; CHECK qty>=0
  Create output lot + balance
  INSERT lot_genealogy edges from issues → output lot
  INSERT wo_outputs; SET wo status=posted
COMMIT
```

FEFO: khi chọn lot, `ORDER BY expires_at NULLS LAST, id` trong app trước khi ghi `wo_issues`.

## Truy vấn recall (ý tưởng)

```sql
-- Forward: component → parents (1 hop; dùng recursive CTE cho nhiều tầng)
WITH RECURSIVE tree AS (
  SELECT parent_lot_id, component_lot_id, 1 AS depth
  FROM lot_genealogy WHERE component_lot_id = :bad_lot
  UNION ALL
  SELECT g.parent_lot_id, g.component_lot_id, t.depth+1
  FROM lot_genealogy g
  JOIN tree t ON g.component_lot_id = t.parent_lot_id
)
SELECT DISTINCT parent_lot_id FROM tree;
```

## Trade-off

- Genealogy tách khỏi stock movement: dễ query trace.  
- Có thể gộp vào `stock_movements` có `ref_wo` — vẫn cần edge rõ ràng cho recall.  
- Serial optional: ô tô/điện tử cao cấp cần; thực phẩm đôi khi chỉ lot.
