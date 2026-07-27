# Đáp án gợi ý — Drills 00

```tsx
function Hello({ name }: { name: string }) {
  return <p>Xin chào, {name}</p>;
}

function Counter() {
  const [n, setN] = useState(0);
  return (
    <div>
      <button type="button" onClick={() => setN((x) => x + 1)}>+</button>
      <span>{n}</span>
      <button type="button" onClick={() => setN((x) => Math.max(0, x - 1))}>-</button>
    </div>
  );
}

function Toggle() {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button type="button" onClick={() => setOpen((o) => !o)}>
        {open ? "Ẩn" : "Hiện"}
      </button>
      {open && <p>Chi tiết sản phẩm…</p>}
    </div>
  );
}

const products = [
  { id: "1", name: "Áo" },
  { id: "2", name: "Giày" },
  { id: "3", name: "Túi" },
];

function ProductNames() {
  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}

function SearchForm() {
  const [q, setQ] = useState("");
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        console.log(q);
      }}
    >
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      <button type="submit">Tìm</button>
    </form>
  );
}
```
