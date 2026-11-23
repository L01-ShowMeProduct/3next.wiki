# Traceability

Chuỗi: **Evidence → User Need → Requirement → User Story → MVP Feature → User Flow → Development Task**.

> **Lưu ý về bằng chứng:** cột Evidence ghi **Form** = khảo sát Google Form 14 sinh viên ([[User Research]], mục 3.1, phần lớn là lời tự kể hoặc dự đoán nên yếu), **D** = desk research ([[Existing Solutions]]), **H** = giả định của nhóm chưa kiểm chứng. **M1 đến M5** = phỏng vấn 5 sinh viên ngày 20/10/2026 ([[User Research]], mục 3.2). Các dòng bên dưới chủ yếu vẫn ghi Form, D, H, chưa gắn mã M vào từng dòng.

## Nhu cầu

| ID | Nhu cầu | Bằng chứng hiện có |
|---|---|---|
| N1 | Gom việc từ nhiều nguồn nhanh, không nhập tay | Form: 13/14 nhận task từ ≥4 nguồn; 4/14 phiền vì phải nhập nhiều bước. D: các app task hiện yêu cầu tự nhập hoặc tự đặt ưu tiên |
| N2 | Ghi lại việc khi không tiện gõ | Form (yếu): 10/14 đang bận khi nhận việc, 7/14 mất thời gian mở app, nhưng chỉ 1/14 thích nói hơn gõ. D: Todoist Ramble và Siri đã có voice |
| N3 | Biết nên làm việc nào trước | Form: 13/14 cần ít nhất vài phút để chọn, 5/14 phải liệt kê hoặc bị rối; AI đề xuất 3 việc được 6/14 chọn là chức năng giải quyết vấn đề nhất (dự đoán). D: chưa app phổ thông nào tự chọn Top N |
| N4 | Giữ quyền kiểm soát và tin kết quả AI | Form (dự đoán): nếu AI sai, 8/14 bỏ qua đề xuất; 7/14 muốn thấy lý do; 4/14 lo AI ghi sai hoặc không đủ ngữ cảnh |
| N5 | Được nhắc chủ động | H (A5) |
| N6 | Xem nhanh việc cần làm không mở app | H (A6) |

## Ma trận truy vết

| Need | Requirement | Story | Feature | Flow | Task |
|---|---|---|---|---|---|
| N1 | R1: nhận input text nhiều việc | US1 | F1 | Flow 1 | T01 |
| N2 | R2: speech-to-text, có phương án dự phòng | US2 | F2 | Flow 1 | T02 |
| N1 | R3: tách task, deadline, priority từ tiếng Việt | US3 | F3 | Flow 1 | T03, T04 |
| N4 | R4: xác nhận / sửa trước khi lưu | US4 | F4 | Flow 1 | T05 |
| N3, N4 | R5: xếp hạng, hiển thị tối đa 3 việc kèm lý do | US5 | F5 | Flow 2 | T06, T07 |
| N3 | R6: đánh dấu hoàn thành, lưu trạng thái | US6 | F6 | Flow 2 | T08 |
| N5 | R7: thông báo việc gấp | US7 | F7 | Flow 2 | T09 |
| N6 | R8: widget Top 3 (có điều kiện) | US8 | F8 | — | T11 |
| (nhánh lỗi) | R9: xử lý lỗi, không mạng, từ chối quyền | US2, US3 | F2, F3 | Flow 1 | T10 |
| A1 | Thu thập bằng chứng nghiên cứu | — | — | — | T12 |

Danh sách task đầy đủ và người phụ trách: [[Project Plan]].

## Từ tính năng đến màn hình Figma

| Feature | User story | Màn hình trong prototype |
|---|---|---|
| F1 Ghi bằng chữ | US1 | G01 Ghi việc trống, G02 Ghi việc có nội dung |
| F2 Ghi bằng giọng nói | US2 | G03 Đang ghi âm, G04 Xem lại lời nói, P01 và P02 (quyền micro) |
| F3 AI tách việc | US3 | G05 Đang xử lý, G05e (lỗi), G05o (mất kết nối), E01 và E03 |
| F4 Xác nhận và sửa | US4 | X01 Xác nhận 4 việc, X02 và X02b Chỉnh hạn, X03 Xác nhận sau chỉnh |
| F5 Top 3 kèm lý do | US5 | T01 Top 3, T02 Tất cả |
| F6 Hoàn thành | US6 | T03 Top 3 sau hoàn thành, T04 Đã xong, T05 Tất cả sau hoàn thành |
| F7 Nhắc việc | US7 | N01 Nhắc việc sắp đến hạn |
| F8 Widget | US8 | W01 Widget màn hình chính. W02 (màn hình khóa) chỉ để tham khảo |
| Trạng thái trống | US5 | E02 Danh sách trống |

Các luồng tương ứng ở [[User Flows]], chi tiết thiết kế ở [[Design and Prototype]].
