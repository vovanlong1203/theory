# 11 — Auth: JWT & authorization

## 1. Authentication vs Authorization

- **Authentication**: bạn là ai (login, token).  
- **Authorization**: bạn được làm gì (role, policy, ownership).

## 2. Hash password

```csharp
// ASP.NET Core Identity hasher, hoặc BCrypt.Net
var hash = new PasswordHasher<User>().HashPassword(user, plain);
var ok = new PasswordHasher<User>()
    .VerifyHashedPassword(user, user.PasswordHash, plain) != PasswordVerificationResult.Failed;
```

Không tự viết SHA256 + salt thủ công. Không lưu plain text.

## 3. Phát JWT

```csharp
var claims = new List<Claim>
{
    new(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
    new(ClaimTypes.Email, user.Email),
    new(ClaimTypes.Role, user.Role)          // "admin" | "customer"
};

var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(opt.Key));
var token = new JwtSecurityToken(
    issuer: opt.Issuer,
    audience: opt.Audience,
    claims: claims,
    expires: DateTime.UtcNow.AddMinutes(opt.ExpiresMinutes),
    signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));

return new JwtSecurityTokenHandler().WriteToken(token);
```

## 4. Validate JWT

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.TokenValidationParameters = new()
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = jwt.Issuer,
            ValidAudience = jwt.Audience,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.Key)),
            ClockSkew = TimeSpan.FromSeconds(30)
        };
    });

builder.Services.AddAuthorization();

app.UseAuthentication();
app.UseAuthorization();
```

## 5. Bảo vệ endpoint

```csharp
app.MapGet("/me", (ClaimsPrincipal user) =>
        Results.Ok(new { id = user.FindFirstValue(JwtRegisteredClaimNames.Sub) }))
   .RequireAuthorization();

app.MapDelete("/products/{id:guid}", DeleteProduct)
   .RequireAuthorization("AdminOnly");

// Controller
[Authorize(Roles = "admin")]
[HttpDelete("{id:guid}")]
public Task<IActionResult> Delete(Guid id, CancellationToken ct) => …;
```

Policy:

```csharp
builder.Services.AddAuthorization(o =>
{
    o.AddPolicy("AdminOnly", p => p.RequireRole("admin"));
    o.AddPolicy("Adult", p => p.RequireClaim("age").RequireAssertion(
        c => int.TryParse(c.User.FindFirstValue("age"), out var a) && a >= 18));
});
```

## 6. Ownership (authorization nghiệp vụ)

Role không đủ: “user chỉ xem đơn của mình”.

```csharp
var userId = Guid.Parse(user.FindFirstValue(JwtRegisteredClaimNames.Sub)!);
var order = await db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);
if (order is null) return Results.NotFound();
if (order.UserId != userId && !user.IsInRole("admin")) return Results.Forbid();
```

Hoặc filter ngay trong query: `.Where(o => o.UserId == userId)` — an toàn hơn vì không thể quên.

## 7. Refresh token (ý tưởng)

Access token ngắn (15–60p) + refresh token dài lưu **DB** (hash, có `revoked_at`, rotate mỗi lần dùng). Không lưu refresh trong localStorage nếu tránh được → HttpOnly cookie.

## 8. Điểm PV hay hỏi

| Câu | Ý trả lời |
|-----|-----------|
| JWT lưu ở đâu? | HttpOnly cookie an toàn hơn localStorage (XSS); cookie cần chống CSRF |
| Logout JWT thế nào? | Token stateless không revoke được → TTL ngắn + blacklist/refresh rotate |
| 401 vs 403 | 401 chưa/không xác thực được; 403 xác thực rồi nhưng không đủ quyền |
| Identity hay tự làm? | Identity cho user/password/2FA sẵn; tự làm khi cần đơn giản/kiểm soát |

---

## Checklist

- [ ] Login trả JWT, hash password đúng cách  
- [ ] Validate issuer/audience/lifetime/key  
- [ ] `RequireAuthorization` + policy role  
- [ ] Ownership check hoặc filter theo user  
- [ ] Phân biệt 401/403  

→ [12 — Testing](../12-testing-xunit-integration/theory.md)
