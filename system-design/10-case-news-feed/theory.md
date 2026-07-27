# 10 — Case: News feed

**YC:** đăng bài, home feed theo follow.

**Fan-out on write:** ghi timeline của followers (nhanh đọc, chậm celebrity).  
**Fan-out on read:** đọc lúc mở feed (ngược lại).  
**Hybrid:** user thường write-fanout; celebrity read-fanout.

Cache timeline Redis list; post body DB/object store. Async fanout qua queue.

→ [11](../11-case-chat/theory.md)
