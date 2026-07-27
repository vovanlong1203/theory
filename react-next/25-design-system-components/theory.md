# 25 — Design system & component library (shadcn / Radix)

> Mục tiêu: dùng được **headless + styled kit** (shadcn/ui, Radix) — không tự viết mọi Dialog/Select từ zero.

---

## 1. Tầng trong đầu

```text
Design tokens (màu, radius, type)
  → Primitives headless (Radix): a11y + behavior
  → Styled components (shadcn / team UI)
  → Product screens (MiniShop pages)
```

- **Headless:** logic + a11y, ít style (Radix Dialog, Dropdown).  
- **shadcn/ui:** copy component vào repo (sở hữu code), thường Radix + Tailwind.  
- **MUI / Chakra / Ant:** kit đầy đủ — chọn khi team đã dùng; đừng học cả 3.

---

## 2. Vì sao headless?

Modal/select tự code dễ sai **focus trap, Escape, aria**.  
Radix lo behavior; bạn lo look.

---

## 3. shadcn mindset (không phải npm package runtime điển hình)

```bash
npx shadcn@latest init
npx shadcn@latest add button dialog
```

→ File vào `components/ui/…` — bạn **sửa được**.  
Khác lib đóng: upgrade = merge code của bạn.

---

## 4. API component tốt (khi tự viết hoặc bọc)

```tsx
// Controlled khi cần sync URL/state ngoài
<Dialog open={open} onOpenChange={setOpen}>
  <DialogTrigger asChild>
    <Button>Mở</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogTitle>Xác nhận</DialogTitle>
    ...
  </DialogContent>
</Dialog>
```

Variant:

```tsx
<Button variant="secondary" size="sm">Hủy</Button>
```

---

## 5. Khi nào dùng kit / khi nào CSS Modules thuần?

| Tình huống | Chọn |
|------------|------|
| Nhiều Dialog, Dropdown, Tabs | Radix/shadcn |
| Landing đơn giản, vài card | CSS Modules đủ |
| Team đã Ant/MUI | Theo team — đừng chống |

---

## 6. Checklist

- [ ] Phân biệt headless vs full UI kit  
- [ ] Biết shadcn = code trong repo  
- [ ] Không tự invent modal accessible nếu có Radix  
- [ ] Tokens thống nhất với Figma  

→ [26 — Animation](../26-animation-basics/theory.md)
