# Đáp án 11

```java
mvc.perform(post("/api/products").contentType(APPLICATION_JSON).content(...))
   .andExpect(status().isCreated());
```
