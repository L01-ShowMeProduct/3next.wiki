# Traceability

Chuỗi: **Evidence → User Need → Requirement → User Story → MVP Feature → User Flow → Development Task**.

> **Lưu ý trung thực về bằng chứng:** phần nghiên cứu người dùng chưa được thực hiện, nên cột Evidence chủ yếu ghi **H = giả định của nhóm** (chờ kiểm chứng bằng [[Evidence Plan]]) hoặc **D = desk research** ([[Existing Solutions]]). Khi có phỏng vấn, thay bằng mã tham chiếu như `P3`, `P5` trong [[User Research]].

## Nhu cầu

| ID | Nhu cầu | Bằng chứng hiện có |
|---|---|---|
| N1 | Gom việc từ nhiều nguồn nhanh, không nhập tay | H (A1). D: các app task hiện yêu cầu tự nhập hoặc tự đặt ưu tiên |
| N2 | Ghi lại việc khi không tiện gõ | H (A4). D: Todoist Ramble và Siri đã có voice, nên nhu cầu có thể tồn tại |
| N3 | Biết nên làm việc nào trước | H (A2). D: chưa app phổ thông nào tự chọn Top N, Motion có nhưng đắt |
| N4 | Giữ quyền kiểm soát và tin kết quả AI | H (A2, A3) |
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
