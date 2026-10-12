# Evidence Evaluation & Product Decisions

> **TRẠNG THÁI:** quyết định cho A1 do nhóm xác nhận ngày 12/10/2026. Dựa trên khảo sát Google Form (12 sinh viên hoàn chỉnh, xem [[User Research]]). **Phỏng vấn chưa thực hiện**, nên các quyết định đều là tạm thời. Không diễn giải bằng chứng yếu cho đẹp.

## Bảng quyết định

| ID | Giả định | Bằng chứng | Hạn chế | Quyết định | Thay đổi trong dự án |
|---|---|---|---|---|---|
| **A1** | Vấn đề gom và sắp xếp việc là có thật, thường xuyên, và cách hiện tại chủ yếu thủ công | **Ủng hộ một phần.** 11/12 nhận task từ ≥4 nguồn. 11/12 cần ít nhất vài phút để chọn việc làm trước, 4/12 phải liệt kê hoặc bị rối. Cách ghi chủ yếu thủ công (tự nhớ 6/12, Notes và Calendar). 8/12 từng quên hoặc trễ. **Không ủng hộ:** chỉ 1–2 lần trong 3 tháng (0/12 từ 3 lần), hậu quả nhẹ, 4/12 không thấy phiền gì, "danh sách dài ngợp" 0/12 | Mẫu nhỏ, chọn thuận tiện, chỉ có sinh viên, lời tự kể, cửa sổ 3 tháng không khớp ngưỡng 2 tuần của [[Evidence Plan]], chưa có phỏng vấn | **Revise** | Đổi trọng tâm vấn đề từ "quên deadline" sang "việc đến từ nhiều nguồn và mất công quyết định làm gì trước". Thu hẹp đối tượng về **sinh viên** |
| A2 | Người dùng muốn và tin AI chọn Top 3 | **Yếu / đáng lo.** Nếu AI sai, 7/12 sẽ bỏ qua đề xuất, chỉ 2/12 sẽ chỉnh lại rồi tiếp tục dùng. 3 người lo AI ghi sai. 6/12 muốn thấy lý do AI ưu tiên. AI Top 3 là chức năng được chọn nhiều nhất (6/12) | Dự đoán tương lai, chưa có prototype | **Investigate further** | Giữ bước xác nhận/sửa (F4). **Bắt buộc hiển thị lý do xếp hạng** trong F5. Xem xét cho người dùng chỉnh số lượng việc hiển thị (4/12 không muốn cố định 3) |
| A3 | AI tách đúng ≥80% với tiếng Việt | Chưa kiểm chứng. 3/12 lo AI ghi sai hoặc phân tích sai | Cần prototype và bộ test | **Investigate further** | Đo sớm bằng bộ test 30 câu (T04) |
| A4 | Người dùng cần voice capture | **Yếu.** Chỉ 1/12 thích nói hơn gõ. 6/12 nói tùy tình huống, 5/12 thích gõ. 5/12 chọn tình huống "đang di chuyển". 6/12 nói mất thời gian mở app, 9/12 nói đang bận khi nhận việc | Dự đoán tương lai | **Investigate further** | Ưu tiên text trước, voice là lựa chọn bổ sung |
| A5 | Notification nhắc việc có ích | Form không hỏi | | **Investigate further** | Hỏi ở phỏng vấn |
| A6 | Người dùng muốn widget Top 3 | Form không hỏi | | **Investigate further** | Widget giữ ở mức sau MVP lõi, có điều kiện. Hỏi ở phỏng vấn |
| A7 | Chịu trả khoảng 39.000 VNĐ/tháng | Form không hỏi | | **Investigate further** | Canvas ghi là giả định |

## Một số điểm rút ra

- **Đối thủ thực sự là trí nhớ, Notes và Google Calendar**, không phải Todoist (chỉ 2/12 dùng). Phần Existing Solutions đã cập nhật.
- **Lý do không ghi ngay** chủ yếu là đang bận (9/12) và nghĩ rằng mình sẽ nhớ (9/12). Phần "mất thời gian mở app" (6/12) ủng hộ ý tưởng giảm ma sát khi capture.
- **Yêu cầu mới ghi nhận:** đồng bộ Google Calendar (1 người nêu). Chưa đưa vào MVP.

## Cách nhóm đã đánh giá

1. **Tìm thấy gì:** xem [[User Research]] mục 3.1.
2. **Mâu thuẫn:** xem mục 4 của [[User Research]]. Đáng chú ý nhất là nỗi đau có thật nhưng ít và nhẹ, và niềm tin vào AI thấp khi AI sai.
3. **Hạn chế:** xem mục 5 của [[User Research]].
4. **Theo ngưỡng đã đặt trước** trong [[Evidence Plan]]: ngưỡng ủng hộ là ≥6/8 người kể tình huống cụ thể gần đây và cách xử lý chủ yếu thủ công. Form cho kết quả 8/12 (khoảng 5,3/8) với cửa sổ 3 tháng thay vì 2 tuần, nằm giữa vùng "chưa kết luận" và "ủng hộ". Vì vậy không kết luận Keep. Nhóm chọn **Revise** cho A1: giữ hướng chung, nhưng chỉnh trọng tâm vấn đề và đối tượng, đồng thời vẫn cần phỏng vấn để kiểm chứng thêm.
5. **Việc cần làm tiếp:** phỏng vấn (T12) để hỏi sâu về tình huống cụ thể gần đây và quan sát hiện vật, ưu tiên những người đã đồng ý dùng thử (10/12 trong form).

## Nhật ký thay đổi sản phẩm

Các thay đổi đã được phản ánh trong [[Project Direction]], [[Business Canvas]] và [[Traceability]].

| Ngày | Thay đổi | Lý do (bằng chứng) |
|---|---|---|
| 12/10/2026 | A1: Revise. Đổi trọng tâm vấn đề từ "quên deadline" sang "việc đến từ nhiều nguồn và mất công quyết định làm gì trước". Thu hẹp đối tượng về sinh viên. F5 phải hiển thị lý do xếp hạng | Khảo sát Google Form, 12 sinh viên: 11/12 nhận task từ ≥4 nguồn, 11/12 cần vài phút để chọn việc làm trước; quên/trễ chỉ 1–2 lần trong 3 tháng; không có dữ liệu người đi làm; 6/12 muốn thấy lý do AI ưu tiên |
