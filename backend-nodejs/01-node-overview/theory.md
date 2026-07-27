# 01 — Node overview

## Runtime

Node.js = V8 + libuv + module system. **Một process, một event loop chính** (trừ worker_threads / child_process).

```bash
node -v          # dùng LTS 20 hoặc 22
npm -v
# hoặc: corepack enable && pnpm -v
```

## Tạo project

```bash
mkdir shop-api && cd shop-api
npm init -y
npm i express
npm i -D typescript tsx @types/node @types/express
npx tsc --init
```

`package.json` scripts:

```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/main.ts",
    "build": "tsc",
    "start": "node dist/main.js",
    "test": "vitest run"
  }
}
```

## Nest CLI (sau Express)

```bash
npx @nestjs/cli new shop-api
```

## Layout gợi ý

```text
src/
  main.ts
  app.ts                 # Express app factory
  modules/products/
  shared/
prisma/schema.prisma
tests/
```

## Checklist

- [ ] Node LTS chạy được  
- [ ] `tsx`/`tsc` chạy TypeScript  
- [ ] Phân biệt runtime Node vs browser  

→ [02 — JS/TS](../02-js-ts-essentials/theory.md)
