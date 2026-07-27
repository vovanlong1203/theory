# Đáp án 09

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        var jwt = builder.Configuration.GetSection("Jwt");
        o.TokenValidationParameters = new()
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = jwt["Issuer"],
            ValidAudience = jwt["Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(jwt["Key"]!)),
            ClockSkew = TimeSpan.FromSeconds(30)
        };
    });
builder.Services.AddAuthorization(o =>
    o.AddPolicy("AdminOnly", p => p.RequireRole("admin")));

app.UseAuthentication();
app.UseAuthorization();

app.MapPost("/auth/login", async (LoginRequest req, AppDbContext db, IOptions<JwtOptions> opt) =>
{
    var user = await db.Users.FirstOrDefaultAsync(u => u.Email == req.Email);
    if (user is null) return Results.Unauthorized();
    var hasher = new PasswordHasher<User>();
    if (hasher.VerifyHashedPassword(user, user.PasswordHash, req.Password)
        == PasswordVerificationResult.Failed)
        return Results.Unauthorized();

    var claims = new[]
    {
        new Claim(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
        new Claim(ClaimTypes.Email, user.Email),
        new Claim(ClaimTypes.Role, user.Role)
    };
    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(opt.Value.Key));
    var token = new JwtSecurityToken(opt.Value.Issuer, opt.Value.Audience, claims,
        expires: DateTime.UtcNow.AddMinutes(opt.Value.ExpiresMinutes),
        signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));
    return Results.Ok(new { accessToken = new JwtSecurityTokenHandler().WriteToken(token) });
});

app.MapGet("/me", (ClaimsPrincipal user) =>
    Results.Ok(new { id = user.FindFirstValue(JwtRegisteredClaimNames.Sub) }))
   .RequireAuthorization();

app.MapDelete("/products/{id:guid}", DeleteProduct)
   .RequireAuthorization("AdminOnly");

app.MapGet("/orders/{id:guid}", async (Guid id, ClaimsPrincipal user, AppDbContext db, CancellationToken ct) =>
{
    var order = await db.Orders.AsNoTracking().FirstOrDefaultAsync(o => o.Id == id, ct);
    if (order is null) return Results.NotFound();
    var uid = Guid.Parse(user.FindFirstValue(JwtRegisteredClaimNames.Sub)!);
    if (order.UserId != uid && !user.IsInRole("admin")) return Results.Forbid();
    return Results.Ok(order);
}).RequireAuthorization();
```

```bash
curl -s -X POST localhost:5xxx/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"a@b.c","password":"Secret1!"}'
curl -s localhost:5xxx/me -H "Authorization: Bearer $TOKEN"
```

**401** chưa/không xác thực; **403** đã login nhưng thiếu quyền. Access token ngắn giảm cửa sổ nếu lộ; refresh rotate để revoke.
