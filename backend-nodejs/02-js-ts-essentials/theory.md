# 02 — JS/TS essentials (backend)

## Strict TypeScript

```json
{
  "compilerOptions": {
    "strict": true,
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "target": "ES2022",
    "outDir": "dist",
    "rootDir": "src",
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

## Type hay dùng

```ts
type Money = number; // hoặc Decimal từ Prisma; JS number ≠ tiền hoàn hảo
// tiền: dùng Prisma Decimal / string / thư viện decimal.js

interface Product { id: string; name: string; price: number }
type CreateProduct = Omit<Product, "id">;
type ProductDto = Pick<Product, "id" | "name" | "price">;

function assertNever(x: never): never {
  throw new Error(`unexpected: ${x}`);
}
```

**Tiền:** tránh cộng `number` thô nếu nghiêm; Prisma `Decimal` hoặc lưu cents (`bigint`/`int`).

## null / undefined

```ts
const name = product?.name ?? "N/A";
if (!product) throw new NotFoundError("product");
```

## Async

```ts
async function getProduct(id: string): Promise<Product | null> {
  return prisma.product.findUnique({ where: { id } });
}
```

## So với C#

| C# | TS |
|----|-----|
| `decimal` | `Decimal` / cents |
| `Task<T>` | `Promise<T>` |
| `record` | type/interface + `readonly` |
| nullable `string?` | `string \| null` |

## Checklist

- [ ] `strict: true`  
- [ ] Phân biệt `interface` / `type`  
- [ ] Không dùng `any` trừ biên tạm  

→ [03 — Modules](../03-modules-npm-tooling/theory.md)
