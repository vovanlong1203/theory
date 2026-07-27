# 07 — Config · logging · errors

## Config fail-fast (Zod)

```ts
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]),
  DATABASE_URL: z.string().url().or(z.string().min(1)),
  JWT_SECRET: z.string().min(32),
  PORT: z.coerce.number().default(3000),
});

export const env = envSchema.parse(process.env);
```

Nest: `@nestjs/config` + validation schema tương tự.

## Logging

- **pino** / winston — structured JSON  
- Log `requestId`, `userId`, latency  
- Không log password/token  

```ts
logger.info({ requestId, ms }, "request completed");
```

## Error shape

```ts
// Problem Details-ish
{ "title": "Out of stock", "status": 409, "detail": "…", "requestId": "…" }
```

Nest:

```ts
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const res = ctx.getResponse<Response>();
    // map HttpException / Prisma error → status
  }
}
```

## Checklist

- [ ] Env parse lúc start  
- [ ] Structured log  
- [ ] Error filter/middleware nhất quán  

→ [08 — Prisma / TypeORM](../08-prisma-typeorm/theory.md)
