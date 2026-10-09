# Critical Assumptions

Danh sách các giả định đứng sau 3Next, mỗi giả định kèm trạng thái bằng chứng hiện có.

## Danh sách giả định

| ID | Giả định | Bằng chứng hiện có | Mức rủi ro nếu sai |
|---|---|---|---|
| **A1** | Sinh viên có lịch dày thường xuyên mất công gom task từ nhiều nguồn và tự quyết định thứ tự làm, đến mức bỏ sót hoặc làm trễ việc. Các công cụ họ đang dùng chưa giải quyết được | Chưa có. Mới là quan sát của nhóm | **Rất cao**: nếu sai thì không có vấn đề để giải quyết |
| A2 | Người dùng thực sự muốn **AI chọn giúp** việc làm trước, và sẵn sàng tin gợi ý đó | Chưa có | Cao |
| A3 | AI tách đúng task / deadline / priority từ câu tiếng Việt tự nhiên (mục tiêu ≥80%) | Chưa có, mới có bản mock | Cao |
| A4 | Sinh viên muốn ghi bằng giọng nói trong các bối cảnh đi đường, giữa giờ học | Chưa có | Trung bình (có text là phương án dự phòng) |
| A5 | Notification nhắc việc gấp có ích, không bị coi là phiền | Chưa có | Trung bình |
| A6 | Người dùng muốn xem Top 3 trên widget mà không mở app | Chưa có | Thấp (tính năng phụ) |
| A7 | Sinh viên chịu trả khoảng 39.000 VNĐ/tháng | Chưa có | Thấp ở giai đoạn môn học, cao nếu phát triển thương mại |

Từ desk research có một điều rút ra được: Todoist Ramble đã ghi task bằng giọng nói tiếng Việt, nên "ghi nhanh bằng giọng nói" không còn là điểm khác biệt. Xem [[Existing Solutions]].

## Giả định được chọn kiểm chứng trước: A1

**Phát biểu cụ thể:** Trong 2 tuần gần nhất, phần lớn sinh viên HCMUT có lịch dày đã gặp ít nhất một lần quên hoặc suýt trễ một việc, hoặc mất đáng kể thời gian để gom và sắp xếp việc cần làm, và cách họ đang dùng (Notes, Zalo, Reminders, trí nhớ) vẫn chủ yếu là thủ công.

### Vì sao chọn A1
- **Có thể làm thay đổi quyết định.** Nếu sai, nhóm phải đổi vấn đề hoặc đối tượng. Nếu đúng một phần, nhóm đổi trọng tâm (ví dụ chỉ làm capture nhanh, bỏ Top 3).
- **Là điều kiện cho mọi giả định còn lại.** A2 đến A6 đều vô nghĩa nếu nỗi đau không có thật.
- **Kiểm được ngay trong thời hạn Assignment 1** bằng phỏng vấn, không cần prototype hoàn chỉnh.

### Vì sao chưa chọn A2 và A3 lúc này
A3 (độ chính xác AI) và A2 (tin vào Top 3) quan trọng, nhưng cần prototype và dữ liệu thật mới đo được. Nhóm đã đặt ngưỡng cho giai đoạn sau: AI tách đúng ≥80%, thứ tự Top 3 trùng lựa chọn thủ công ≥70%. Hai giả định này được để lại cho Assignment sau.

Cách kiểm chứng A1 nằm ở [[Evidence Plan]].
