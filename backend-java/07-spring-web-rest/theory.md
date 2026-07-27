# 07 — Spring Web REST

```java
@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
public class ProductController {
  private final ProductService products;

  @GetMapping("/{id}")
  public ProductDto get(@PathVariable UUID id) {
    return products.get(id);
  }

  @PostMapping
  @ResponseStatus(HttpStatus.CREATED)
  public ProductDto create(@Valid @RequestBody CreateProductRequest req) {
    return products.create(req);
  }

  @DeleteMapping("/{id}")
  @ResponseStatus(HttpStatus.NO_CONTENT)
  public void delete(@PathVariable UUID id) {
    products.delete(id);
  }
}
```

## DTO ≠ Entity

MapStruct hoặc map tay. Không trả entity (lazy proxy / vòng lặp JSON).

## ResponseEntity khi cần

```java
return ResponseEntity.created(uri).body(dto);
return ResponseEntity.notFound().build();
```

## Checklist

- [ ] CRUD + status  
- [ ] `@Valid` body  
- [ ] DTO record  

→ [08 — JPA / Hibernate](../08-jpa-hibernate/theory.md)
