# Bài 09 — JWT auth + ownership

**★★★** · ~2 giờ · Lý thuyết 11

## Yêu cầu

1. Bảng/store `User` (Id, Email unique, PasswordHash, Role: `customer`|`admin`).  
2. `POST /auth/register`, `POST /auth/login` → trả JWT (claims: `sub`, email, role).  
3. Hash password bằng `PasswordHasher<T>` (Identity) hoặc BCrypt — **không** plain/SHA tự chế.  
4. Bảo vệ:  
   - `GET /me` → RequireAuthorization, trả user id từ token  
   - `DELETE /products/{id}` → policy `AdminOnly`  
   - `GET /orders/{id}` → chỉ owner hoặc admin (403 nếu không đủ quyền, 404 nếu không tồn tại — chọn 1 chiến lược và ghi rõ)  
5. `appsettings`: Jwt Issuer/Audience/Key/ExpiresMinutes; Key từ user-secrets hoặc env (không hardcode dài trong git).  
6. Demo curl: login → gọi `/me` với `Authorization: Bearer …`.  
7. `my-answer.md`: 401 vs 403; vì sao TTL access token nên ngắn.

## Acceptance

- [ ] Register/login chạy  
- [ ] Token sai → 401  
- [ ] Customer không xóa product → 403  
- [ ] Ownership trên order hoạt động  

[`solution.md`](./solution.md)
