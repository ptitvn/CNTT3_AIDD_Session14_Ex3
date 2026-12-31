# Bài 3: Nhật ký tái hiện, sửa và chống quay lại

- Họ tên: le trung dong
- Lớp: CNTT3
- Phiên bản Node (`node --version`): v22.18.0

Mức AI: AI-0 (không hỏi agent ở cả bốn bước).

Mỗi bước một dòng. Cột "Lệnh" ghi lệnh đã chạy (trong dấu backtick); cột cuối chép kết quả đọc được (dòng tổng kết, số tiền, dòng lỗi).

| Bước | Việc đã làm | Lệnh | Kết quả đọc được |
|---|---|---|---|
| 1. Giả thuyết | Chạy báo cáo 14/12–15/12 và khoảng có đơn trả sáng 17/12 (`2026-12-17 08:00:00`), đọc `src/routes/report.js`. Giả thuyết: `src/routes/report.js:15` truyền chuỗi `to` (`YYYY-MM-DD`) vào `returned_at <= ?` trong khi `returned_at` có dạng `YYYY-MM-DD HH:MM:SS`, nên so sánh chuỗi làm mất mọi đơn trả trong ngày cuối (cả sáng lẫn tối). | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` và `node scripts/try-api.js GET "/reports/revenue?from=2026-12-16&to=2026-12-17"` | 14/12–15/12 ra `order_count: 2`, `total_amount: 156000` (`156.000đ`, thiếu đơn 8 và 9); 16/12–17/12 ra `order_count: 0`, `total_amount: 0` (`0đ`, thiếu cả đơn 10 trả lúc `08:00:00`). |
| 2. Tái hiện | Chép khung test sang `test/revenue-last-day.test.js`, điền khoảng `2026-12-14`..`2026-12-15`, kỳ vọng đếm tay đơn `[6, 7, 8, 9]` và `382000`, kiểm đỏ đúng lý do rồi commit `ce1fa1c`. | `node ../check.mjs red test/revenue-last-day.test.js` | `tests 1, pass 0, fail 1, skipped 0, todo 0`; `Dòng lỗi: AssertionError`; `Lý do: kết quả khác kết quả mong đợi: lỗi hiện ra. Đỏ đúng lý do.` |
| 3. Sửa đúng gốc | Sửa 1 dòng tại `src/routes/report.js:15` từ `.all(from, to)` thành ``.all(from, `${to} 23:59:59`)``, kiểm tra `git diff --stat` và chạy `npm test`. | `npm test` và `git diff --stat` | `tests 10, pass 10, fail 0`; `src/routes/report.js` đổi 1 dòng (`1 insertion(+), 1 deletion(-)`); gọi lại 14/12–15/12 ra `order_count: 4`, `total_amount: 382000` (`382.000đ`). |
| 4. Chống quay lại | Cất tạm bản sửa bằng `git stash`, chạy test tái hiện (phải đỏ), sau đó `git stash pop` lấy lại bản sửa và chạy lại (phải xanh), rồi commit `44ed13a`. | `git stash push -- src/routes/report.js` ; `node --test test/revenue-last-day.test.js` ; `git stash pop` ; `node --test test/revenue-last-day.test.js` | Khi cất bản sửa: đỏ (`tests 1, pass 0, fail 1`, `AssertionError`, actual `[6, 7]`). Khi lấy lại bản sửa: xanh (`tests 1, pass 1, fail 0`). |

- Lời đoán "giờ quốc tế" của anh thợ đúng hay sai, lệnh nào cho thấy: Sai — lệnh `node scripts/try-api.js GET "/reports/revenue?from=2026-12-16&to=2026-12-17"` cho thấy đơn 10 trả lúc `2026-12-17 08:00:00` (tức `01:00:00` UTC cùng ngày `2026-12-17`, không bị lệch sang ngày hôm sau) vẫn bị loại và báo cáo trả `order_count: 0`, `total_amount: 0`, chứng tỏ lỗi do so sánh chuỗi `returned_at <= 'YYYY-MM-DD'`.
- Mã hai commit của em (`git log --oneline -2`): `44ed13a Sửa lỗi: bao gồm đến 23:59:59 của ngày cuối trong báo cáo doanh thu` ; `ce1fa1c Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối`
