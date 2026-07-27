# Đáp án gợi ý — 12

```css
.container {
  width: min(100% - 2rem, 1100px);
  margin-inline: auto;
}

.header {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  align-items: center;
  justify-content: space-between;
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

Tailwind tương đương: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4`.
