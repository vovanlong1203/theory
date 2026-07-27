# Đáp án 01

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    environment:
      NGINX_HOST: localhost
```

```bash
docker compose -f compose.yaml config
docker compose -f compose.yaml up -d
```
