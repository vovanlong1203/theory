# 15 — Architecture (Spring)

## Layered (phổ biến JP/enterprise)

```text
controller → service → repository
dto / mapper
domain entity
```

## Package-by-feature

```text
com.shop.product/
com.shop.order/
com.shop.common/
```

Service chứa transaction boundary. Controller mỏng. Không để business trong controller.

## PV

Nêu package, chiều phụ thuộc, chỗ Security, chỗ Flyway, 1 trade-off (MapStruct vs tay, OSIV off…).

## Checklist

- [ ] Layer rõ  
- [ ] 1 trade-off  

→ [16 — Docker & CI](../16-docker-cicd/theory.md)
