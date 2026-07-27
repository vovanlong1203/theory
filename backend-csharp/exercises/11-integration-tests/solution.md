# Đáp án 11

```csharp
// Program.cs cuối file:
public partial class Program;

public sealed class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll(typeof(DbContextOptions<AppDbContext>));
            services.AddDbContext<AppDbContext>(o =>
                o.UseNpgsql(Environment.GetEnvironmentVariable("TEST_CS")
                    ?? "Host=localhost;Database=shop_test;Username=postgres;Password=pass"));

            services.RemoveAll<IEmailSender>();
            services.AddSingleton<IEmailSender, NoopEmailSender>();
        });
    }
}

public sealed class ProductsApiTests : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client;
    public ProductsApiTests(ApiFactory factory) => _client = factory.CreateClient();

    [Fact]
    public async Task Create_then_get()
    {
        var create = await _client.PostAsJsonAsync("/products",
            new { name = "Áo", price = 100m, stock = 5 });
        Assert.Equal(HttpStatusCode.Created, create.StatusCode);

        var location = create.Headers.Location!;
        var get = await _client.GetAsync(location);
        Assert.Equal(HttpStatusCode.OK, get.StatusCode);
    }
}
```

Testcontainers:

```csharp
var pg = new PostgreSqlBuilder().WithImage("postgres:16-alpine").Build();
await pg.StartAsync();
// dùng pg.GetConnectionString() trong factory
```

SQLite in-memory nhanh nhưng khác Postgres (constraint, concurrency) — ghi rõ trong answer.
