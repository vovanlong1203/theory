# Đáp án 05

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    volumes:
      - ./public:/usr/share/nginx/html:ro
```

```bash
docker compose up -d
docker compose down
```
