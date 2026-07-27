# Đáp án gợi ý — 16

```ts
// addToCart.test.ts
import { describe, expect, it } from "vitest";
import { addToCart } from "./addToCart";

describe("addToCart", () => {
  it("thêm item mới", () => {
    const next = addToCart([], { id: "1", name: "Áo", price: 10 }, 2);
    expect(next).toEqual([
      { productId: "1", name: "Áo", price: 10, qty: 2 },
    ]);
  });

  it("cộng dồn qty", () => {
    const cart = [{ productId: "1", name: "Áo", price: 10, qty: 1 }];
    const next = addToCart(cart, { id: "1", name: "Áo", price: 10 }, 2);
    expect(next[0].qty).toBe(3);
  });
});
```

```tsx
// AddProductForm.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { vi, expect, test } from "vitest";
import { AddProductForm } from "./AddProductForm";

test("lỗi khi thiếu tên", async () => {
  const user = userEvent.setup();
  const onCreate = vi.fn();
  render(<AddProductForm onCreate={onCreate} />);
  await user.click(screen.getByRole("button", { name: /thêm/i }));
  expect(screen.getByRole("alert")).toBeInTheDocument();
  expect(onCreate).not.toHaveBeenCalled();
});
```
