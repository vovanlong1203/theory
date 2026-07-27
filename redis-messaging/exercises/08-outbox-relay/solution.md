# Đáp án 08

```ts
import Database from "better-sqlite3";
import Redis from "ioredis";

const db = new Database("lab.sqlite");
const redis = new Redis();

db.exec(`
CREATE TABLE IF NOT EXISTS orders(id TEXT PRIMARY KEY, total INT);
CREATE TABLE IF NOT EXISTS outbox(id TEXT PRIMARY KEY, payload TEXT, published_at TEXT);
CREATE TABLE IF NOT EXISTS processed(id TEXT PRIMARY KEY);
`);

function placeOrder(id: string, total: number) {
  const tx = db.transaction(() => {
    db.prepare("INSERT INTO orders VALUES (?, ?)").run(id, total);
    db.prepare("INSERT INTO outbox VALUES (?, ?, NULL)").run(
      id,
      JSON.stringify({ type: "OrderPlaced", id, total })
    );
  });
  tx();
}

async function relayOnce() {
  const rows = db
    .prepare("SELECT * FROM outbox WHERE published_at IS NULL LIMIT 50")
    .all() as { id: string; payload: string }[];
  for (const r of rows) {
    await redis.lpush("events", r.payload);
    db.prepare("UPDATE outbox SET published_at = ? WHERE id = ?").run(
      new Date().toISOString(),
      r.id
    );
  }
}

async function consumeOnce() {
  const raw = await redis.rpop("events");
  if (!raw) return;
  const ev = JSON.parse(raw) as { id: string };
  const seen = db.prepare("SELECT 1 FROM processed WHERE id = ?").get(ev.id);
  if (seen) {
    console.log("skip duplicate", ev.id);
    return;
  }
  console.log("handle", ev);
  db.prepare("INSERT INTO processed VALUES (?)").run(ev.id);
}
```

```text
[API] placeOrder TX → orders + outbox
         ↓
[Relay] outbox → Redis LIST
         ↓
[Worker] handle + processed (idempotent)
```
