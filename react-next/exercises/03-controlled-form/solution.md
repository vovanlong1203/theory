# Đáp án gợi ý — 03 Form

```tsx
function AddProductForm({
  onCreate,
}: {
  onCreate: (p: { name: string; price: number }) => Promise<void> | void;
}) {
  const [name, setName] = useState("");
  const [price, setPrice] = useState("");
  const [error, setError] = useState("");
  const [saving, setSaving] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    if (!name.trim()) return setError("Tên bắt buộc");
    const n = Number(price);
    if (Number.isNaN(n) || n < 0) return setError("Giá không hợp lệ");
    setError("");
    setSaving(true);
    try {
      await onCreate({ name: name.trim(), price: n });
      setName("");
      setPrice("");
    } finally {
      setSaving(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      {error && <p role="alert">{error}</p>}
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <input value={price} onChange={(e) => setPrice(e.target.value)} />
      <button type="submit" disabled={saving}>
        {saving ? "Đang lưu…" : "Thêm"}
      </button>
    </form>
  );
}
```
