# 12 — Testing (Vitest / Jest)

## Unit

```ts
import { describe, it, expect, vi } from "vitest";

describe("price", () => {
  it("sums lines", () => {
    expect(total([{ price: 100, qty: 2 }])).toBe(200);
  });
});
```

Mock email:

```ts
const send = vi.fn();
await placeOrder({ email: { send } }, cmd);
expect(send).toHaveBeenCalledOnce();
```

## Integration / e2e

- Supertest + Express app  
- Nest: `INestApplication` + `request(app.getHttpServer())`  
- DB: Testcontainers Postgres hoặc DB test riêng + migrate

```ts
const res = await request(app).post("/products").send({ name: "Áo", price: 100, stock: 5 });
expect(res.status).toBe(201);
```

## Checklist

- [ ] Unit logic tiền/trạng thái  
- [ ] 1 e2e create→get  
- [ ] Mock dependency ngoài  

→ [13 — Jobs BullMQ](../13-jobs-bullmq/theory.md)
