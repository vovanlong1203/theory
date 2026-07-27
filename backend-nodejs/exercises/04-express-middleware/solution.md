# Đáp án 04

```ts
app.use((req, res, next) => {
  const id = req.header("x-request-id") ?? crypto.randomUUID();
  (req as any).requestId = id;
  res.setHeader("x-request-id", id);
  const t = Date.now();
  res.on("finish", () => console.log(req.method, req.path, res.statusCode, Date.now() - t));
  next();
});
app.use((err, req, res, _next) => {
  res.status(500).json({ title: "Server error", status: 500, requestId: (req as any).requestId });
});
```
