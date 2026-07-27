# 05 — Spring Boot fundamentals

## Starter

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Auto-configuration: classpath có gì → Boot cấu hình bean tương ứng. Tắt/override bằng properties hoặc `@Bean` mình.

```java
@SpringBootApplication
public class ShopApplication {
  public static void main(String[] args) {
    SpringApplication.run(ShopApplication.class, args);
  }
}
```

## application.yml

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/shop
    username: postgres
    password: pass
  jpa:
    open-in-view: false          # tắt OSIV — quan trọng
    hibernate:
      ddl-auto: validate         # prod: validate; migrate bằng Flyway
server:
  port: 8080
```

**OSIV (`open-in-view`)**: để `true` dễ N+1 “ẩn” trong view layer — mid nên `false`.

## Checklist

- [ ] App chạy `/` hoặc actuator health  
- [ ] `open-in-view: false`  
- [ ] Hiểu starter / auto-config ý  

→ [06 — DI · config · logging](../06-di-config-logging/theory.md)
