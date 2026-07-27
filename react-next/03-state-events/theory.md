# 03 — State · Events

## 1. State là gì?

State = dữ liệu **thay đổi theo thời gian** và khi đổi thì UI phải render lại.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button type="button" onClick={() => setCount(count + 1)}>
      Đã bấm {count}
    </button>
  );
}
```

- `count` = giá trị hiện tại  
- `setCount` = hàm cập nhật → lên lịch render lại  

---

## 2. Quy tắc cập nhật state

### Không mutate trực tiếp

```js
// SAI
cart.items.push(newItem);
setCart(cart);

// ĐÚNG — tạo object/array mới
setCart({ ...cart, items: [...cart.items, newItem] });
```

React so sánh (thường theo reference với object). Mutate tại chỗ có thể **không re-render**.

### Functional update — khi dựa trên giá trị cũ

```js
setCount((c) => c + 1);
```

Cần khi update liên tiếp hoặc trong async/closure cũ:

```js
setCount(count + 1);
setCount(count + 1); // có thể cả hai dùng cùng count cũ
// → dùng setCount(c => c + 1) hai lần
```

---

## 3. Nhiều state vs một object

```jsx
// Rõ ràng, tách concern
const [name, setName] = useState("");
const [qty, setQty] = useState(1);

// Gom khi luôn đi cùng nhau
const [form, setForm] = useState({ name: "", qty: 1 });
setForm((f) => ({ ...f, name: "Áo" }));
```

Tránh một state “siêu object” cả trang trừ khi thật sự gắn bó.

---

## 4. Events trong React

```jsx
function SearchBox() {
  const [q, setQ] = useState("");

  function handleChange(e) {
    setQ(e.target.value);
  }

  function handleSubmit(e) {
    e.preventDefault(); // chặn reload form
    console.log("search", q);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={q} onChange={handleChange} />
      <button type="submit">Tìm</button>
    </form>
  );
}
```

- `onClick`, `onChange`, `onSubmit` — camelCase  
- Handler nhận SyntheticEvent (giống event DOM đủ dùng)  
- Form: nhớ `preventDefault`

Truyền tham số:

```jsx
<button type="button" onClick={() => addToCart(product.id)}>
  Thêm
</button>
```

---

## 5. Ví dụ MiniShop — số lượng trong card

```jsx
function ProductCard({ product, onAdd }) {
  const [qty, setQty] = useState(1);

  return (
    <article>
      <h2>{product.name}</h2>
      <input
        type="number"
        min={1}
        value={qty}
        onChange={(e) => setQty(Number(e.target.value))}
      />
      <button type="button" onClick={() => onAdd(product.id, qty)}>
        Thêm giỏ
      </button>
    </article>
  );
}
```

`qty` là state local. Giỏ thật nằm ở cha → `onAdd` callback (lifting — ch.07).

---

## 6. State vs biến thường

```jsx
let n = 0;
function bump() {
  n += 1; // đổi biến KHÔNG làm React render lại
}
```

Chỉ **state / props / context** (và một số hook store) kích hoạt render đúng cách.

---

## 7. Batching

React 18+ gộp nhiều `setState` trong cùng event → một render.  
Đừng phụ thuộc “setState đồng bộ đọc ngay giá trị mới” — dùng functional update hoặc `useEffect` nếu cần side-effect sau khi đổi.

---

## Checklist

- [ ] Dùng `useState` đúng  
- [ ] Không mutate array/object state  
- [ ] Biết functional update  
- [ ] Form có `preventDefault`  

→ [04 — Hooks cốt lõi](../04-hooks-core/theory.md)
