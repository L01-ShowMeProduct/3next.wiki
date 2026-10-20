# Critical Assumptions

Các giả định đứng sau 3Next và bằng chứng hiện có cho từng giả định.

| ID | Giả định | Bằng chứng | Rủi ro nếu sai |
|---|---|---|---|
| A1 | Sinh viên có lịch dày thường mất công gom việc từ nhiều nguồn và tự quyết định thứ tự làm, đến mức bỏ sót hoặc làm trễ. Công cụ họ đang dùng chưa giải quyết được | Có một phần từ khảo sát, xem [[Evidence Evaluation]] | Rất cao: nếu sai thì không có vấn đề để giải quyết |
| A2 | Người dùng muốn AI chọn giúp việc làm trước và tin gợi ý đó | Yếu, xem [[Evidence Evaluation]] | Cao |
| A3 | AI tách đúng task, deadline, ưu tiên từ câu tiếng Việt (mục tiêu ≥80%) | Chưa có, mới có bản mock | Cao |
| A4 | Sinh viên muốn ghi bằng giọng nói khi đi đường hoặc giữa giờ học | Yếu, xem [[Evidence Evaluation]] | Trung bình (có text làm phương án dự phòng) |
| A5 | Thông báo nhắc việc gấp có ích, không gây phiền | Chưa có | Trung bình |
| A6 | Người dùng muốn xem Top 3 trên widget mà không mở app | Chưa có | Thấp (tính năng phụ) |
| A7 | Sinh viên chịu trả khoảng 39.000 VNĐ/tháng | Chưa có | Thấp trong môn học, cao nếu làm thật |

Từ desk research: Todoist Ramble đã ghi task bằng giọng nói tiếng Việt, nên ghi nhanh bằng giọng nói không còn là điểm khác biệt. Xem [[Existing Solutions]].

## Giả định chọn kiểm chứng trước: A1

Phát biểu cụ thể: phần lớn sinh viên có lịch dày đã gặp ít nhất một lần quên hoặc suýt trễ một việc, hoặc mất nhiều thời gian để gom và sắp xếp việc, và cách họ đang dùng (Notes, Zalo, Reminders, trí nhớ) vẫn chủ yếu là thủ công.

Lý do chọn A1:
- Nếu A1 sai, nhóm phải đổi vấn đề hoặc đối tượng. Nếu đúng một phần, nhóm đổi trọng tâm. Nên kết quả có thể làm thay đổi quyết định.
- Các giả định còn lại đều vô nghĩa nếu nỗi đau không có thật.
- Có thể kiểm tra ngay bằng phỏng vấn và khảo sát, không cần prototype.

A2 và A3 cũng quan trọng nhưng cần prototype và dữ liệu thật mới đo được. Ngưỡng cho giai đoạn sau: AI tách đúng ≥80%, thứ tự Top 3 trùng lựa chọn thủ công ≥70%.

Cách kiểm chứng A1 ở [[Evidence Plan]].
