# Đặc tả: Hạn mức giờ đặt phòng theo tuần

## Vấn đề
Hiện tại ứng dụng Đặt phòng họp chưa giới hạn tổng thời lượng đặt phòng của mỗi người trong một tuần. Một người có thể đặt nhiều khung giờ ở một hoặc nhiều phòng khác nhau, gây tình trạng giữ phòng quá nhiều và làm người khác khó tìm phòng trống.

Yêu cầu gốc từ chị Linh (`docs/request.md`): *"Mỗi người một tuần chỉ được đặt một số giờ thôi."*

Cần bổ sung quy tắc kiểm tra hạn mức giờ đặt phòng theo tuần ở phía máy chủ cho cả thao tác tạo lịch mới và đổi giờ, đảm bảo rõ ràng, kiểm thử được và nhất quán với quy ước trong `AGENTS.md`.

## Phạm vi

### Làm
- Áp dụng hạn mức tối đa **4 giờ/tuần** (**240 phút**) cho mỗi người đặt (`owner`), áp dụng chung một mức cho mọi người và cộng dồn trên **tất cả các phòng**.
- Tính thời lượng chính xác theo **phút** (ví dụ: `09:00` – `10:30` = `90 phút` = `1,5 giờ`).
- Xác định tuần theo **tuần lịch cố định từ Thứ Hai đến hết Chủ Nhật**, dựa trên ngày đặt (`date` dạng `YYYY-MM-DD`).
- Kiểm tra hạn mức ở phía **máy chủ** cho cả hai thao tác:
  - Tạo lịch mới (`POST /api/bookings`).
  - Đổi giờ lịch hiện có (`PATCH /api/bookings/:id/reschedule`).
- Chuẩn hóa tên người đặt (`owner`): bỏ khoảng trắng thừa đầu/cuối (`trim`) trước khi lưu; khi cộng dồn giờ trong tuần thì so sánh `trim` và không phân biệt chữ hoa/thường.
- Chỉ tính các lịch còn hiệu lực (`cancelled_at IS NULL`); lịch đã hủy được hoàn lại giờ vào quỹ tuần.
- Khi vượt hạn mức, máy chủ trả về **HTTP `409`** kèm thông báo tiếng Việt ghi rõ hạn mức, số giờ đã đặt và số giờ còn lại.

### Không làm
- **Ngoại lệ hạn mức theo chức vụ/vai trò** (ví dụ trưởng nhóm, quản lý được đặt hơn 4 giờ/tuần): chưa làm trong phiên bản này vì ứng dụng chưa có đăng nhập và phân quyền (tránh nhập tên giả để lách hạn mức).
  - *Ghi chú mở:* **Chưa biết, cần hỏi chị Linh** xem sau này có cần cấp hạn mức riêng theo vai trò khi hệ thống có tài khoản/phân quyền hay không.
- Không tự động hủy các lịch đã đặt từ trước khi áp dụng quy định này.
- Không làm màn hình quản trị để đổi số giờ hạn mức.
- Không thay đổi cơ chế lưu trữ lịch đã hủy (vẫn ghi `cancelled_at`, không xóa bản ghi theo `AGENTS.md`).

## Hành vi

1. **Định nghĩa hạn mức và cách hiển thị thời lượng**
   - Hạn mức tuần cố định: **4 giờ (240 phút)** cho mỗi người, cộng dồn tất cả các phòng.
   - Thời lượng một lịch đặt = `endTime - startTime` tính bằng phút.
   - Chạm đúng hạn mức (`tổng thời lượng <= 240 phút`) vẫn **được phép**; chỉ từ chối khi vượt quá (`> 240 phút`).
   - Định dạng hiển thị thời lượng trong lời báo tiếng Việt:
     - Chia hết cho 60 phút → dạng `X giờ` (ví dụ: `0 giờ`, `2 giờ`, `4 giờ`).
     - Chia hết cho 30 phút → dạng `X,5 giờ` (ví dụ: `1,5 giờ`, `2,5 giờ`).
     - Lẻ phút khác → dạng `X giờ Y phút` (ví dụ: `1 giờ 35 phút`, hoặc `45 phút` nếu `< 60 phút`).

2. **Định nghĩa tuần lịch**
   - Tuần lịch cố định bắt đầu từ **Thứ Hai** và kết thúc vào hết **Chủ Nhật** theo ngày `date` (`YYYY-MM-DD`) của lịch đặt.
   - Ví dụ: từ Thứ Hai `2026-12-14` đến hết Chủ Nhật `2026-12-20` là cùng một tuần; sang Thứ Hai `2026-12-21` là tuần mới với quỹ 4 giờ độc lập.

3. **Xác định người đặt (`owner`)**
   - Lưu `owner` sau khi `trim` khoảng trắng thừa đầu/cuối (giữ nguyên chữ hoa/thường người dùng nhập để hiển thị).
   - Khi cộng dồn giờ trong tuần, chuẩn hóa `owner` bằng `trim` và không phân biệt chữ hoa/thường (`'Nam'`, `' nam '`, `'NAM'` tính là cùng một người).

4. **Lịch đã hủy**
   - Chỉ cộng thời lượng các lịch có `cancelled_at IS NULL`.
   - Khi hủy lịch (`PATCH /api/bookings/:id/cancel`), lịch được ghi `cancelled_at` và số giờ của lịch đó được hoàn lại ngay vào quỹ tuần tương ứng.

5. **Tạo lịch mới (`POST /api/bookings`)**
   - Bước 1: Kiểm tra dữ liệu đầu vào hợp lệ (`roomId`, `owner` sau `trim` không rỗng, `title`, `date`, `startTime`, `endTime`, `endTime > startTime`). Sai → trả về **HTTP `400`** (`{"error": "Thông tin chưa hợp lệ"}`).
   - Bước 2: Kiểm tra trùng giờ phòng trên các lịch hiệu lực (`cancelled_at IS NULL`). Trùng → trả về **HTTP `409`** (`{"error": "Phòng đã có người đặt trong giờ này"}`).
   - Bước 3: Tính `usedMinutes` = tổng thời lượng các lịch hiệu lực cùng tuần của `owner` (đã chuẩn hóa). Tính `remainingMinutes = max(0, 240 - usedMinutes)`.
     - Nếu `usedMinutes + newDuration > 240` → từ chối, không lưu lịch mới, trả về **HTTP `409`** với lời báo:
       `"Vượt hạn mức 4 giờ/tuần (đã đặt <used>, còn lại <remaining>)"`
       (ví dụ: `"Vượt hạn mức 4 giờ/tuần (đã đặt 2,5 giờ, còn lại 1,5 giờ)"`).
     - Nếu `<= 240` → lưu lịch mới và trả về **HTTP `201`**.

6. **Đổi giờ lịch hiện có (`PATCH /api/bookings/:id/reschedule`)**
   - Bước 1: Kiểm tra dữ liệu đầu vào (`startTime`, `endTime`, `endTime > startTime`). Sai → trả về **HTTP `400`**.
   - Bước 2: Tìm lịch hiệu lực theo `id` (`cancelled_at IS NULL`). Không thấy → trả về **HTTP `404`**.
   - Bước 3: Kiểm tra trùng giờ phòng (loại trừ `id` đang đổi). Trùng → trả về **HTTP `409`** (`{"error": "Phòng đã có người đặt trong giờ này"}`).
   - Bước 4: Tính `otherMinutes` = tổng thời lượng các lịch hiệu lực khác trong cùng tuần của `existing.owner` (đã chuẩn hóa, loại trừ `id` đang đổi). Tính `maxForThisBooking = max(0, 240 - otherMinutes)`.
     - Nếu `otherMinutes + newDuration > 240` → từ chối, **giữ nguyên lịch cũ** (không ghi `cancelled_at`, không tạo dòng mới), trả về **HTTP `409`** với lời báo:
       `"Vượt hạn mức 4 giờ/tuần (các lịch khác đã đặt <other>, lịch này tối đa <maxForThisBooking>)"`
       (ví dụ: `"Vượt hạn mức 4 giờ/tuần (các lịch khác đã đặt 1,5 giờ, lịch này tối đa 2,5 giờ)"`).
     - Nếu `<= 240` → thực hiện hủy dòng cũ (ghi `cancelled_at`) và chèn dòng mới trong cùng giao dịch như hiện tại, trả về **HTTP `200`**.

## Trường hợp biên

1. **Chạm đúng mốc 4 giờ và vượt 1 phút**
   - Đã đặt `2,5 giờ` (`150 phút`), đặt thêm `1,5 giờ` (`90 phút`) → tổng `240 phút` (`4 giờ`) → **cho phép (`201`)**.
   - Đã đặt `2,5 giờ` (`150 phút`), đặt thêm `1 giờ 31 phút` (`91 phút`) → tổng `241 phút` → **từ chối (`409`)**.
2. **Đặt nhiều phòng khác nhau trong cùng tuần**
   - Các lịch ở Phòng Sen, Phòng Trúc, Phòng Mai của cùng một người trong cùng tuần đều cộng dồn vào chung quỹ `4 giờ`.
3. **Ranh giới giữa hai tuần (Chủ Nhật và Thứ Hai)**
   - Lịch ngày Chủ Nhật `2026-12-20` tính vào tuần `14/12 – 20/12`.
   - Lịch ngày Thứ Hai `2026-12-21` tính vào tuần mới `21/12 – 27/12`, quỹ `4 giờ` độc lập.
4. **Khác biệt chữ hoa/thường và khoảng trắng thừa ở `owner`**
   - Đã có `2,5 giờ` dưới tên `'Nam'`; đặt thêm `2 giờ` dưới tên `' nam '` hoặc `'NAM'` trong cùng tuần → tính cùng người và **từ chối (`409`)**.
5. **Hủy lịch rồi đặt lại**
   - Đang có `4 giờ` trong tuần, hủy 1 lịch `1,5 giờ` → quỹ còn lại tăng thành `1,5 giờ`, đặt mới tối đa `1,5 giờ` trong tuần đó thành công.
6. **Đổi giờ giữ nguyên, rút ngắn hoặc kéo dài**
   - Đang có `4 giờ` (2 lịch, mỗi lịch `2 giờ`): đổi 1 lịch sang khung giờ khác cùng `2 giờ` hoặc ngắn hơn `1,5 giờ` → **cho phép (`200`)** vì loại trừ lịch đang đổi; đổi lên `2,5 giờ` (tổng `4,5 giờ`) → **từ chối (`409`)**, giữ nguyên lịch cũ.
7. **Vừa trùng phòng vừa vượt hạn mức**
   - Kiểm tra trùng phòng chạy trước kiểm tra hạn mức → trả về `409` với `"Phòng đã có người đặt trong giờ này"`.
8. **Người đã vượt hạn mức từ trước khi áp dụng quy định**
   - Giả sử một người đã có sẵn `5 giờ` lịch hiệu lực trong tuần từ trước:
     - Các lịch hiện có được **giữ nguyên**, không tự động hủy.
     - Đặt thêm bất kỳ lịch mới nào trong tuần đó → **từ chối (`409`)**, báo còn lại **`0 giờ`** (không hiện số âm): `"Vượt hạn mức 4 giờ/tuần (đã đặt 5 giờ, còn lại 0 giờ)"`.
     - Đổi giờ (`reschedule`) vẫn áp dụng thống nhất `(tổng các lịch hiệu lực khác + thời lượng mới) <= 4 giờ`; nếu vẫn vượt `4 giờ` thì **từ chối (`409`)** và giữ nguyên lịch cũ (cần hủy bớt lịch trước).
9. **Một lịch đơn lẻ dài hơn 4 giờ**
   - Chưa có lịch nào trong tuần nhưng đặt 1 lịch `4,5 giờ` → **từ chối (`409`)**, báo `"Vượt hạn mức 4 giờ/tuần (đã đặt 0 giờ, còn lại 4 giờ)"`.

## Tiêu chí nghiệm thu

1. **Đặt mới chạm đúng hạn mức (dữ liệu mẫu tuần 14/12):** Với dữ liệu mẫu ban đầu (Nam đã có `2,5 giờ`: `2026-12-14` Phòng Sen `09:00–10:00` và `2026-12-15` Phòng Mai `14:00–15:30`), Nam đặt thêm Phòng Sen ngày `2026-12-16` từ `10:00` đến `11:30` (`1,5 giờ`) → thành công (**HTTP `201`**), tổng tuần đạt đúng `4 giờ`.
2. **Đặt mới vượt hạn mức (dữ liệu mẫu tuần 14/12):** Từ dữ liệu mẫu ban đầu (Nam đang có `2,5 giờ`), Nam đặt thêm Phòng Sen ngày `2026-12-16` từ `10:00` đến `12:00` (`2 giờ`) → bị máy chủ từ chối (**HTTP `409`**), không tạo lịch mới, trả về `"Vượt hạn mức 4 giờ/tuần (đã đặt 2,5 giờ, còn lại 1,5 giờ)"`.
3. **Sang tuần mới (Thứ Hai kế tiếp):** Dù tuần `14/12 – 20/12` Nam đã đặt đủ `4 giờ`, Nam đặt thêm `4 giờ` vào Thứ Hai `2026-12-21` → thành công (**HTTP `201`**).
4. **Chuẩn hóa `owner`:** Từ dữ liệu mẫu ban đầu (Nam đang có `2,5 giờ`), gửi yêu cầu đặt `2 giờ` ngày `2026-12-16` với `owner` là `" nam "` hoặc `"NAM"` → bị từ chối (**HTTP `409`**).
5. **Hoàn giờ khi hủy lịch:** Từ dữ liệu mẫu ban đầu, Nam hủy lịch `Demo cho khách` (`1,5 giờ`, ngày `2026-12-15`), sau đó đặt lịch mới `3 giờ` ngày `2026-12-16` → thành công (**HTTP `201`**, tổng `1 + 3 = 4 giờ`).
6. **Đổi giờ làm dài thêm (`reschedule`):**
   - Từ dữ liệu mẫu ban đầu, Nam đổi lịch `Họp nhóm tuần` (`2026-12-14`, `09:00–10:00`) thành `09:00–11:30` (`2,5 giờ`, tổng tuần = `1,5 + 2,5 = 4 giờ`) → thành công (**HTTP `200`**).
   - Từ dữ liệu mẫu ban đầu, Nam đổi lịch `Họp nhóm tuần` (`2026-12-14`, `09:00–10:00`) thành `09:00–12:00` (`3 giờ`, tổng tuần = `1,5 + 3 = 4,5 giờ`) → bị từ chối (**HTTP `409`**), lịch cũ `09:00–10:00` giữ nguyên và trả về `"Vượt hạn mức 4 giờ/tuần (các lịch khác đã đặt 1,5 giờ, lịch này tối đa 2,5 giờ)"`.
7. **Thứ tự lỗi (trùng phòng ưu tiên hơn hạn mức):** Yêu cầu vừa trùng giờ phòng vừa vượt 4 giờ/tuần → trả về **HTTP `409`** với thông báo `"Phòng đã có người đặt trong giờ này"`.
8. **Người đã vượt hạn mức từ trước (`5 giờ`):** Lịch cũ giữ nguyên không bị hủy; đặt mới bất kỳ lịch nào trong tuần đó bị từ chối (**HTTP `409`**) kèm `"còn lại 0 giờ"`; đổi giờ mà tổng sau đổi vẫn `> 4 giờ` bị từ chối (**HTTP `409`**) và giữ nguyên lịch cũ.
9. **Không có ngoại lệ cứng:** Không có cơ chế miễn trừ theo tên/chức vụ; mục ngoại lệ được ghi rõ trong `Không làm` kèm ghi chú cần hỏi chị Linh.
