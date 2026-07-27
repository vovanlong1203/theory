# 19 — Auth patterns với Next.js (App Router)

> Mục tiêu: biết **session nằm đâu**, **route nào bảo vệ thế nào**, không tự viết OAuth từ zero.

---

## 1. Các mảnh của auth

| Mảnh | Việc |
|------|------|
| **Credentials / OAuth** | User chứng minh danh tính |
| **Session** | Server nhớ “đang là ai” sau login |
| **Authorization** | User được làm gì (role/permission) |
| **UI** | Login form, redirect, ẩn nav admin |

Mid implement thường dùng thư viện: **Auth.js (NextAuth)**, Clerk, Supabase Auth, Lucia…  
Bạn cần hiểu **luồng**, không cần reinvent crypto.

---

## 2. Session ở đâu?

| Cách | Ý | Ghi chú |
|------|---|---------|
| **HTTP-only cookie session** | Browser gửi cookie mỗi request; JS không đọc được token | Phổ biến, chống XSS lấy token |
| **JWT trong cookie** | Tương tự, payload signed | Cần hết hạn / rotate |
| **localStorage token** | Client gắn `Authorization` header | Dễ XSS hơn — tránh cho web Next nếu có cookie option |

Với App Router: ưu tiên **cookie HTTP-only** + kiểm tra session trên **Server Component / Server Action / middleware**.

---

## 3. Luồng login đơn giản (tưởng tượng)

```text
POST login (Server Action hoặc route handler)
  → verify password hash (DB)
  → tạo session row / JWT
  → Set-Cookie HttpOnly Secure SameSite
  → redirect /
```

```text
Mỗi request tới /admin
  → đọc cookie → validate session
  → không OK → redirect /login
```

---

## 4. Bảo vệ route — 3 lớp (biết dùng)

### A. `middleware.ts` (gate mỏng)

```ts
// ý tưởng — chi tiết tùy lib
export function middleware(request: NextRequest) {
  const session = request.cookies.get("session");
  if (!session && request.nextUrl.pathname.startsWith("/admin")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
}
```

Middleware: **nhanh, không query DB nặng** nếu tránh được. Chỉ check cookie tồn tại / JWT verify nhẹ.

### B. Server Layout / Page

```tsx
// app/admin/layout.tsx
import { redirect } from "next/navigation";
import { getSession } from "@/lib/auth";

export default async function AdminLayout({ children }) {
  const session = await getSession(); // đọc cookie + DB/JWT
  if (!session) redirect("/login");
  if (session.role !== "admin") redirect("/");
  return <>{children}</>;
}
```

Đây là chỗ **đáng tin** hơn chỉ dựa UI ẩn nút.

### C. Client UI

Ẩn link “Admin” nếu chưa login — **chỉ UX**. Không phải security.

---

## 5. Server Action phải check auth lại

```tsx
"use server";

export async function deleteProduct(id: string) {
  const session = await getSession();
  if (!session || session.role !== "admin") {
    throw new Error("Unauthorized");
  }
  // delete...
}
```

Không tin “user đã vào được trang admin” là đủ — Action gọi thẳng vẫn phải chặn.

---

## 6. `getSession` mental model

```ts
// lib/auth.ts — pseudo
export async function getSession() {
  const token = cookies().get("session")?.value;
  if (!token) return null;
  return verifyAndLoadUser(token); // hoặc gọi Auth.js auth()
}
```

Trong Next 15 API `cookies()` có thể async — theo docs version bạn dùng.

---

## 7. Logout

```text
Server Action → xóa session DB + Clear-Cookie → redirect /login
```

---

## 8. Nối database-design

- Bảng `users` (email unique, password_hash)  
- Optional `sessions (id, user_id, expires_at)`  
- Không lưu plaintext password  
- Soft delete user ≠ xóa order history  

---

## 9. Checklist mid

- [ ] Phân biệt session cookie vs localStorage  
- [ ] Protected layout `redirect`  
- [ ] Server Action check auth  
- [ ] UI ẩn nút ≠ bảo mật  
- [ ] Biết chọn 1 lib auth thay vì tự OAuth  

## Không cần ngay

- Tự implement OAuth2/OIDC đầy đủ  
- RBAC 20 role phức tạp  
- SSO enterprise  

→ [20 — Testing basics](../20-testing-basics/theory.md)
