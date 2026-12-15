# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt ngày trong khoảng 14 ngày kể từ hôm nay, tính cả ngày thứ 14; kiểm tra ở giao diện và tại máy chủ.
- Không làm: hạn mức theo người, duyệt ngoại lệ và làm màn quản trị thay đổi giới hạn.
- Quyết định giữ nguyên hiện có: thay đổi giờ của một lịch đã đặt **không** kiểm tra lại cửa sổ ngày đặt phòng, vì ngày của lịch không thay đổi. Quyết định này được giữ lại từ spec hiện tại; team answers không đề cập đến trường hợp này.

## Hành vi
- Từ mốc hôm nay, ngày xa nhất còn được đặt là hôm nay cộng 14 ngày, tính cả hai đầu mốc.
- Hôm nay được đặt. Ngày trước hôm nay không được đặt.
- Đặt lịch mới hoặc yêu cầu đặt lại qua máy chủ phải tuân thủ cửa sổ ngày. Máy chủ là lớp bắt buộc và phải từ chối yêu cầu vi phạm ngay cả khi người dùng bỏ qua giao diện.
- Khi từ chối do quá xa, lời báo phải ghi rõ ngày xa nhất còn đặt được (ngày hôm nay cộng 14 ngày).
- Khi từ chối do ngày đã qua, lời báo cũng phải cho biết ngày hiện tại/giới hạn hợp lệ là hôm nay trở đi.
- Lịch đã đặt trước khi giới hạn này được áp dụng vẫn giữ nguyên, kể cả khi ngày của lịch xa hơn 14 ngày hoặc đã qua hôm nay.
- Không có màn quản trị cho thay đổi số ngày giới hạn.
- Đổi giờ lịch hiện có không kích hoạt kiểm tra lại cửa sổ ngày vì chỉ thay đổi giờ, không thay đổi ngày.

## Quy tắc đã chốt
1. Cửa sổ đặt ngày: 14 ngày kể từ hôm nay, tính cả ngày thứ 14.
2. Hôm nay được đặt; ngày đã qua không được đặt.
3. Lịch đã đặt trước đó giữ nguyên, bất kể có nằm ngoài cửa sổ hiện tại hay không.
4. Máy chủ bắt buộc áp dụng quy tắc; kiểm tra giao diện chỉ là bổ sung.
5. Lời báo lỗi cho yêu cầu quá xa phải nêu ngày xa nhất còn đặt được.
6. Không làm màn quản trị.

## Tiêu chí nghiệm thu
Các ví dụ dùng ngày hôm nay là 2026-12-15 để tạo thành các mốc tính toán cụ thể.

### Biên hợp lệ và biên không hợp lệ
1. **GIVEN** hôm nay là 2026-12-15  
   **WHEN** người dùng đặt phòng cho ngày 2026-12-15  
   **THEN** máy chủ/phần đặt phòng chấp nhận lịch và không trả lỗi cửa sổ ngày.

2. **GIVEN** hôm nay là 2026-12-15  
   **WHEN** người dùng đặt phòng cho ngày 2026-12-29 (ngày thứ 14)  
   **THEN** máy chủ/phần đặt phòng chấp nhận lịch và không trả lỗi cửa sổ ngày.

3. **GIVEN** hôm nay là 2026-12-15  
   **WHEN** người dùng đặt phòng cho ngày 2026-12-30 (ngày thứ 15)  
   **THEN** yêu cầu bị từ chối và lỗi nêu rõ “Ngày xa nhất còn đặt được là 2026-12-29”.

4. **GIVEN** hôm nay là 2026-12-15  
   **WHEN** người dùng đặt phòng cho ngày 2026-12-14  
   **THEN** yêu cầu bị từ chối vì ngày đã qua.

### Duyệt yêu cầu ở máy chủ
5. **GIVEN** hôm nay là 2026-12-15 và giao diện không chặn ngày không hợp lệ  
   **WHEN** một client gọi trực tiếp máy chủ để đặt phòng cho ngày 2026-12-30  
   **THEN** máy chủ từ chối yêu cầu, không tạo lịch, và phản hồi lỗi nêu ngày xa nhất là 2026-12-29.

6. **GIVEN** hôm nay là 2026-12-15 và giao diện không chặn ngày không hợp lệ  
   **WHEN** một client gọi trực tiếp máy chủ để đặt phòng cho ngày 2026-12-14  
   **THEN** máy chủ từ chối yêu cầu, không tạo lịch, và phản hồi lỗi cho biết ngày hợp lệ bắt đầu từ 2026-12-15.

### Lịch cũ và đổi giờ
7. **GIVEN** đã có một lịch được đặt cho ngày 2027-01-10 trước khi cửa sổ được áp dụng  
   **WHEN** ngày hôm nay trở thành 2026-12-15 và hệ thống xử lý danh sách lịch hiện có  
   **THEN** lịch ngày 2027-01-10 vẫn giữ nguyên.

8. **GIVEN** đã có một lịch cho ngày 2026-12-29 với giờ ban đầu  
   **WHEN** người dùng đổi giờ của lịch này và không thay đổi ngày 2026-12-29  
   **THEN** thay đổi giờ được chấp nhận mà không kiểm tra lại cửa sổ ngày.
