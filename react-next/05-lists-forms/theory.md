# 05 — Lists · Forms

## 1. Render list + `key`

```jsx
function CartList({ items, onRemove }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>
          {item.name} × {item.qty}
          <button type="button" onClick={() => onRemove(item.id)}>
            Xóa
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### `key` dùng để làm gì?

React nhận diện từng phần tử giữa 2 lần render. Sai `key` → bug state (input nhầm hàng), perf kém.

| Key | Đánh giá |
|-----|----------|
| `id` ổn định từ DB | Tốt |
| Index mảng (`key={i}`) | Tạm khi list **không** thêm/xóa/sort giữa chừng |
| Random mỗi render | Rất xấu — remount liên tục |

---

## 2. Conditional render

```jsx
{items.length === 0 ? <p>Giỏ trống</p> : <CartList items={items} />}
{error && <p role="alert">{error}</p>}
{user?.isAdmin && <AdminLink />}
```

Tránh `&&` với số `0` (vẫn render `0`):

```jsx
// rủi ro: count && <Badge /> khi count=0 hiện "0"
{count > 0 && <Badge n={count} />}
```

---

## 3. Controlled vs Uncontrolled input

### Controlled (khuyến nghị học trước)

Giá trị input = state React.

```jsx
function LoginForm({ onSubmit }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    onSubmit({ email, password });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button type="submit">Đăng nhập</button>
    </form>
  );
}
```

Ưu: validate live, disable nút, một nguồn sự thật.

### Uncontrolled

Lấy giá trị qua `ref` khi submit — ít state. Dùng khi form đơn giản / file input đôi khi tiện.

```jsx
const ref = useRef();
// <input ref={ref} defaultValue="..." />
// ref.current.value lúc submit
```

---

## 4. Form nhiều field — pattern object

```jsx
const [form, setForm] = useState({ name: "", price: "" });

function setField(key, value) {
  setForm((f) => ({ ...f, [key]: value }));
}

<input
  value={form.name}
  onChange={(e) => setField("name", e.target.value)}
/>
```

Validate đơn giản:

```jsx
const errors = {};
if (!form.name.trim()) errors.name = "Bắt buộc";
if (Number(form.price) < 0) errors.price = "Giá không âm";
```

Thư viện (RHF / Formik) học **sau** khi tự làm được controlled.

---

## 5. Ví dụ — thêm sản phẩm (admin nhỏ)

```jsx
function AddProductForm({ onCreate }) {
  const [form, setForm] = useState({ name: "", price: "" });
  const [error, setError] = useState("");

  async function handleSubmit(e) {
    e.preventDefault();
    if (!form.name.trim()) {
      setError("Tên bắt buộc");
      return;
    }
    setError("");
    await onCreate({
      name: form.name.trim(),
      price: Number(form.price),
    });
    setForm({ name: "", price: "" });
  }

  return (
    <form onSubmit={handleSubmit}>
      {error && <p role="alert">{error}</p>}
      <input
        value={form.name}
        onChange={(e) => setForm((f) => ({ ...f, name: e.target.value }))}
        placeholder="Tên SP"
      />
      <input
        value={form.price}
        onChange={(e) => setForm((f) => ({ ...f, price: e.target.value }))}
        placeholder="Giá"
        inputMode="numeric"
      />
      <button type="submit">Tạo</button>
    </form>
  );
}
```

---

## Checklist

- [ ] `key` = id ổn định  
- [ ] Controlled input thành thạo  
- [ ] `preventDefault` trên submit  
- [ ] Hiện lỗi validate cơ bản  

→ [06 — Effects · Fetch client](../06-effects-data-client/theory.md)
