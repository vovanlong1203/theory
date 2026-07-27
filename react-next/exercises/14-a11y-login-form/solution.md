# Đáp án gợi ý — 14

```tsx
function LoginForm({ onSubmit }: { onSubmit: (v: { email: string; password: string }) => void }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    if (!email.trim() || !password) {
      setError("Email và mật khẩu bắt buộc");
      return;
    }
    setError("");
    onSubmit({ email: email.trim(), password });
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      {error && (
        <p id="form-error" role="alert">
          {error}
        </p>
      )}
      <label htmlFor="email">Email</label>
      <input
        id="email"
        name="email"
        type="email"
        autoComplete="email"
        value={email}
        aria-invalid={!!error}
        aria-describedby={error ? "form-error" : undefined}
        onChange={(e) => setEmail(e.target.value)}
      />
      <label htmlFor="password">Mật khẩu</label>
      <input
        id="password"
        name="password"
        type="password"
        autoComplete="current-password"
        value={password}
        aria-invalid={!!error}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button type="submit">Đăng nhập</button>
    </form>
  );
}
```

```css
button:focus-visible,
input:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```
