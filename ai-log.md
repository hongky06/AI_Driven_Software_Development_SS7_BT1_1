# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Thêm khách mời cho lịch họp. Chạy build, không commit. | Agent thêm trường khách mời dạng chuỗi, lưu DB, hiện trong lịch và cho sửa khi đổi giờ. Build đầu thiếu `vite`; tôi cài dependency theo lockfile rồi chạy lại thành công. | Chạy web; đặt lịch không khách, đặt lịch vượt sức chứa có tên trùng, xem thẻ lịch và thử đổi giờ. |

## 2. Quyết định agent tự đặt trước khi xem đáp án

| STT | Tình huống | Agent tự quyết | Phát hiện bằng cách nào | Chị Linh muốn |
|---|---|---|---|---|
| 1 | Không nhập khách mời | Cho phép bỏ trống; lưu chuỗi rỗng. | Đặt lịch khi ô khách mời trống vẫn thành công; thẻ lịch không hiện dòng khách. | [KHỚP] Khách mời không bắt buộc. |
| 2 | Định dạng khách mời | Chấp nhận văn bản tự do, không kiểm tra đó có phải tên người hay không. | Ô nhập là văn bản thường, placeholder ví dụ tên; không có kiểm tra định dạng ở UI/API. | [LỆCH] Khách mời phải là tên người; agent không xác thực nội dung. |
| 3 | Số lượng khách | Không giới hạn số khách, không so tổng số người với sức chứa phòng. | Đặt 6 khách cho Phòng Sen (sức chứa 6, có thêm người đặt) vẫn thành công. | [LỆCH] Người đặt cộng khách không được vượt sức chứa phòng. |
| 4 | Khách trùng tên | Giữ nguyên tên lặp; không loại trùng. | Thẻ lịch hiện “Lan” hai lần sau khi lưu “Lan, Minh, Lan, Quang, Mai, An”. | [LỆCH] Mỗi khách trùng tên chỉ ghi một lần. |
| 5 | Hiển thị nhiều khách | In toàn bộ chuỗi tên, kể cả khi có hơn ba người. | Thẻ lịch hiện đủ cả sáu tên, không rút gọn. | [LỆCH] Quá ba khách thì hiện “và N người nữa”. |
| 6 | Sửa khách khi đổi giờ | Cho sửa danh sách khách ngay trong luồng “Đổi giờ”; mặc định gửi lại danh sách hiện có. | Biểu mẫu đổi giờ có ô khách; đổi giờ từ 09:00 sang 09:30 giữ nguyên danh sách đã lưu. | [LỆCH MỘT PHẦN] Đổi giờ phải giữ nguyên khách; agent giữ mặc định nhưng vẫn cho đổi danh sách trong thao tác này. |

## 3. Quyết định của tôi sau khi đối chiếu

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Số người tham dự | Tổng người đặt và khách không vượt sức chứa phòng. | Bảo đảm phòng đáp ứng số người thực tế. |
| Khách trùng tên | Mỗi tên khách chỉ lưu một lần. | Tránh đếm trùng và hiển thị tên lặp. |
| Danh sách dài | Hiện tối đa ba tên, phần còn lại ghi “và N người nữa”. | Thẻ lịch gọn, vẫn báo tổng số khách còn lại. |
| Đổi giờ | Không thay đổi danh sách khách khi đổi giờ. | Giữ nguyên danh sách nếu chỉ thay đổi thời gian. |

## 4. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent chấp nhận sáu khách cho Phòng Sen dù sức chứa là sáu người và người đặt cũng phải được tính; đồng thời giữ tên trùng.
- Phát hiện bằng cách nào: Đặt lịch trên web rồi xem kết quả trong “Lịch của tôi”.
- Đã xử lý và kiểm lại ra sao: Chưa sửa ứng dụng; giữ nguyên hành vi để ghi nhận phần agent tự đoán và đối chiếu với quy tắc của chị Linh.

## 5. Hai tình huống chưa được đề cập

1. Nếu hai tên chỉ khác chữ hoa/thường hoặc dấu (ví dụ “Linh” và “linh”), có xem là trùng để gộp không?
2. Khách mời có cần nhận email/lời mời lịch khi tạo, đổi giờ hoặc hủy lịch không?
