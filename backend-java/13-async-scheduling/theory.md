# 13 — Async · scheduling · outbox

```java
@EnableScheduling
@Scheduled(fixedDelay = 2000)
public void relayOutbox() {
  // poll unpublished → publish → mark
}
```

```java
@Async
public CompletableFuture<Void> sendEmail(…) { … }
```

Outbox trong cùng `@Transactional` với order. Multi-instance: ShedLock / DB lock / queue (Rabbit/Kafka).

Nối [redis-messaging](../../redis-messaging/).

## Checklist

- [ ] `@Scheduled` hoặc listener  
- [ ] Outbox cùng TX  
- [ ] Biết vấn đề scale >1  

→ [14 — Caching Redis](../14-caching-redis/theory.md)
