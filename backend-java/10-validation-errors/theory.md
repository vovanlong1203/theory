# 10 — Validation & errors

```java
public record CreateProductRequest(
  @NotBlank @Size(min = 2, max = 200) String name,
  @NotNull @DecimalMin("0.01") BigDecimal price,
  @Min(0) int stock
) {}
```

```java
@RestControllerAdvice
public class ApiExceptionHandler {
  @ExceptionHandler(MethodArgumentNotValidException.class)
  ResponseEntity<ProblemDetail> validation(MethodArgumentNotValidException ex) {
    ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
    pd.setTitle("Validation failed");
    // thêm errors map
    return ResponseEntity.badRequest().body(pd);
  }

  @ExceptionHandler(OutOfStockException.class)
  ResponseEntity<ProblemDetail> stock(OutOfStockException ex) {
    return ResponseEntity.status(409).body(ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage()));
  }
}
```

Spring 6: `ProblemDetail` (RFC 7807). Không trả stack ở prod.

## Checklist

- [ ] `@Valid` + Bean Validation  
- [ ] `@RestControllerAdvice`  
- [ ] 409/404/400 đúng  

→ [11 — Spring Security JWT](../11-spring-security-jwt/theory.md)
