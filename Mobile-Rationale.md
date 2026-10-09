# Mobile Rationale

Câu hỏi cần trả lời: **mobile có thực sự cải thiện nhiệm vụ và bối cảnh của người dùng không?**

## Nhiệm vụ và bối cảnh

Nhiệm vụ: ghi nhanh những việc vừa nghe hoặc vừa nhớ ra, và biết nên làm gì tiếp theo. Bối cảnh: đang đi đường, giữa giờ học, đầu ngày, trước khi ngủ. Đó là những lúc người dùng cầm điện thoại, tay bận, và không ngồi trước máy tính.

## Khả năng mobile phục vụ trực tiếp nhiệm vụ

| Khả năng | Vì sao liên quan | Mức độ |
|---|---|---|
| **Microphone + speech-to-text** | Nói thay vì gõ khi đang đi bộ hoặc vừa ra khỏi lớp. Đây là lý do chính | Cốt lõi |
| **Thiết bị cá nhân luôn mang theo** | Việc phát sinh bất kỳ lúc nào, cần ghi ngay trước khi quên | Cốt lõi |
| **Push notification** | Nhắc việc gấp mà người dùng không cần tự nhớ mở app | Cốt lõi |
| **Widget màn hình chính (Android)** | Xem Top 3 mà không cần mở app | Phụ, chưa có bằng chứng, xem bên dưới |

## Ràng buộc của mobile mà nhóm đã tính đến

- **Nhận dạng giọng nói tiếng Việt** có thể sai khi ồn (đường phố, hành lang). Vì vậy luôn có phương án nhập text và bước xác nhận trước khi lưu.
- **Cần mạng** để gọi LLM. Khi không có mạng, app lưu bản capture thô và xử lý khi có mạng lại (xem nhánh lỗi trong [[User Flows]]).
- **Quyền truy cập** microphone và notification có thể bị từ chối. App phải dùng được ở chế độ text.
- **Android có thể chặn hoặc trì hoãn notification** của app chạy nền (tiết kiệm pin). Cần kiểm tra trên thiết bị thật.
- **Màn hình nhỏ:** nên chỉ hiển thị 3 việc, điều này cũng khớp với ý tưởng Top 3.

## Các nền tảng khác có giải quyết được không?

| Phương án | Đánh giá |
|---|---|
| **Web / desktop app** | Không có mặt ở những lúc cần capture (đi đường, giữa giờ học). Motion là ví dụ: mạnh nhưng thiên desktop |
| **Chatbot trên Zalo / Telegram** | **Ứng viên thay thế đáng cân nhắc nhất**: không cần cài app, đã có sẵn thói quen nhắn tin. Nhược điểm: không có widget, notification phụ thuộc app chat, khó làm giao diện xác nhận và kéo thả. Nhóm sẽ hỏi trong phỏng vấn xem người dùng có thích hướng này không |
| **Siri / Google Assistant** | Tạo reminder bằng giọng nói được, nhưng không tách nhiều việc trong một câu và không xếp hạng |
| **Todoist Ramble** | Ghi bằng giọng nói tốt, nhưng không chọn việc nên làm trước. Xem [[Existing Solutions]] |

Kết luận tạm thời: mobile phù hợp vì lý do **voice capture đúng lúc** và **notification chủ động**. Phương án chatbot chưa bị loại và sẽ được đưa vào [[Interview Guide]].

## Về widget / lock screen

Nhóm vẫn muốn làm widget, nhưng xếp nó là **tính năng phụ**, không dùng làm lý do chính để chọn mobile, vì chưa có bằng chứng người dùng cần xem Top 3 mà không mở app.

- Khả thi nhất: widget màn hình chính trên **Android** (Flutter + package `home_widget`, phần giao diện widget viết native bằng Kotlin/XML).
- Widget lock screen chỉ thực tế trên iOS (WidgetKit, cần Mac và Xcode), nên không nằm trong kế hoạch.
- Sẽ làm sau khi luồng chính chạy ổn, và chỉ giữ nếu phỏng vấn cho thấy nhu cầu. Xem [[MVP Scope]] và [[Impact-Effort Matrix]].
