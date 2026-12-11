# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (hội thoại phân tích, Claude Code) | Dán nguyên đề "S05 Bài 10 – Gỡ một hội thoại làm ba việc" và `ex10/docs/chat-log.md`. | `phan-tich.md`: tách 3 việc (A tìm lịch, B đếm lịch theo phòng, C đổi tiêu đề) kèm điều đã chốt theo từng dòng log; so sánh 3 cách tổ chức theo 4 tiêu chí; chọn "mỗi việc một hội thoại + handoff"; viết lời giao cho A, B, C. `app/docs/handoff.md` cho cả ba việc. | Dò lại từng dòng log 1–10: mọi yêu cầu (kể cả dòng 7, 8 chen giữa việc khác) đều về đúng việc; hai yêu cầu của chị Linh (dòng 4, 8) có trong handoff. Kiểm số đếm mẫu ghi trong "Cách kiểm" việc B bằng dữ liệu seed (14/12: Sen 1, Trúc 1, Mai 0). |
| 2 (hội thoại mới – Việc A) | "Dự án ở thư mục D:\ADV\SS05\submission\TenLop_AIDD_Session05_Ex10\app (đã npm install). Đọc `docs/handoff.md`, làm **Việc A – Tìm lịch** đúng các điều đã chốt trong đó. Chỉ sửa giao diện màn "Lịch của tôi", không đụng server và không làm việc B, C. Kiểm theo mục "Cách kiểm" của việc A, `npm run build` sạch, rồi báo lại từng điều đã chốt đã kiểm thế nào. Không commit." (kèm một câu cách chạy app và tắt tiến trình) | Thêm `searchText`, `visibleBookings`, ô `type="search"`, câu "Không tìm thấy lịch phù hợp"; 4 dòng CSS. Báo đã kiểm trên trình duyệt từng điều; không bấm hủy thật. | Đọc diff (chỉ 2 file, không đụng server, không làm B/C); tự kiểm lại trên giao diện với dữ liệu sạch (`ex10-A1` → `A6`), gồm **hủy thật khi đang lọc**; build sạch; commit riêng. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: agent ghi lại toàn bộ `MyBookings.jsx` và `styles.css` với xuống dòng **CRLF**, nên `git diff` hiện cả 235 dòng bị thay – commit "riêng một việc" sẽ không đọc/kiểm được, trái với quy tắc "mỗi việc phải kiểm và commit riêng được". Ngoài ra agent chưa kiểm "hủy khi đang lọc" thật (chỉ mở hộp xác nhận) và tự thêm `trim()` – điều handoff không chốt.
- Phát hiện bằng cách nào: `git diff` trước khi commit thấy cả file bị đổi; `file src/MyBookings.jsx` báo "with CRLF line terminators".
- Đã xử lý và kiểm lại ra sao: đổi lại về LF → diff còn 21 + 4 dòng đúng thay đổi thật; tự hủy "Demo cho khách" khi đang lọc `demo` và xem `show:bookings` (id 2 có `cancelled_at`). Giữ `trim()` (hợp lý, không trái điều đã chốt) và ghi nó vào mục "Đã làm" của handoff để hội thoại sau biết.

> Ghi chú: các lời giao ở trên chép nguyên văn nên còn đường dẫn `TenLop_AIDD_Session05_...`; khi nộp, thư mục được đổi tên thành `CNTT1_AIDD_Session05_Ex10`.
