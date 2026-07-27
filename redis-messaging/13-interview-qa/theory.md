# 13 — Interview Redis · Queue · Kafka · Batch (Mid)

**Q1.** Redis dùng làm gì? **Đ:** Cache, session, counter, rate limit, lock, queue nhẹ — không thay DB quan hệ.  
**Q2.** Cache-aside? **Đ:** Đọc cache→miss→DB→set; ghi DB→invalidate.  
**Q3.** Cache stampede? **Đ:** Nhiều request miss cùng lúc; lock/singleflight/jitter TTL.  
**Q4.** TTL jitter? **Đ:** Random thêm vài giây tránh hết hạn đồng loạt.  
**Q5.** KEYS * trên prod? **Đ:** Block Redis — dùng SCAN.  
**Q6.** At-least-once? **Đ:** Có thể trùng message → idempotent handler.  
**Q7.** Ack khi nào? **Đ:** Sau xử lý thành công (manual ack).  
**Q8.** DLQ? **Đ:** Message fail quá số lần → hàng chờ chết để investigate.  
**Q9.** Competing consumers? **Đ:** Nhiều worker chia sẻ queue, mỗi msg một worker.  
**Q10.** Pub/Sub Redis vs queue? **Đ:** Pub/Sub không durable; queue có ack/retry.  
**Q11.** Kafka vs Rabbit? **Đ:** Log + replay + nhiều group vs queue task routing.  
**Q12.** Partition? **Đ:** Đơn vị song song; order trong partition; key chọn partition.  
**Q13.** Consumer group? **Đ:** Chia partition; group khác đọc độc lập.  
**Q14.** Offset? **Đ:** Vị trí đã đọc; commit cẩn thận.  
**Q15.** Exactly-once? **Đ:** Khó end-to-end; thường at-least-once + idempotency.  
**Q16.** Outbox? **Đ:** Ghi event cùng TX DB; relay publish — tránh dual-write.  
**Q17.** Distributed lock thay trừ kho? **Đ:** Không đủ; vẫn cần DB constraint/TX.  
**Q18.** Batch lớn? **Đ:** Chunk + cursor; không load hết RAM.  
**Q19.** Worker tách API? **Đ:** Scale độc lập; không block request.  
**Q20.** Khi nào không cần Kafka? **Đ:** Ít service, chỉ background job đơn giản.

Thêm: [full-question-bank.md](./full-question-bank.md)
