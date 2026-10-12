# Project Direction

## Sản phẩm

**3Next — AI Quick Capture & Next Action Assistant.** Người dùng nói hoặc gõ một câu lộn xộn, AI tách thành task có deadline và mức ưu tiên, rồi app chỉ hiển thị **3 việc nên làm tiếp theo**.

## Vấn đề

Sinh viên nhận task và deadline từ nhiều nguồn rời rạc: giảng viên nói miệng trên lớp, tin nhắn nhóm Zalo, thông báo LMS, lời dặn của bạn cùng nhóm. Họ phải tự gom lại thành việc cụ thể, rồi tự quyết định làm việc nào trước. Hệ quả: tốn công suy nghĩ mỗi lần phải chọn việc làm trước, và đôi khi quên hoặc làm gấp vào phút cuối.

> Khảo sát 12 sinh viên cho thấy 11/12 nhận task từ 4 nguồn trở lên và 11/12 cần ít nhất vài phút để chọn việc làm trước. Việc quên hoặc trễ có xảy ra nhưng ít (1–2 lần trong 3 tháng). Nhóm vẫn cần phỏng vấn để kiểm chứng thêm. Xem [[User Research]], [[Critical Assumptions]] và [[Evidence Plan]].

## Người dùng mục tiêu

Sinh viên đại học có lịch dày và nhiều deadline chồng chéo trong cùng một khoảng thời gian. Chưa có dữ liệu về người đi làm trẻ (khảo sát chỉ có 1 phản hồi chưa hoàn chỉnh), nên nhóm tập trung vào sinh viên.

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

Sau khảo sát Google Form (12/10/2026), nhóm quyết định **Revise** giả định A1. Xem [[Evidence Evaluation]].

| Trước | Sau | Bằng chứng |
|---|---|---|
| Vấn đề chính là dễ quên và trễ deadline | Vấn đề chính là việc đến từ nhiều nguồn và mất công quyết định làm gì trước | 11/12 nhận task từ ≥4 nguồn; 11/12 cần vài phút để chọn; quên/trễ chỉ 1–2 lần/3 tháng, 0/12 từ 3 lần |
| Đối tượng: sinh viên và người đi làm trẻ | Tập trung vào sinh viên | Không có dữ liệu người đi làm |
| Top 3 hiển thị kết quả | Top 3 phải kèm lý do xếp hạng | 6/12 muốn thấy lý do; 7/12 sẽ bỏ qua đề xuất nếu AI sai |
