# 06 — NestJS fundamentals

## Khái niệm

| Thứ | Vai trò |
|-----|---------|
| Module | Nhóm feature (`ProductsModule`) |
| Controller | HTTP boundary |
| Provider/Service | Nghiệp vụ — inject được |
| Pipe | Transform/validate |
| Guard | Authz |
| Interceptor/Filter | Cross-cutting / error |

```ts
@Controller("products")
export class ProductsController {
  constructor(private readonly products: ProductsService) {}

  @Get(":id")
  findOne(@Param("id") id: string) {
    return this.products.findOne(id);
  }

  @Post()
  @HttpCode(201)
  create(@Body() dto: CreateProductDto) {
    return this.products.create(dto);
  }
}

@Injectable()
export class ProductsService {
  constructor(private readonly prisma: PrismaService) {}
  findOne(id: string) {
    return this.prisma.product.findUnique({ where: { id } });
  }
}
```

```ts
@Module({
  controllers: [ProductsController],
  providers: [ProductsService],
  exports: [ProductsService],
})
export class ProductsModule {}
```

## DI scope

Mặc định singleton. `REQUEST` scope khi cần per-request (hiếm — tốn hơn).

## Express vs Nest

| | Express | Nest |
|---|---|---|
| Cấu trúc | Tự tổ chức | Module bắt buộc |
| DI | Thủ công | Built-in |
| Đội lớn | Dễ loạn | Chuẩn hóa |
| Học | Nhanh | Thêm abstraction |

Mid: **biết cả hai** — Express để hiểu HTTP, Nest để làm việc team.

## Checklist

- [ ] Module + Controller + Service  
- [ ] Inject PrismaService  
- [ ] Giải thích DI Nest  

→ [07 — Config · logging · errors](../07-config-logging-errors/theory.md)
