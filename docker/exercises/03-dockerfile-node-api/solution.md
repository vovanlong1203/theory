# Đáp án 03

```js
// server.js
require("http")
  .createServer((_, res) => {
    res.setHeader("content-type", "application/json");
    res.end(JSON.stringify({ ok: true }));
  })
  .listen(3000, "0.0.0.0");
```

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY server.js ./
EXPOSE 3000
CMD ["node", "server.js"]
```

Cache: đổi code không bắt npm install lại nếu `package.json` không đổi.
