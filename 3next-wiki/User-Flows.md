# User Flows

> 🚧 Bản nháp theo core flow của MVP. Nhóm chỉnh lại cho khớp thiết kế màn hình.

## Flow 1: Quick Capture

```mermaid
flowchart TD
    A(["Mở app / widget"]) --> B{"Chọn cách nhập"}
    B -->|"Voice"| C["Nói nội dung"]
    B -->|"Text"| D["Gõ nội dung"]
    C --> E["AI tách task, deadline, priority"]
    D --> E
    E --> F["Hiển thị kết quả để xác nhận"]
    F --> G{"Kết quả đúng chưa?"}
    G -->|"Chưa"| H["User sửa task"]
    H --> I["Lưu task"]
    G -->|"Đúng"| I
    I --> J(["Cập nhật Top 3"])
```

## Flow 2: Xem Top 3 và hoàn thành task

```mermaid
flowchart TD
    A(["Nhận notification / mở app"]) --> B["Màn hình Top 3 việc tiếp theo"]
    B --> C["Chọn một task"]
    C --> D["Xem chi tiết task"]
    D --> E{"Hành động"}
    E -->|"Hoàn thành"| F["Đánh dấu Done"]
    E -->|"Để sau"| G["Hoãn lại"]
    F --> H["Hệ thống xếp hạng lại"]
    G --> H
    H --> B
```
