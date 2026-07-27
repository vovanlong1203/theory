# 06 — DI · config · logging · Actuator

## Bean & inject

```java
@Service
@RequiredArgsConstructor
public class OrderService {
  private final OrderRepository orders;
  private final EmailSender email;
}
```

Constructor injection (Lombok `@RequiredArgsConstructor` hoặc tự viết) — **không** field `@Autowired` nếu tránh được.

## Scope

| Scope | Khi nào |
|-------|---------|
| singleton (mặc định) | hầu hết service |
| prototype | hiếm |
| request/session | web-specific |

Singleton giữ state mutable request-scoped → bug. DB access qua repository, không giữ EntityManager như field dùng sai cách.

## Profiles

```yaml
# application-dev.yml / application-prod.yml
spring:
  config:
    activate:
      on-profile: dev
```

`SPRING_PROFILES_ACTIVE=prod`

## Config properties

```java
@ConfigurationProperties(prefix = "jwt")
public record JwtProperties(String secret, String issuer, int expiresMinutes) {}
```

## Logging

SLF4J + Logback. Structured: Logstash encoder hoặc JSON layout.

```java
log.info("Order {} placed by {}", orderId, userId);
```

## Actuator

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

`/actuator/health` cho Docker/K8s probe.

## Checklist

- [ ] Constructor injection  
- [ ] Profiles + `@ConfigurationProperties`  
- [ ] Actuator health  

→ [07 — Spring Web REST](../07-spring-web-rest/theory.md)
