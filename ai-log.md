# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | “In a fresh isolated review, compare only ex04/docs/specs/booking-window.md against ex04/docs/team-answers.md. Do not edit files. Produce a concise table of each issue, classify as open-ended / added / changed / missing, state the source rule, and identify any likely false positives. Objective ends after this review.” | Agent tìm thấy giới hạn 14 ngày thay vì một tháng; ngày thứ 14/hôm nay/ngày quá khứ chưa được chốt rõ; lịch cũ có thể bị hủy hoặc giữ; kiểm ở giao diện chưa đủ; thông báo chưa nêu ngày xa nhất; màn quản trị còn mở. Agent ghi nhận quy tắc đổi giờ không mâu thuẫn nhưng team chưa trả lời trực tiếp. | Tự lập bảng trước khi giao việc; đối chiếu từng hàng với `team-answers.md`. Agent không bỏ sót hoặc báo nhầm điểm nào trong bảng; phần màn quản trị cần chốt rõ vì “nếu muốn” vẫn để lựa chọn mở. |
| 2 | “Using your completed Ex04 comparison, now update only ex04/docs/specs/booking-window.md to close all contradictions and open decisions against ex04/docs/team-answers.md. Keep all six settled rules explicit: 14 days from today inclusive; today allowed/past disallowed; prior bookings unchanged; server enforcement; error identifies latest allowed date; no admin screen. Preserve the existing time-change design choice, but state it explicitly as a retained design choice because the team answers do not address it. Make acceptance criteria executable with concrete given/when/then cases covering valid and invalid boundaries and server-side bypass. Do not write code or change other files. Report the exact changes and confirm no other files were edited.” | Agent sửa duy nhất spec: ghi đủ quy tắc đã chốt và thêm tiêu chí cụ thể cho ngày biên, ngày quá khứ, gọi trực tiếp server, lịch cũ và đổi giờ. | Đọc lại toàn bộ spec sau sửa, xác nhận không viết code và chỉ có file spec được sửa. Đối chiếu lại ngày mẫu `2026-12-15`, `2026-12-29`, `2026-12-30`, `2026-12-14` với quy tắc 14 ngày. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ lịch cũ không được nêu trong team answers | Không kiểm tra lại giới hạn ngày khi đổi giờ | Ngày không đổi; giữ lựa chọn hiện có trong spec và không chặn lịch đã đặt vì một giới hạn không liên quan đến thao tác đổi giờ. |
| Lỗi đặt ngày đã qua chưa có câu chữ cụ thể | Báo rõ ngày đã qua và yêu cầu chọn ngày từ hôm nay trở đi | Team chỉ yêu cầu rõ ngày tối đa khi đặt quá xa; thông báo phân biệt lỗi giúp người dùng sửa đúng dữ liệu. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Không thấy agent làm lệch hoặc bỏ thiếu nội dung đã chốt. Câu chữ lỗi cho ngày quá khứ là quyết định bổ sung, không phải quy tắc do team đưa ra.
- Phát hiện bằng cách nào: So sánh từng mục trong spec đã sửa với `team-answers.md` và bảng rà soát tự lập.
- Đã xử lý và kiểm lại ra sao: Ghi rõ đây là quyết định của người làm trong phần quyết định ở trên và giải thích lý do; xác nhận spec vẫn bao gồm tất cả quy tắc đã chốt.
