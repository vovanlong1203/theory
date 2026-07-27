# 07 — Composition patterns (thiết kế UI React)

Design React tốt = **state đúng chỗ** + **composition** hơn là prop khổng lồ / global store sớm.

---

## 1. Lifting state up

State dùng bởi nhiều anh em → đưa lên cha chung gần nhất.

```jsx
function Shop() {
  const [cart, setCart] = useState([]);

  function add(productId, qty) {
    setCart((c) => [...c, { productId, qty }]);
  }

  return (
    <>
      <ProductGrid onAdd={add} />
      <CartDrawer items={cart} />
    </>
  );
}
```

`ProductGrid` không giữ cart riêng nếu `CartDrawer` cần cùng data.

---

## 2. Composition với `children` (thắng props drilling nhiều case)

```jsx
function Modal({ open, onClose, children }) {
  if (!open) return null;
  return (
    <div className="modal" role="dialog">
      <button type="button" onClick={onClose}>
        Đóng
      </button>
      {children}
    </div>
  );
}

<Modal open={open} onClose={() => setOpen(false)}>
  <CheckoutForm />
</Modal>
```

Cha quyết định *nội dung*; `Modal` chỉ khung.

---

## 3. Props drilling — khi nào chấp nhận / khi nào Context

```text
App → Layout → Sidebar → UserBadge(user)
```

3 tầng truyền `user` = chấp nhận được.  
8 tầng + nhiều prop = Context hoặc composition (đưa `UserBadge` lên gần data).

**Đừng** đưa mọi state vào Context “cho tiện”.

---

## 4. Controlled component pattern (component thư viện)

```jsx
function Tabs({ value, onChange, items }) {
  return (
    <div>
      {items.map((item) => (
        <button
          key={item.id}
          type="button"
          aria-selected={value === item.id}
          onClick={() => onChange(item.id)}
        >
          {item.label}
        </button>
      ))}
    </div>
  );
}

// Cha giữ state
const [tab, setTab] = useState("info");
<Tabs value={tab} onChange={setTab} items={...} />
```

Giống controlled input: cha sở hữu state → dễ sync URL / analytics.

---

## 5. Container / Presentational (ý hiện đại)

- **Presentational:** nhận data + callbacks, ít fetch.  
- **Container / page:** fetch + ghép.  

Với Next: “container” thường là **Server Component / page**; presentational có thể Client Component mỏng.

---

## 6. Tránh anti-patterns

| Anti-pattern | Thay bằng |
|--------------|-----------|
| God component 2000 dòng | Tách theo UI/domain |
| Prop `data` + `flag1…flag20` | Composition / vài variant component |
| `useEffect` sync hai state liên tục | Một state + derived |
| Context cho form mỗi keystroke | State local / colocate |
| Copy state props vào state rồi lệch | Dùng props trực tiếp hoặc `key` reset |

---

## 7. Colocation

Giữ state **gần nơi dùng**.  
Cart chỉ mở drawer → state ở layout shop, không nhét Redux root ngay ngày đầu.

---

## 8. Mini kiến trúc MiniShop (React thuần)

```text
App
├── Header (đọc cart.length)
├── ProductPage
│     └── ProductGrid → ProductCard (onAdd)
└── CartDrawer (items, onRemove)
```

State `cart` tại `App` hoặc `ShopLayout`.  
Sau này Next: `cart` có thể cookie/server + client optimistic — học ở phần B.

---

## Checklist phần A (React)

- [ ] Lifting state đúng chỗ  
- [ ] Composition `children`  
- [ ] Biết giới hạn Context  
- [ ] Controlled Tabs/Modal pattern  

**Xong React nền.** → [08 — Next.js fundamentals](../08-nextjs-fundamentals/theory.md)
