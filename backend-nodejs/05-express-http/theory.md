# 05 — HTTP & Express

## App tối thiểu

```ts
import express from "express";

const app = express();
app.use(express.json());

app.get("/health", (_req, res) => res.json({ ok: true }));

app.get("/products/:id", async (req, res, next) => {
  try {
    const product = await repo.findById(req.params.id);
    if (!product) return res.status(404).json({ title: "Not found" });
    res.json(product);
  } catch (e) {
    next(e);
  }
});

app.use((err: unknown, _req: express.Request, res: express.Response, _next: express.NextFunction) => {
  console.error(err);
  res.status(500).json({ title: "Server error" });
});

app.listen(3000);
```

## REST

| Việc | Method | Success |
|------|--------|---------|
| List | GET `/products?page=1` | 200 |
| Create | POST `/products` | 201 + Location |
| Update | PUT/PATCH | 200/204 |
| Delete | DELETE | 204 |

## Middleware order

```ts
app.use(requestId);
app.use(express.json());
app.use(authOptional);
app.use("/products", productRouter);
app.use(errorHandler); // cuối
```

## Router

```ts
export const productRouter = express.Router();
productRouter.get("/", list);
productRouter.post("/", create);
```

## Checklist

- [ ] CRUD + status đúng  
- [ ] Error middleware cuối pipeline  
- [ ] Không trả internal stack ở production  

→ [06 — NestJS](../06-nestjs-fundamentals/theory.md)
