# MVP Scope

## Mục tiêu chính của người dùng

Ghi lại nhanh những việc vừa nhận được và biết ngay nên làm việc nào trước.

## Core value path

**Capture (text / voice) → AI tách task, deadline, priority → Người dùng xác nhận / sửa → Xếp hạng → Top 3 → Đánh dấu hoàn thành → Notification khi có việc gấp**

Đây là con đường nhỏ nhất vẫn kiểm chứng được giá trị cốt lõi: "Top 3 giúp tôi hành động nhanh hơn".

## Feature trong MVP

| ID | Feature | Vì sao cần | Truy vết |
|---|---|---|---|
| F1 | Capture bằng text | Input tối thiểu và là phương án dự phòng khi không nói được | US1, N1 |
| F2 | Capture bằng voice | Lý do chính để làm mobile | US2, N2 |
| F3 | AI tách task / deadline / priority | Biến thông tin thô thành task có cấu trúc | US3, N1 |
| F4 | Xác nhận / sửa task trước khi lưu | Giảm rủi ro AI tách sai, giữ niềm tin | US4, N4 |
| F5 | Xếp hạng và màn hình Top 3 | **Điểm khác biệt chính**, cần để kiểm chứng core hypothesis | US5, N3 |
| F6 | Đánh dấu hoàn thành | Giữ Top 3 luôn cập nhật, cho dữ liệu đo | US6, N3 |
| F7 | Notification việc gấp | Giá trị mobile thứ hai, nhắc chủ động | US7, N5 |

Lý do chi tiết từng feature: [[Impact-Effort Matrix]].

## Widget Android (F8)

| ID | Feature | Ghi chú |
|---|---|---|
| F8 | Widget Top 3 trên màn hình chính Android | Nằm trong phạm vi MVP từ Assignment 2. Đã có bản demo trong `android-widget/`. Nhu cầu của người dùng (A6) sẽ được kiểm tra trong [[Usability Testing]]. Rủi ro: cần code native Kotlin hoặc XML. Truy vết: US8, N6. Xem [[Changes since Assignment 1]] |

## Loại khỏi MVP

- Ghi chú dài (full note-taking)
- Giao diện lịch đầy đủ
- Theo dõi thói quen
- Cộng tác nhóm / mạng xã hội
- Quản lý dự án nâng cao
- Widget trên màn hình khóa (Android điện thoại thường không hỗ trợ, iOS cần máy Mac)

## Rủi ro và giả định chưa giải quyết

| Rủi ro | Liên quan | Cách giảm |
|---|---|---|
| Nỗi đau không có thật hoặc không thường xuyên | A1 | Phỏng vấn ([[Evidence Plan]]) |
| AI tách sai task / deadline tiếng Việt | A3 | Bước xác nhận F4, bộ test 30 câu mẫu, đo độ chính xác sớm |
| Người dùng không tin thứ tự Top 3 | A2 | Hiển thị lý do xếp hạng, cho phép đổi thứ tự |
| Notification bị hệ thống chặn | A5 | Test trên thiết bị Android thật |
| Chi phí gọi LLM tăng | Chi phí | Giới hạn lượt gọi, dùng Cloud Function làm proxy |
| Widget là code native, khó tích hợp với app React | F8 | Đã có bản demo native. Thống nhất cách tích hợp khi làm Assignment 3 |

## Kích thước MVP

Bảy feature lõi đều nằm trên **một luồng duy nhất**, không có feature độc lập nào bắt người dùng làm nhiều bước trước khi nhận giá trị. Người dùng nhận giá trị ngay sau lần capture đầu tiên.

Các flow minh họa: [[User Flows]]. Backlog thực hiện: [[Project Plan]].
