# Đáp án gợi ý — 04 Filter

```tsx
const [query, setQuery] = useState("");
const [sort, setSort] = useState<"price-asc" | "price-desc" | "name">("name");

const visible = products
  .filter((p) => p.name.toLowerCase().includes(query.trim().toLowerCase()))
  .slice()
  .sort((a, b) => {
    if (sort === "price-asc") return a.price - b.price;
    if (sort === "price-desc") return b.price - a.price;
    return a.name.localeCompare(b.name, "vi");
  });

// render: visible.length === 0 ? empty : list
```
