# Đáp án 02

```dockerfile
FROM nginx:1.27-alpine
COPY public /usr/share/nginx/html
EXPOSE 80
```

```bash
docker build -t mysite:1 .
docker run --rm -p 8080:80 mysite:1
```
