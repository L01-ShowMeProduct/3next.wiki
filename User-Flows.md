# User Flows
Hai flow đầu là hai luồng quan trọng nhất của MVP, bao phủ các feature F1–F6 trong [[MVP Scope]]. Các flow 3 đến 9 ở cuối trang bổ sung giọng nói, widget, thông báo, lỗi, danh sách trống, mất mạng và quyền micro

## Flow 1: Quick Capture
> Kịch bản: Lan đang đi đường, nhớ ra vài việc cần làm. Bạn mở 3Next và nói: "Thứ 6 nộp báo cáo môn Mobile, mai họp nhóm lúc 9 giờ."

```mermaid
flowchart TD
    A(["Mở app"]) --> B{"Chọn cách nhập"}
    B -->|"Voice"| C["Nói nội dung"]
    B -->|"Text"| D["Gõ nội dung"]
    C --> C1{"Nhận dạng giọng nói được?"}
    C1 -->|"Không"| D
    C1 -->|"Có"| E["AI tách task, deadline, priority"]
    D --> E
    E --> E1{"Tách được task?"}
    E1 -->|"Không"| E2["Báo lỗi, gợi ý nhập lại"]
    E2 --> B
    E1 -->|"Có"| F["Hiển thị danh sách task để xác nhận"]
    F --> G{"Kết quả đúng chưa?"}
    G -->|"Chưa"| H["User sửa hoặc xóa task"]
    H --> F
    G -->|"Đúng"| I["Lưu task"]
    I --> J["Hệ thống xếp hạng lại"]
    J --> K(["Hiển thị Top 3 đã cập nhật"])
 
    classDef user fill:#dbeafe,stroke:#2563eb,color:#111
    classDef system fill:#ffedd5,stroke:#ea580c,color:#111
    class A,B,C,D,G,H user
    class C1,E,E1,E2,F,I,J,K system
```
 
| Bước | Thực hiện bởi | Mô tả |
|---|---|---|
| 1 | User | Mở app và chọn nhập bằng voice hoặc text |
| 2 | User | Nói hoặc gõ một câu tự nhiên, có thể chứa nhiều việc |
| 3 | Hệ thống | Nếu voice không nhận dạng được (nhiễu, chưa cấp quyền micro) thì chuyển sang nhập text |
| 4 | AI | Tách nội dung thành danh sách task, kèm deadline và mức ưu tiên. Nếu không có deadline thì để trống, không tự suy đoán |
| 5 | Hệ thống | Nếu không tách được task nào thì báo lỗi và cho nhập lại |
| 6 | Hệ thống | Hiển thị danh sách task vừa tách để user xác nhận |
| 7 | User | Kiểm tra, sửa hoặc xóa từng task nếu AI tách sai |
| 8 | Hệ thống | Lưu task, xếp hạng lại và cập nhật màn hình Top 3 |
 

## Flow 2: Xem Top 3 và hoàn thành task

> Kịch bản mẫu: Đầu ngày, Lan nhận notification nhắc việc gấp, mở app để xem nên làm gì trước, làm xong thì đánh dấu hoàn thành.
 
```mermaid
flowchart TD
    A(["Nhận notification / mở app"]) --> B{"Có task chưa xong?"}
    B -->|"Không"| B1["Empty state: gợi ý ghi việc mới"]
    B1 --> Z(["Chuyển sang Flow 1"])
    B -->|"Có"| C["Màn hình Top 3 việc tiếp theo"]
    C --> D["Chọn một task, xem chi tiết"]
    D --> E{"Hành động"}
    E -->|"Hoàn thành"| F["Đánh dấu Done"]
    E -->|"Sửa"| G["Sửa deadline / priority"]
    F --> H["Hệ thống xếp hạng lại"]
    G --> H
    H --> C
 
    classDef user fill:#dbeafe,stroke:#2563eb,color:#111
    classDef system fill:#ffedd5,stroke:#ea580c,color:#111
    class A,D,E,F,G user
    class B,B1,C,H,Z system
```
 
| Bước | Thực hiện bởi | Mô tả |
|---|---|---|
| 1 | Hệ thống / User | Hệ thống gửi notification khi có việc gấp, user bấm vào hoặc tự mở app |
| 2 | Hệ thống | Kiểm tra còn task chưa xong không. Nếu không, hiện empty state và dẫn về Flow 1 |
| 3 | Hệ thống | Hiển thị đúng 3 việc nên làm tiếp theo |
| 4 | User | Chọn một task để xem chi tiết (nội dung, deadline, priority) |
| 5 | User | Chọn **Hoàn thành** hoặc **Sửa** deadline / priority |
| 6 | Hệ thống | Xếp hạng lại toàn bộ task và cập nhật Top 3 |


## Nhánh lỗi bổ sung

| Tình huống | Hành vi mong đợi | Task |
|---|---|---|
| Không có mạng khi capture | Lưu bản capture thô, báo "sẽ xử lý khi có mạng", tự xử lý khi có mạng lại | T10 |
| Người dùng từ chối quyền micro hoặc notification | Dùng được ở chế độ text, có hướng dẫn bật lại quyền | T02, T09 |
| AI tách sai hoặc thiếu deadline | Hiển thị ở bước xác nhận để người dùng sửa, không tự bịa deadline | T05 |

## Truy vết

- Flow 1 phục vụ US1–US4 (F1–F4), xem [[User Stories]].
- Flow 2 phục vụ US5–US7 (F5–F7).
- Chuỗi đầy đủ từ bằng chứng đến task: [[Traceability]].


## Các luồng bổ sung (Assignment 2)

Mỗi luồng tương ứng một điểm bắt đầu trong prototype Figma, xem [[Design and Prototype]].

### Flow 3: Ghi việc bằng giọng nói

```mermaid
flowchart TD
    A(["Mở app, tab Ghi lại"]) --> B["Chọn Giọng nói"]
    B --> C{"Đã cấp quyền micro?"}
    C -->|"Chưa"| D["Hộp thoại xin quyền (Flow 9)"]
    C -->|"Rồi"| E["Đang ghi âm"]
    D --> E
    E --> F["Dừng và xem lại lời nói"]
    F --> G{"Nội dung đúng chưa?"}
    G -->|"Chưa"| H["Sửa lại bằng chữ"]
    H --> I["Bấm Tách công việc"]
    G -->|"Rồi"| I
    I --> J(["Đang xử lý, sang màn hình Xác nhận"])
```

### Flow 4: Widget màn hình chính

```mermaid
flowchart TD
    A(["Màn hình chính"]) --> B["Widget hiện 3 việc tiếp theo"]
    B --> C{"Người dùng chọn"}
    C -->|"Bấm Mở 3Next"| D(["Mở app ở màn hình Top 3"])
    C -->|"Bấm Ghi nhanh (trong thiết kế)"| E(["Mở app ở màn hình Ghi việc"])
    C -->|"Bấm tích một việc (bản demo Android)"| F["Hoàn thành việc, widget cập nhật Top 3"]
```

Thiết kế còn một màn hình hiển thị Top 3 trên màn hình khóa. Luồng này chỉ để tham khảo, nhóm không làm vì Android điện thoại thường không có widget trên màn hình khóa.

### Flow 5: Nhắc việc sắp đến hạn

```mermaid
flowchart TD
    A(["Có việc sắp đến hạn"]) --> B["Hiện thông báo nhắc việc"]
    B --> C{"Người dùng bấm thông báo?"}
    C -->|"Có"| D(["Mở app ở Top 3, việc cần chú ý nằm đầu"])
    C -->|"Không"| E["Thông báo ở lại trong khay thông báo"]
```

### Flow 6: Lỗi khi tách việc

```mermaid
flowchart TD
    A["Bấm Tách công việc"] --> B{"Tách được việc nào?"}
    B -->|"Có"| C(["Sang màn hình Xác nhận"])
    B -->|"Không"| D["Màn hình lỗi: Chưa tách được công việc, câu gốc được giữ"]
    D --> E{"Người dùng chọn"}
    E -->|"Thử lại"| A
    E -->|"Chỉnh nội dung"| F["Sửa câu gốc"]
    F --> A
```

### Flow 7: Danh sách trống

```mermaid
flowchart TD
    A(["Mở tab Việc của tôi"]) --> B{"Có việc chưa xong?"}
    B -->|"Có"| C(["Hiện Top 3"])
    B -->|"Không"| D["Trạng thái trống, gợi ý ghi việc mới"]
    D --> E(["Chuyển sang tab Ghi lại"])
```

### Flow 8: Mất mạng

```mermaid
flowchart TD
    A["Bấm Tách công việc"] --> B{"Có kết nối mạng?"}
    B -->|"Có"| C(["Xử lý bình thường"])
    B -->|"Không"| D["Màn hình: Chưa có kết nối mạng, câu gốc được giữ"]
    D --> E{"Người dùng chọn"}
    E -->|"Thử kết nối lại"| A
    E -->|"Tách trên máy"| F(["Tách tại máy, sang màn hình Xác nhận"])
```

### Flow 9: Quyền micro

```mermaid
flowchart TD
    A["Chọn Giọng nói lần đầu"] --> B["Hộp thoại: Cho phép 3Next dùng micro?"]
    B --> C{"Người dùng chọn"}
    C -->|"Cho phép khi dùng ứng dụng"| D(["Bắt đầu ghi âm"])
    C -->|"Không cho phép"| E["Thông báo micro chưa được cho phép"]
    E --> F(["Chuyển sang Nhập văn bản"])
```

### Đối chiếu với prototype

| Flow | Điểm bắt đầu trong prototype |
|---|---|
| 1, 2, 3 | 01 · Ghi việc và cập nhật Top 3 |
| 4 | 02 · Widget màn hình chính |
| 5 | 04 · Nhắc hạn |
| 6 | 05 · Thử lại khi xử lý lỗi và 07 · Tách lỗi và thử lại |
| 7 | 06 · Danh sách trống |
| 8 | 08 · Mất mạng và tách trên máy |
| 9 | 09 · Quyền micro và nhập chữ |
