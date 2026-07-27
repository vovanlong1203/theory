# Note — Nên học / Không học (Backend Java)

> Doanh nghiệp cần: **Spring Boot REST**, **JPA không N+1**, **Security**, **test**, **transaction đúng**. Không cần biết JVM bytecode ngày đầu.

---

## Nên học

| Nội dung | Vì sao |
|----------|--------|
| Java 17/21: record, sealed, switch, Optional | Syntax hiện đại |
| Collections + Stream API | Xử lý data hàng ngày |
| `CompletableFuture` / `@Async` ý | Không block vô ích |
| Spring Boot 3 starters | 90% job Java backend |
| DI (`@Component`, `@Service`, scope) | Trục Spring |
| Spring MVC REST + DTO | API |
| JPA + Spring Data + Flyway/Liquibase | Persistence |
| `@Transactional` + isolation/lock | Checkout, tiền |
| Bean Validation + ProblemDetail | Lỗi chuẩn |
| Spring Security JWT | Auth |
| JUnit 5 + MockMvc + Testcontainers | Mid |
| `@Scheduled` / outbox | Job nền |
| Redis `@Cacheable` | Cache |
| Docker + CI Maven/Gradle | Deploy |

---

## Không học sớm

| Nội dung | Lý do |
|----------|--------|
| EJB / Java EE cổ | Spring Boot thay thế |
| XML Spring config sâu | Java config / Boot |
| Hibernate Session API thuần | Spring Data JPA đủ |
| Reactive WebFlux full | Học MVC trước; WebFlux khi JD cần |
| Quarkus/Micronaut war | Một stack Spring trước |
| GC tuning sâu | Khi có metric thật |
| Android | Khác track |

---

## Thứ tự

```text
Java 17 + collections/stream
  → Spring Boot + DI
  → REST controller
  → JPA + Flyway + TX
  → Validation / Security / Test
  → Async/schedule + Redis
  → Docker/CI
```

## Thị trường

| | Nhật | US/UK |
|---|------|-------|
| Hay gặp | Spring + SQL Server/Oracle, layered, tài liệu kỹ | Spring Boot 3, Postgres, Testcontainers, cloud |
| PV | quy trình, maintain, đọc spec | design, trade-off, concurrency |
