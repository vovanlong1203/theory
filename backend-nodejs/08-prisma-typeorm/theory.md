# 08 — Prisma (ưu tiên) & TypeORM ý

## Prisma schema

```prisma
model Product {
  id        String   @id @default(uuid())
  name      String
  price     Decimal  @db.Decimal(18, 2)
  stock     Int
  createdAt DateTime @default(now())
  items     OrderItem[]
}

model Order {
  id        String      @id @default(uuid())
  userId    String
  total     Decimal     @db.Decimal(18, 2)
  createdAt DateTime    @default(now())
  items     OrderItem[]
}

model OrderItem {
  id        String  @id @default(uuid())
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  productId String
  product   Product @relation(fields: [productId], references: [id])
  qty       Int
  unitPrice Decimal @db.Decimal(18, 2)
}
```

```bash
npx prisma migrate dev -n init
npx prisma generate
```

## Client

```ts
const products = await prisma.product.findMany({
  select: { id: true, name: true, price: true },
  skip: (page - 1) * size,
  take: size,
  orderBy: { createdAt: "desc" },
});
```

## Nest PrismaService

```ts
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }
}
```

## TypeORM (biết tên)

Decorator entity + `Repository` + migration — phổ biến codebase cũ. Mid mới: Prisma hoặc Drizzle cũng gặp; **học sâu 1 cái** (Prisma).

## Checklist

- [ ] Schema + migrate  
- [ ] Quan hệ 1-N  
- [ ] `Decimal` cho tiền  
- [ ] `select` thay vì lấy full graph  

→ [09 — Query & TX](../09-query-perf-transactions/theory.md)
