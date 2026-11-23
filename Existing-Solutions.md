# Existing Solutions & Alternatives

## 1. Sản phẩm tương tự

| # | Sản phẩm | Loại | Điểm mạnh | Hạn chế so với 3Next |
|---|---|---|---|---|
| 1 | Apple Notes / Google Keep | Ghi chú | Ghi cực nhanh, miễn phí, có sẵn trên máy | Ghi tự do, không tách task/deadline, không nói làm gì trước |
| 2 | Apple Reminders | To-do | Tạo nhắc việc bằng Siri. Từ iOS 26, Apple Intelligence gợi ý reminder từ nội dung được chia sẻ và tự chia nhóm task | Chỉ có trên thiết bị Apple, tính năng AI cần iPhone đời mới. Chỉ phân nhóm, không xếp hạng việc nào làm trước |
| 3 | Todoist | To-do | **Ramble** (2026): nói tự nhiên, AI chuyển thành task, hiểu tiếng Việt, chạy trên mọi nền tảng | **Không tự xếp ưu tiên**: user phải tự nói "P1", "urgent". Vẫn là một danh sách dài. Bản free giới hạn 10 lần Ramble/tháng |
| 4 | Google Calendar | Lịch | Quản lý thời gian và deadline tốt, miễn phí | Không giúp quyết định thứ tự làm việc, nhập liệu thủ công |
| 5 | Motion | AI planner | AI **tự xếp ưu tiên và tự sắp lịch** theo deadline, tự điều chỉnh khi kế hoạch thay đổi | Không có gói free, từ **$19/tháng** (trả theo năm). Nhắm vào dân văn phòng và team. App mobile bị giới hạn so với bản desktop |

## 2. Bảng so sánh tính năng

Có hoặc Không cho từng tính năng.

| Tính năng | Notes / Keep | Reminders | Todoist | Google Calendar | Motion | **3Next** |
|---|---|---|---|---|---|---|
| Nói tự nhiên → tạo task | Không | Có (Siri) | Có (Ramble) | Có (Google Assistant) | Có | Có |
| AI tự xếp hạng ưu tiên | Không | Không | Không | Không | Có | Có |
| Rút gọn còn Top 3 việc tiếp theo | Không | Không | Không | Không | Không | Có |
| Hiểu tiếng Việt | No AI | No AI | Có | Có | Có (cơ bản, giao diện chưa hỗ trợ tiếng Việt)| Có |
| Mobile-first | Có | Có | Có | Có | Không | Có |
| Nền tảng | Notes: Apple · Keep: đa nền tảng | Chỉ Apple | Đa nền tảng | Đa nền tảng | Web, desktop, mobile hạn chế | iOS / Android |
| Giá | Miễn phí | Miễn phí | Free (giới hạn Ramble) / Pro trả phí | Miễn phí | Từ $19/tháng, không free | Từ **39.000 VNĐ/tháng** |

## 3. Insights: gap và cơ hội cho 3Next

**"Ghi nhanh bằng giọng nói" không còn là điểm khác biệt.** Todoist Ramble đã làm được, kể cả tiếng Việt. Siri cũng tạo reminder bằng giọng nói được.

**Khoảng trống thật nằm ở bước sau khi ghi:** quyết định nên làm gì trước.

| | Ghi nhanh | Tự quyết định làm gì trước | Phù hợp sinh viên |
|---|---|---|---|
| Todoist | Có | Không (user tự set priority) | Có |
| Motion | Không | Có | Không (đắt, thiên desktop, cho dân văn phòng) |
| **3Next** | Có | Có (AI chọn Top 3) | Có |

### Positioning

> Todoist giúp ghi nhanh nhưng không nói bạn nên làm gì trước. Motion nói được bạn nên làm gì trước nhưng đắt, thiên về desktop và dân văn phòng.
> **3Next nằm ở khoảng giữa: nói một câu, AI tự chọn 3 việc nên làm tiếp. Mobile-first, chi phí phù hợp với sinh viên.**

### Hệ quả cho sản phẩm

- **AI xếp hạng và màn hình Top 3** là lõi của sản phẩm, không phải phần phụ. Nếu phần này làm không tốt, 3Next chỉ còn là bản sao của Todoist Ramble.
- Cần làm rõ AI dựa vào đâu để xếp hạng (deadline, mức độ gấp, thời lượng ước tính...) và cho user thấy lý do vì sao một task nằm trong Top 3.

## 4. Ma trận định vị thị trường (Positioning Matrix)

Thị trường chia thành 4 góc phần tư dựa trên hai trục:
* **Trục hoành:** Khả năng tự động hóa quyết định hành động (*Thủ công* ↔ *AI tự đề xuất việc tiếp theo*).
* **Trục tung:** Tốc độ nhập liệu & Độ thân thiện thiết bị (*Cồng kềnh / Desktop-first* ↔ *Nhanh chóng / Mobile-first*).

```text
                   Nhanh chóng / Mobile-first
                               ▲
            Google Calendar    │
            Apple Notes        │      ★ 3NEXT
            Google Keep        │      (Nói nhanh, AI chọn Top 3)
                               │
            Todoist Ramble     │
                               │
  Thủ công ────────────────────┼──────────────────── AI tự quyết định
  (User tự xếp P1, P2)         │                     (AI tự chọn Next Action)
                               │
                               │      Motion
                               │      (Tự xếp lịch, đắt, desktop)
                               │
                               ▼
                    Cồng kềnh / Desktop-first
```

## 5. Chiến lược định giá (Pricing Strategy)
**Bảng so sánh mức giá thị trường**

| Sản phẩm | Mô hình | Chi phí thực tế (Quy đổi VNĐ) | Khả năng chi trả của sinh viên |
| -- | -- | -- | -- |
| Apple Reminders / Keep | Miễn phí hoàn toàn | 0 VNĐ | Mặc định sử dụng |
| Google Calendar | Miễn phí hoàn toàn | 0 VNĐ | Mặc định sử dụng |
| Todoist | Freemium | ~100.000 VNĐ/tháng (bản Pro trả năm) | Trung bình, bản free đủ cho nhu cầu cơ bản |
| Motion | Trả phí bắt buộc | ~480.000 VNĐ/tháng ($19/tháng) | Không khả thi với đại đa số sinh viên |
| **3Next** | Freemium | ~**39.000 VNĐ/tháng** (~300.000 VNĐ/năm)| Phù hợp (tương đương 1–2 bữa ăn nhẹ/tháng) |

Để người dùng chuyển từ bản Free sang gói trả phí ~39.000 VNĐ/tháng, bản miễn phí không được khóa tính năng Top 3 (vì đây là giá trị cốt lõi), mà cần giới hạn theo tần suất và ngữ cảnh:

- **Gói Miễn phí (Free Tier):**
   - Giới hạn 20–30 lần capture bằng Voice AI/tháng (đủ dùng thử nghiệm).
   - Hiển thị Top 3 cơ bản dựa trên deadline cố định.

- **Gói Sinh viên (Pro ~ 39.000 VNĐ/tháng):**
   - Không giới hạn Voice Capture và Paste nội dung dài (bóc tách cả thông báo môn học/tin nhắn nhóm).
   - Dynamic Top 3: Tự động tính toán lại Top 3 theo khung giờ thực tế trong ngày và thời lượng rảnh rỗi.
   - Tích hợp Lock Screen Widget tương tác trực tiếp.

## Nguồn

- Todoist Ramble, ngôn ngữ, giới hạn gói free, priority: [Todoist Help – Dictate to add tasks with Ramble](https://www.todoist.com/help/todoist/todoist-and-ai/dictate-to-add-tasks-with-ramble-P1Raq7vVF)
- Ngày ra mắt Ramble: [PR Newswire – Introducing Todoist Ramble](https://www.prnewswire.com/news-releases/introducing-todoist-ramble-ai-that-turns-natural-speech-into-structured-tasks-302666143.html)
- Motion: [Efficient App – Motion Review](https://efficient.app/apps/motion)
- Apple Reminders iOS 26: [9to5Mac – Everything new in Reminders with iOS 26](https://9to5mac.com/2025/10/13/heres-everything-new-in-reminders-with-ios-26/)

## 6. Điều nhóm học được từ phân tích

| Câu hỏi | Trả lời từ nghiên cứu hiện có |
|---|---|
| Người dùng đã dùng gì? | Theo khảo sát 14 sinh viên ([[User Research]]): Notes 11, tự nhớ trong đầu 7, Google Calendar 7, Zalo/Messenger tự nhắn cho mình 5, Reminders/Todoist chỉ 3. Cách dùng thường xuyên nhất là tự nhớ (6). Todoist không phải đối thủ chính. Cần xác minh thêm bằng phỏng vấn ([[Evidence Plan]]) |
| Cái gì đã làm tốt? | Ghi nhanh bằng giọng nói (Todoist Ramble, Siri), nhắc việc, quản lý lịch |
| Cái gì làm chưa tốt? | Không công cụ phổ thông nào chọn giúp "việc nên làm trước". Motion làm được nhưng đắt và thiên desktop |
| Khoảng trống còn lại? | Bước từ "danh sách dài" đến "3 việc nên làm bây giờ", dành cho sinh viên với chi phí thấp |
| Điều gì có thể tạo khác biệt? | Top 3 kèm lý do xếp hạng, hỗ trợ tiếng Việt, bước xác nhận để giữ niềm tin |
| Rủi ro? | Todoist có thể thêm tính năng tự chọn ưu tiên bất cứ lúc nào; lợi thế của 3Next dễ bị sao chép |

## 7. Giải pháp thủ công cần kiểm tra thêm

Ngoài 5 sản phẩm trên, sinh viên có thể đang dùng những cách mà nhóm **chưa nghiên cứu**: nhắn cho chính mình trên Zalo ("Cloud của tôi"), ghi vào sổ tay giấy, chụp ảnh màn hình thông báo, xem deadline trực tiếp trên LMS. Nhóm sẽ hỏi ở phần 3 của [[Interview Guide]] để biết cách nào phổ biến nhất, vì đây mới là đối thủ thực sự mà 3Next phải thay thế.

## 8. Hạn chế

- Thông tin về các sản phẩm lấy từ tài liệu công khai, **chưa dùng thử trực tiếp**. Có thể bổ sung ảnh chụp hoặc ghi chú dùng thử.
- Giá và tính năng có thể thay đổi theo thời gian.