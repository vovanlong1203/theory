# Đáp án 01

```java
public record ProductDto(UUID id, String name, BigDecimal price) {}
System.out.println(0.1 + 0.2 == 0.3); // false
System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2"))
    .compareTo(new BigDecimal("0.3")) == 0); // true
```
