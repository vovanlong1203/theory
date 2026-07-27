# 04 — Hooks cốt lõi

Hooks = hàm React cho phép function component có state và tính năng React khác. Chỉ học sâu những hook **dùng hàng ngày**.

---

## 1. Rules of Hooks (bắt buộc)

1. Chỉ gọi hook ở **top level** component/custom hook — không trong `if`, loop, nested function.  
2. Chỉ gọi từ **React function component** hoặc **custom hook** (`useXxx`).

```jsx
// SAI
if (open) {
  const [x, setX] = useState(0);
}
```

Lý do: React dựa vào **thứ tự gọi** hook giữa các lần render.

---

## 2. `useState` — đã học ở ch.03

Nhắc: giá trị khởi tạo lazy khi tính toán đắt:

```jsx
const [data, setData] = useState(() => createExpensiveInitial());
```

---

## 3. `useRef` — hộp giá trị không gây render

```jsx
const inputRef = useRef(null);

useEffect(() => {
  inputRef.current?.focus();
}, []);

return <input ref={inputRef} />;
```

Dùng khi:

- Trỏ DOM (focus, scroll, measure)  
- Giữ timer id / giá trị mutable **không** cần hiển thị  
- Giữ previous value  

```jsx
const countRef = useRef(0);
countRef.current += 1; // đổi không trigger render
```

**Khác state:** đổi `.current` không re-render.

---

## 4. `useContext` — tránh props drilling vừa phải

```jsx
const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Page />
    </ThemeContext.Provider>
  );
}

function ThemedButton() {
  const theme = useContext(ThemeContext);
  return <button className={theme}>OK</button>;
}
```

Khi nào dùng:

- Theme, locale, auth user hiện tại — data “global UI” ổn định vừa phải  

Khi nào **chưa**:

- Mọi state form/cart nhét context → re-render rộng, khó debug  
- Thay luôn server state phức tạp (cân nhắc thư viện sau)

---

## 5. Custom hook — tái sử dụng logic

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = () => setOn((v) => !v);
  return [on, toggle];
}

function Panel() {
  const [open, toggle] = useToggle(true);
  return (
    <div>
      <button type="button" onClick={toggle}>
        {open ? "Đóng" : "Mở"}
      </button>
      {open && <p>Nội dung</p>}
    </div>
  );
}
```

Tên bắt đầu `use…`. Không thêm “magic” — chỉ tách logic stateful dùng lại.

---

## 6. Hooks sẽ gặp thêm (biết tên, học đúng lúc)

| Hook | Khi cần |
|------|---------|
| `useEffect` | Side effect — **ch.06** |
| `useMemo` / `useCallback` | Tối ưu khi **đo được** re-render đắt — không default |
| `useReducer` | State máy trạng thái phức tạp / nhiều action |
| `useId` | id ổn định cho a11y label |
| `useDeferredValue` / `useTransition` | UI nặng, concurrent (React 18+) — sau khi vững nền |

**Mid rule:** đừng thêm `useMemo` mọi chỗ. Correctness trước, optimize sau.

---

## 7. Ví dụ — Auth context mỏng

```jsx
const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const login = async (email, password) => {
    const u = await apiLogin(email, password);
    setUser(u);
  };
  const logout = () => setUser(null);

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth outside provider");
  return ctx;
}
```

---

## Checklist

- [ ] Thuộc Rules of Hooks  
- [ ] Phân biệt `useState` vs `useRef`  
- [ ] Viết được Context nhỏ + `useAuth`  
- [ ] Biết chưa abuse `useMemo`  

→ [05 — Lists · Forms](../05-lists-forms/theory.md)
