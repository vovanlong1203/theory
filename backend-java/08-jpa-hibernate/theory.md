# 08 — JPA / Hibernate · Flyway

## Entity

```java
@Entity
@Table(name = "products")
public class Product {
  @Id
  private UUID id;

  @Column(nullable = false, length = 200)
  private String name;

  @Column(nullable = false, precision = 18, scale = 2)
  private BigDecimal price;

  private int stock;

  @CreationTimestamp
  private Instant createdAt;
}
```

## Spring Data

```java
public interface ProductRepository extends JpaRepository<Product, UUID> {
  Page<Product> findByNameContainingIgnoreCase(String q, Pageable pageable);
}
```

## Quan hệ

```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderItem> items = new ArrayList<>();
```

## Flyway

```text
src/main/resources/db/migration/V1__init.sql
```

```yaml
spring:
  flyway:
    enabled: true
  jpa:
    hibernate:
      ddl-auto: validate
```

## Checklist

- [ ] Entity + repo  
- [ ] Flyway V1  
- [ ] BigDecimal precision  
- [ ] ddl-auto validate  

→ [09 — JPA query & transactions](../09-jpa-query-transactions/theory.md)
