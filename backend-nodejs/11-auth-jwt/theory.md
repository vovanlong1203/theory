# 11 — Auth JWT

## Hash password

```ts
import bcrypt from "bcryptjs";
const hash = await bcrypt.hash(password, 10);
const ok = await bcrypt.compare(password, hash);
```

## Phát / verify token

```ts
import jwt from "jsonwebtoken";

const token = jwt.sign(
  { sub: user.id, role: user.role },
  env.JWT_SECRET,
  { expiresIn: "1h", issuer: "shop", audience: "shop-api" }
);

const payload = jwt.verify(token, env.JWT_SECRET) as { sub: string; role: string };
```

## Express middleware

```ts
function requireAuth(req, res, next) {
  const header = req.headers.authorization;
  if (!header?.startsWith("Bearer ")) return res.status(401).json({ title: "Unauthorized" });
  try {
    req.user = jwt.verify(header.slice(7), env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ title: "Unauthorized" });
  }
}

function requireRole(...roles: string[]) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) return res.status(403).json({ title: "Forbidden" });
    next();
  };
}
```

## Nest

`@UseGuards(AuthGuard('jwt'), RolesGuard)` + `@Roles('admin')`.

## Ownership

```ts
if (order.userId !== req.user.sub && req.user.role !== "admin") {
  return res.status(403).json({ title: "Forbidden" });
}
```

Hoặc filter `where: { id, userId }` → 404 nếu không thuộc (không leak tồn tại).

## Checklist

- [ ] bcrypt + JWT sign/verify  
- [ ] 401 vs 403  
- [ ] Ownership trên order  

→ [12 — Testing](../12-testing/theory.md)
