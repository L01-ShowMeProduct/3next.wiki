# Mobile Rationale

Câu hỏi cần trả lời: mobile có thật sự giúp người dùng làm việc này tốt hơn không?

## Nhiệm vụ và bối cảnh

Người dùng cần ghi nhanh những việc vừa nghe hoặc vừa nhớ ra, và biết nên làm gì tiếp theo. Họ thường ở ngoài lớp, trên đường, hoặc đang cầm điện thoại với tay bận. Những lúc này họ không ngồi trước máy tính.

## Khả năng của mobile liên quan trực tiếp

| Khả năng | Liên quan thế nào |
|---|---|
| Microphone và speech-to-text | Nói thay vì gõ khi đang đi hoặc vừa ra khỏi lớp. Đây là lý do chính |
| Thiết bị mang theo người | Việc phát sinh bất kỳ lúc nào, cần ghi ngay trước khi quên |
| Push notification | Nhắc việc gấp mà người dùng không cần tự nhớ mở app |
| Widget màn hình chính (Android) | Xem Top 3 không cần mở app. Chỉ là phần phụ, chưa có bằng chứng người dùng cần |

## Hạn chế của mobile

- Nhận dạng giọng nói tiếng Việt có thể sai khi ồn. App cần cho nhập text và có bước xác nhận trước khi lưu.
- Gọi LLM cần có mạng. Khi mất mạng, app lưu bản ghi thô rồi xử lý lại khi có mạng (xem [[User Flows]]).
- Người dùng có thể từ chối quyền micro hoặc thông báo. App vẫn phải dùng được ở chế độ text.
- Android có thể chặn hoặc trì hoãn thông báo của app chạy nền, cần thử trên máy thật.

## Các nền tảng khác có làm được không

| Phương án | Nhận xét |
|---|---|
| Web hoặc desktop | Không có mặt đúng lúc cần ghi (đi đường, giữa giờ học). Motion là ví dụ: mạnh nhưng thiên về desktop |
| Chatbot Zalo hoặc Telegram | Phương án thay thế đáng cân nhắc nhất: không cần cài app, người dùng quen nhắn tin. Nhược điểm: không có widget, thông báo phụ thuộc app chat, khó làm màn hình xác nhận và kéo thả |
| Siri, Google Assistant | Tạo nhắc việc bằng giọng nói được, nhưng không tách nhiều việc trong một câu và không xếp hạng |
| Todoist Ramble | Ghi bằng giọng nói tốt, nhưng không chọn việc nên làm trước. Xem [[Existing Solutions]] |

Kết luận: mobile phù hợp nhờ voice capture đúng lúc và thông báo chủ động. Khảo sát cho thấy voice chưa phải lựa chọn chính của người dùng (chỉ 1/14 thích nói hơn gõ, 6/14 tùy tình huống), nên text vẫn là đường nhập mặc định. Phương án chatbot chưa bị loại, nhóm sẽ hỏi trong phỏng vấn ([[Interview Guide]]).

## Về widget

Nhóm vẫn muốn làm widget nhưng coi là tính năng phụ, không dùng làm lý do chọn mobile, vì chưa có bằng chứng người dùng cần xem Top 3 mà không mở app.

- Khả thi nhất là widget màn hình chính trên Android (Flutter, package `home_widget`, phần giao diện viết bằng Kotlin và XML).
- Widget lock screen chỉ có trên iOS (WidgetKit, cần Mac và Xcode), nên không nằm trong kế hoạch.
- Chỉ làm sau khi luồng chính chạy ổn. Xem [[MVP Scope]] và [[Impact-Effort Matrix]].
