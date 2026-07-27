# Đáp án 02

```ts
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));
console.time("seq");
await sleep(1000); await sleep(1000); await sleep(1000);
console.timeEnd("seq");
console.time("all");
await Promise.all([sleep(1000), sleep(1000), sleep(1000)]);
console.timeEnd("all");
```
