# 12 — Testing (JUnit 5 · MockMvc · Testcontainers)

```java
@SpringBootTest
@AutoConfigureMockMvc
class ProductApiTest {
  @Autowired MockMvc mvc;

  @Test
  void create_returns_201() throws Exception {
    mvc.perform(post("/api/products")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
          {"name":"Áo","price":100,"stock":5}
          """))
      .andExpect(status().isCreated());
  }
}
```

Unit: Mockito mock `EmailSender`.

Testcontainers:

```java
@Container
static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16-alpine");
```

`@DataJpaTest` cho persistence slice; `@WebMvcTest` cho controller slice.

## Checklist

- [ ] JUnit Fact/Parameterized  
- [ ] MockMvc 1 flow  
- [ ] Mock dependency ngoài  

→ [13 — Async & scheduling](../13-async-scheduling/theory.md)
