# Evidence Evaluation & Product Decisions

Quyết định cho A1 được nhóm xác nhận ngày 12/10/2026, dựa trên khảo sát Google Form (14 phản hồi hoàn chỉnh, xem [[User Research]]). Phỏng vấn chưa thực hiện.

## Bảng quyết định

| ID | Giả định | Bằng chứng | Hạn chế | Quyết định | Thay đổi trong dự án |
|---|---|---|---|---|---|
| **A1** | Vấn đề gom và sắp xếp việc là có thật, thường xuyên, và cách hiện tại chủ yếu thủ công | **Ủng hộ một phần.** 13/14 nhận task từ ≥4 nguồn. 13/14 cần ít nhất vài phút để chọn việc làm trước, 5/14 phải liệt kê hoặc bị rối. Cách ghi chủ yếu thủ công (tự nhớ là cách dùng thường xuyên nhất, 6/14; Notes 11/14; Calendar 7/14). 10/14 từng quên hoặc trễ. **Không ủng hộ:** chỉ 1–2 lần trong 3 tháng (0/14 từ 3 lần), hậu quả hay gặp nhất là làm gấp phút cuối, 4/14 không thấy phiền gì, "danh sách dài ngợp" 0/14 | Mẫu nhỏ, chọn thuận tiện, chỉ có sinh viên, lời tự kể, cửa sổ 3 tháng không khớp ngưỡng 2 tuần của [[Evidence Plan]], chưa có phỏng vấn | **Revise** | Đổi trọng tâm vấn đề từ "quên deadline" sang "việc đến từ nhiều nguồn và mất công quyết định làm gì trước". Thu hẹp đối tượng về **sinh viên** |
| A2 | Người dùng muốn và tin AI chọn Top 3 | **Yếu / đáng lo.** Nếu AI sai, 8/14 sẽ bỏ qua đề xuất, chỉ 3/14 sẽ chỉnh lại rồi tiếp tục dùng. 4 người lo AI ghi sai hoặc không đủ ngữ cảnh. 7/14 muốn thấy lý do AI ưu tiên. AI đề xuất 3 việc được 6/14 chọn là chức năng giải quyết vấn đề nhất (bằng với ghi nhanh, thấp hơn "AI tự tách câu thành task" 7/14) | Dự đoán tương lai, chưa có prototype | **Investigate further** | Giữ bước xác nhận/sửa (F4). **Bắt buộc hiển thị lý do xếp hạng** trong F5. Xem xét cho người dùng chỉnh số lượng việc hiển thị (6/14 không thấy "3" là vừa đủ) |
| A3 | AI tách đúng ≥80% với tiếng Việt | Chưa kiểm chứng. 4/14 lo AI ghi sai hoặc không đủ ngữ cảnh. "AI tự tách câu thành task" là chức năng được chọn nhiều nhất (7/14, dự đoán) | Cần prototype và bộ test | **Investigate further** | Đo sớm bằng bộ test 30 câu (T04) |
| A4 | Người dùng cần voice capture | **Yếu.** Chỉ 1/14 thích nói hơn gõ. 6/14 nói tùy tình huống, 7/14 thích gõ. 6/14 chọn tình huống "đang di chuyển". 7/14 nói mất thời gian mở app, 10/14 nói đang bận khi nhận việc | Dự đoán tương lai | **Investigate further** | Ưu tiên text trước, voice là lựa chọn bổ sung |
| A5 | Notification nhắc việc có ích | Form không hỏi | | **Investigate further** | Hỏi ở phỏng vấn |
| A6 | Người dùng muốn widget Top 3 | Form không hỏi | | **Investigate further** | Widget giữ ở mức sau MVP lõi, có điều kiện. Hỏi ở phỏng vấn |
| A7 | Chịu trả khoảng 39.000 VNĐ/tháng | Form không hỏi | | **Investigate further** | Canvas ghi là giả định |

## Một số điểm rút ra

- **Đối thủ thực sự là trí nhớ, Notes và Google Calendar**, không phải Todoist (chỉ 3/14 dùng). Phần Existing Solutions đã cập nhật.
- **Lý do không ghi ngay** chủ yếu là đang bận (10/14) và nghĩ rằng mình sẽ nhớ (10/14). Phần "mất thời gian mở app" (7/14) ủng hộ ý tưởng giảm ma sát khi capture.
- **Yêu cầu mới ghi nhận:** đồng bộ Google Calendar (1 người nêu). Chưa đưa vào MVP.

## Cách nhóm đã đánh giá

1. **Tìm thấy gì:** xem [[User Research]] mục 3.1.
2. **Mâu thuẫn:** xem mục 4 của [[User Research]]. Đáng chú ý nhất là nỗi đau có thật nhưng ít và nhẹ, và niềm tin vào AI thấp khi AI sai.
3. **Hạn chế:** xem mục 5 của [[User Research]].
4. **Theo ngưỡng đã đặt trước** trong [[Evidence Plan]]: ngưỡng ủng hộ là ≥6/8 người kể tình huống cụ thể gần đây và cách xử lý chủ yếu thủ công. Form cho kết quả 10/14 (khoảng 5,7/8) với cửa sổ 3 tháng thay vì 2 tuần, vẫn dưới ngưỡng ủng hộ. Vì vậy không kết luận Keep. Nhóm chọn **Revise** cho A1: giữ hướng chung, nhưng chỉnh trọng tâm vấn đề và đối tượng, đồng thời vẫn cần phỏng vấn để kiểm chứng thêm.
5. **Việc cần làm tiếp:** phỏng vấn người thật (T12) để hỏi sâu về tình huống cụ thể gần đây và xem hiện vật, ưu tiên những người đã đồng ý dùng thử (12/14 trong form). Phần phỏng vấn mô phỏng trong [[User Research]] mục 3.2 do AI đóng vai, không được tính vào đánh giá ở trang này.

## Nhật ký thay đổi sản phẩm

| Ngày | Thay đổi | Lý do (bằng chứng) |
|---|---|---|
| 12/10/2026 | A1: Revise. Đổi trọng tâm vấn đề từ "quên deadline" sang "việc đến từ nhiều nguồn và mất công quyết định làm gì trước". Thu hẹp đối tượng về sinh viên. F5 phải hiển thị lý do xếp hạng | Khảo sát Google Form (lúc đó 12 phản hồi hoàn chỉnh): 11/12 nhận task từ ≥4 nguồn, 11/12 cần vài phút để chọn việc làm trước; quên/trễ chỉ 1–2 lần trong 3 tháng; không có dữ liệu người đi làm; 6/12 muốn thấy lý do AI ưu tiên |
| 20/10/2026 | Cập nhật số liệu với 14 phản hồi hoàn chỉnh. Quyết định A1 không đổi | Kết quả tương tự: 13/14 nhận task từ ≥4 nguồn, 10/14 từng quên hoặc trễ (1–2 lần), 0/14 từ 3 lần; 8/14 sẽ bỏ qua đề xuất nếu AI sai |

Các thay đổi đã được phản ánh trong [[Project Direction]], [[Business Canvas]] và [[Traceability]].
