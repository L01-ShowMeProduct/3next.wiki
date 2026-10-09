# User Stories

Mỗi story truy vết về một nhu cầu (N) và một feature (F). Trạng thái bằng chứng của các nhu cầu xem ở [[Traceability]]. Phần lớn nhu cầu hiện là **giả định chờ kiểm chứng**.

| ID | User story | Nhu cầu | Feature | Flow |
|---|---|---|---|---|
| US1 | Là một sinh viên vừa nghe giảng viên báo deadline, tôi muốn gõ nhanh một câu chứa nhiều việc, để khỏi phải nhập từng việc và từng trường dữ liệu. | N1 | F1 | Flow 1 |
| US2 | Là một sinh viên đang đi đường hoặc vừa ra khỏi lớp, tôi muốn nói thay vì gõ, để ghi lại việc ngay trước khi quên. | N2 | F2 | Flow 1 |
| US3 | Là một sinh viên có nhiều việc từ nhiều nguồn, tôi muốn app tự tách thành từng việc kèm deadline và mức ưu tiên, để khỏi phải tự gom và nhập tay. | N1 | F3 | Flow 1 |
| US4 | Là một sinh viên, tôi muốn xem và sửa các việc AI vừa tách trước khi lưu, để chắc rằng deadline và nội dung đúng và tôi còn kiểm soát. | N4 | F4 | Flow 1 |
| US5 | Là một sinh viên có nhiều deadline chồng chéo, tôi muốn thấy đúng 3 việc nên làm tiếp theo kèm lý do, để khỏi phải tự sắp xếp và quyết định. | N3, N4 | F5 | Flow 2 |
| US6 | Là một sinh viên, tôi muốn đánh dấu việc đã xong bằng một chạm, để danh sách Top 3 luôn phản ánh việc còn lại. | N3 | F6 | Flow 2 |
| US7 | Là một sinh viên hay bận học, tôi muốn được nhắc khi có việc gấp sắp đến hạn, để khỏi phải tự nhớ mở app kiểm tra. | N5 | F7 | Flow 2 |
| US8 *(sau MVP lõi, có điều kiện)* | Là một sinh viên, tôi muốn xem Top 3 ngay trên màn hình chính, để biết nên làm gì mà không phải mở app. | N6 | F8 | — |

## Tiêu chí chấp nhận ngắn

| Story | Chấp nhận khi |
|---|---|
| US1 | Nhập một câu nhiều việc và nhận danh sách việc ở bước xác nhận |
| US2 | Nói một câu, văn bản hiện ra để kiểm tra; nếu không nhận dạng được thì chuyển sang nhập text |
| US3 | Mỗi việc có nội dung, deadline (có thể trống) và mức ưu tiên; câu không có deadline không bị bịa deadline |
| US4 | Sửa hoặc xóa từng việc trước khi lưu |
| US5 | Luôn hiển thị tối đa 3 việc, kèm lý do xếp hạng, cho đổi thứ tự |
| US6 | Đánh dấu xong thì việc biến khỏi Top 3 và Top 3 được xếp lại |
| US7 | Nhận thông báo khi việc có mức gấp cao hoặc sắp đến hạn; mở thông báo dẫn tới Top 3 |
| US8 | Widget hiển thị Top 3 và cập nhật sau khi xác nhận hoặc hoàn thành |
