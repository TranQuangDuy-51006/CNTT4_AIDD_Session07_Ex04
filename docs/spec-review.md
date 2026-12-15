# Rà soát spec giới hạn đặt phòng trước

## Bảng chỗ hở tự lập trước khi hỏi agent

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | “chỉ cho đặt trong khoảng một tháng tới” | Đổi điều đã chốt | Thay bằng tối đa 14 ngày kể từ hôm nay; ngày thứ 14 được tính. |
| 2 | “Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.” | Bỏ ngỏ / thiếu | Tính ngày thứ 14; hôm nay đặt được, ngày trước hôm nay không đặt được. |
| 3 | “Lịch đã đặt từ trước ... sẽ bị hủy hoặc giữ nguyên.” | Bỏ ngỏ | Giữ nguyên tất cả lịch đã có, kể cả lịch ngoài cửa sổ. |
| 4 | “Giới hạn được kiểm ở màn Đặt phòng.” | Đổi điều đã chốt | Máy chủ bắt buộc từ chối ngày không hợp lệ; kiểm tra giao diện chỉ là bổ sung. |
| 5 | “hiện lời báo khi vượt” / “báo lỗi phù hợp” | Thiếu | Lỗi ngày quá xa phải ghi ngày xa nhất còn đặt được. |
| 6 | “Nếu muốn, thêm màn quản trị để đổi số ngày.” | Bỏ ngỏ | Không làm màn quản trị theo câu trả lời của nhóm. |
| 7 | “Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.” | Chưa có câu trả lời trong team answers | Giữ quyết định đã có trong spec: đổi giờ không kiểm lại cửa sổ ngày. Lý do: thao tác không đổi ngày; giữ hành vi hiện tại và tránh chặn lịch đã đặt chỉ vì giới hạn thay đổi. |

## Đối chiếu với lượt duyệt của agent

Agent xác nhận các điểm 1–6, đồng thời nêu rõ rằng quy tắc đổi giờ không mâu thuẫn với câu trả lời nhóm, nhưng nhóm chưa trả lời trực tiếp. Agent không bỏ sót điểm nào trong bảng tự lập và không báo nhầm điểm nào là mâu thuẫn. Nhận định rằng mục màn quản trị có thể đã hàm ý là ngoài phạm vi là chưa đủ để chốt: chữ “nếu muốn” vẫn để lựa chọn mở, nên phải chốt rõ là không làm.

## Quyết định cuối

- Các quy tắc 1–6 được sửa theo `team-answers.md`.
- Quy tắc đổi giờ được giữ như lựa chọn thiết kế hiện có vì không có câu trả lời của nhóm phủ định nó; lý do được ghi ngay trong spec.
- Lỗi cho ngày đã qua được chọn hiển thị rõ đó là ngày đã qua, để người dùng phân biệt với lỗi vượt ngày tối đa. Đây là quyết định bổ sung vì team answers không quy định câu chữ lỗi này.
- Đã đọc lại spec sau khi agent sửa; các tiêu chí có ngày cụ thể cho hôm nay `2026-12-15`, ngày biên `2026-12-29`, ngày vượt biên `2026-12-30`, ngày quá khứ `2026-12-14`, và đường gọi trực tiếp máy chủ.
