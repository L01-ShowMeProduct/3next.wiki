# Impact-Effort Matrix

## Core value

User capture một câu nói hoặc dòng chữ lộn xộn, và ngay lập tức biết được **3 việc quan trọng nhất** cần làm tiếp theo.

## Core flow

**Capture (text / voice) → AI tách task, deadline, priority → Xếp hạng → Màn hình Top 3 → Notification khi có việc gấp**

## Danh sách feature ứng viên

| # | Feature | Impact | Effort | Vào MVP? |
|---|---|---|---|---|
| F1 | Capture bằng text | High| Low| ✅ |
| F2 | Capture bằng voice |High |Low–Medium | ✅|
| F3 | AI tách task / deadline / priority |High |High | ✅|
| F4 | Xác nhận / sửa task trước khi lưu | High| Low| ✅|
| F5 | Xếp hạng và màn hình Top 3 | High |High | ✅ (điểm khác biệt chính)|
| F6 | Đánh dấu hoàn thành task | High| Low| ✅|
| F7 | Push notification khi có việc gấp | High |Medium | ✅|
| F8 | Widget Top 3 (Android) | Chưa rõ (cần kiểm chứng A6) | High | ⏳ Sau MVP lõi, có điều kiện |

> ⚠️ **F5 là điểm khác biệt chính** so với Todoist Ramble (xem [[Existing Solutions]]), nên phải có trong MVP dù effort cao. F2 và F3 cần cho flow, nhưng bản thân chúng không còn là điểm khác biệt.

## Impact-Effort Matrix

|  | **Low Effort** | **High Effort** |
|---|---|---|
| **High Impact** | ⭐ Quick wins (làm trước): F1 Capture text, F2 Capture voice, F4 Xác nhận/sửa task, F6 Đánh dấu hoàn thành | 🏔️ Major projects (lên kế hoạch):  F3 AI tách task, F5 Xếp hạng + Top 3, F7 Push notification|
| **Low Impact** | 🧩 Fill-ins (nếu dư thời gian): Habit tracking, Chuỗi hằng ngày, Báo cáo tổng hợp | ⏳ Hoãn: F8 Widget Android (làm sau F1–F7). ❌ Bỏ qua: Widget lock screen iOS, Full note-taking, Full calendar, Team collaboration/social, Advanced project management |

![Impact-Effort Matrix](https://github.com/L01-ShowMeProduct/3next/raw/develop/docs/assets/impact-effort-matrix.png)

## Vì sao chọn các feature này
- **F1 – Capture bằng text (High / Low).** Đây là input tối thiểu của flow và là phương án dự phòng khi user không tiện nói (đang ở lớp, nơi ồn). Làm nhanh nên có thể test sớm toàn bộ pipeline AI mà chưa cần voice.

- **F2 – Capture bằng voice (High / Low–Medium).** Đây là lý do cốt lõi để làm mobile: user ghi ngay lúc đang đi đường hoặc giữa giờ học, những lúc không gõ phím được. Chỉ cần dùng speech-to-text có sẵn của điện thoại, nên effort thấp so với giá trị mang lại. Đây là điều kiện cần của flow chứ không phải điểm khác biệt, vì Todoist Ramble đã có voice.

- **F3 – AI tách task / deadline / priority (High / High).** Đây là bước biến “thông tin thô” thành “task có cấu trúc”, thiếu nó thì 3Next chỉ là Notes. Effort cao vì phải xử lý tiếng Việt tự nhiên, cách nói thời gian mơ hồ (“thứ 6 tuần sau”, “trước khi ngủ”) và một câu có thể chứa nhiều task. Độ chính xác của F3 cũng là một chỉ số đo chính (AI accuracy), nên phải đầu tư.

- **F4 – Xác nhận / sửa task trước khi lưu (High / Low).** Đây là lớp bảo hiểm cho rủi ro “AI tách sai” đã nêu trong riskiest assumption. Nếu AI sai mà user không sửa được, họ sẽ mất tin tưởng vào Top 3. Chỉ cần một màn hình xem nhanh và sửa nhanh, nên effort thấp nhưng bảo vệ được niềm tin của user. Đây cũng chính là hướng “revise” mà nhóm đã dự kiến.

- **F5 – Xếp hạng và màn hình Top 3 (High / High).** Đây là điểm khác biệt chính của 3Next: user không phải tự set ưu tiên hay lướt một danh sách dài, và giảm decision fatigue. Dù effort cao, feature này bắt buộc có trong MVP, vì nếu bỏ thì không thể kiểm chứng core hypothesis (“Top 3 giúp user hành động nhanh hơn”). Với MVP, có thể bắt đầu bằng công thức chấm điểm đơn giản dựa trên deadline và mức ưu tiên AI gán, chưa cần mô hình phức tạp.

- **F6 – Đánh dấu hoàn thành (High / Low).** Nếu không có, task xong vẫn nằm trong Top 3 và danh sách không bao giờ cập nhật. Feature này cũng cung cấp dữ liệu cho chỉ số tỉ lệ task trong Top 3 được hoàn thành, là cách đo trực tiếp xem user có làm theo gợi ý hay không. Chỉ là thao tác một chạm nên effort rất thấp.

- **F7 – Push notification khi có việc gấp (High / Medium).** Đây là giá trị mobile thứ hai (nhắc chủ động, user không cần tự nhớ mở app) và là bước cuối của core flow. Với MVP chỉ cần bản đơn giản: thông báo khi task sắp đến hạn hoặc có ưu tiên cao, chưa cần tùy chỉnh phức tạp. Notification cũng giúp user quay lại dùng mỗi ngày, hỗ trợ chỉ số số ngày sử dụng liên tiếp.

- **F8 – Widget Top 3 Android (impact chưa rõ / High effort)** hoãn sang sau MVP lõi và chỉ làm khi có bằng chứng (A6). Nhóm vẫn muốn làm widget. Chỉ làm Android, vì lock screen iOS cần Mac. Widget tiện lợi và là một phần của giá trị mobile, nhưng nó chỉ là kênh hiển thị lại cùng thông tin Top 3. Nó không ảnh hưởng đến việc kiểm chứng core hypothesis, trong khi effort cao (code native riêng cho từng nền tảng, đồng bộ dữ liệu, giới hạn cập nhật của hệ điều hành). Nếu phỏng vấn và prototype cho thấy nhu cầu xem nhanh Top 3 thì bổ sung ở milestone Beta. Xem [[MVP Scope]].

## Không đưa vào MVP

- Full note-taking system
- Full calendar interface
- Habit tracking
- Team collaboration / social
- Advanced project management
