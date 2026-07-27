# 03 — OOP & collections · Stream

## Interface + DI-friendly

```java
public interface EmailSender {
  void send(String to, String subject, String body);
}
```

## Collections

| | Khi nào |
|---|--------|
| `List` / `ArrayList` | mặc định |
| `Map` / `HashMap` | key → value |
| `Set` / `HashSet` | unique |
| `ConcurrentHashMap` | multi-thread |

## Stream

```java
var cheap = products.stream()
    .filter(p -> p.getPrice().compareTo(new BigDecimal("100")) < 0)
    .sorted(Comparator.comparing(Product::getCreatedAt).reversed())
    .map(p -> new ProductDto(p.getId(), p.getName(), p.getPrice()))
    .toList();

BigDecimal total = items.stream()
    .map(i -> i.getUnitPrice().multiply(BigDecimal.valueOf(i.getQty())))
    .reduce(BigDecimal.ZERO, BigDecimal::add);
```

Stream trên DB lớn → làm ở **SQL/JPA**, không load hết rồi stream.

## Checklist

- [ ] List/Map/Set chọn đúng  
- [ ] filter/map/collect  
- [ ] Không stream cả bảng DB  

→ [04 — Concurrency](../04-concurrency/theory.md)
