# Lộ trình thực hành Backend C# — 16 buổi

> Mỗi bài: copy [`_template.md`](./_template.md) → `my-answer.md`.  
> Tự code trước, solution chỉ để đối chiếu ([HOC-TU-CODE](../../HOC-TU-CODE.md)).

## Chuẩn bị máy

```bash
dotnet --version                       # cần 8.x / 9.x
dotnet tool install --global dotnet-ef  # bài 06+
docker --version                        # bài 06+
```

Infra: [`_shared/compose.dev.yaml`](./_shared/compose.dev.yaml) (Postgres + Redis).

```bash
cd backend-csharp/exercises
docker compose -f _shared/compose.dev.yaml up -d
```

## Lịch

| Buổi | Bài | Việc tay | Lý thuyết |
|------|-----|----------|-----------|
| 1 | 00 → 01 | Drills + console: record, decimal, nullable | 01–02 |
| 2 | 02 | LINQ trên list order | 04 |
| 3 | 03 | Async: WhenAll, cancel, đo thời gian | 05 |
| 4 | 04 | Minimal API CRUD in-memory | 06 |
| 5 | 05 | DI lifetime demo + middleware log | 07 |
| 6–7 | 06 | EF Core + Postgres: migration, 1-N, seed | 08 |
| 8 | 07 | Sửa N+1, projection, transaction trừ kho | 09 |
| 9 | 08 | FluentValidation + ProblemDetails + handler | 10 |
| 10 | 09 | JWT login + `[Authorize]` + ownership | 11 |
| 11 | 10 | xUnit unit test + mock | 12 |
| 12 | 11 | Integration test `WebApplicationFactory` | 12 |
| 13 | 12 | Outbox + `BackgroundService` | 13 |
| 14 | 13 | Redis cache-aside + invalidate | 14 |
| 15 | 14 | Dockerfile multi-stage + GitHub Actions | 16 |
| 16+ | 15 | Capstone MiniShop API | 15, 18 |

## Quy tắc mỗi buổi

- [ ] Viết kế hoạch trước khi gõ code  
- [ ] Không copy solution — gõ tay  
- [ ] Chạy được mới xem đáp án  
- [ ] Ghi 3 dòng bài học

## Tự chấm

| Tiêu chí | /10 |
|----------|-----|
| Tự làm trước solution | /2 |
| Chạy được / test pass | /4 |
| Đúng pattern (async, ct, DTO, lifetime) | /3 |
| Ghi chú + bài học | /1 |
