# 12 — Testing (xUnit · mock · integration)

## 1. Tháp test dùng được ở mức mid

| Loại | Số lượng | Chạy gì |
|------|----------|---------|
| Unit | nhiều | service/domain, không DB thật |
| Integration | vừa | API + DB thật (Testcontainers / SQLite / DB test) |
| E2E | ít | luồng người dùng (thường team QA) |

## 2. xUnit cơ bản

```csharp
public sealed class PriceCalculatorTests
{
    [Fact]
    public void Total_includes_vat()
    {
        var sut = new PriceCalculator(vatPercent: 10);
        Assert.Equal(110m, sut.Total(100m));
    }

    [Theory]
    [InlineData(0, 0)]
    [InlineData(100, 110)]
    [InlineData(19.99, 21.989)]
    public void Total_cases(decimal input, decimal expected)
        => Assert.Equal(expected, new PriceCalculator(10).Total(input));
}
```

Đặt tên test: `Method_condition_expected`. Cấu trúc **Arrange – Act – Assert**.

## 3. Mock dependency (Moq / NSubstitute)

```csharp
[Fact]
public async Task PlaceOrder_sends_email()
{
    var email = new Mock<IEmailSender>();
    var sut = new OrderService(FakeDb(), email.Object, NullLogger<OrderService>.Instance);

    await sut.PlaceAsync(new PlaceOrderCommand(userId, items), CancellationToken.None);

    email.Verify(x => x.SendAsync(
        It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()),
        Times.Once);
}
```

Mock **dependency ngoài** (email, payment, clock). Đừng mock `DbContext` bằng Moq — dùng InMemory/SQLite/Testcontainers.

## 4. Fake thay vì mock cho thứ đơn giản

```csharp
public sealed class FixedClock(DateTime now) : IClock { public DateTime UtcNow => now; }
```

Test thời gian, random, Guid → inject interface, không gọi `DateTime.Now` trực tiếp trong service.

## 5. EF Core trong test

| Cách | Ưu | Nhược |
|------|-----|-------|
| `UseInMemoryDatabase` | nhanh, dễ | không có constraint/SQL thật, không transaction đúng |
| SQLite in-memory | gần SQL hơn | khác Postgres/SQL Server một số chỗ |
| **Testcontainers** | DB thật trong Docker | chậm hơn, cần Docker |

```csharp
var db = new PostgreSqlBuilder().WithImage("postgres:16-alpine").Build();
await db.StartAsync();
var cs = db.GetConnectionString();
```

Test logic query/constraint quan trọng → dùng DB thật.

## 6. Integration test API

```csharp
public sealed class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<DbContextOptions<AppDbContext>>();
            services.AddDbContext<AppDbContext>(o => o.UseNpgsql(TestConnectionString));
            services.AddSingleton<IEmailSender, NoopEmailSender>();
        });
    }
}

public sealed class ProductsApiTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    [Fact]
    public async Task Create_then_get_returns_201_and_200()
    {
        var client = factory.CreateClient();

        var create = await client.PostAsJsonAsync("/products",
            new { name = "Áo", price = 100m });
        Assert.Equal(HttpStatusCode.Created, create.StatusCode);

        var dto = await create.Content.ReadFromJsonAsync<ProductDto>();
        var get = await client.GetAsync($"/products/{dto!.Id}");
        Assert.Equal(HttpStatusCode.OK, get.StatusCode);
    }
}
```

`Program.cs` cần `public partial class Program;` (hoặc `InternalsVisibleTo`) để test thấy được.

## 7. Chạy & CI

```bash
dotnet test
dotnet test --collect:"XPlat Code Coverage"
dotnet test --filter "FullyQualifiedName~ProductsApiTests"
```

CI: xem ch.16 + [devops](../../devops/).

## 8. Test cái gì trước (khi thời gian ít)

1. Logic tính tiền / trạng thái đơn  
2. Luồng có transaction (trừ kho, thanh toán)  
3. Auth/ownership (không xem được đơn người khác)  
4. Validation biên (0, âm, quá dài)  

---

## Checklist

- [ ] `[Fact]` + `[Theory]` chạy được  
- [ ] Mock 1 dependency ngoài  
- [ ] 1 integration test qua `WebApplicationFactory`  
- [ ] Không phụ thuộc `DateTime.Now` trong service  

→ [13 — Background jobs](../13-background-jobs-hosted-services/theory.md)
