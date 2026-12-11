# Ex10 – Gỡ một hội thoại làm ba việc

- Đầu vào: `input-docs/chat-log.md` (hội thoại của Nam).
- Phân tích, so sánh cách tổ chức, lời giao cho từng việc: **`phan-tich.md`**.
- Sản phẩm: `app/` (từ `starter-booking-app`), đã làm **Việc A – Tìm lịch**.
- Bàn giao cho hai việc còn lại (B – đếm lịch theo phòng, C – đổi tiêu đề): **`app/docs/handoff.md`**.
- Ảnh: `evidence/`. Nhật ký: `ai-log.md`.

## Tóm tắt

| Việc | Đã chốt | Trạng thái |
|---|---|---|
| A. Ô tìm ở "Lịch của tôi" | Tìm theo nội dung, lọc khi gõ, không phân biệt hoa/thường, không có kết quả → "Không tìm thấy lịch phù hợp" | **Xong**, commit riêng `a1be2c2` |
| B. Số lịch mỗi phòng theo ngày ở "Phòng họp" | Ngày mặc định 14/12/2026, lịch đã hủy không đếm | Handoff |
| C. Tiêu đề màn Đặt phòng | "Đặt phòng mới" | Handoff |

Cách chọn: **mỗi việc một hội thoại mới, nối bằng `docs/handoff.md`, kiểm + commit riêng** (so sánh với hai cách khác trong `phan-tich.md`).

## Kiểm Việc A (trên giao diện, dữ liệu mẫu)

| Điều đã chốt | Kết quả | Bằng chứng |
|---|---|---|
| Ô trống → đủ lịch | 2 lịch của Nam | `ex10-A1-o-tim-trong.png` |
| Gõ `họp` | Chỉ "Họp nhóm tuần" | `ex10-A2-go-hop-thuong.png` |
| Gõ `HỌP` (không phân biệt hoa/thường) | Giống hệt | `ex10-A3-go-HOP-hoa.png` |
| Gõ `xyz` | "Không tìm thấy lịch phù hợp" | `ex10-A4-khong-tim-thay.png` |
| Hủy khi đang lọc `demo` | Hủy đúng "Demo cho khách"; dữ liệu id 2 có `cancelled_at` | `ex10-A5-huy-khi-dang-loc.png`, `ex10-A6-sau-huy-khi-loc.png` |

`npm run build` sạch. Commit việc A chỉ chạm `src/MyBookings.jsx`, `src/styles.css`, `docs/handoff.md` (trạng thái) và ảnh.
