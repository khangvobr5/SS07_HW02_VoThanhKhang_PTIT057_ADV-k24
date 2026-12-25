# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc ex07/docs/request.md và starter-booking-app/AGENTS.md, starter-booking-app/server/index.js, starter-booking-app/server/db.js. Chúng ta cần làm rõ yêu cầu của chị Linh: "Mỗi người một tuần chỉ được đặt một số giờ thôi." để viết spec hạn mức giờ đặt phòng theo tuần (chưa viết code). Hãy hỏi tôi TỪNG CÂU MỘT (mỗi lượt chỉ hỏi đúng 1 câu, kèm theo lời khuyên ngắn gọn của bạn) để làm rõ các quy tắc và trường hợp biên. Đừng hỏi gộp nhiều câu. Bắt đầu bằng câu hỏi số 1.` | Agent lần lượt hỏi từng câu một (tổng cộng 8 câu) kèm lời khuyên ngắn, bao phủ số giờ hạn mức, mốc tính tuần, lịch đã hủy, đổi giờ (`reschedule`), chuẩn hóa `owner`, mã lỗi/lời báo, người đã vượt hạn mức từ trước và ngoại lệ theo vai trò. | Kiểm tra từng câu hỏi và trả lời từng lượt: chọn khác lời khuyên ở Câu 1 (4 giờ thay vì 5 giờ), ghi "Chưa biết, cần hỏi chị Linh" ở Câu 8, và chủ động yêu cầu agent hỏi thêm trường hợp người đã vượt hạn mức từ trước ở Câu 7 để đủ 4 điểm bắt buộc. |
| 2 | `Cảm ơn bạn đã hỏi đủ 8 câu. Bây giờ hãy viết bản nháp đầy đủ cho tệp docs/specs/weekly-quota.md gồm đủ 5 phần (Vấn đề, Phạm vi, Hành vi, Trường hợp biên, Tiêu chí nghiệm thu) dựa trên toàn bộ 8 câu đã chốt. Không viết code.` | Agent trả về bản nháp đủ 5 phần cho `docs/specs/weekly-quota.md` và không viết bất kỳ dòng code nào. | Đối chiếu bản nháp với cả 8 câu đã chốt trong `answers.md`, phát hiện 3 điểm chưa chặt (mẫu lời báo khi `reschedule`, quên ghi `trim` `owner` khi lưu và định dạng hiển thị giờ lẻ, còn từ "hoặc" trong tiêu chí nghiệm thu), sửa trực tiếp khi ghi `docs/specs/weekly-quota.md` và tính tay 2 tiêu chí bằng dữ liệu mẫu tuần 14/12. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Số giờ hạn mức mỗi tuần (agent khuyên 5 giờ/tuần) | **4 giờ/tuần** (240 phút), cộng dồn tất cả phòng, tính theo phút | Chọn khác lời khuyên: chặt hơn để chống giữ phòng quá nhiều, đồng thời khớp đẹp với dữ liệu mẫu của Nam (2,5 giờ, còn lại 1,5 giờ) |
| Tuần tính từ thứ mấy | Tuần lịch cố định **Thứ Hai – hết Chủ Nhật** theo `date` | Phù hợp lịch làm việc tại Việt Nam, dễ tính nhẩm và kiểm thử ranh giới tuần |
| Lịch đã hủy (`cancelled_at IS NOT NULL`) | **Hoàn lại giờ** vào quỹ tuần | Nhất quán với `AGENTS.md` (*"Lịch đã hủy không hiện và không giữ chỗ"*) |
| Đổi giờ (`reschedule`) làm dài thêm | Kiểm tra `(tổng các lịch hiệu lực khác + thời lượng mới) <= 4 giờ`; vượt thì từ chối `409` và giữ nguyên lịch cũ | Chặn lách hạn mức bằng cách đặt ngắn rồi đổi dài, nhưng không tính đúp lịch đang đổi |
| Người đã vượt hạn mức từ trước (ví dụ 5 giờ) | Giữ nguyên lịch cũ, chặn đặt thêm (báo còn `0 giờ`), đổi giờ vẫn theo quy tắc tổng mới `<= 4 giờ` | Không tự hủy lịch họp đã hẹn trước, tránh nhánh ngoại lệ phức tạp |
| Ngoại lệ hạn mức cho trưởng nhóm/quản lý | **Chưa biết, cần hỏi chị Linh** (tạm đưa vào `Không làm` kèm ghi chú mở) | App chưa có đăng nhập/phân quyền nên chưa thể xác thực vai trò, cần hỏi chị Linh trước khi quyết định |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Trong phiên hỏi đáp, sau 6 câu đầu agent chưa tự hỏi đến trường hợp **người đã vượt hạn mức từ trước** (một trong 4 điểm bắt buộc của đề). Ngoài ra, khi viết bản nháp `docs/specs/weekly-quota.md`, agent viết thiếu quy tắc `trim` `owner` trước khi lưu, chưa chốt mẫu câu báo lỗi cụ thể cho `reschedule` và định dạng hiển thị giờ lẻ, đồng thời để sót cách viết bỏ ngỏ `1 giờ 35 phút (hoặc 2 giờ)` trong tiêu chí nghiệm thu.
- **Phát hiện bằng cách nào:** Đối chiếu danh sách câu hỏi với 4 yêu cầu bắt buộc ở mục 4 đề bài, sau đó đọc kỹ từng dòng bản nháp spec và đối chiếu từng câu đã chốt + tính tay lại trên dữ liệu mẫu trong `server/db.js`.
- **Đã xử lý và kiểm lại ra sao:** Chủ động yêu cầu agent hỏi thêm Câu 7 (người vượt hạn mức từ trước) và Câu 8 (ngoại lệ), sửa cả 3 điểm chưa chặt vào bản chính thức `docs/specs/weekly-quota.md`, tính tay kiểm chứng 2 tiêu chí bằng dữ liệu mẫu tuần 14/12 trong `answers.md`, và kiểm tra toàn bộ `ex07/app` không có thay đổi nào ở mã nguồn.
