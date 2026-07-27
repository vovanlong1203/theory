# Bộ câu hỏi PV — Backend Node.js (rút gọn đủ mid)

## Runtime & ngôn ngữ (20)

1. Event loop các phase?  
2. Microtask vs macrotask?  
3. Vì sao `fs.readFileSync` xấu trên server?  
4. `worker_threads` khi nào?  
5. ESM vs CJS?  
6. `process.env` và fail-fast config?  
7. `number` vs Decimal cho tiền?  
8. `null` vs `undefined`?  
9. Promise.all vs allSettled vs race?  
10. Unhandled rejection hậu quả?  
11. Streams dùng khi nào?  
12. Buffer là gì?  
13. libuv thread pool?  
14. Cluster module vs K8s replicas?  
15. Memory leak Node thường gặp?  
16. `setImmediate` vs `process.nextTick`?  
17. AbortController?  
18. TypeScript `strict` bật gì?  
19. `unknown` vs `any`?  
20. Zod parse env lúc boot vì sao?

## HTTP / Express / Nest (25)

21. Middleware pipeline?  
22. Error middleware chữ ký 4 args?  
23. REST status 201/204/409?  
24. CORS preflight?  
25. Rate limit ở đâu?  
26. Helmet / security headers?  
27. Nest module vs provider?  
28. Guard vs interceptor vs pipe?  
29. REQUEST scope Nest khi nào?  
30. ValidationPipe whitelist?  
31. Exception filter map Prisma P2025?  
32. Versioning API?  
33. Pagination response shape?  
34. Idempotency-Key header?  
35. Multipart upload?  
36. Graceful shutdown Nest/Express?  
37. Health check?  
38. Structured logging fields?  
39. Correlation / request id?  
40. Express vs Nest chọn khi nào?  
41. Clean architecture trong Nest?  
42. Circular dependency Nest xử lý?  
43. Config module + Joi/Zod?  
44. Static file phục vụ?  
45. WebSocket/Gateway ý (biết tên)?

## Data & Redis (25)

46. Prisma migrate vs db push?  
47. Decimal mapping?  
48. N+1 phát hiện?  
49. `$transaction` interactive vs batch?  
50. updateMany stock?  
51. Optimistic locking Prisma?  
52. Soft delete pattern?  
53. Connection pool size?  
54. Raw query an toàn?  
55. Index cho list + filter?  
56. Outbox pattern Node?  
57. BullMQ attempts/backoff?  
58. jobId idempotent?  
59. Redis cache-aside?  
60. Cache stampede?  
61. ioredis vs node-redis?  
62. Pub/Sub vs queue?  
63. Kafka khi nào thay BullMQ?  
64. Prisma middleware/extension?  
65. Seed data?  
66. Multi-tenant Prisma?  
67. Read replica ý?  
68. Migration production?  
69. SQLite vs Postgres test?  
70. Xử lý email gửi 2 lần?

## Auth · test · ops (20)

71. bcrypt cost factor?  
72. JWT claims chuẩn?  
73. Refresh rotate?  
74. 401 vs 403?  
75. Ownership check?  
76. Cookie vs Bearer?  
77. CSRF khi cookie?  
78. Vitest vs Jest?  
79. Mock vs stub?  
80. Supertest e2e?  
81. Testcontainers?  
82. Dockerfile multi-stage Node?  
83. USER node vì sao?  
84. npm ci vs install?  
85. CI cache node_modules?  
86. NODE_ENV=production khác gì?  
87. Heap snapshot khi nào?  
88. PM2 vs systemd vs K8s?  
89. Zero-downtime deploy Node?  
90. Secrets trên Compose/K8s?

## Luyện

Tự trả lời miệng 60–90s/câu → đánh dấu bí → đọc theory → mock 45p.
