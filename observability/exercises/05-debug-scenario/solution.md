# Gợi ý 05

Scope deploy → RED → trace span DB/N+1/lock → log → rollback nếu cần. Giả thuyết: thiếu index, N+1, pool exhaust, dependency chậm.
