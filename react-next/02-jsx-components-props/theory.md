# 02 — JSX · Components · Props

## 1. JSX

JSX = cú pháp mở rộng JS, trông như HTML trong JS.

```jsx
const title = "MiniShop";
const el = <h1 className="hero">{title}</h1>;
```

Quy tắc hay quên:

| HTML | JSX |
|------|-----|
| `class` | `className` |
| `for` | `htmlFor` |
| `onclick` | `onClick` (camelCase) |
| style string | `style={{ color: "red" }}` object |
| comment | `{/* ... */}` |

**Một component return một cây** (hoặc fragment):

```jsx
return (
  <>
    <h1>Title</h1>
    <p>Sub</p>
  </>
);
```

Biểu thức JS trong `{}`:

```jsx
<p>{user ? user.name : "Khách"}</p>
<p>{items.length} sản phẩm</p>
```

**Không** đặt `if` statement trực tiếp trong `{}` — dùng ternary, `&&`, hoặc tính biến trước `return`.

---

## 2. Function component

```jsx
function ProductCard({ name, price }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{price.toLocaleString("vi-VN")} đ</p>
    </article>
  );
}
```

Convention: **PascalCase** tên component (`ProductCard`), file có thể `ProductCard.tsx`.

---

## 3. Props — input một chiều

- Cha truyền → con nhận.  
- Con **không** sửa props (read-only). Muốn đổi → báo cha (callback) hoặc dùng state riêng.

```jsx
function Parent() {
  return <ProductCard name="Áo" price={199000} />;
}
```

### Props mặc định & destructure

```jsx
function Badge({ text, tone = "info" }) {
  return <span className={`badge badge-${tone}`}>{text}</span>;
}
```

### `children`

```jsx
function Panel({ title, children }) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children}</div>
    </section>
  );
}

<Panel title="Giỏ hàng">
  <CartList />
</Panel>
```

`children` = composition — mạnh hơn prop “nội dung string” cứng.

---

## 4. Ví dụ MiniShop — tách component

```jsx
function FormatPrice({ value }) {
  return <span>{value.toLocaleString("vi-VN")} đ</span>;
}

function ProductCard({ product }) {
  return (
    <article className="card">
      <h2>{product.name}</h2>
      <FormatPrice value={product.price} />
    </article>
  );
}

function ProductGrid({ products }) {
  return (
    <div className="grid">
      {products.map((p) => (
        <ProductCard key={p.id} product={p} />
      ))}
    </div>
  );
}
```

Tách theo **UI có ý nghĩa**, không tách mỗi thẻ `<div>` thành 1 file.

---

## 5. Props drilling (nhắc trước)

Cha → con → cháu → … truyền prop dài = drilling.  
Giải pháp sau: lifting state hợp lý, Context, hoặc composition — xem ch.07.  
Chưa vội Redux.

---

## 6. TypeScript nhẹ (đọc được)

```tsx
type Product = { id: number; name: string; price: number };

function ProductCard({ product }: { product: Product }) {
  return <h2>{product.name}</h2>;
}
```

---

## Checklist

- [ ] Viết JSX đúng `className`, `onClick`  
- [ ] Component nhận props + `children`  
- [ ] Không mutate props  
- [ ] Tách `ProductCard` / `ProductGrid` hợp lý  

→ [03 — State · Events](../03-state-events/theory.md)
