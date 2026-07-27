# 14 — Caching Redis (Spring)

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
  cache:
    type: redis
```

```java
@EnableCaching
@Cacheable(value = "products", key = "#id")
public ProductDto get(UUID id) { … }

@CacheEvict(value = "products", key = "#id")
public void update(UUID id, …) { … }
```

Hoặc RedisTemplate cho INCR rate limit. Không cache stock chân lý.

## Checklist

- [ ] `@Cacheable` / `@CacheEvict`  
- [ ] Redis connection  

→ [15 — Architecture](../15-architecture/theory.md)
