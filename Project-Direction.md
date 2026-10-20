# Project Direction

## Sản phẩm

3Next (AI Quick Capture & Next Action Assistant) là app cho phép người dùng nói hoặc gõ một câu, AI tự tách thành các task kèm deadline và mức ưu tiên, rồi chỉ hiển thị 3 việc nên làm tiếp theo.

## Vấn đề

Sinh viên nhận việc từ nhiều nơi: giảng viên nói trên lớp, nhóm Zalo, thông báo LMS, bạn cùng nhóm nhắn. Họ phải tự gom lại thành từng việc, rồi tự quyết định làm việc nào trước. Việc này tốn công, và đôi khi dẫn đến quên hoặc làm gấp vào phút cuối.

Khảo sát 14 sinh viên cho thấy 13/14 người nhận việc từ 4 nguồn trở lên, và 13/14 người cần ít nhất vài phút để chọn việc làm trước. Quên hoặc trễ có xảy ra nhưng không nhiều (1–2 lần trong 3 tháng). Xem [[User Research]].

## Người dùng mục tiêu

Sinh viên đại học có lịch dày, nhiều deadline chồng nhau. Khảo sát chưa có dữ liệu về người đi làm trẻ (chỉ có 1 phản hồi chưa hoàn chỉnh), nên nhóm tập trung vào sinh viên.

## Bối cảnh

Nhu cầu ghi và sắp xếp việc thường xuất hiện lúc đang đi đường, giữa giờ học, đầu ngày và trước khi ngủ. Đây đều là lúc khó mở app phức tạp hoặc gõ nhiều.

## Cách người dùng đang xử lý

- Ghi vào Notes hoặc nhắn cho chính mình trên Zalo: nhanh nhưng không có cấu trúc, không cho biết việc nào làm trước.
- Dùng Reminders hoặc Todoist: phải tự nhập từng mục và tự đặt mức ưu tiên.
- Nhớ trong đầu.

Khảo sát cho thấy cách phổ biến nhất là tự nhớ (6/14), sau đó là Google Calendar (4/14). Chỉ 3/14 người dùng Reminders hoặc Todoist.

## Hướng giải pháp

1. Nhập bằng text hoặc voice, một câu có thể chứa nhiều việc.
2. AI tách task, deadline, mức ưu tiên.
3. Người dùng xem và sửa trước khi lưu.
4. App xếp hạng và chỉ hiện Top 3, kèm lý do.
5. Thông báo nhắc việc gấp.

Điểm khác với các công cụ hiện có là bước 4: app chọn giúp việc nên làm tiếp, thay vì chỉ ghi nhanh. Xem [[Existing Solutions]].

## Mục tiêu và cách đo

| Mục tiêu | Cách đo |
|---|---|
| Ghi nhanh hơn cách hiện tại | Thời gian và số thao tác để ghi một việc |
| AI tách đúng task, deadline, ưu tiên | Tỉ lệ task AI tách đúng |
| Người dùng làm theo Top 3 | Tỉ lệ task trong Top 3 được hoàn thành |
| Người dùng quay lại dùng | Số ngày dùng liên tiếp |

## Thay đổi so với ý tưởng ban đầu

Sau khảo sát, nhóm chọn Revise cho giả định A1 (xem [[Evidence Evaluation]]). Các thay đổi:

| Trước | Sau | Lý do |
|---|---|---|
| Vấn đề chính là dễ quên và trễ deadline | Vấn đề chính là việc đến từ nhiều nguồn và mất công quyết định làm gì trước | 13/14 nhận việc từ ≥4 nguồn, 13/14 cần vài phút để chọn. Quên hoặc trễ chỉ 1–2 lần trong 3 tháng, không ai quá 3 lần |
| Đối tượng: sinh viên và người đi làm trẻ | Chỉ tập trung vào sinh viên | Chưa có dữ liệu về người đi làm |
| Top 3 chỉ hiển thị kết quả | Top 3 kèm lý do xếp hạng | 7/14 muốn thấy lý do. 8/14 sẽ bỏ qua đề xuất nếu AI sai |
