# Business Canvas

Canvas 3×3 theo yêu cầu của môn. Mỗi ô ghi rõ **Bằng chứng** hay **Giả định**. Hiện tại phần lớn nội dung còn là giả định, vì chưa có dữ liệu nghiên cứu người dùng ([[User Research]]).

| | | |
|---|---|---|
| **Problem** | **Solution** | **Value** |
| Sinh viên nhận task từ nhiều nguồn rời rạc, phải tự gom và tự quyết định làm việc nào trước, nên dễ quên và tốn công. *(Giả định A1, chưa kiểm chứng)* | Capture bằng giọng nói hoặc text, AI tách task/deadline/priority, người dùng xác nhận, app hiển thị Top 3 và nhắc việc gấp. *(Xem [[MVP Scope]])* | Từ một câu nói lộn xộn đến "3 việc nên làm tiếp" mà không phải nhập tay hay tự sắp xếp, giảm gánh nặng quyết định. *(Giả định A2)* |
| **Customer / User** | **Advantage** | **Metrics** |
| Sinh viên đại học lịch dày, nhiều deadline chồng chéo (bắt đầu với sinh viên HCMUT năm 2 trở lên). *(Cần xác nhận bằng phỏng vấn)* | Chọn sẵn Top 3 thay vì chỉ ghi nhanh (Todoist Ramble chỉ ghi nhanh), hỗ trợ tiếng Việt, giá hợp sinh viên so với Motion (từ $19/tháng). *(Bằng chứng: [[Existing Solutions]]. Lợi thế này **dễ bị sao chép**, nên cần kiểm chứng giá trị thật của Top 3)* | Thời gian capture một task; tỉ lệ AI tách đúng (mục tiêu ≥80%); thứ tự Top 3 trùng lựa chọn của người dùng (≥70%); tỉ lệ task trong Top 3 hoàn thành; số ngày dùng liên tiếp |
| **Channels** | **Costs** | **Revenue** |
| Demo trong lớp, nhóm lớp và khoa HCMUT, định hướng sau này lên Google Play. *(Giả định)* | Gọi LLM API (theo số lượt), Firebase (free tier giai đoạn đầu), thời gian phát triển của nhóm. | Giai đoạn môn học: miễn phí. Định hướng dài hạn: freemium, khoảng 39.000 VNĐ/tháng cho gói nâng cao. *(Giả định A7: chưa có bằng chứng người dùng chịu trả)* |

## Quan hệ giữa các ô

- **Problem → Customer → Channels:** vấn đề xảy ra với sinh viên lịch dày, nên kênh tiếp cận tự nhiên là nhóm lớp, khoa và buổi demo.
- **Solution → Advantage → Costs:** lợi thế nằm ở bước AI chọn Top 3, mà chính bước này làm phát sinh chi phí gọi LLM. Cần kiểm soát chi phí bằng giới hạn lượt gọi, xem gói free trong [[Existing Solutions]].
- **Value → Metrics → Revenue:** giá trị chỉ có thật nếu các chỉ số (độ chính xác, tỉ lệ làm theo Top 3) đạt ngưỡng. Nếu không đạt thì không có cơ sở thu phí.

## Điều còn là giả định

- Nỗi đau có thật và thường xuyên (A1).
- Người dùng tin vào Top 3 (A2).
- Mức giá và ý định chi trả (A7).

Canvas sẽ được cập nhật theo [[Evidence Evaluation]].
