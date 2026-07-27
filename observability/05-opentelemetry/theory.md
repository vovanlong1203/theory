# 05 — OpenTelemetry (ý)

Chuẩn **instrument** 1 lần → export sang Jaeger/Tempo/Datadog/Grafana.

| Signal | Export ví dụ |
|--------|----------------|
| Traces | OTLP → Tempo/Jaeger |
| Metrics | OTLP/Prometheus |
| Logs | OTLP/Loki (đang chín) |

Auto-instrument HTTP/DB phổ biến; custom span quanh nghiệp vụ quan trọng (`place_order`).

→ [06](../06-health-probes/theory.md)
