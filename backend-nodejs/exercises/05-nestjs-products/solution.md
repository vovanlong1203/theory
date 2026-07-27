# Đáp án 05

```ts
@Controller("products")
export class ProductsController {
  constructor(private readonly svc: ProductsService) {}
  @Get() findAll() { return this.svc.findAll(); }
  @Post() create(@Body() dto: CreateProductDto) { return this.svc.create(dto); }
}
```
