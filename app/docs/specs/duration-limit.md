# Spec: Giới hạn thời lượng một lịch

## Vấn đề
Có người giữ phòng cả ngày rồi chỉ dùng một tiếng. Tuy nhiên, Phòng Mai thường dùng cho đào tạo nên cần thời lượng dài hơn các phòng họp thường.

## Phạm vi
- Làm:
  - Mỗi lịch dài tối thiểu 15 phút, áp dụng cho tất cả các phòng khi **đặt mới** và khi **đổi giờ**.
  - Giới hạn tối đa theo phòng:
    - **Phòng Mai**: tối đa **4 giờ** (240 phút).
    - **Các phòng còn lại** (Phòng Sen, Phòng Trúc): tối đa **2 giờ** (120 phút).
  - Sửa lỗi endpoint đổi giờ (`PATCH /api/bookings/:id/reschedule`) chưa kiểm tra thời lượng.
- Không làm: hạn mức theo người; tự động sửa hoặc hủy các lịch đã đặt trước đây.

## Trường hợp biên đã chốt (bổ sung ngoài tin nhắn)
1. **Lịch đã đặt trước đây (bao gồm lịch dài đã tồn tại)**: Giữ nguyên, không tự động sửa hay hủy. Tuy nhiên, nếu người dùng chủ động thao tác **đổi giờ** trên lịch đó thì thời lượng mới vẫn phải tuân theo giới hạn hiện hành của phòng; nếu vi phạm thì từ chối và giữ nguyên lịch cũ.
2. **Cách xác định phòng**: Kiểm tra theo tên phòng từ cơ sở dữ liệu (`Phòng Mai` -> tối đa 4 giờ; các phòng khác -> tối đa 2 giờ) khi cả đặt mới lẫn đổi giờ.

## Hành vi
- Lịch quá ngắn (< 15 phút) hoặc quá dài (> giới hạn của phòng) thì không lưu, trả về lỗi HTTP 400 kèm thông báo tiếng Việt nói rõ giới hạn (ví dụ: tối thiểu 15 phút; tối đa 4 giờ với Phòng Mai hoặc tối đa 2 giờ với các phòng khác).
- Khi đổi giờ bị từ chối, lịch cũ vẫn giữ nguyên (không bị hủy).

## Tiêu chí nghiệm thu
1. **Đặt mới Phòng Mai 4 giờ** (ví dụ `08:00–12:00`): thành công (HTTP 201); đặt `08:00–12:01` (4 giờ 1 phút): bị từ chối (HTTP 400).
2. **Đặt mới Phòng Sen / Phòng Trúc 2 giờ** (ví dụ `09:00–11:00`): thành công (HTTP 201); đặt `09:00–11:01` (2 giờ 1 phút): bị từ chối (HTTP 400).
3. **Đặt mới 15 phút** (`09:00–09:15`): thành công; **14 phút** (`09:00–09:14`): bị từ chối.
4. **Đổi giờ Phòng Sen thành 2 giờ 1 phút** (ví dụ `09:00–11:01`): bị từ chối (HTTP 400), lịch cũ giữ nguyên.
5. **Đổi giờ Phòng Mai thành 4 giờ** (ví dụ `13:00–17:00`): thành công; đổi thành 4 giờ 1 phút: bị từ chối, lịch cũ giữ nguyên.
