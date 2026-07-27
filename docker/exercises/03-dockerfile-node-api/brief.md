# Bài 03 — Dockerfile Node API

Tạo API tối thiểu `server.js` listen 3000 trả `{ ok: true }`, có `package.json`.

1. Dockerfile: `node:22-alpine`, `WORKDIR`, copy package + `npm ci`/`npm install`, copy source, `CMD node server.js`.  
2. `.dockerignore` có `node_modules`.  
3. Build `myapi:1`, run `-p 3000:3000`, `curl localhost:3000` OK.  
4. Giải thích trong `my-answer.md`: vì sao copy `package.json` trước source.

[`solution.md`](./solution.md)
