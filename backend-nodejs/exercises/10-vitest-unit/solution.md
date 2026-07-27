# Đáp án 10

```ts
const send = vi.fn();
await placeOrder({ send }, cmd);
expect(send).toHaveBeenCalledOnce();
```
