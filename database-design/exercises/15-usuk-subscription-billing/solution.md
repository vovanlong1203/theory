# Đáp án gợi ý — BillStripe

```sql
CREATE TABLE tenants (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  billing_email VARCHAR(255) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE plans (
  id BIGSERIAL PRIMARY KEY,
  code VARCHAR(40) NOT NULL UNIQUE,
  name VARCHAR(100) NOT NULL,
  price_monthly_cents INT NOT NULL CHECK (price_monthly_cents >= 0),
  included_units INT NOT NULL DEFAULT 0,
  overage_cents_per_unit INT NOT NULL DEFAULT 0
);

CREATE TABLE plan_features (
  plan_id BIGINT NOT NULL REFERENCES plans(id),
  feature_key VARCHAR(60) NOT NULL,
  PRIMARY KEY (plan_id, feature_key)
);

CREATE TABLE subscriptions (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  plan_id BIGINT NOT NULL REFERENCES plans(id),
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'trialing','active','past_due','cancelled'
  )),
  current_period_start TIMESTAMPTZ NOT NULL,
  current_period_end TIMESTAMPTZ NOT NULL,
  cancel_at_period_end BOOLEAN NOT NULL DEFAULT false,
  UNIQUE (tenant_id) -- MVP: 1 sub active/tenant; production có thể nới
);

-- Raw events (append); aggregate khi đóng period
CREATE TABLE usage_events (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  units INT NOT NULL CHECK (units > 0),
  occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  idempotency_key VARCHAR(100) UNIQUE -- client/API dedupe
);
CREATE INDEX idx_usage_tenant_time ON usage_events(tenant_id, occurred_at);

CREATE TABLE invoices (
  id BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL REFERENCES tenants(id),
  subscription_id BIGINT NOT NULL REFERENCES subscriptions(id),
  period_start TIMESTAMPTZ NOT NULL,
  period_end TIMESTAMPTZ NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN (
    'draft','open','paid','void','uncollectible'
  )),
  total_cents INT NOT NULL CHECK (total_cents >= 0),
  provider_invoice_id VARCHAR(100) UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE invoice_lines (
  id BIGSERIAL PRIMARY KEY,
  invoice_id BIGINT NOT NULL REFERENCES invoices(id),
  description VARCHAR(300) NOT NULL,
  quantity INT NOT NULL,
  unit_amount_cents INT NOT NULL,
  amount_cents INT NOT NULL
);

CREATE TABLE payments (
  id BIGSERIAL PRIMARY KEY,
  invoice_id BIGINT NOT NULL REFERENCES invoices(id),
  amount_cents INT NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN ('pending','succeeded','failed')),
  provider_payment_id VARCHAR(100) UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE provider_events (
  event_id VARCHAR(100) PRIMARY KEY,
  event_type VARCHAR(80) NOT NULL,
  payload JSONB NOT NULL,
  received_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  processed_at TIMESTAMPTZ
);
```

## Đóng period → invoice

```text
SUM usage_events in [period_start, period_end)
overage = max(0, sum - included_units)
lines: plan fee + overage
INSERT invoice status=open
```

Aggregate table `usage_daily` có thể thêm sau khi volume lớn — MVP raw events ổn.

## Webhook idempotent

```text
BEGIN
  INSERT provider_events(event_id, …) ON CONFLICT DO NOTHING
  IF not inserted: return OK  # already processed or in-flight
  -- handle invoice.paid:
  UPDATE invoices SET status='paid' WHERE id=? AND status <> 'paid'
  UPDATE subscriptions SET status='active' …
  SET processed_at = now()
COMMIT
```

Gọi 2 lần cùng `event_id` → lần 2 no-op.

## Feature gate

```sql
SELECT 1
FROM subscriptions s
JOIN plan_features pf ON pf.plan_id = s.plan_id
WHERE s.tenant_id = ? AND s.status IN ('trialing','active')
  AND pf.feature_key = 'sso'
```

## Trade-off

Tiền dùng **integer cents**.  
UK VAT/tax lines: có thể thêm sau trên `invoice_lines` — nêu out-of-scope v1 nếu cần.
