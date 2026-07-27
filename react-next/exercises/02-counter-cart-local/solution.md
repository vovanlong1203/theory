# Đáp án gợi ý — 02 Cart local

```tsx
type CartItem = {
  productId: string;
  name: string;
  price: number;
  qty: number;
};

function addToCart(
  cart: CartItem[],
  product: { id: string; name: string; price: number },
  qty: number
): CartItem[] {
  const i = cart.findIndex((c) => c.productId === product.id);
  if (i === -1) {
    return [...cart, { productId: product.id, name: product.name, price: product.price, qty }];
  }
  return cart.map((c, idx) =>
    idx === i ? { ...c, qty: c.qty + qty } : c
  );
}

// Trong App:
const [cart, setCart] = useState<CartItem[]>([]);

function handleAdd(product, qty: number) {
  setCart((c) => addToCart(c, product, qty));
}

function handleRemove(productId: string) {
  setCart((c) => c.filter((x) => x.productId !== productId));
}

const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
```
