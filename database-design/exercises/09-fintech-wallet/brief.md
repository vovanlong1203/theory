# Bài 09 — PayLite (Ví điện tử / chuyển tiền)

> Gần MoMo / chuyển khoản nội bộ ví: số dư, transfer, nhật ký giao dịch, chống double-spend.

**Độ khó:** ★★★★  
**Thời gian:** 2–3 giờ  
**Lý thuyết:** 06, 08, 09  

---

## Bối cảnh

Đây là bài **gần production fintech nhất**. Sai schema/transaction = mất tiền. Làm cẩn thận.

## Functional requirements

1. Mỗi user có 1 ví `wallets` (currency VND); `balance` >= 0.
2. `ledger_entries` / `transactions` append-only: mọi thay đổi số dư qua chứng từ.
3. Use cases:
   - Nạp tiền (top-up) — từ cổng giả lập, có `idempotency_key`
   - Chuyển tiền A → B: trừ A, cộng B **atomic**
   - Rút tiền (withdraw) pending → succeeded/failed
4. Mỗi transfer tạo được biên lai; user xem lịch sử (cursor phân trang).
5. Không bao giờ âm số dư.
6. Retry API không nhân đôi giao dịch.

## Mô hình kế toán (bạn chọn 1 và giải thích)

**A. Account + balance cache + double-entry ledger**  
Mỗi movement 2 dòng: debit account X / credit account Y.

**B. Đơn giản hơn:** `wallet_transactions` với `from_wallet`, `to_wallet`, `amount` + update 2 balance.

Với fintech thật, **A** được ưa hơn. Hãy cố làm A; nếu bí có thể B nhưng nêu hạn chế.

## Threats phải address

- Lost update khi 2 transfer cùng lúc từ 1 ví.
- Deadlock khi A→B và B→A đồng thời (lock order).
- Idempotency cho mọi API ghi tiền.
- Không update `balance` mà không có ledger row.

## Deliverables

- Schema đầy đủ
- Pseudo-transaction cho transfer
- Quy tắc lock (ORDER BY wallet_id)
- Ít nhất 1 invariant bạn sẽ viết test (ví dụ: sum ledger = balance)

## Đáp án

[`solution.md`](./solution.md)
