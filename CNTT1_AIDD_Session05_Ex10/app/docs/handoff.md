# Bàn giao: ba việc tách từ hội thoại của Nam

Nguồn: `../input-docs/chat-log.md`. Các yêu cầu của chị Linh trong log **vẫn có hiệu lực**.
Mỗi việc làm trong **một hội thoại riêng**, kiểm và **commit riêng**. Không làm lẫn việc khác.

## Mục tiêu

Làm lại ba việc Nam bỏ dở trên `starter-booking-app`, mỗi việc kiểm được và commit được độc lập.

## Trạng thái

| Việc | Trạng thái |
|---|---|
| A. Tìm lịch ở "Lịch của tôi" | **Xong 11/12/2026**, đã kiểm trên giao diện, commit riêng "Ex10 viec A" (`evidence/ex10-A1…A6`) |
| B. Đếm lịch theo phòng ở "Phòng họp" | Chưa làm |
| C. Đổi tiêu đề màn Đặt phòng | Chưa làm |

---

## Việc A – Tìm lịch ở màn "Lịch của tôi"

**Đã chốt**
- Ô tìm theo **nội dung** (cột `title`) của lịch.
- **Lọc ngay khi gõ**, không cần bấm nút.
- **Không phân biệt chữ hoa, chữ thường** ("HỌP" tìm ra "Họp nhóm tuần"). Giữ nguyên dấu tiếng Việt.
- Không có lịch nào khớp → hiện đúng câu **"Không tìm thấy lịch phù hợp"** (chị Linh).
- Ô trống → hiện tất cả lịch như cũ. Người chưa có lịch nào vẫn thấy màn trống cũ, không thấy câu trên.

**Đã làm**: ô `type="search"` trên danh sách, lọc `title` bằng `normalize('NFC').toLowerCase()`, bỏ khoảng trắng đầu/cuối; ô chỉ hiện khi người dùng có ít nhất một lịch.

**Phạm vi**: chỉ `src/MyBookings.jsx` (và `src/styles.css` nếu cần). Không sửa server.

**Cách kiểm**
1. `npm run build` sạch.
2. Mở "Lịch của tôi" (dữ liệu mẫu: Nam có "Họp nhóm tuần", "Demo cho khách").
3. Gõ `họp` → chỉ còn "Họp nhóm tuần". Gõ `HỌP` → kết quả giống hệt.
4. Gõ `xyz` → hiện "Không tìm thấy lịch phù hợp".
5. Xóa ô → hiện lại đủ 2 lịch. Hủy/đổi giờ vẫn chạy khi đang lọc.

## Việc B – Đếm lịch theo phòng ở màn "Phòng họp"

**Đã chốt**
- Màn "Phòng họp" có ô chọn ngày; mỗi thẻ phòng hiện **số lịch của phòng đó trong ngày đã chọn**.
- **Ngày mặc định: 14/12/2026** (`2026-12-14`) (chị Linh).
- **Lịch đã hủy không được đếm** (`cancelled_at IS NULL`) (chị Linh). Lịch cũ của một lần đổi giờ cũng là lịch đã hủy → không đếm.
- Đếm ở server: `GET /api/rooms?date=YYYY-MM-DD` trả thêm `bookingCount` cho mỗi phòng (phòng không có lịch → 0). Không truyền `date` → vẫn trả như cũ.
- Hội thoại cũ có sửa dở `server/index.js` nhưng không còn; làm lại từ code hiện tại.

**Cách kiểm** (dữ liệu mẫu ngày 14/12: Phòng Sen 1, Phòng Trúc 1, Phòng Mai 0)
1. `curl "localhost:5191/api/rooms?date=2026-12-14"` → Sen 1, Trúc 1, Mai 0.
2. Mở màn Phòng họp → ô ngày là 14/12/2026, số trên thẻ khớp bước 1.
3. Hủy "Họp nhóm tuần" (Phòng Sen) → `npm run show:bookings` dòng 1 có `cancelled_at` → Phòng Sen còn 0.
4. Đổi giờ một lịch → số đếm không tăng (dòng cũ đã hủy không đếm).
5. Chọn 15/12/2026 → Phòng Mai 1, còn lại 0.

## Việc C – Đổi tiêu đề màn Đặt phòng

**Đã chốt**
- Tiêu đề (`<h1>`) của màn Đặt phòng đổi thành **"Đặt phòng mới"** (hiện là "Đặt phòng họp", trong `TITLES.book` ở `src/main.jsx`).
- Nút điều hướng "Đặt phòng" **giữ nguyên** (Nam chỉ nói tiêu đề). Nếu cần đổi cả nút → hỏi Nam trước.

**Cách kiểm**: bấm "Đặt phòng" → tiêu đề "Đặt phòng mới"; hai màn còn lại không đổi tiêu đề.

## Bước tiếp

Việc A đã xong. Mở hội thoại mới cho **C** rồi **B** theo lời giao trong `../phan-tich.md` mục 3.
Xong mỗi việc: kiểm theo "Cách kiểm", commit riêng, cập nhật bảng "Trạng thái" ở trên.
