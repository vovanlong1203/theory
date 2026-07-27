# 09 — Debug production (5 bước)

```text
1. Xác nhận phạm vi     ai bị? region? deploy mới?
2. RED dashboard         rate/error/latency lệch chỗ nào?
3. Trace 1 request chậm  span thủ phạm
4. Log theo traceId      exception / input
5. Giả thuyết → fix/rollback → verify metric
```

Không SSH đoán mò trước khi nhìn signal. Giữ postmortem ngắn: impact, cause, action.

→ [10](../10-sli-slo-sla/theory.md)
