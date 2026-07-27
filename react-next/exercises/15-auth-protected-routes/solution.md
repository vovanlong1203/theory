# Đáp án gợi ý — 15

```tsx
// app/login/actions.ts
"use server";
import { cookies } from "next/headers";
import { redirect } from "next/navigation";

export async function login(formData: FormData) {
  const email = String(formData.get("email") ?? "");
  const password = String(formData.get("password") ?? "");
  if (email !== "admin@test.com" || password !== "password") {
    return { ok: false as const, error: "Sai thông tin" };
  }
  const jar = await cookies();
  jar.set("session", "admin", {
    httpOnly: true,
    path: "/",
    sameSite: "lax",
  });
  redirect("/admin");
}

export async function logout() {
  const jar = await cookies();
  jar.delete("session");
  redirect("/login");
}

export async function requireAdmin() {
  const jar = await cookies();
  const session = jar.get("session")?.value;
  if (session !== "admin") return null;
  return { role: "admin" as const };
}
```

```tsx
// app/admin/layout.tsx
import { redirect } from "next/navigation";
import { requireAdmin } from "../login/actions";

export default async function AdminLayout({ children }: { children: React.ReactNode }) {
  const session = await requireAdmin();
  if (!session) redirect("/login");
  return (
    <div>
      <p>Admin area</p>
      {children}
    </div>
  );
}
```

Mọi mutation admin: gọi `requireAdmin()` trước khi ghi DB.
