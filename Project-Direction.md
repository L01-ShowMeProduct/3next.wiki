# Project Direction

## Sản phẩm

**3Next — AI Quick Capture & Next Action Assistant.** Người dùng nói hoặc gõ một câu lộn xộn, AI tách thành task có deadline và mức ưu tiên, rồi app chỉ hiển thị **3 việc nên làm tiếp theo**.

## Vấn đề

Sinh viên nhận task và deadline từ nhiều nguồn rời rạc: giảng viên nói miệng trên lớp, tin nhắn nhóm Zalo, thông báo LMS, lời dặn của bạn cùng nhóm. Họ phải tự gom lại thành việc cụ thể, rồi tự quyết định làm việc nào trước. Hệ quả mà nhóm đang giả định: dễ quên, nộp trễ, và tốn công suy nghĩ mỗi lần phải chọn.

> Đây là **giả định của nhóm**, chưa được kiểm chứng bằng nghiên cứu người dùng. Xem [[Critical Assumptions]] và [[Evidence Plan]].

## Người dùng mục tiêu

Sinh viên đại học có lịch dày và nhiều deadline chồng chéo trong cùng một khoảng thời gian (nhóm bắt đầu với sinh viên HCMUT từ năm 2 trở lên, vì họ có nhiều môn có đồ án và deadline song song).

## Bối cảnh xảy ra vấn đề

Nhu cầu ghi và sắp xếp việc xuất hiện ở bốn thời điểm: **đang đi đường, giữa giờ học, đầu ngày, trước khi ngủ**. Đó đều là lúc không tiện mở app phức tạp hoặc gõ nhiều.

## Người dùng đang xử lý thế nào (giả định ban đầu)

- Ghi tự do vào Notes hoặc nhắn cho chính mình trên Zalo: nhanh, nhưng không có cấu trúc, không nói việc nào làm trước.
- Dùng Reminders / Todoist: phải tự nhập từng field và tự đặt mức ưu tiên.
- Nhớ trong đầu.

Không có bước nào tự động biến "thông tin thô" thành "danh sách đã xếp hạng". Phần này sẽ được kiểm tra lại bằng phỏng vấn, xem [[User Research]].

## Hướng giải pháp

1. Capture bằng text hoặc voice, một câu có thể chứa nhiều việc.
2. AI tách task, deadline, priority.
3. Người dùng xác nhận hoặc sửa trước khi lưu (để kiểm soát lỗi của AI).
4. App xếp hạng và chỉ hiển thị Top 3.
5. Notification nhắc việc gấp.

Điểm khác biệt so với các công cụ hiện có nằm ở bước 4: không chỉ ghi nhanh, mà **chọn giúp** việc nên làm tiếp theo. Chi tiết ở [[Existing Solutions]].

## Mục tiêu và cách đo

| Mục tiêu | Cách đo |
|---|---|
| Capture nhanh hơn cách hiện tại | Thời gian và số thao tác để ghi một task |
| AI tách task / deadline / priority đúng | Tỉ lệ task AI tách đúng |
| Người dùng làm theo Top 3 | Tỉ lệ task trong Top 3 được hoàn thành |
| Người dùng quay lại dùng | Số ngày dùng liên tiếp |

## Thay đổi so với ý tưởng ban đầu

[CẦN ĐIỀN sau khi có kết quả nghiên cứu.] Ví dụ cần ghi: điều gì nhóm tin lúc đầu, bằng chứng nào làm nhóm đổi ý, và đổi phần nào (người dùng, vấn đề, tính năng). Nếu chưa đổi gì thì ghi rõ "chưa có thay đổi" kèm lý do. Xem [[Evidence Evaluation]].
