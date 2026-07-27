# 01 — Khung trả lời PV (45 phút)

```text
1. Làm rõ yêu cầu (5')     functional + non-functional
2. Ước lượng (5')          QPS, storage, bandwidth
3. API + data (10')        endpoints, schema chính
4. Design 1 box (5')       đúng trước, scale sau
5. Bottleneck → scale (15') cache, shard, queue…
6. Failures + trade-off (5')
```

Câu hỏi ngược: DAU? read/write ratio? latency P99? consistency cần mạnh không? offline OK không?

Luôn nói **giả định** to (“giả sử 10M DAU, 1:100 write:read”).

→ [02](../02-requirements-estimation/theory.md)
