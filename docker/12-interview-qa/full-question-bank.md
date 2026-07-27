# Ngân hàng PV Docker — bổ sung

**D1.** Docker Hub là gì? **Đ:** Registry công khai kéo/push image.  
**D2.** `docker exec` vs `docker attach`? **Đ:** exec lệnh mới; attach gắn process chính.  
**D3.** PID 1 trong container? **Đ:** Process chính; signal stop liên quan.  
**D4.** `.dockerignore` ảnh hưởng? **Đ:** Context gửi daemon nhỏ hơn, an toàn hơn.  
**D5.** COPY vs ADD? **Đ:** COPY rõ ràng; ADD có thêm tar/URL — ít dùng.  
**D6.** USER instruction? **Đ:** Chạy không root.  
**D7.** `docker system prune`? **Đ:** Dọn resource thừa — cẩn thận.  
**D8.** Bridge vs host network? **Đ:** Bridge mặc định có NAT; host dùng network stack máy (Linux).  
**D9.** Compose v2 plugin? **Đ:** `docker compose` (space) thay binary cũ.  
**D10.** Scale service? **Đ:** `compose up --scale worker=3` — biết ý; stateful DB không scale mù.  
**D11.** Read-only root fs? **Đ:** Siết bảo mật — nâng cao.  
**D12.** Distroless? **Đ:** Image cực tối — biết tên.  
**D13.** BuildKit? **Đ:** Backend build hiện đại, cache tốt hơn.  
**D14.** Image digest `@sha256`? **Đ:** Pin bất biến hơn tag.  
**D15.** Init container / sidecar? **Đ:** Pattern K8s; Compose ít formal hơn.  

Mini mock: Q1–Q20 trong theory.md + giải thích compose file web+db 5 phút.
