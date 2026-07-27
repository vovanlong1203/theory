# Đáp án gợi ý — 06 Lift state

```tsx
function ShopApp() {
  const [cart, setCart] = useState<CartItem[]>([]);
  const [theme, setTheme] = useState<"light" | "dark">("light");

  const count = cart.reduce((s, i) => s + i.qty, 0);

  return (
    <ThemeContext.Provider value={theme}>
      <Header cartCount={count} onToggleTheme={() =>
        setTheme((t) => (t === "light" ? "dark" : "light"))
      } />
      <ProductGrid onAdd={(p, qty) => setCart((c) => addToCart(c, p, qty))} />
      <CartDrawer
        items={cart}
        onRemove={(id) => setCart((c) => c.filter((x) => x.productId !== id))}
      />
    </ThemeContext.Provider>
  );
}
```

Cart = props. Theme = Context mỏng. Không đảo ngược.
