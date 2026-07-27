# 20 — Testing basics (React / Next · mức mid)

> Mục tiêu: biết **test cái gì** và viết được vài test thành phần / smoke — không xây testing pyramid hoàn hảo ngày đầu.

---

## 1. Ba tầng (hiểu để chọn)

| Tầng | Tool hay gặp | Kiểm tra gì |
|------|--------------|-------------|
| **Unit / Component** | Vitest + Testing Library | Component/form logic |
| **Integration** | RTL + mock fetch | Vài component + tương tác |
| **E2E** | Playwright / Cypress | Luồng thật trên browser |

Mid: **vài component test quan trọng** + optional **1 E2E** happy path.  
Đừng cố 100% coverage.

---

## 2. Testing Library mindset

Test như **user**:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { AddProductForm } from "./AddProductForm";

test("hiện lỗi khi tên trống", async () => {
  const user = userEvent.setup();
  const onCreate = vi.fn();
  render(<AddProductForm onCreate={onCreate} />);

  await user.click(screen.getByRole("button", { name: /thêm/i }));

  expect(screen.getByRole("alert")).toHaveTextContent(/tên/i);
  expect(onCreate).not.toHaveBeenCalled();
});
```

Ưu tiên query:

1. `getByRole`  
2. `getByLabelText`  
3. `getByText`  
Tránh `getByTestId` trừ khi hết cách.

→ A11y tốt giúp test dễ hơn (ch.18).

---

## 3. Vitest + RTL (Vite) — setup ý

```bash
npm i -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

`vite.config` thêm `test: { environment: "jsdom" }`.  
Script: `"test": "vitest"`.

---

## 4. Next.js — lưu ý

- Server Components / Server Actions: test nặng hơn; ưu tiên test **client islands** + logic thuần (`lib/`).  
- Extract `addToCart(cart, item)` pure function → unit test không cần React.  
- E2E Playwright cho: login → thêm giỏ → thấy tổng.

```bash
npm i -D @playwright/test
npx playwright install
```

```ts
// e2e/home.spec.ts — ý
test("trang products có heading", async ({ page }) => {
  await page.goto("/products");
  await expect(page.getByRole("heading", { name: /sản phẩm/i })).toBeVisible();
});
```

---

## 5. Nên test / không nên test

| Nên | Không nên (sớm) |
|-----|-----------------|
| Validate form | Snapshot khổng lồ mọi component |
| Pure cart logic | Implementation detail (state nội bộ) |
| “Click thêm → gọi onAdd” | Copy paste test vô nghĩa cho coverage |
| 1 E2E checkout happy | E2E mọi edge pixel |

---

## 6. Checklist

- [ ] Viết được 1 test form bằng `getByRole`  
- [ ] Tách pure function để unit test  
- [ ] Biết RTL ≠ E2E  
- [ ] Không chase 100% coverage  

→ [21 — Performance Next](../21-performance-next/theory.md)
