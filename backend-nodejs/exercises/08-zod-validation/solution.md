# Đáp án 08

```ts
const schema = z.object({ name: z.string().min(2), price: z.number().positive() }).strict();
const parsed = schema.safeParse(req.body);
if (!parsed.success) return res.status(400).json(parsed.error.flatten());
```
