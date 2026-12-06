# Changes since Assignment 1

Những gì đã đổi so với Assignment 1, lý do và bằng chứng.

| # | Nội dung | Assignment 1 | Hiện tại | Lý do và bằng chứng |
|---|---|---|---|---|
| 1 | Vấn đề trọng tâm | Dễ quên và trễ deadline | Việc đến từ nhiều nguồn và mất công quyết định làm gì trước | Khảo sát 14 sinh viên: 13/14 nhận việc từ 4 nguồn trở lên, 13/14 cần vài phút để chọn việc. Quên hoặc trễ chỉ 1 đến 2 lần trong 3 tháng. Xem [[Evidence Evaluation]] |
| 2 | Người dùng mục tiêu | Sinh viên và người đi làm trẻ | Sinh viên đại học | Chưa có dữ liệu về người đi làm (chỉ 1 phản hồi chưa hoàn chỉnh) |
| 3 | Top 3 | Chỉ hiển thị 3 việc | Hiển thị 3 việc kèm lý do xếp hạng | 7/14 người muốn thấy lý do, 8/14 sẽ bỏ qua gợi ý nếu AI xếp sai |
| 4 | Widget | Sau MVP lõi, làm nếu có bằng chứng | Nằm trong phạm vi MVP (Android) | Nhóm xem đây là điểm riêng của mobile: xem việc mà không cần mở app. Nhu cầu (giả định A6) chưa được khảo sát, nên sẽ kiểm tra trong kiểm thử prototype (kết quả trong case study Behance). Đã có bản demo |
| 5 | Widget trên màn hình khóa | Có trong ý tưởng ban đầu | Không làm | Android điện thoại thường không có widget trên màn hình khóa, iOS cần máy Mac. Phần thiết kế W02 chỉ để tham khảo |
| 6 | Nhập liệu | Voice là điểm nhấn | Nhập chữ là mặc định, giọng nói là lựa chọn | Khảo sát: chỉ 1/14 thích nói hơn gõ, 6/14 tùy tình huống, 7/14 thích gõ |
| 7 | Trạng thái và lỗi | Chỉ có luồng chính | Thêm trạng thái lỗi, danh sách trống, mất mạng, xin quyền micro | Để người dùng không mất câu đã nhập. Có 4/14 người lo AI hiểu sai. Xem [[Design and Prototype]] |
| 8 | Lối thoát khi mất mạng | Chưa có | Có nút "Tách trên máy" khi không kết nối được | Mất mạng vẫn phải ghi được việc, không cần gọi máy chủ |
| 9 | Công nghệ | Flutter, Firebase | Flutter (Dart), backend NestJS có Swagger chạy trên Azure | Bản Flutter chạy được từ giai đoạn demo nên nhóm giữ lại. Backend tự viết thay cho Firebase |
| 10 | Kiểm chứng | Phỏng vấn, khảo sát | Thêm kiểm thử prototype với người dùng ngoài nhóm | Yêu cầu của Assignment 2 |

## Chưa đổi

- Giá trị cốt lõi: nói hoặc gõ một câu, AI tách việc, người dùng xác nhận, app chọn 3 việc nên làm tiếp.
- Các tính năng MVP F1 đến F7 (xem [[MVP Scope]]).
- Quyết định A1 là Revise (xem [[Evidence Evaluation]]).

## Những điều còn chờ kiểm chứng

- Người dùng có tin và hiểu lý do xếp hạng không (A2).
- Người dùng có thật sự cần widget không (A6). Sẽ hỏi trong kiểm thử.
- Việc sửa các điểm khả năng truy cập đã nêu trong [[Design and Prototype]].
