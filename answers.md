# Bài làm Ex07: Hỏi đáp và spec cho hạn mức giờ đặt phòng

Tài liệu đầu vào: `docs/request.md` (*"Mỗi người một tuần chỉ được đặt một số giờ thôi."*).  
Spec hoàn chỉnh: `docs/specs/weekly-quota.md`.  
*(Không viết code trong toàn bộ bài này.)*

---

## 1. Bảng hỏi đáp từng câu với agent ở hội thoại mới

| Câu hỏi của agent | Khuyên | Bạn chọn | Lý do |
|---|---|---|---|
| **Câu 1:** Hạn mức tối đa mỗi người được đặt trong một tuần là bao nhiêu giờ (và có áp dụng chung một mức cho mọi người, cộng dồn tất cả các phòng không)? | Chọn số cố định **5 giờ/tuần**, tính chính xác theo phút, áp dụng chung cho mọi người và cộng dồn tất cả các phòng. | **Chọn khác lời khuyên:** chốt **4 giờ/tuần** (240 phút), vẫn tính chính xác theo phút, áp dụng chung cho mọi người và cộng dồn tất cả các phòng. | Mức 4 giờ chặt hơn 5 giờ để hạn chế giữ phòng quá nhiều, đồng thời rất gọn để kiểm thử với dữ liệu mẫu (Nam đang có 2,5 giờ, còn đúng 1,5 giờ). |
| **Câu 2:** "Một tuần" được tính theo tuần lịch cố định từ Thứ Hai đến Chủ Nhật (dựa trên `date`) hay 7 ngày trượt? | Dùng **tuần lịch cố định từ Thứ Hai đến hết Chủ Nhật** theo chuẩn Việt Nam/ISO. | Đồng ý: **tuần lịch cố định từ Thứ Hai đến hết Chủ Nhật** dựa trên `date` (`YYYY-MM-DD`). | Minh bạch, khớp thói quen làm việc tại Việt Nam, người dùng tự tính nhẩm được và dễ kiểm thử ranh giới Chủ Nhật – Thứ Hai. |
| **Câu 3:** Khi một lịch đặt đã bị hủy (có `cancelled_at`), số giờ của lịch đó có được hoàn lại vào quỹ 4 giờ/tuần không? | **Hoàn lại** — chỉ cộng thời lượng các lịch còn hiệu lực (`cancelled_at IS NULL`). | Đồng ý: **hoàn lại giờ** khi hủy lịch, chỉ tính các lịch `cancelled_at IS NULL`. | Nhất quán với quy ước trong `AGENTS.md` (*"Lịch đã hủy không hiện và không giữ chỗ"*) và khuyến khích hủy lịch khi không dùng phòng. |
| **Câu 4:** Khi đổi giờ (`PATCH /api/bookings/:id/reschedule`) sang khung giờ dài hơn, có kiểm tra `(tổng giờ các lịch hiệu lực khác trong tuần + thời lượng mới) <= 4 giờ` không? | **Có**, loại trừ chính lịch đang đổi (`id != existing.id`) để không tính đúp và chặn lách hạn mức. | Đồng ý: **có kiểm tra khi đổi giờ**, loại trừ lịch đang đổi; nếu đổi dài thêm vượt 4 giờ thì từ chối và giữ nguyên lịch cũ. | Chặn lỗ hổng đặt lịch ngắn rồi đổi dài thêm để vượt hạn mức, nhưng vẫn cho phép đổi sang khung giờ bằng hoặc ngắn hơn bình thường. |
| **Câu 5:** Vì chưa có đăng nhập, khi cộng dồn giờ theo `owner` nên chuẩn hóa tên (`trim` + không phân biệt hoa/thường) hay so sánh chính xác từng ký tự? | **Chuẩn hóa** (`trim` + không phân biệt hoa/thường khi tính tổng, và `trim` trước khi lưu). | Đồng ý: **chuẩn hóa `owner`** (`trim` khi lưu và so sánh không phân biệt hoa/thường khi cộng dồn). | Tránh người dùng gõ dư dấu cách (`" nam "`) hoặc khác hoa/thường (`"NAM"`) vô tình tạo ra quỹ 4 giờ mới. |
| **Câu 6:** Khi vượt quá 4 giờ/tuần, API trả về mã HTTP nào và thông báo lỗi tiếng Việt chi tiết tới mức nào? | Trả **HTTP `409`** (sau bước kiểm đầu vào `400` và kiểm trùng giờ phòng `409`), kèm lời báo ghi rõ hạn mức, số giờ đã đặt và số giờ còn lại. | Đồng ý: trả **HTTP `409`**, kiểm tra sau bước `400` và trùng phòng `409`, kèm lời báo tiếng Việt ghi rõ hạn mức, số giờ đã đặt và số giờ còn lại. | Đồng bộ với mã lỗi nghiệp vụ hiện có trong `server/index.js` và giúp người dùng biết ngay mình còn đặt được bao nhiêu giờ. |
| **Câu 7:** Với người **đã có sẵn lịch vượt quá 4 giờ/tuần từ trước** (ví dụ đang có 5 giờ), xử lý lịch hiện có, đặt thêm và đổi giờ như thế nào? | **Giữ nguyên lịch cũ**, chặn đặt thêm (báo còn lại `0 giờ`), và với đổi giờ vẫn áp dụng thống nhất `(tổng các lịch khác + thời lượng mới) <= 4 giờ`. | Đồng ý: **giữ nguyên lịch cũ** (không tự hủy), **chặn đặt thêm** (báo còn lại `0 giờ`), và **đổi giờ** vẫn theo quy tắc tổng mới `<= 4 giờ`. | Không làm gián đoạn lịch họp đã hẹn trước khi bật quy định, đồng thời tránh tạo thêm nhánh ngoại lệ phức tạp khi đổi giờ. |
| **Câu 8:** Có cần ngoại lệ hạn mức cho trưởng nhóm/quản lý hay áp dụng đồng nhất không ngoại lệ? | Không có ngoại lệ ở giai đoạn này vì chưa có đăng nhập/phân quyền. | **Chưa biết, cần hỏi chị Linh.** Tạm thời đưa vào mục `Không làm` trong phiên bản này và ghi chú mở cần xác nhận thêm. | Ứng dụng chưa có tài khoản/phân quyền nên không thể xác thực ai là quản lý; cần hỏi chị Linh trước khi quyết định có mở rộng ở phiên bản sau không. |

---

## 2. Đối chiếu bản nháp spec của agent với từng câu đã chốt và sửa chỗ lệch

Sau khi agent viết bản nháp `docs/specs/weekly-quota.md`, tôi đối chiếu từng mục với cả 8 câu đã chốt ở bảng trên. Các quy tắc chính đều khớp, nhưng phát hiện **3 điểm lệch/chưa chặt** và đã sửa trực tiếp trong `docs/specs/weekly-quota.md`:

| STT | Chỗ lệch / chưa chặt trong bản nháp | Đã sửa trong `docs/specs/weekly-quota.md` |
|---|---|---|
| 1 | Ở mục `Hành vi (6)` cho `reschedule`, bản nháp ghi thông báo lỗi là *"số giờ đã đặt (của các lịch hiệu lực khác) và số giờ còn lại"* nhưng không viết mẫu câu cụ thể, dễ gây nhầm giữa tổng đã đặt hiện tại và tổng các lịch khác. | Chốt mẫu câu rõ ràng riêng cho `reschedule`: `"Vượt hạn mức 4 giờ/tuần (các lịch khác đã đặt <other>, lịch này tối đa <maxForThisBooking>)"`. |
| 2 | Mục `Hành vi (3)` chỉ nói chuẩn hóa `owner` khi cộng dồn mà quên ghi quy tắc `trim` trước khi lưu như đã bàn ở Câu 5; đồng thời chưa chốt định dạng hiển thị thời lượng (ví dụ `1,5 giờ` hay `1 giờ 35 phút`). | Bổ sung quy tắc `trim` `owner` trước khi lưu (giữ hoa/thường để hiển thị) và bổ sung quy tắc định dạng hiển thị thời lượng ở `Hành vi (1)`. |
| 3 | Mục `Tiêu chí nghiệm thu (1)` còn dùng cách viết bỏ ngỏ `1 giờ 35 phút (hoặc 2 giờ)` và chưa chỉ định rõ phòng + ngày + khung giờ không bị trùng với dữ liệu mẫu để bấm thử ngay. | Bỏ từ "hoặc", chốt rõ phòng, ngày và khung giờ cụ thể trên tuần `14/12` (`Phòng Sen`, `2026-12-16`, `10:00–11:30` và `10:00–12:00`) để kiểm thử được ngay. |

---

## 3. Tính tay hai tiêu chí bằng dữ liệu mẫu (tuần 14/12/2026 của Nam)

### Dữ liệu mẫu gốc trong `server/db.js` (tuần `2026-12-14` Thứ Hai đến `2026-12-20` Chủ Nhật)

| ID | Phòng | Người đặt (`owner`) | Tiêu đề | Ngày (`date`) | Khung giờ | Thời lượng | Tính cho Nam? |
|---|---|---|---|---|---|---|---|
| 1 | Phòng Sen | Nam | Họp nhóm tuần | `2026-12-14` (Thứ Hai) | `09:00` – `10:00` | `60 phút` (`1 giờ`) | Có |
| 2 | Phòng Mai | Nam | Demo cho khách | `2026-12-15` (Thứ Ba) | `14:00` – `15:30` | `90 phút` (`1,5 giờ`) | Có |
| 3 | Phòng Trúc | Hà | Phỏng vấn | `2026-12-14` (Thứ Hai) | `13:30` – `14:30` | `60 phút` (`1 giờ`) | Không (của Hà) |

- **Tổng thời lượng Nam đang có trong tuần 14/12:** `60 + 90 = 150 phút` = **`2,5 giờ`**.
- **Hạn mức tuần:** `4 giờ` = **`240 phút`**.
- **Thời lượng Nam còn lại trong tuần 14/12:** `240 - 150 = 90 phút` = **`1,5 giờ`**.

### Tính tay Tiêu chí 1: Đặt mới chạm đúng hạn mức (Thành công)
- **Thao tác bấm thử:** Nam đặt **Phòng Sen**, ngày **`2026-12-16`** (Thứ Tư, thuộc tuần `14/12 – 20/12`), khung giờ **`10:00` – `11:30`**.
- **Kiểm tra trùng phòng:** Ngày `2026-12-16` chưa có lịch nào → không trùng.
- **Tính hạn mức:**
  - Thời lượng lịch mới: `11:30 - 10:00 = 90 phút` (`1,5 giờ`).
  - Tổng sau khi đặt: `150 + 90 = 240 phút` (`4 giờ`).
  - So sánh: `240 <= 240` → **Hợp lệ**.
- **Kết quả mong đợi:** Máy chủ trả về **HTTP `201`**, lịch mới được lưu, tổng tuần của Nam đạt đúng `4 giờ`.

### Tính tay Tiêu chí 2: Đặt mới vượt hạn mức (Bị từ chối)
- **Thao tác bấm thử (từ dữ liệu gốc):** Nam đặt **Phòng Sen**, ngày **`2026-12-16`**, khung giờ **`10:00` – `12:00`**.
- **Kiểm tra trùng phòng:** Ngày `2026-12-16` chưa có lịch nào → không trùng.
- **Tính hạn mức:**
  - Thời lượng lịch mới: `12:00 - 10:00 = 120 phút` (`2 giờ`).
  - Tổng dự kiến: `150 + 120 = 270 phút` (`4,5 giờ`).
  - So sánh: `270 > 240` → **Vượt hạn mức** (`30 phút`).
- **Kết quả mong đợi:** Máy chủ từ chối với **HTTP `409`**, không tạo lịch mới, trả về thông báo:  
  `"Vượt hạn mức 4 giờ/tuần (đã đặt 2,5 giờ, còn lại 1,5 giờ)"`.

*(Kiểm chứng thêm cho thao tác đổi giờ làm dài thêm từ dữ liệu gốc: nếu Nam đổi lịch `Họp nhóm tuần` ngày `2026-12-14` từ `09:00–10:00` thành `09:00–12:00` = `180 phút`, tổng lịch khác của Nam là `90 phút`, tổng mới = `90 + 180 = 270 phút > 240 phút` → từ chối **HTTP `409`**, giữ nguyên lịch cũ `09:00–10:00`, trả về `"Vượt hạn mức 4 giờ/tuần (các lịch khác đã đặt 1,5 giờ, lịch này tối đa 2,5 giờ)"`.)*
