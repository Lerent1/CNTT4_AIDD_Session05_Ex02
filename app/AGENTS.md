# Quy ước dự án — Đặt phòng họp (`ex02/app`)

Tài liệu này định nghĩa các quy ước bắt buộc, kiểm chứng được cho dữ liệu, API, giao diện và kiểm thử của ứng dụng đặt phòng họp.

## 1. Dữ liệu & Lược đồ SQLite (`server/db.js`)

- Bảng `bookings` bắt buộc có cột `cancelled_at TEXT DEFAULT NULL` để lưu thời điểm hủy lịch theo chuẩn ISO-8601 UTC (ví dụ: `2026-12-11T08:30:00.000Z`).
- **Tương thích cơ sở dữ liệu sẵn có**: Khi khởi tạo `server/db.js`, phải kiểm tra `PRAGMA table_info(bookings)`. Nếu bảng `bookings` đã tồn tại nhưng chưa có cột `cancelled_at`, phải tự động chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` mà không làm mất dữ liệu hiện có.
- **Không xóa cứng (Soft Delete)**: Tuyệt đối không chạy `DELETE FROM bookings` trong chức năng hủy lịch. Mọi thao tác hủy chỉ được cập nhật giá trị cột `cancelled_at` từ `NULL` sang thời điểm hủy hiện tại để bộ phận kế toán luôn tra cứu lại được toàn bộ lịch sử đặt và hủy.
- Dữ liệu toàn bộ bảng `bookings` (bao gồm cả lịch đang hoạt động và lịch đã hủy có `cancelled_at`) phải kiểm tra được qua lệnh `npm run show:bookings`.

## 2. Hợp đồng API (`server/index.js`)

Mọi response trả về JSON với header `content-type: application/json; charset=utf-8` và thông báo lỗi tiếng Việt rõ ràng.

### 2.1. Hủy lịch — `PATCH /api/bookings/:id/cancel`
- Endpoint duy nhất để hủy lịch là `PATCH /api/bookings/:id/cancel`.
- Loại bỏ hoàn toàn endpoint `DELETE /api/bookings/:id` (nếu client gọi `DELETE /api/bookings/:id` phải trả HTTP `404` `{error: 'Không tìm thấy'}`).
- Chỉ cập nhật bản ghi khi `id` tồn tại và chưa bị hủy (`cancelled_at IS NULL`):
  `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`
- Kết quả trả về:
  - Thành công (`changes === 1`): HTTP `200`, JSON `{ok: true, id, cancelledAt}` (hoặc chứa `ok: true` và thời điểm hủy).
  - Không tìm thấy `id` hoặc lịch đã bị hủy trước đó (`changes === 0`): HTTP `404`, JSON `{error: 'Không tìm thấy'}`.

### 2.2. Lấy danh sách lịch — `GET /api/bookings`
- Hỗ trợ tùy chọn lọc theo `?owner=<tên>`.
- Chỉ trả về các lịch đang hoạt động (`b.cancelled_at IS NULL`). Lịch đã hủy (`b.cancelled_at IS NOT NULL`) không được xuất hiện trong response.
- Giữ nguyên cấu trúc phần tử trả về (`id`, `roomId`, `roomName`, `owner`, `title`, `date`, `startTime`, `endTime`) và sắp xếp theo `b.date ASC, b.start_time ASC`.

### 2.3. Tạo lịch mới — `POST /api/bookings`
- Validate đủ các trường bắt buộc (`roomId`, `owner`, `title`, `date`, `startTime`, `endTime`) và điều kiện `endTime > startTime`; sai trả HTTP `400` `{error: 'Thông tin chưa hợp lệ'}`.
- Kiểm tra trùng khung giờ **chỉ xét các lịch chưa hủy**:
  `SELECT id FROM bookings WHERE room_id = ? AND date = ? AND cancelled_at IS NULL AND start_time < ? AND end_time > ?`
- Nếu trùng với lịch đang hoạt động: trả HTTP `409` `{error: 'Phòng đã có người đặt trong giờ này'}`.
- Nếu khung giờ đó chỉ có lịch đã hủy (`cancelled_at IS NOT NULL`): cho phép đặt lại bình thường, chèn một dòng mới với `cancelled_at = NULL`, trả HTTP `201` `{ok: true}` (giữ nguyên dòng đã hủy trước đó trong bảng `bookings`).

## 3. Giao diện người dùng (`src/`)

- Giữ nguyên thiết kế, hệ màu (`src/styles.css`) và ngôn ngữ hiển thị tiếng Việt hiện có.
- **`src/MyBookings.jsx`**:
  - Giữ quy trình xác nhận 2 bước khi hủy (`Hủy lịch` → `Chắc chắn hủy` / `Giữ lại`) và khóa nút khi đang gửi request.
  - Gọi đúng `PATCH /api/bookings/${id}/cancel` (không gọi `DELETE /api/bookings/${id}`).
  - Khi hủy thành công, ẩn lịch đó khỏi danh sách ngay lập tức; sau khi tải lại trang, lịch đã hủy không được hiện lại vì `GET /api/bookings?owner=Nam` chỉ trả lịch chưa hủy.
  - Khi gặp lỗi từ server, hiển thị thông báo lỗi bằng `.error-text` và giữ nguyên trạng thái lịch trên màn hình.
- **`src/BookingForm.jsx`**:
  - Gửi `POST /api/bookings` với header `content-type: application/json`, hiển thị `Đã đặt phòng` khi thành công và thông báo lỗi từ server khi thất bại (như trùng giờ `409`).

## 4. Kiểm chứng bắt buộc trước khi hoàn tất

Mọi thay đổi liên quan đến đặt/hủy lịch phải tự kiểm và đạt đủ 5 tiêu chí sau:

1. **Build frontend sạch**: `npm run build` thoát với mã `0`.
2. **Đúng endpoint hủy**: `PATCH /api/bookings/:id/cancel` trả `200`; gọi lại lần 2 cùng `:id` trả `404`; gọi `DELETE /api/bookings/:id` trả `404`.
3. **Không mất dữ liệu (Soft Delete)**: Chạy `npm run show:bookings` sau khi hủy — dòng vừa hủy vẫn còn trong bảng `bookings` và có giá trị `cancelled_at` khác `null`.
4. **Ẩn lịch đã hủy khỏi danh sách**: `GET /api/bookings` và `GET /api/bookings?owner=Nam` không còn chứa lịch vừa hủy.
5. **Đặt lại được khung giờ đã hủy**: `POST /api/bookings` với đúng `roomId`, `date`, `startTime`, `endTime` của lịch vừa hủy trả `201`; `npm run show:bookings` hiển thị cả dòng cũ (có `cancelled_at`) và dòng mới (`cancelled_at = null`); đặt trùng thêm lần nữa với khung giờ đang hoạt động trả `409`.
