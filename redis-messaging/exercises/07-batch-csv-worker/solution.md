# Đáp án 07

```ts
import fs from "node:fs";

const TOTAL = 10_000;
const CHUNK = 500;
const CURSOR_FILE = ".cursor";

let cursor = Number(
  fs.existsSync(CURSOR_FILE) ? fs.readFileSync(CURSOR_FILE, "utf8") : "0"
);

while (cursor < TOTAL) {
  const end = Math.min(cursor + CHUNK, TOTAL);
  console.log("process", cursor + 1, "→", end);
  // giả: SELECT * FROM orders WHERE id > cursor ORDER BY id LIMIT CHUNK
  cursor = end;
  fs.writeFileSync(CURSOR_FILE, String(cursor));
}

console.log("done");
```

Chunk: (1) RAM ổn định (2) retry/resume hẹp (3) không lock DB lâu / timeout.
