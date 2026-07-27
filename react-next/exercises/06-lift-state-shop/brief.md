# Bài 06 — Shop: lift state + composition

**Lý thuyết:** 07 · **~90 phút**

## Yêu cầu — dựng MiniShop React thuần

```text
ShopApp
├── Header (hiện số món trong giỏ)
├── ProductGrid → ProductCard (qty local + Thêm)
├── CartDrawer (list, xóa, tổng)
└── (optional) Modal xác nhận xóa — children composition
```

1. `cart` state **chỉ** ở `ShopApp` (hoặc gần nhất).
2. `Header` + `CartDrawer` + `ProductGrid` nhận props/callbacks — không duplicate cart state.
3. Optional: `ThemeContext` chỉ cho theme `light|dark` (không nhét cart vào context).
4. Tách component file rõ ràng.

## Acceptance

- [ ] Một nguồn sự thật cho cart  
- [ ] Header cập nhật khi thêm/xóa  
- [ ] Không Context cho cart (trừ khi biện minh được)  

## Đáp án

[`solution.md`](./solution.md)
