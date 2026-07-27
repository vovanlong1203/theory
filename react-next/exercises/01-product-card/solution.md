# Đáp án gợi ý — 01 ProductCard

```tsx
type Product = {
  id: string;
  name: string;
  price: number;
  imageUrl?: string;
};

function FormatPrice({ value }: { value: number }) {
  return <span>{value.toLocaleString("vi-VN")} đ</span>;
}

function ProductCard({ product }: { product: Product }) {
  return (
    <article>
      <img
        src={product.imageUrl ?? "https://placehold.co/200x200"}
        alt={product.name}
        width={200}
        height={200}
      />
      <h2>{product.name}</h2>
      <p>
        <FormatPrice value={product.price} />
      </p>
    </article>
  );
}

function ProductGrid({ products }: { products: Product[] }) {
  return (
    <div className="grid">
      {products.map((p) => (
        <ProductCard key={p.id} product={p} />
      ))}
    </div>
  );
}
```
