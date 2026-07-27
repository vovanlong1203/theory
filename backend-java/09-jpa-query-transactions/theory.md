# 09 — JPA query · N+1 · transactions

## N+1

```java
// XẤU: getItems() trong loop với LAZY
List<Order> orders = orderRepo.findAll();
orders.forEach(o -> o.getItems().size());

// TỐT: join fetch
@Query("select o from Order o left join fetch o.items where o.id = :id")
Optional<Order> findWithItems(UUID id);

// TỐT hơn cho list: DTO projection / interface projection
```

Bật `spring.jpa.show-sql=true` (dev) hoặc p6spy.

## @Transactional

```java
@Service
@RequiredArgsConstructor
public class OrderService {
  private final ProductRepository products;
  private final OrderRepository orders;

  @Transactional
  public UUID place(PlaceOrderCommand cmd) {
    int updated = products.decrementStock(cmd.productId(), cmd.qty());
    if (updated == 0) throw new OutOfStockException();
    // create order...
    return orderId;
  }
}
```

```java
@Modifying
@Query("update Product p set p.stock = p.stock - :qty where p.id = :id and p.stock >= :qty")
int decrementStock(UUID id, int qty);
```

## Optimistic lock

```java
@Version
private Long version;
```

`OptimisticLockException` → 409.

## OSIV

`open-in-view: false` → không lazy load sau khi service return; phải fetch đủ trong TX.

## Checklist

- [ ] join fetch / DTO projection  
- [ ] `@Transactional` trên service  
- [ ] decrement stock atomic  
- [ ] OSIV tắt  

→ [10 — Validation & errors](../10-validation-errors/theory.md)
