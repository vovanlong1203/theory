# 04 — Distributed tracing

Trace = cây spans (HTTP → service → DB → queue).

Nhìn P99 chậm: span nào chiếm thời gian? N+1 = nhiều span DB ngắn lặp.

Propagate `traceparent` header giữa service. Sampling: giữ 100% error + % traffic.

→ [05](../05-opentelemetry/theory.md)
