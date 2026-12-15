# Plan: Giới hạn thời lượng theo phòng

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|
| 1 | `server/duration.js` | Cập nhật `checkDuration(startTime, endTime, roomName)`: tối thiểu 15 phút cho mọi phòng; tối đa 240 phút (4 giờ) cho `Phòng Mai`, 120 phút (2 giờ) cho các phòng khác; báo lỗi tiếng Việt nêu rõ giới hạn. | Gọi hàm với `14`, `15`, `120`, `121` phút cho phòng thường và `240`, `241` phút cho `Phòng Mai`. |
| 2 | `server/index.js` | `POST /api/bookings` lấy tên phòng từ DB theo `roomId` và gọi `checkDuration(startTime, endTime, room.name)`. | Đặt mới Phòng Mai 4 giờ (thành công), 4 giờ 1 phút (từ chối); Phòng Sen 2 giờ (thành công), 2 giờ 1 phút (từ chối). |
| 3 | `server/index.js` | **Sửa lỗi bước 1 (Tiêu chí 3 chưa đạt)**: `PATCH /api/bookings/:id/reschedule` join/lấy tên phòng và gọi `checkDuration(startTime, endTime, existing.roomName)` trước khi kiểm tra trùng giờ và cập nhật DB. | Đổi giờ Phòng Sen thành 2 giờ 1 phút -> từ chối, lịch cũ giữ nguyên; đổi giờ Phòng Mai thành 4 giờ -> thành công. |
| 4 | Không sửa | Build sạch và kiểm thử toàn bộ giao diện + API theo spec mới. | `npm run build` và thử trực tiếp trên web UI: đặt mới Phòng Mai 4 giờ, đổi giờ Phòng Sen 2 giờ 1 phút. |
