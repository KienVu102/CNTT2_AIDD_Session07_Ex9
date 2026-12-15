# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra bản đang chạy `ex09/app` theo đủ 3 tiêu chí của `docs/specs/duration-limit.md` cũ trước khi đổi. | Báo cáo Tiêu chí 1 (2h / 2h1m) và Tiêu chí 2 (15m / 14m) đạt; **Tiêu chí 3 (đổi giờ thành 08:00–12:00 bị từ chối) KHÔNG ĐẠT** vì `PATCH /api/bookings/:id/reschedule` trả về `200 OK` do chưa gọi `checkDuration`. | Chạy server `node server/index.js`, gọi `POST /api/bookings` và `PATCH /api/bookings/1/reschedule` trực tiếp qua HTTP và đối chiếu mã trạng thái + dữ liệu trả về. |
| 2 | Cập nhật `docs/specs/duration-limit.md` theo tin nhắn mới ở `docs/change-request.md` và chốt thêm trường hợp biên tin nhắn chưa nói. | Đã sửa spec: Phòng Mai tối đa 4 giờ (240 phút), các phòng khác tối đa 2 giờ (120 phút), tối thiểu 15 phút; chốt thêm quy tắc đổi giờ cho lịch đã tồn tại và cách xác định phòng theo tên trong DB. | Đọc lại `app/docs/specs/duration-limit.md`, kiểm tra đủ 5 tiêu chí nghiệm thu mới và có mục trường hợp biên. |
| 3 | Lập lại `docs/plans/duration-limit.md` theo spec mới, có cả task sửa lỗi Tiêu chí 3 ở bước 1. | Đã cập nhật bảng kế hoạch 4 task: sửa `server/duration.js`, sửa `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule` trong `server/index.js`, build & kiểm thử. | Đọc lại `app/docs/plans/duration-limit.md` để xác nhận thứ tự task và có task sửa endpoint đổi giờ. |
| 4 | Thực hiện code theo plan, chạy `npm run build`, test API và chụp ảnh minh chứng UI trong `evidence/`. | Đã sửa `server/duration.js` và `server/index.js`, chạy `npm run build` thành công, test unit + API đạt toàn bộ tiêu chí và chụp 2 ảnh UI trong `evidence/`. | Kiểm tra trực tiếp trên giao diện `http://localhost:5190`: (1) Đặt mới Phòng Mai 4 giờ (`08:00–12:00`) thấy `"Đã đặt phòng"`; (2) Đổi giờ Phòng Sen `2 giờ 1 phút` (`09:00–11:01`) thấy báo lỗi `"Mỗi lịch dài tối đa 2 giờ"` và lịch cũ `09:00–10:00` còn nguyên. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Lịch dài đã đặt trước đây khi người dùng bấm **Đổi giờ** | Giữ nguyên lịch cũ trong DB (không tự động hủy/sửa); nhưng nếu người dùng chủ động đổi giờ thì thời lượng mới phải tuân theo giới hạn hiện hành của phòng đó, vi phạm thì từ chối và giữ nguyên lịch cũ. | Đáp ứng đúng yêu cầu "Mấy lịch đã đặt rồi thì thôi, đừng đụng vào" của chị Linh nhưng không tạo lỗ hổng cho phép kéo dài lịch tùy ý qua thao tác đổi giờ. |
| Cách nhận diện "Phòng Mai" khi kiểm tra thời lượng | Tra bảng `rooms` theo `roomId` để lấy `room.name === 'Phòng Mai'` ở cả `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule`. | Không phụ thuộc cứng vào ID phòng; đồng nhất giữa đặt mới và đổi giờ. |
| Thông báo lỗi khi vượt giới hạn | Trả HTTP 400 với thông báo tiếng Việt nêu rõ mức tối đa của từng loại phòng (`Phòng Mai chỉ cho đặt tối đa 4 giờ` / `Mỗi lịch dài tối đa 2 giờ`). | Đúng quy ước `AGENTS.md` và giúp người dùng biết ngay giới hạn của phòng đang chọn. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Ở bản hiện tại trước khi sửa (code ban đầu của `ex09/app`), endpoint `PATCH /api/bookings/:id/reschedule` trong `server/index.js` bị thiếu bước gọi `checkDuration`, dẫn đến **Tiêu chí 3 của spec cũ không đạt** (đổi giờ thành `08:00–12:00` vẫn cho lưu thành công).
- Phát hiện bằng cách nào: Thực hiện kiểm tra đủ 3 tiêu chí nghiệm thu của spec cũ trước khi sửa đổi; khi gửi `PATCH /api/bookings/1/reschedule` với khoảng `08:00–12:00` thấy API trả về `200 OK` thay vì `400`.
- Đã xử lý và kiểm lại ra sao: Đưa việc sửa `PATCH /api/bookings/:id/reschedule` vào Task 3 của `docs/plans/duration-limit.md`, cập nhật `server/index.js` để join `rooms` lấy `roomName` và gọi `checkDuration(startTime, endTime, existing.roomName)` trước khi kiểm tra trùng giờ và cập nhật DB. Kiểm lại qua cả API và giao diện web: đổi giờ Phòng Sen thành `2 giờ 1 phút` (`09:00–11:01`) bị từ chối với lỗi `"Mỗi lịch dài tối đa 2 giờ"` và lịch cũ `09:00–10:00` vẫn giữ nguyên.
