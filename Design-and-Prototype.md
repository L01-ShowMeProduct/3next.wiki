# Design & Prototype

Tóm tắt thiết kế giao diện, design system và prototype của 3Next cho Assignment 2. Chi tiết xem trong file Figma.

## Liên kết

| Mục | Link |
|---|---|
| Thiết kế trên Figma | https://www.figma.com/design/4RREZGItQj0N0mV3ZdMH3W/Untitled--Copy-?node-id=0-1 |
| Prototype tương tác (điểm bắt đầu: Ghi việc) | https://www.figma.com/proto/4RREZGItQj0N0mV3ZdMH3W/?page-id=0%3A1&node-id=22-681&starting-point-node-id=22%3A681&scaling=min-zoom&content-scaling=fixed&show-proto-sidebar=1 |
| Landing page | https://l01-showmeproduct.github.io/3next/ |
| Case study Behance | https://www.behance.net/gallery/258883263/3Next-AI-Quick-Capture-Next-Action-Assistant |

## Cấu trúc file Figma

| Phần | Nội dung |
|---|---|
| 00 · Tổng quan và nhận diện | Giới thiệu sản phẩm, logo, nhận diện |
| 01 · Design system | Màu, chữ, khoảng cách, icon |
| 02 · Components | Các component và biến thể |
| 03 · Luồng chính | Các màn hình theo từng luồng |
| 04 · Trạng thái, widget và thông báo | Lỗi, danh sách trống, mất mạng, widget, thông báo |
| 05 · Prototype BTL2 | Các màn hình đã nối thành prototype, có 9 điểm bắt đầu |
| 08 · Behance | Nội dung case study |

## Design system

| Hạng mục | Nội dung |
|---|---|
| Màu chính | Xanh `#2563EB` (nút, liên kết, trạng thái đang chọn) |
| Màu chữ | Navy `#152F57` (tiêu đề, nội dung), xám xanh `#60738D` (chú thích) |
| Màu nền | `#EAF3FF` và `#F4F8FF` (xanh nhạt), trắng |
| Màu phụ | Teal `#34B9A5` (đã chọn, thành công), đỏ nhạt `#B14444` trên nền `#FAEEEE` (lỗi) |
| Font | Inter, các độ đậm 400 đến 800 |
| Text style | 5 style: Tiêu đề, Tiêu đề thẻ, Nội dung, Chú thích, Nhãn nút |
| Component | 44 component, trong đó 12 component set có biến thể (ví dụ thẻ việc, nút, thẻ lỗi) |
| Bố cục | Dùng auto layout và biến (variables) cho màu, khoảng cách |
| Kích thước màn hình | 412 x 916, thanh điều hướng dưới có 2 tab: Ghi lại và Việc của tôi |

## Luồng trong prototype

Prototype có 9 điểm bắt đầu, mỗi điểm là một luồng. Chi tiết các luồng ở [[User Flows]].

| # | Luồng (điểm bắt đầu) | Các màn hình |
|---|---|---|
| 1 | Ghi việc và cập nhật Top 3 | G01 Ghi việc trống, G02 Ghi việc có nội dung, G03 Đang ghi âm, G04 Xem lại lời nói, G05 Đang xử lý, X01 Xác nhận 4 việc, X02 Chỉnh hạn, X03 Xác nhận sau chỉnh, T01 Top 3, T02 Tất cả, T03 Top 3 sau hoàn thành, T04 Đã xong, T05 Tất cả sau hoàn thành |
| 2 | Widget màn hình chính | W01 |
| 3 | Top 3 trên màn hình khóa | W02 |
| 4 | Nhắc hạn | N01 Nhắc việc sắp đến hạn |
| 5 | Thử lại khi xử lý lỗi | E01 Lỗi xử lý |
| 6 | Danh sách trống | E02 |
| 7 | Tách lỗi và thử lại | G02e Ghi việc, kịch bản lỗi, G05e Xử lý, kết quả lỗi |
| 8 | Mất mạng và tách trên máy | G05o Xử lý, mất kết nối, E03 Mất kết nối |
| 9 | Quyền micro và nhập chữ | P01 Xin quyền micro, P02 Micro chưa được cho phép |

## Các trạng thái đã thiết kế

| Trạng thái | Màn hình |
|---|---|
| Mặc định, đang nhập | G01, G02, T01 |
| Đang tải, đang xử lý | G03, G05 |
| Trống | E02, G01 |
| Thành công, xác nhận | X03, T04 |
| Lỗi và phục hồi | E01, G05e (Thử lại, Chỉnh nội dung, câu gốc được giữ) |
| Mất kết nối | E03, G05o (Thử kết nối lại, Tách trên máy) |
| Quyền | P01, P02 (nói rõ lý do cần micro, từ chối vẫn nhập chữ được) |

## Quyết định thiết kế chính

- **Luôn xem lại trước khi lưu.** Sau khi AI tách việc, người dùng sửa hoặc bỏ bớt ở màn hình xác nhận. Khảo sát cho thấy 8/14 người sẽ bỏ qua gợi ý nếu AI xếp sai, nên quyền kiểm soát quan trọng hơn tốc độ.
- **Top 3 kèm lý do.** Mỗi việc có một dòng giải thích ("Đến hạn sớm nhất hôm nay"), vì 7/14 người muốn thấy lý do xếp hạng. Xem [[Evidence Evaluation]].
- **Nhập chữ là mặc định, giọng nói là lựa chọn.** Khảo sát chỉ có 1/14 người thích nói hơn gõ, 6/14 tùy tình huống.
- **Câu gốc không bao giờ bị mất.** Khi lỗi hoặc mất mạng, câu đã nhập vẫn được giữ để thử lại hoặc chỉnh.
- **Có đường thoát khi mất mạng.** Nút "Tách trên máy" cho phép tiếp tục mà không cần kết nối.
- **Xin quyền có giải thích.** Hộp thoại nói rõ vì sao cần micro, và có đường đi tiếp khi bị từ chối.
- **Giao diện nhẹ, chữ rõ.** Tông xanh nhạt, chữ lớn, vì sinh viên hay ghi việc lúc đang đi hoặc giữa giờ học.

## Rà soát khả năng truy cập

Các số đo dưới đây lấy từ file Figma. Đây là kết quả tự rà soát thiết kế, **không phải kết quả từ người dùng**.

| Hạng mục | Kết quả | Cần cải thiện |
|---|---|---|
| Độ tương phản chữ chính trên nền trắng | 13,3:1, đạt | Không |
| Chữ phụ xám xanh trên nền trắng | 4,85:1, đạt | Không |
| Chữ phụ xám xanh trên nền xanh nhạt `#EAF3FF` | 4,33:1, thấp hơn mức 4,5:1 | Đậm màu chữ phụ ở các nền xanh |
| Chữ trắng trên chip teal "Đã chọn" | 2,43:1, chưa đạt | Dùng teal đậm hơn hoặc đổi sang chữ navy |
| Vùng bấm của nút tích hoàn thành | 32 px | Mở rộng vùng bấm lên ít nhất 44 px |
| Vùng bấm "Hoàn tác" và "Mở 3Next" trên widget | 36 px và 32 px | Mở rộng lên ít nhất 44 px |
| Chữ nhỏ của huy hiệu ưu tiên (Cao, Vừa) | 11 px | Tăng lên 12 px |

## Khác biệt giữa thiết kế và bản đã làm

| Điểm | Thiết kế Figma | Bản đã làm (`android-widget/`) |
|---|---|---|
| Nút trên widget | "Ghi nhanh" (micro) và "Mở 3Next" | Nút tích hoàn thành từng việc, nút làm mới, vạch màu ưu tiên |
| Widget trên màn hình khóa | Có màn hình W02 | Không làm. Android điện thoại thường không có widget trên màn hình khóa, nên W02 là hướng thiết kế tham khảo |

Hai điểm này cần thống nhất lại trước Assignment 3. Thay đổi nào có sẽ ghi ở [[Changes since Assignment 1]].
