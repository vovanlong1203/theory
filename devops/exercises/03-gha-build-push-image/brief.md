# Bài 03 — Build & push image (GHCR)

1. Có Dockerfile (từ `docker/exercises` api hoặc nginx demo).  
2. Workflow: sau test (hoặc job riêng `needs: test`), login GHCR, build-push với tag `${{ github.sha }}` và optional `latest`.  
3. `permissions: packages: write`.  
4. Document cách xem package trên GitHub.  
5. **Không** nhúng password trong YAML.

Nếu không muốn push thật: viết workflow đủ đúng + giải thích từng step trong `my-answer.md` (được tính đạt nếu YAML đúng chuẩn).

[`solution.md`](./solution.md)
