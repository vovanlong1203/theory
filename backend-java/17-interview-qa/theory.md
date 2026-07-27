# 17 — Interview Q&A · Java/Spring (mid)

> Bank: [full-question-bank.md](./full-question-bank.md)

**JDK vs JRE?** Dev cần JDK; prod image dùng JRE đủ chạy jar.

**`==` vs `equals`?** Reference vs giá trị; String dùng equals; BigDecimal compareTo.

**Bean scope?** Singleton mặc định; cẩn thận state.

**IoC/DI?** Container tạo và inject dependency — test được, lỏng coupling.

**`@Transactional` hoạt động sao?** Proxy AOP; self-invocation không qua proxy → TX không chạy.

**N+1 Hibernate?** Lazy load từng cái; join fetch / entity graph / DTO.

**OSIV?** Session mở suốt request — ẩn N+1; nên tắt.

**Optimistic vs pessimistic?** Version/`@Version` vs `LockModeType.PESSIMISTIC_WRITE`.

**Spring Security filter chain?** Chuỗi filter trước controller; JWT stateless.

**401 vs 403?** Chưa xác thực vs không đủ quyền.

## Red flags

`double` tiền · OSIV + “không biết N+1” · `@Autowired` field + circular · `@Transactional` trên private · không Flyway.

→ [18 — Mid prep](../18-mid-level-prep/theory.md)
