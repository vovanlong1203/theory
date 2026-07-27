# Bộ câu hỏi PV — Backend Java / Spring (mid)

## Java (25)

1. JVM / JDK / bytecode?  
2. Heap vs stack?  
3. checked vs unchecked exception?  
4. `final` class/method/field?  
5. abstract vs interface?  
6. default method interface?  
7. record vs class?  
8. sealed class?  
9. Optional anti-pattern?  
10. BigDecimal scale/rounding?  
11. String immutability / pool?  
12. `equals`/`hashCode` contract?  
13. generics type erasure?  
14. `Comparable` vs `Comparator`?  
15. ArrayList vs LinkedList?  
16. HashMap internals ý (bucket)?  
17. ConcurrentHashMap?  
18. Stream pipeline lazy?  
19. parallel stream khi nào (không)?  
20. try-with-resources?  
21. `CompletableFuture`?  
22. synchronized vs Lock?  
23. volatile?  
24. Thread pool kinds?  
25. Memory leak Java thường gặp?

## Spring Boot (25)

26. Auto-configuration?  
27. Starter là gì?  
28. `@SpringBootApplication` gồm gì?  
29. ApplicationContext?  
30. Bean lifecycle?  
31. Constructor vs field injection?  
32. Circular dependency xử lý?  
33. `@Configuration` vs `@Component`?  
34. Profiles?  
35. `@ConfigurationProperties`?  
36. `application.yml` override env?  
37. Actuator endpoints?  
38. Graceful shutdown?  
39. Fat jar vs layered jar?  
40. Devtools?  
41. `@ConditionalOn*`?  
42. Filter vs Interceptor vs AOP?  
43. `@Async` điều kiện?  
44. `@Scheduled` multi-instance?  
45. Transaction propagation REQUIRED vs REQUIRES_NEW?  
46. readOnly transaction?  
47. OSIV?  
48. ProblemDetail?  
49. Content negotiation?  
50. CORS Spring?

## JPA / DB (25)

51. Entity identity?  
52. Persistence context?  
53. transient / persistent / detached / removed?  
54. Lazy vs Eager?  
55. N+1 sửa thế nào?  
56. `join fetch` cartesian?  
57. `@EntityGraph`?  
58. DTO projection?  
59. `@Query` JPQL vs native?  
60. `@Modifying` clearAutomatically?  
61. Flyway vs Liquibase vs ddl-auto?  
62. `@Version`?  
63. Pessimistic lock?  
64. Cascade types?  
65. orphanRemoval?  
66. embeddable?  
67. Inheritance mapping (SINGLE_TABLE…)?  
68. Second-level cache ý?  
69. Connection pool HikariCP?  
70. Batch insert Hibernate?  
71. Soft delete `@Where`/`@SQLDelete`?  
72. Multi-tenancy ý?  
73. Trừ kho atomic query?  
74. Deadlock xử lý?  
75. Migration zero-downtime?

## Security · test · ops (20)

76. SecurityFilterChain?  
77. CSRF khi nào cần?  
78. JWT vs session?  
79. PasswordEncoder?  
80. Method security `@PreAuthorize`?  
81. CORS + credentials?  
82. JUnit 5 lifecycle?  
83. Mockito `when`/`verify`?  
84. `@WebMvcTest` vs `@SpringBootTest`?  
85. Testcontainers?  
86. `@DataJpaTest`?  
87. Test slice nhanh hơn chỗ nào?  
88. Dockerfile JRE?  
89. Layered jar Docker cache?  
90. CI Maven cache?  
91. Heap dump khi OOM?  
92. Micrometer metrics?  
93. Distributed tracing?  
94. Blue-green / rolling + Flyway?  
95. Secrets trên K8s?

Tự trả lời miệng → đánh dấu bí → theory → mock.
