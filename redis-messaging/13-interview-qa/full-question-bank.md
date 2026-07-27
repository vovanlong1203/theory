# Ngân hàng PV bổ sung

**R1.** Hot key? **Đ:** 1 key traffic cực lớn — shard/local cache.  
**R2.** Cache penetration? **Đ:** Query key không tồn tại đập DB — cache null ngắn / bloom.  
**R3.** Redis persistence RDB vs AOF? **Đ:** Snapshot vs log lệnh.  
**Q1.** Visibility timeout SQS? **Đ:** Ẩn msg khi đang xử lý.  
**Q2.** Prefetch Rabbit? **Đ:** Số msg đẩy cho consumer chưa ack.  
**K1.** ISR / replication Kafka? **Đ:** Biết tên — độ bền.  
**K2.** Compacted topic? **Đ:** Giữ bản ghi mới nhất theo key.  
**K3.** Poison pill? **Đ:** Msg làm consumer crash — DLQ/skip.  
**B1.** Cron 2 replica? **Đ:** Double job — lock/leader.  
**B2.** Backpressure? **Đ:** Queue dài — limit produce / scale consumer.

Mini mock: thiết kế gửi email + cập nhật search index sau order — nêu DB, outbox, queue/Kafka.
