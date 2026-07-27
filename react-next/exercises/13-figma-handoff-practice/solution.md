# Đáp án gợi ý — 13 (checklist đối chiếu)

Không có một Figma chung — tự chấm bằng checklist:

## Token

- [ ] Đã ghi hex màu chính + gap + radius trước khi style lan man  
- [ ] Dùng CSS variables hoặc scale Tailwind nhất quán  

## Cấu trúc

- [ ] JSX phản ánh Auto Layout (flex hàng / cột / grid)  
- [ ] Không gộp mọi thứ một `<div>` phẳng khó responsive  

## Độ trung thực

| Mức | Đạt mid? |
|-----|----------|
| Hierarchy + spacing nhịp 4/8 gần đúng | Đạt |
| Lệch 2–4px vài chỗ | Chấp nhận |
| Vỡ mobile / font không đọc được | Chưa đạt |
| Pixel-perfect 100% | Bonus, không bắt buộc |

## Chỗ hay “khó map”

- Line-height / letter-spacing Figma vs browser  
- Absolute layer trang trí → CSS `position` hoặc bỏ bớt  
- Gradient/shadow phức tạp → xấp xỉ đơn giản hơn OK cho MVP  

## Bài học mẫu (3 dòng)

1. Đo gap/padding trước, đừng đoán.  
2. Auto Layout ≈ flex + gap.  
3. Hỏi designer khi thiếu empty/loading state.
