# 03 — Modules · npm · tooling

## ESM vs CJS

```ts
// ESM (khuyến nghị) — "type": "module"
import express from "express";
export function createApp() { /* … */ }

// CJS cũ
const express = require("express");
module.exports = { createApp };
```

Import local cần extension trong một số setup ESM thuần: `./foo.js` (kể cả file `.ts` compile ra `.js`).

## Dependencies

```bash
npm i express zod prisma @prisma/client ioredis bullmq
npm i -D typescript vitest @types/express
```

- `dependencies` = runtime  
- `devDependencies` = build/test  
- Lockfile (`package-lock.json`) **commit**

## Env

```bash
# .env (không commit)
DATABASE_URL=postgresql://postgres:pass@localhost:5432/shop
JWT_SECRET=dev-only-change-me
```

```ts
import "dotenv/config";
// hoặc Zod parse env lúc start (fail fast)
```

## Scripts hữu ích

```json
{
  "prisma:migrate": "prisma migrate dev",
  "prisma:generate": "prisma generate"
}
```

## Checklist

- [ ] ESM + lockfile  
- [ ] Secret không commit  
- [ ] Phân biệt dep / devDep  

→ [04 — Async & event loop](../04-async-event-loop/theory.md)
