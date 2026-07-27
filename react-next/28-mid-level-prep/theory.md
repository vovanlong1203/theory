# 28 — Lộ trình Mid Frontend (React + Next)

Mục tiêu: pass vòng FE mid khi JD ghi React/Next — **tự code** + giải thích trade-off.

Kèm: [HOC-TU-CODE](../../HOC-TU-CODE.md) · [Interview](../27-interview-qa/theory.md)

---

## 1. Mid FE khác junior

| Junior | Mid |
|--------|-----|
| Làm theo mock | Chia Server/Client đúng |
| useEffect fetch mọi thứ | RSC + Action khi hợp |
| CSS “vừa đẹp” | Responsive + a11y form |
| Tin UI ẩn nút | Auth check server |
| Không test | Vài test quan trọng |
| “Thêm memo” | Đo rồi mới tối ưu |

---

## 2. Checklist must-know (tick)

### React
- [ ] State immutability, controlled form  
- [ ] Effect + abort race  
- [ ] Lifting state / context vừa phải  

### Next
- [ ] App Router layout/page  
- [ ] RSC island + Server Action  
- [ ] loading / not-found / revalidate  

### UI
- [ ] Flex/Grid + mobile-first  
- [ ] Label/focus/alert  
- [ ] Đọc Figma token  

### Chất lượng
- [ ] Cookie session mindset  
- [ ] 3+ tests RTL/unit  
- [ ] next/image + dynamic import  

### Mở rộng (biết)
- [ ] i18n / Intl  
- [ ] PWA manifest ý  
- [ ] Radix/shadcn khi nào  
- [ ] CSS motion + reduced-motion  

---

## 3. Lịch 21 ngày (sau khi đọc theory)

| Ngày | Việc |
|------|------|
| 1–5 | Bài 00–06 + 11–12 (tự code) |
| 6–10 | Bài 07–10 Next + 13 Figma |
| 11–14 | Bài 14–17 a11y/auth/test/perf |
| 15–16 | Bài 18–20 i18n/shadcn/animation |
| 17–18 | Ôn interview mini 15 câu |
| 19–20 | Mock vòng 1–2 (dưới) |
| 21 | Làm lại 1 bài khó offline AI |

---

## 4. Mock 3 vòng

### Vòng 1 — React (45p)
Xây filter product + cart local; hỏi immutability, key, empty state.

### Vòng 2 — Next (45p)
Product detail RSC + AddToCart client + sketch Server Action create; hỏi `"use client"` đặt đâu.

### Vòng 3 — Chất lượng (45p)
Protected admin; a11y login; 1 test viết live; image/dynamic.

Rubric /20: chức năng 6 · đúng ranh giới 4 · a11y/auth 4 · giao tiếp trade-off 3 · test/perf 3.  
Pass tạm: ≥ 14 và không fail auth/a11y cơ bản.

---

## 5. Red flags

- `"use client"` mọi file  
- Mutate state  
- Fetch không abort  
- Chỉ validate client  
- Outline none không thay  
- Chase coverage / animation trước khi feature chạy  

---

## Curriculum FE đã khép

Xem [FRONTEND-SCOPE.md](../FRONTEND-SCOPE.md) — danh sách đủ / ngoài scope.
