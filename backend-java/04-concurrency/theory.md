# 04 — Concurrency cơ bản

## Thread pool

Tomcat (Spring MVC) đã có thread per request. Đừng `new Thread()` lung tung.

```java
ExecutorService pool = Executors.newFixedThreadPool(8);
CompletableFuture<User> u = CompletableFuture.supplyAsync(() -> loadUser(id), pool);
CompletableFuture<List<Order>> o = CompletableFuture.supplyAsync(() -> loadOrders(id), pool);
CompletableFuture.allOf(u, o).join();
```

## @Async (Spring)

Bật `@EnableAsync`; method public trên **bean khác** (self-invocation không qua proxy).

## Đồng bộ

- `synchronized` / `Lock` khi shared mutable state  
- DB transaction + row lock cho nghiệp vụ (stock) — **không** chỉ dựa lock JVM khi multi-instance  

## Checklist

- [ ] CompletableFuture.allOf  
- [ ] Hiểu thread-per-request MVC  
- [ ] Multi-instance → lock phân tán / DB  

→ [05 — Spring Boot fundamentals](../05-spring-boot-fundamentals/theory.md)
