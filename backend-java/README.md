# Backend Java / Spring Boot

Backend **Java 17/21 + Spring Boot 3** cho mục tiêu **mid-level**: REST API, JPA đúng, Security JWT, test, Docker/CI — phổ biến enterprise / banking / JP.

> Note: [NOTES-hoc-va-khong-hoc.md](./NOTES-hoc-va-khong-hoc.md) · [SCOPE.md](./SCOPE.md)  
> Tự code: [HOC-TU-CODE.md](../HOC-TU-CODE.md)  
> Nền: [database-design](../database-design/) · [docker](../docker/) · [redis-messaging](../redis-messaging/)  
> Song song: [backend-csharp](../backend-csharp/) · [backend-nodejs](../backend-nodejs/)

## Lý thuyết

| # | Chương | Mục tiêu |
|---|--------|----------|
| 01 | [Java & JVM overview](./01-java-jvm-overview/theory.md) | JDK, build Maven/Gradle |
| 02 | [Java language](./02-java-language-essentials/theory.md) | type, record, sealed, Optional |
| 03 | [OOP & collections](./03-oop-collections/theory.md) | interface, List/Map, Stream |
| 04 | [Concurrency](./04-concurrency/theory.md) | thread, Executor, CompletableFuture |
| 05 | [Spring Boot fundamentals](./05-spring-boot-fundamentals/theory.md) | starter, auto-config, app |
| 06 | [DI · config · logging](./06-di-config-logging/theory.md) | bean scope, profiles, Actuator |
| 07 | [Spring Web REST](./07-spring-web-rest/theory.md) | controller, DTO, status |
| 08 | [JPA / Hibernate](./08-jpa-hibernate/theory.md) | entity, repo, migration Flyway |
| 09 | [JPA query & TX](./09-jpa-query-transactions/theory.md) | N+1, `@Transactional`, lock |
| 10 | [Validation & errors](./10-validation-errors/theory.md) | Bean Validation, ProblemDetail |
| 11 | [Spring Security JWT](./11-spring-security-jwt/theory.md) | filter chain, roles |
| 12 | [Testing](./12-testing/theory.md) | JUnit5, MockMvc, Testcontainers |
| 13 | [Async & scheduling](./13-async-scheduling/theory.md) | `@Async`, `@Scheduled`, outbox |
| 14 | [Caching Redis](./14-caching-redis/theory.md) | `@Cacheable`, Redis |
| 15 | [Architecture](./15-architecture/theory.md) | layered, package-by-feature |
| 16 | [Docker & CI](./16-docker-cicd/theory.md) | multi-stage, Actions |
| 17 | [Interview Q&A](./17-interview-qa/theory.md) | PV mid · [bank](./17-interview-qa/full-question-bank.md) |
| 18 | [Mid prep](./18-mid-level-prep/theory.md) | lộ trình + mock |

## Thực hành

[`exercises/`](./exercises/README.md) · [`PRACTICE-PATH.md`](./exercises/PRACTICE-PATH.md)

```bash
java -version    # 17 hoặc 21
# Maven hoặc Gradle
cd backend-java/exercises
```

## Tiến độ (4–6 tuần)

| Tuần | Việc |
|------|------|
| 1 | Ch.01–04 + bài 00–03 |
| 2 | Ch.05–07 + bài 04–05 |
| 3 | Ch.08–09 + bài 06–07 |
| 4 | Ch.10–12 + bài 08–10 |
| 5 | Ch.13–16 + bài 11–13 |
| 6 | Capstone 14 + PV 17–18 |
