# 02 — Java language essentials

## Type

```java
int qty = 3;
long id = 1L;
BigDecimal price = new BigDecimal("19.99"); // TIỀN — không dùng double
String name = "Áo";
var list = new ArrayList<String>(); // var OK từ Java 10, vẫn static type
```

## record (Java 16+)

```java
public record ProductDto(UUID id, String name, BigDecimal price) {}
```

## Optional

```java
Optional<Product> p = repo.findById(id);
return p.orElseThrow(() -> new NotFoundException("product"));
```

Đừng dùng Optional field trên entity; dùng cho **return** có thể trống.

## switch expression / sealed (biết)

```java
String label = switch (status) {
  case PENDING -> "Chờ";
  case PAID -> "Đã trả";
  case CANCELED -> "Hủy";
};
```

## null-safety

Không có nullable type như C#/TS — dùng Optional, Objects.requireNonNull, hoặc checker. NPE vẫn là #1 runtime bug.

## Checklist

- [ ] BigDecimal cho tiền  
- [ ] record DTO  
- [ ] Optional đúng chỗ  

→ [03 — OOP & collections](../03-oop-collections/theory.md)
