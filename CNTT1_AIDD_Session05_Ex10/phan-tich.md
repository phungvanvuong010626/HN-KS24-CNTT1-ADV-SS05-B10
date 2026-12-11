# Ex10 – Gỡ một hội thoại làm ba việc

Đầu vào: `input-docs/chat-log.md` (hội thoại dài của Nam, chưa commit). Làm lại trên `starter-booking-app` (thư mục `app/`).

## 1. Tách ra: có những việc nào, mỗi việc đã chốt điều gì

| Việc | Nội dung | Đã chốt (dòng trong log) | Còn mở / tự quyết định | File chạm vào |
|---|---|---|---|---|
| **A. Tìm lịch** | Ô tìm theo nội dung ở màn "Lịch của tôi" | Tìm theo **nội dung** (title) (1); **lọc ngay khi gõ** (2); **không phân biệt hoa/thường** (7); không có kết quả → hiện đúng chữ **"Không tìm thấy lịch phù hợp"** (8 – chị Linh) | Agent cũ báo "đã thêm" nhưng **Nam chưa mở web xem** (2) → coi như chưa xong. Có bỏ dấu tiếng Việt không? → không chốt, giữ nguyên dấu (chỉ bỏ hoa/thường). Ô trống → hiện tất cả. | `src/MyBookings.jsx`, `src/styles.css` |
| **B. Đếm lịch theo phòng** | Màn "Phòng họp" hiện số lịch của mỗi phòng trong một ngày chọn được | Có ô chọn ngày (3); **lịch đã hủy không đếm** (4 – chị Linh); **ngày mặc định 14/12/2026** (4 – chị Linh) | Agent cũ "đang sửa `server/index.js`" (5) → dở dang, không rõ sửa gì. Đếm ở server (API mới) hay client? → chốt đếm ở server (giống ý dòng 5), lọc `cancelled_at IS NULL`. | `server/index.js`, `src/Rooms.jsx`, `src/styles.css` |
| **C. Đổi tiêu đề** | Tiêu đề màn Đặt phòng thành "Đặt phòng mới" | Chữ chính xác: **"Đặt phòng mới"** (6) | Chỉ đổi tiêu đề `<h1>` của màn; nút điều hướng "Đặt phòng" giữ nguyên (Nam chỉ nói "tiêu đề"). | `src/main.jsx` |

Ba việc **độc lập** nhau: không dùng chung dữ liệu mới, chỉ A và B cùng chạm `styles.css` (thêm class khác nhau).

Lý do agent cũ hỏi "Bạn muốn làm tiếp phần nào?" (10): ba việc đan nhau trong một hội thoại, không việc nào được kiểm hay commit, nên "làm tiếp" không trỏ tới việc nào.

## 2. Các cách tổ chức hội thoại

**Cách 1 – Một hội thoại dài, làm cả ba (như Nam đã làm).**
**Cách 2 – Mỗi việc một hội thoại mới**, nối bằng `docs/handoff.md`; mỗi việc xong thì kiểm và commit riêng rồi mới mở hội thoại sau.
**Cách 3 – Một hội thoại nhưng làm tuần tự**: xong việc nào kiểm + commit việc đó rồi mới nói việc tiếp theo trong cùng hội thoại.

| Tiêu chí | Cách 1: một hội thoại, đan xen | Cách 2: mỗi việc một hội thoại + handoff | Cách 3: một hội thoại, tuần tự + commit từng việc |
|---|---|---|---|
| Dễ kiểm | Kém: không biết việc nào xong, diff trộn lẫn | **Tốt**: mỗi hội thoại có "cách kiểm" riêng, một commit = một việc | Khá: có commit riêng, nhưng ngữ cảnh dài dễ làm agent "nhớ nhầm" đã kiểm |
| Dễ bỏ một việc | Rất khó: phải gỡ tay từng dòng trong diff chung | **Dễ**: không mở hội thoại đó / `git revert` đúng một commit | Dễ (revert commit), nhưng ngữ cảnh việc bỏ vẫn nằm trong hội thoại |
| Số lần phải giải thích lại | Ít nhất (0) – nhưng thông tin bị chôn trong log | 1 lần mỗi việc – **đã viết sẵn trong handoff**, chỉ cần "đọc handoff, làm việc X" | 0–1 lần; khi hội thoại quá dài vẫn phải nhắc lại |
| Nguy cơ lẫn việc | **Cao** (thực tế đã xảy ra: dòng 7–8 là của việc A nhưng chen giữa B và C) | **Thấp**: mỗi hội thoại chỉ biết một việc | Trung bình: yêu cầu bổ sung tới muộn (như dòng 7, 8) dễ bị gán nhầm việc |

## 3. Chọn cách

Chọn **Cách 2**: mỗi việc một hội thoại mới, đầu vào duy nhất là `docs/handoff.md`; xong việc → kiểm theo "Cách kiểm" → commit riêng → cập nhật handoff. Đổi lại phải viết handoff kỹ một lần, nhưng đó cũng chính là chỗ lưu các yêu cầu của chị Linh (quy tắc nghiệp vụ "vẫn có hiệu lực").

Thứ tự: A (đã có nhiều yêu cầu nhất, dễ thấy lỗi nhất) → C (nhỏ) → B (chạm server).

### Lời giao cho từng việc

**Việc A – Tìm lịch** (đã làm trong ex này):

> Đọc `docs/handoff.md`, làm **Việc A – Tìm lịch** đúng các điều đã chốt trong đó. Chỉ sửa giao diện màn "Lịch của tôi", không đụng server và không làm việc B, C. Kiểm theo mục "Cách kiểm" của việc A, `npm run build` sạch, rồi báo lại từng điều đã chốt đã kiểm thế nào. Không commit.

**Việc C – Đổi tiêu đề:**

> Đọc `docs/handoff.md`, làm **Việc C – Đổi tiêu đề** đúng các điều đã chốt trong đó. Không làm việc khác. Kiểm theo mục "Cách kiểm" của việc C và báo lại. Không commit.

**Việc B – Đếm lịch theo phòng:**

> Đọc `docs/handoff.md`, làm **Việc B – Đếm lịch theo phòng** đúng các điều đã chốt trong đó (có quy tắc của chị Linh). Không làm việc khác. Kiểm theo mục "Cách kiểm" của việc B, kèm kết quả `npm run show:bookings` và số đếm trên màn hình trước/sau khi hủy một lịch. Không commit.

## 4. Kết quả

- Việc A: đã làm trong một hội thoại mới theo lời giao trên, kiểm và commit riêng (xem `ai-log.md`, `evidence/`).
- Việc B, C: chưa làm, đã ghi đầy đủ trong `app/docs/handoff.md`.
