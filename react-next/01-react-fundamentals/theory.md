# 01 — React fundamentals

## 1. React giải quyết gì?

UI web thay đổi liên tục theo dữ liệu (state). Tự `document.querySelector` + sửa DOM từng chỗ → dễ loạn khi app lớn.

**React:** mô tả UI = **hàm của state** (`UI = f(state)`). Khi state đổi, React tính lại phần UI cần cập nhật.

```text
State / Props  →  Component (render)  →  UI trên màn hình
       ↑                    │
       └──── event / fetch ─┘
```

---

## 2. Mental model (thuộc ý này)

1. **Component** = viên gạch UI (function trả về mô tả giao diện).  
2. **Props** = input từ ngoài (cha → con), read-only.  
3. **State** = dữ liệu nội bộ thay đổi theo thời gian.  
4. **Render** = gọi function component → tạo “mô tả UI” (React elements).  
5. **Commit** = React áp thay đổi cần thiết lên DOM thật.

Bạn ít đụng DOM trực tiếp; bạn đổi state → UI cập nhật.

---

## 3. Virtual DOM — hiểu đúng mức mid

Không cần thuộc thuật toán diff. Hiểu:

- Mỗi lần render, React tạo cây element mới (mô tả nhẹ).  
- So với lần trước → cập nhật DOM tối thiểu.  
- **Bạn tối ưu bằng cách:** state đúng chỗ, tránh render nặng không cần, `key` đúng list — không “ảo tưởng Virtual DOM = luôn nhanh”.

---

## 4. SPA vs MPA (bối cảnh trước Next)

| | SPA (React thuần Vite) | MPA / Server-rendered |
|--|------------------------|------------------------|
| Điều hướng | Client router, ít reload | Server trả HTML từng trang |
| SEO / first paint | Cần thêm SSR nếu cần | HTML sẵn |
| Data | Thường fetch từ API client | Có thể render sẵn từ server |

**Next.js** = React + routing + SSR/RSC/SSR hybrid — học sau khi vững React.

---

## 5. Ví dụ tối thiểu

```jsx
function Hello({ name }) {
  return <h1>Xin chào, {name}</h1>;
}

// Dùng:
<Hello name="Lan" />
```

`Hello` là component. `name` là prop. JSX trông như HTML nhưng là JavaScript (compile qua Babel/SWC).

---

## 6. Tooling bạn sẽ gặp

| Tool | Vai trò |
|------|---------|
| **Vite + React** | Học React thuần, nhanh |
| **Next.js** | App production: route, SSR, RSC |
| **TypeScript** | Type props/state — khuyến nghị dần |
| **ESLint** | Bắt sai hook deps, patterns xấu |

---

## 7. Declarative vs Imperative

**Imperative (DOM):**

```js
const el = document.getElementById("count");
el.textContent = String(n);
```

**Declarative (React):**

```jsx
return <span>{n}</span>;
```

Bạn mô tả *UI phải là gì*; React lo *làm thế nào cập nhật*.

---

## Checklist

- [ ] Giải thích UI = f(state)  
- [ ] Phân biệt props vs state (ý)  
- [ ] Biết vì sao ít đụng DOM trực tiếp  
- [ ] Biết SPA khác gì hướng Next/SSR  

→ [02 — JSX · Components · Props](../02-jsx-components-props/theory.md)
