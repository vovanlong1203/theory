# 12 — Câu hỏi phỏng vấn Docker / Compose (Mid)

Trả lời ngắn + ví dụ. Ngân hàng thêm: [full-question-bank.md](./full-question-bank.md)

---

### Q1. Image khác container?
**Đ:** Image = template bất biến (layers). Container = instance đang/đã chạy từ image.

### Q2. Container khác VM?
**Đ:** Container chia kernel host, nhẹ/nhanh; VM ảo hóa cả OS.

### Q3. `-p 3000:3000` nghĩa?
**Đ:** Port 3000 máy host forward vào port 3000 trong container.

### Q4. Vì sao API trong Docker không dùng localhost cho Postgres?
**Đ:** localhost là chính container API. Dùng hostname service (`db`) trên cùng network.

### Q5. Volume để làm gì?
**Đ:** Persist data (DB) vượt vòng đời container. Bind mount gắn thư mục host (dev).

### Q6. `docker compose down -v` nguy hiểm?
**Đ:** Xóa named volumes → mất data DB.

### Q7. Layer cache Dockerfile?
**Đ:** Chỉ build lại từ layer đổi. Copy `package.json` + npm trước code để cache deps.

### Q8. `.dockerignore`?
**Đ:** Loại `node_modules`, `.git`, `.env` khỏi build context.

### Q9. Multi-stage build?
**Đ:** Build ở stage nặng, copy artifact sang runtime mỏng → image nhỏ/an toàn hơn.

### Q10. CMD vs ENTRYPOINT?
**Đ:** Cả hai liên quan lệnh start; ENTRYPOINT cố định hơn, CMD argument mặc định — biết ý phân biệt.

### Q11. `depends_on` đủ chờ DB ready?
**Đ:** Không (trừ health condition). Nên healthcheck + app retry.

### Q12. Secret trong image?
**Đ:** Không bake password vào Dockerfile/layer. Dùng env runtime / secret manager.

### Q13. Dev vs prod image?
**Đ:** Dev: mount + hot reload. Prod: multi-stage, no devDeps, restart policy.

### Q14. Cách debug container crash?
**Đ:** `logs`, `ps -a`, chạy lại không `-d`, `exec` nếu còn sống, kiểm tra env/port.

### Q15. Compose network mặc định?
**Đ:** Tạo bridge network; service name = DNS.

### Q16. EXPOSE có publish port?
**Đ:** Chỉ document; publish cần `-p` hoặc `ports:` trong compose.

### Q17. Tag `latest`?
**Đ:** Mơ hồ cho prod — pin version (`postgres:16-alpine`).

### Q18. Healthcheck?
**Đ:** Lệnh định kỳ báo service healthy — dùng với depends_on condition.

### Q19. Khi nào cần Kubernetes?
**Đ:** Nhiều node, orchestration lớn, team platform. Mid app nhỏ: Compose/cloud PaaS đủ nhiều case.

### Q20. Bind mount `node_modules` vấn đề?
**Đ:** Host và container OS/abi khác → thường anonymous volume cho `node_modules`.

---

Ôn rộng: [full-question-bank.md](./full-question-bank.md) · [Mid prep](../13-mid-level-prep/theory.md)
