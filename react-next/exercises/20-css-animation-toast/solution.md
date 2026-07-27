# Đáp án gợi ý — 20

```css
.toast {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  padding: 0.75rem 1rem;
  background: #111;
  color: #fff;
  border-radius: 8px;
  animation: toast-in 200ms ease-out;
}

@keyframes toast-in {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.btn {
  transition: transform 150ms ease;
}
.btn:hover {
  transform: translateY(-1px);
}

@media (prefers-reduced-motion: reduce) {
  .toast {
    animation: none;
  }
  .btn {
    transition: none;
  }
}
```

```tsx
{open && (
  <div className="toast" role="status">
    Đã thêm giỏ
  </div>
)}
```
