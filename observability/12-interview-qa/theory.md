# 12 — Interview Q&A · Observability

> [bank](./full-question-bank.md)

**Log vs metric vs trace?** Sự kiện chi tiết / số liệu thời gian / đường đi request.

**Tại sao JSON log?** Query theo field, không parse regex mong manh.

**RED?** Rate, Errors, Duration cho service.

**Cardinality cao?** Label `userId` trên metric → nổ time-series; để log/trace.

**Liveness vs readiness?** Chết restart vs chưa nhận traffic.

**Alert ồn?** Threshold kém, thiếu for-duration, alert triệu chứng không nguyên nhân.

→ [13](../13-mid-level-prep/theory.md)
