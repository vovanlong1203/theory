# Bài 01 — Nginx

1. Chạy nginx alpine tên `web`, `-d`, map `8080:80`.  
2. Mở `http://localhost:8080` thấy trang mặc định.  
3. `docker logs web`.  
4. `docker exec -it web sh` rồi `ls /usr/share/nginx/html`.  
5. `docker stop web && docker rm web`.

[`solution.md`](./solution.md)
