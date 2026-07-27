# Bài 08 — Multi-stage

1. App có bước build giả: `src/server.js` → copy thành `dist/server.js` bằng script `build` (hoặc `tsc` nếu muốn).  
2. Dockerfile multi-stage: stage build chạy `npm run build`; stage runner chỉ production deps + `dist`.  
3. So sánh (ước lượng): image single-stage vs multi-stage (`docker images`).  
4. Runner không chứa thư mục `src` nếu không cần.

[`solution.md`](./solution.md)
