# Đáp án 01

```ts
type Item = { priceCents: number; qty: number };
const total = (items: Item[]) => items.reduce((s, i) => s + i.priceCents * i.qty, 0);
console.log(0.1 + 0.2 === 0.3); // false
console.log(total([{ priceCents: 1000, qty: 2 }])); // 2000
```
