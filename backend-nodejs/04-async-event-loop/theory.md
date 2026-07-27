# 04 — Async & event loop

## Mô hình

```text
Call stack → microtasks (Promise) → macrotasks (setTimeout, I/O)
I/O nặng: libuv thread pool (fs, crypto, dns một phần)
CPU nặng trên main thread → block mọi request
```

## Promise / async

```ts
const [user, orders] = await Promise.all([
  getUser(id),
  getOrders(id),
]); // song song I/O
```

```ts
// XẤU: tuần tự không cần thiết
const user = await getUser(id);
const orders = await getOrders(id);
```

## Sai lầm

| Sai | Hậu quả |
|-----|---------|
| `fs.readFileSync` trong request | Block event loop |
| Vòng `for` hash bcrypt sync | API treo |
| Quên `await` | Race / response sớm |
| `Promise.all` + transaction cùng client Prisma sai cách | Lỗi TX |

CPU nặng → `worker_threads` hoặc queue (BullMQ). Password: `bcrypt` async / `argon2`.

## AbortSignal

```ts
app.get("/products", async (req, res) => {
  const products = await prisma.product.findMany({
    // một số client hỗ trợ signal / timeout
  });
  res.json(products);
});
```

## Checklist

- [ ] Giải thích vì sao sync I/O xấu  
- [ ] Dùng `Promise.all` đúng chỗ  
- [ ] Không block CPU trên request path  

→ [05 — Express](../05-express-http/theory.md)
