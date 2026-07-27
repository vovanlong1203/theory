# Bài 04 — Queue bằng Redis LIST

**Độ khó:** ★★☆ · **Thời gian:** 60–90 phút · **Lý thuyết:** 06  

## Việc phải làm

1. **Producer** (script hoặc CLI): `LPUSH email:q` JSON `{ "to", "subject" }` — đẩy ≥5 job.  
2. **Worker**: vòng lặp `BRPOP email:q 0` → `console.log("SEND", …, pid)`.  
3. Chạy **2 worker** song song — mỗi message chỉ một worker nhận (competing consumers).  
4. `my-answer.md`:  
   - Worker chết **sau** `BRPOP` / trước khi gửi xong → message mất không?  
   - Cải thiện thế nào (visibility timeout / Streams / BullMQ)?

## Acceptance

- [ ] 5 message được “gửi” (log)  
- [ ] 2 worker chia việc (pid khác nhau trên log)  
- [ ] Trả lời rủi ro mất message  

[`solution.md`](./solution.md)
