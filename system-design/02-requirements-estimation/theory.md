# 02 — Yêu cầu & ước lượng

## Functional vs NFR

| Functional | Non-functional |
|------------|----------------|
| rút gọn URL, redirect | 10ms redirect P99, 99.9% uptime |
| gửi tin nhắn | 100k concurrent WS |

## Back-of-envelope

```text
QPS ≈ DAU × actions/day / 86400 × peak_factor(2–3)
Storage ≈ objects × size × retention × replicas
```

Ví dụ: 100M URL, 10B redirect/tháng → ~4k QPS avg, peak ~10k; metadata ~ vài trăm GB.

Làm tròn; PV chấm **cách nghĩ**, không số tuyệt đối.

→ [03](../03-api-data-model/theory.md)
