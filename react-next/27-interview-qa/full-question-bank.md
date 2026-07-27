# Ngân hàng PV Frontend Mid — React · Next · CSS · Auth

> ~100 ý hỏi + đáp ngắn. Ôn theo cụm. Tự trả lời to trước khi đọc **Đ.**

Liên quan: [theory.md](./theory.md) · [Mid prep](../28-mid-level-prep/theory.md)

---

## A. React nền (1–20)

**A1.** UI = f(state) nghĩa là gì?  
**Đ:** UI suy ra từ state/props; đổi state → render lại.

**A2.** SPA vs MPA?  
**Đ:** SPA điều hướng client; MPA server trả HTML từng trang. Next hybrid.

**A3.** Fragment `<>` để làm gì?  
**Đ:** Bọc nhiều node không thêm DOM.

**A4.** `className` không phải `class`?  
**Đ:** `class` là keyword JS; JSX dùng `className`.

**A5.** Children prop?  
**Đ:** Nội dung giữa thẻ mở/đóng — composition.

**A6.** Default props / destructure default?  
**Đ:** `function B({ tone = "info" })`.

**A7.** Functional setState khi nào?  
**Đ:** Khi dựa giá trị trước: `setN(n => n+1)`.

**A8.** Batching?  
**Đ:** React 18 gộp nhiều setState trong event → một render.

**A9.** Derived state anti-pattern?  
**Đ:** Không copy props vào state rồi sync effect; tính lúc render hoặc `key` reset.

**A10.** Custom hook quy tắc tên?  
**Đ:** Bắt đầu `use`; chỉ gọi hook khác/top level.

**A11.** useReducer khi nào?  
**Đ:** Nhiều action / state machine phức tạp.

**A12.** Strict Mode double effect?  
**Đ:** Dev mount-unmount-mount bắt thiếu cleanup.

**A13.** Portal?  
**Đ:** Render ngoài DOM parent (modal) — biết tên.

**A14.** Error boundary?  
**Đ:** Bắt lỗi render subtree; Next có `error.tsx`.

**A15.** Hydration mismatch?  
**Đ:** HTML server ≠ client lần đầu — tránh `Date.now()` random trong render SSR.

**A16.** React 19 / compiler — nói gì nếu hỏi?  
**Đ:** Biết đang có hướng optimize tự động; không bịa chi tiết — nói theo docs team dùng.

**A17.** Composition vs inheritance?  
**Đ:** React ưu composition (`children`, slots).

**A18.** Presentational vs container?  
**Đ:** UI nhận data vs nơi fetch; Next: page server ≈ container.

**A19.** Prop drilling giải thế nào?  
**Đ:** Composition, context vừa phải, không Redux ngay.

**A20.** Tại sao keys phải ổn định giữa render?  
**Đ:** Sai key → remount mất state input.

---

## B. Hooks & data client (21–35)

**B1.** deps `[]` nghĩa?  
**Đ:** Chạy sau mount (Strict Mode có thể 2 lần dev).

**B2.** Thiếu dependency?  
**Đ:** Stale closure — giá trị cũ.

**B3.** Object trong deps?  
**Đ:** Reference mới mỗi render → effect chạy luôn.

**B4.** AbortController?  
**Đ:** Hủy fetch khi unmount/đổi id.

**B5.** localStorage sync?  
**Đ:** Init lazy `useState(()=>…)`; effect ghi khi đổi — cẩn thận SSR.

**B6.** React Query staleTime?  
**Đ:** Thời gian data còn “tươi” không refetch nền.

**B7.** invalidateQueries?  
**Đ:** Đánh dấu stale → refetch query liên quan sau mutation.

**B8.** Optimistic update?  
**Đ:** Đổi UI trước; lỗi thì rollback — biết ý.

**B9.** SWR vs TanStack — cần thuộc không?  
**Đ:** Cùng họ client cache; nói được 1 tool team dùng là đủ.

**B10.** Khi nào giữ useEffect fetch?  
**Đ:** Đơn giản / học; phức tạp → lib hoặc RSC.

**B11.** useTransition?  
**Đ:** Đánh dấu update không khẩn — giữ UI responsive (biết tên).

**B12.** useDeferredValue?  
**Đ:** Trì hoãn giá trị đắt khi gõ search.

**B13.** Suspense data client?  
**Đ:** Pattern mới/lib; Next hay Suspense server.

**B14.** Event handler async setState sau unmount?  
**Đ:** Flag/abort — tránh warning/leak logic.

**B15.** Debounce search?  
**Đ:** Delay gọi API khi gõ — timeout + cleanup.

---

## C. Next App Router (36–55)

**C1.** `page.tsx` vs `layout.tsx`?  
**Đ:** Page = UI route; layout = khung dùng chung, nested.

**C2.** Dynamic `[id]`?  
**Đ:** Segment param từ URL.

**C3.** `notFound()`?  
**Đ:** Kích hoạt UI 404.

**C4.** Route groups `(shop)`?  
**Đ:** Tổ chức file, không vào URL.

**C5.** `route.ts`?  
**Đ:** HTTP handlers API.

**C6.** Middleware dùng cho?  
**Đ:** Auth gate mỏng, locale, redirect — không DB nặng.

**C7.** `revalidatePath` vs `revalidateTag`?  
**Đ:** Làm mới theo path vs theo tag fetch.

**C8.** `redirect` trong Server Action?  
**Đ:** Điều hướng sau mutation thành công.

**C9.** Truyền function server → client?  
**Đ:** Chỉ Server Actions (serializable reference), không hàm tùy ý.

**C10.** Cookies trong Server Component?  
**Đ:** Đọc qua `cookies()` API — dynamic.

**C11.** `generateMetadata`?  
**Đ:** SEO title/description động.

**C12.** Parallel routes / intercepting — cần sâu?  
**Đ:** Biết tồn tại; học khi làm modal route.

**C13.** Edge runtime?  
**Đ:** Chạy edge — hạn chế API; biết khi deploy.

**C14.** Env `NEXT_PUBLIC_`?  
**Đ:** Lộ ra client; secrets không prefix.

**C15.** Image remote config?  
**Đ:** Whitelist domain trong next.config.

**C16.** Font `next/font`?  
**Đ:** Tối ưu load font, giảm CLS.

**C17.** Static export?  
**Đ:** Xuất static — mất nhiều server features.

**C18.** Pages Router `getServerSideProps` vs App?  
**Đ:** Legacy data API; App dùng async RSC/fetch.

**C19.** Streaming benefit?  
**Đ:** Gửi HTML sớm, phần chậm suspense sau.

**C20.** Partial prerender — nếu hỏi?  
**Đ:** Hướng kết hợp static+dynamic; nói mức cao, không bịa.

---

## D. CSS · Responsive · Figma (56–70)

**D1.** box-sizing border-box?  
**Đ:** width gồm padding+border.

**D2.** rem vs px?  
**Đ:** rem theo root — scale/a11y; px cố định nhỏ.

**D3.** gap vs margin?  
**Đ:** gap giữa flex/grid children sạch hơn.

**D4.** min-width 0 trong flex?  
**Đ:** Cho phép truncate/tránh tràn.

**D5.** auto-fill minmax?  
**Đ:** Grid tự số cột theo bề rộng.

**D6.** Mobile-first media?  
**Đ:** `min-width` breakpoints.

**D7.** Viewport meta?  
**Đ:** `width=device-width, initial-scale=1`.

**D8.** CSS Modules lợi?  
**Đ:** Scope local, tránh đụng class.

**D9.** Tailwind lợi/hại?  
**Đ:** Nhanh; class dài; cần kỷ luật.

**D10.** Figma Auto Layout ≈?  
**Đ:** Flex + gap + padding.

**D11.** Token?  
**Đ:** Biến màu/spacing dùng chung design-dev.

**D12.** object-fit cover?  
**Đ:** Ảnh fill khung cắt đều.

**D13.** Clamp font?  
**Đ:** `clamp(min, pref, max)` responsive type — biết tên.

**D14.** Container queries?  
**Đ:** Responsive theo container — sau media viewport.

**D15.** z-index stacking?  
**Đ:** Context chồng lớp — cẩn thận modal.

---

## E. A11y · Auth · Test · Perf · i18n · PWA (71–95)

**E1.** Semantic before ARIA?  
**Đ:** Đúng thẻ HTML trước; ARIA bổ sung.

**E2.** aria-invalid?  
**Đ:** Báo field lỗi cho AT.

**E3.** role=alert?  
**Đ:** Đọc thông báo lỗi mới.

**E4.** alt rỗng?  
**Đ:** Ảnh trang trí `alt=""`.

**E5.** Skip link?  
**Đ:** Nhảy tới main content.

**E6.** HttpOnly?  
**Đ:** JS không đọc cookie — giảm rủi XSS lấy session.

**E7.** SameSite cookie?  
**Đ:** Giảm CSRF gửi kèm cross-site.

**E8.** CSRF với cookie session?  
**Đ:** Token / SameSite / kiểm origin — biết có rủi.

**E9.** RBAC?  
**Đ:** Role → permission; check server.

**E10.** RTL query ưu tiên?  
**Đ:** getByRole → label → text.

**E11.** userEvent vs fireEvent?  
**Đ:** userEvent gần user thật hơn.

**E12.** E2E vs unit?  
**Đ:** E2E luồng thật; unit nhanh hẹp.

**E13.** LCP?  
**Đ:** Largest Contentful Paint — ảnh hero ảnh hưởng.

**E14.** CLS?  
**Đ:** Nhảy layout — cần size ảnh/font.

**E15.** dynamic import ssr:false?  
**Đ:** Chỉ client; dùng khi lib không SSR được.

**E16.** i18n key?  
**Đ:** `cart.add` thay hardcode string.

**E17.** Intl currency?  
**Đ:** NumberFormat theo locale.

**E18.** PWA manifest?  
**Đ:** metadata cài app: icon, display, start_url.

**E19.** SW cache API user?  
**Đ:** Thường tránh / network-only.

**E20.** prefers-reduced-motion?  
**Đ:** Tắt/giảm animation.

**E21.** Radix vs MUI?  
**Đ:** Headless vs full kit styled.

**E22.** shadcn sở hữu code?  
**Đ:** Component copy vào repo, sửa trực tiếp.

**E23.** Double submit form?  
**Đ:** pending disable + server idempotency.

**E24.** XSS trong React?  
**Đ:** Mặc định escape text; tránh `dangerouslySetInnerHTML` với user input.

**E25.** CORS liên quan FE?  
**Đ:** Browser chặn call cross-origin; API phải cho phép — biết khi debug.

---

## F. Tình huống (96–105)

**F1.** Cart mất khi F5?  
**Đ:** Chỉ state memory — cần localStorage/cookie/server.

**F2.** Mở 2 tab thêm giỏ lệch?  
**Đ:** Đồng bộ storage event hoặc server cart.

**F3.** SEO product?  
**Đ:** RSC/SSR metadata; không chỉ client fetch.

**F4.** Modal focus kẹt?  
**Đ:** Focus trap — dùng Radix Dialog.

**F5.** List 10k row chậm?  
**Đ:** Pagination/virtualize; không render hết.

**F6.** Flash wrong theme?  
**Đ:** Script sớm / cookie theme trước paint.

**F7.** Server Action chậm?  
**Đ:** Pending UI; không block cả trang nếu có thể.

**F8.** Hydration error random id?  
**Đ:** `useId` hoặc generate chỉ client trong effect.

**F9.** Design Figma absolute layers?  
**Đ:** Xấp xỉ flex/grid; hỏi designer.

**F10.** Chọn Vite SPA hay Next?  
**Đ:** Dashboard nội bộ → Vite có thể đủ; SEO/full-stack → Next.

---

## Mini mock 15 câu (ưu tiên)

1. Props vs state  
2. Mutate state  
3. useEffect cleanup  
4. key list  
5. RSC vs client  
6. Island pattern  
7. Server Action + revalidate  
8. Fetch race  
9. Cookie session vs localStorage  
10. Flex vs Grid  
11. Mobile-first  
12. Label a11y  
13. next/image  
14. RTL getByRole  
15. Whiteboard: product list + detail Next  

Làm trôi chảy 15 câu trên = cover phần lớn vòng FE mid.
