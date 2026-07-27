# Bài 15 — BillStripe (Subscription + Usage Billing) · Hướng Mỹ/Anh

> Billing kiểu Stripe / SaaS US-UK: plan, subscription, invoice, webhook idempotent, metered usage.

**Track:** 🇺🇸🇬🇧 Mỹ/Anh  
**Độ khó:** ★★★★  
**Thời gian:** 2–3 giờ  
**Liên quan:** 03, 06, 08, 09  

---

## Bối cảnh

SaaS B2B bán API. Khách subscribe plan; tính thêm usage (số call API). Thanh toán qua payment provider (Stripe-like) — bạn **không** implement Stripe, chỉ thiết kế DB + webhook.

## Functional requirements

1. `tenants` (customer accounts).
2. `plans`: `free`/`pro`/`enterprise`; `price_monthly_cents`; included_quota (API calls/tháng).
3. `subscriptions`: tenant + plan; status `trialing` | `active` | `past_due` | `cancelled`; `current_period_start/end`.
4. Metered: `usage_events` (tenant, units, at) **hoặc** aggregate `usage_periods` — chọn 1 và biện minh.
5. `invoices` + `invoice_lines` (subscription fee + overage).
6. `payments`: gắn invoice; `provider_payment_id`; status.
7. Webhook inbox: `provider_events(event_id UNIQUE, type, payload, processed_at)` — xử lý `invoice.paid`, `payment_failed` **idempotent**.
8. Feature gate: bảng `plan_features` (feature_key → plan).

## Luồng bắt buộc mô tả transaction/pseudo

1. Tạo subscription mới.  
2. Đóng period: tính usage → tạo invoice.  
3. Webhook `invoice.paid` gọi 2 lần.  
4. `payment_failed` → `past_due`.

## Queries

1. Subscription hiện tại của tenant.  
2. Usage tháng này vs quota.  
3. Invoices chưa trả.  
4. Tenant có feature `sso` không?

## Compliance notes (ngắn)

- UK/EU: lưu ý PII trên billing email; không cần full GDPR design nhưng nêu retention invoice.

## Đáp án

[`solution.md`](./solution.md)
