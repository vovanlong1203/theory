# 02 — Structured logging

JSON log, không string tự do khó query:

```json
{"level":"info","msg":"order placed","orderId":"…","userId":"…","requestId":"…","ms":42}
```

- Level: debug/info/warn/error  
- Có `requestId` / `traceId`  
- **Không** log password, token, thẻ, PII thừa  
- App container: log **stdout** (thu thập ngoài)

→ [03](../03-metrics-red-use/theory.md)
