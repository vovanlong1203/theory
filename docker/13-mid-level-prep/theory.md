# 13 — Mid prep · Docker + Compose

## Checklist must

- [ ] Lifecycle container  
- [ ] Dockerfile Node + `.dockerignore` + cache layers  
- [ ] Volume DB persist  
- [ ] Compose web+Postgres (+ Redis)  
- [ ] Hostname `db` không localhost  
- [ ] healthcheck  
- [ ] Multi-stage  
- [ ] `.env` không commit  
- [ ] Debug bằng logs/exec  

## Lịch 10 ngày

| Ngày | Việc |
|------|------|
| 1–2 | Ch.01–05 + bài 00–04 |
| 3–5 | Ch.06–09 + bài 05–08 |
| 6–7 | Ch.10–11 + bài 09 |
| 8–9 | Ôn PV Q1–20 |
| 10 | Làm lại compose stack offline AI |

## Mock 45 phút

1. Viết Dockerfile multi-stage API  
2. Viết compose api + postgres + volume + health  
3. Interviewer hỏi: đổi localhost → ? ; down -v ? ; secret ?  

## Red flags

- Commit `.env`  
- `latest` everywhere prod  
- DB data không volume  
- `depends_on` tưởng đủ ready  
- Image chứa cả `node_modules` dev + build tools  

Docker mid **đủ** khi pass mock + bài 09. K8s học sau.
