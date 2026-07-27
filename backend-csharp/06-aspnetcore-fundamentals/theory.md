# 06 — ASP.NET Core fundamentals

## 1. Minimal API

```csharp
var app = builder.Build();

app.MapGet("/products", async (AppDbContext db, CancellationToken ct) =>
    await db.Products.AsNoTracking()
        .Select(p => new ProductDto(p.Id, p.Name, p.Price))
        .ToListAsync(ct));

app.MapGet("/products/{id:guid}", async (Guid id, AppDbContext db, CancellationToken ct) =>
{
    var p = await db.Products.FindAsync([id], ct);
    return p is null ? Results.NotFound() : Results.Ok(p);
});

app.MapPost("/products", async (CreateProductRequest req, AppDbContext db, CancellationToken ct) =>
{
    var p = new Product { Name = req.Name, Price = req.Price };
    db.Products.Add(p);
    await db.SaveChangesAsync(ct);
    return Results.Created($"/products/{p.Id}", new ProductDto(p.Id, p.Name, p.Price));
});
```

Nhóm endpoint:

```csharp
var products = app.MapGroup("/products").WithTags("Products").RequireAuthorization();
products.MapGet("/", GetAll);
```

## 2. Controller (JP/enterprise hay dùng)

```csharp
[ApiController]
[Route("api/[controller]")]
public sealed class ProductsController(AppDbContext db) : ControllerBase
{
    [HttpGet("{id:guid}")]
    [ProducesResponseType<ProductDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<ProductDto>> Get(Guid id, CancellationToken ct)
    {
        var p = await db.Products.AsNoTracking()
            .Where(x => x.Id == id)
            .Select(x => new ProductDto(x.Id, x.Name, x.Price))
            .FirstOrDefaultAsync(ct);

        return p is null ? NotFound() : Ok(p);
    }
}
```

`[ApiController]` tự trả 400 + ProblemDetails khi model invalid.

## 3. Model binding

| Nguồn | Cách |
|-------|------|
| route | `/{id:guid}` → tham số `Guid id` |
| query | `[FromQuery] int page = 1` |
| body JSON | `[FromBody]` (minimal API: tham số phức hợp mặc định) |
| header | `[FromHeader(Name = "X-Request-Id")]` |
| service | `[FromServices]` (minimal API tự resolve) |

Route constraint: `{id:int}`, `{id:guid}`, `{slug:minlength(3)}`.

## 4. Kết quả trả về

```csharp
Results.Ok(dto);
Results.Created($"/products/{id}", dto);
Results.NoContent();               // 204 sau update/delete
Results.NotFound();
Results.BadRequest(new { error = "…" });
Results.Problem(statusCode: 409, title: "Conflict");
Results.ValidationProblem(errors);
```

Controller: `Ok()`, `CreatedAtAction()`, `NoContent()`, `Conflict()`, `Problem()`.

## 5. REST convention dùng được ở PV

| Việc | Method + path | Success |
|------|---------------|---------|
| List | `GET /products?page=1&size=20` | 200 |
| Detail | `GET /products/{id}` | 200 / 404 |
| Create | `POST /products` | 201 + Location |
| Update | `PUT /products/{id}` | 200 / 204 |
| Partial | `PATCH /products/{id}` | 200 / 204 |
| Delete | `DELETE /products/{id}` | 204 |
| Hành động | `POST /orders/{id}/cancel` | 200 |

## 6. DTO ≠ Entity

Không trả entity EF ra ngoài: rò rỉ field nội bộ, vòng lặp navigation, phá contract khi đổi DB. Dùng `record` DTO + projection.

## 7. Swagger

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
```

(.NET 9 chuyển sang `AddOpenApi()` / `MapOpenApi()`; Swashbuckle vẫn phổ biến.)

---

## Checklist

- [ ] CRUD bằng minimal API **và** controller  
- [ ] Đúng status code + Location  
- [ ] DTO record, không trả entity  
- [ ] `MapGroup` + Swagger chạy  

→ [07 — DI · middleware · config · logging](../07-di-middleware-config-logging/theory.md)
