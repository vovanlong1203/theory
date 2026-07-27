# Đáp án 01

```bash
docker run --name web -d -p 8080:80 nginx:1.27-alpine
docker logs web
docker exec -it web sh
# ls /usr/share/nginx/html
exit
docker stop web && docker rm web
```
