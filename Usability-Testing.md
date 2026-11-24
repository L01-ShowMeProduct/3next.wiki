# Kiểm thử prototype với người dùng

Nhóm cho **3 người (A, B, C) dùng thử trực tiếp prototype ban đầu**, quan sát thao tác và trao đổi về những điểm chưa rõ. Chi tiết từng người: [[Usability-Test-Sheets]].

[Prototype được dùng để kiểm thử](https://www.figma.com/proto/7Hcd8Lb03KcxZkjDCdDmAt/Untitled--Copy---Copy-?node-id=22-1113&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=22%3A681).

## Mục tiêu và cách thực hiện

Kiểm tra người dùng có hiểu và thao tác được luồng ghi việc → chỉnh sửa → xác nhận → hoàn thành; nhận diện những điểm thiếu tương tác hoặc gây khó khăn trong prototype.

- Có 3 người tham gia, đều là sinh viên năm 3: A là Nguyễn Tiến Nam; B là Huỳnh Nhật Anh; C giữ ẩn danh.
- Thực hiện trực tiếp với prototype Figma ban đầu; nhóm quan sát thao tác và trao đổi về những điểm chưa rõ.
- Thông tin hiện có chưa ghi cụ thể ngày thử, cách tuyển người tham gia và quan hệ với nhóm. Các thông tin này cần được nhóm xác nhận nếu bổ sung vào báo cáo.

## Nội dung thử

1. Dùng nội dung mẫu để tách công việc.
2. Sửa hạn của việc “Gửi slide cho nhóm” sang 17:00 rồi lưu.
3. Đánh dấu việc gửi slide đã hoàn thành.

## Phát hiện từ kiểm thử trực tiếp

| Bằng chứng | Vấn đề phát hiện | Thay đổi sau kiểm thử |
|---|---|---|
| Cả 3 người đều thử nhấn vào ô nhập trống nhưng không có phản hồi. | Ô nhập chưa được gắn tương tác trong prototype. | Bổ sung tương tác từ ô nhập trống sang màn có nội dung mẫu để mô phỏng bước nhập. |
| A hỏi các nút ưu tiên và “Xem lời nhắn gốc” có bấm được không. | Các điều khiển này đã xuất hiện nhưng chưa có tương tác tương ứng. | Bổ sung chọn Cao/Vừa/Thấp và mở, đóng phần lời nhắn gốc. |
| B nhận xét phần chỉnh thời gian sơ sài, thiếu linh hoạt vì chỉ có 17:00 và 18:00. | Thiết kế bộ chọn giờ giới hạn lựa chọn. | Thiết kế lại thành bộ chọn giờ và phút riêng, bổ sung tương tác chọn thời gian. |

## Minh chứng và đề xuất của B

[Minh chứng khảo sát — Huỳnh Nhật Anh, sinh viên năm 3](https://drive.google.com/file/d/15Uo8cooacWiAPEr6JMJMf4iYRSNJXGjj/view?usp=sharing).

B đề xuất đa dạng nguồn nhập (PDF, DOC, ảnh và ngữ cảnh cá nhân nếu có), chọn thời gian bằng bộ chọn giờ/phút dạng cuộn và chọn ưu tiên bằng thanh trượt theo nấc (Discrete Slider), tương tự thanh chỉnh mức suy luận của ChatGPT. Chi tiết được ghi tại [[Usability-Test-Sheets]].

Các ý này là đề xuất để cân nhắc, chưa được ghi nhận là đã triển khai. Thay đổi hiện tại là bộ chọn giờ/phút riêng và các nút ưu tiên Cao/Vừa/Thấp; việc mở rộng nguồn nhập cần được cân nhắc theo phạm vi MVP.

Chưa ghi nhận đánh giá tổng thể về tính thẩm mỹ của giao diện. Các góp ý thiết kế của B tập trung vào cách nhập và lựa chọn thông tin.

## Bổ sung từ quá trình nhóm tự rà soát

Khi hoàn thiện lại prototype, nhóm bổ sung trạng thái trống riêng cho các tab **Tất cả**, **Đã xong** và các nhánh mô phỏng **thứ tự Top 3 thay đổi theo mức ưu tiên**. Đây là những điểm nhóm tự suy xét bổ sung, không phải phát hiện trực tiếp từ 3 người thử.

## Giới hạn

- Lượt thử gồm 3 người và tập trung vào một số nhiệm vụ trên prototype ban đầu, chưa bao phủ toàn bộ trải nghiệm.
- Ghi nhận chủ yếu là hành vi quan sát và phản hồi trực tiếp; không có số liệu thời gian, điểm đánh giá hoặc tỷ lệ hoàn thành được thu thập để tổng hợp.
- Các phát hiện giúp hoàn thiện khả năng sử dụng của prototype, chưa đủ để kết luận về nhu cầu sử dụng, giá trị sản phẩm hoặc độ chính xác của AI khi chạy thực tế.
- Tài liệu hiện chưa có kết quả kiểm thử lại bản cải tiến.

## Kết quả & quyết định

Nhóm hoàn thiện các tương tác còn thiếu và thiết kế lại bộ chọn giờ theo phản hồi thực tế. Các nhánh bổ sung giúp prototype mô phỏng đầy đủ hơn quá trình ghi việc, chỉnh sửa, xác nhận và xem danh sách. Hiệu quả đối với người dùng cần được xác nhận qua lượt kiểm thử tiếp theo.

[Thiết kế sau cải tiến](https://www.figma.com/design/4RREZGItQj0N0mV3ZdMH3W/Untitled--Copy-?node-id=0-1) · [Prototype sau cải tiến](https://www.figma.com/proto/4RREZGItQj0N0mV3ZdMH3W/Untitled--Copy-?node-id=22-681&starting-point-node-id=22%3A681).
