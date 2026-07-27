# 10 — Validation (Zod / class-validator)

## Zod (Express / thuần)

```ts
const CreateProduct = z.object({
  name: z.string().min(2).max(200),
  price: z.number().positive(),
  stock: z.number().int().nonnegative(),
});

app.post("/products", (req, res) => {
  const parsed = CreateProduct.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({
      title: "Validation failed",
      status: 400,
      errors: parsed.error.flatten(),
    });
  }
  // parsed.data
});
```

## Nest class-validator

```ts
export class CreateProductDto {
  @IsString() @Length(2, 200) name!: string;
  @IsNumber() @Min(0.01) price!: number;
  @IsInt() @Min(0) stock!: number;
}

// main.ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true }));
```

`whitelist` bỏ field lạ; quan trọng chống mass assignment.

## Checklist

- [ ] Validate mọi input biên  
- [ ] 400 có field errors  
- [ ] whitelist / strip unknown  

→ [11 — Auth JWT](../11-auth-jwt/theory.md)
