# Đáp án 02

```java
orders.stream().filter(o -> o.status() == PAID).map(Order::total)
  .reduce(BigDecimal.ZERO, BigDecimal::add);
orders.stream().collect(Collectors.groupingBy(Order::status, Collectors.counting()));
```
