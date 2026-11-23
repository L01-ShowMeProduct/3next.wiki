# Project Plan

## Milestones (đã có trên GitHub)

| Milestone | Nội dung dự kiến |
|---|---|
| **A1 – Project Set-Up** | Wiki, nghiên cứu, GitHub Org / Project, backlog (Assignment 1) |
| **MVP Release** | F1–F7 chạy được với AI thật |
| **Beta** | Hoàn thiện, test với người dùng, widget Android nếu còn thời gian |
| **Final Presentation** | Đánh giá, báo cáo, demo |

## Phân công (4 thành viên)

| Vai trò | Phạm vi chính | Người phụ trách |
|---|---|---|
| Mobile UI & Voice | Capture, Top 3, confirm, voice-to-text, widget Android | Phạm Nguyễn Đăng Khoa |
| AI Integration | Prompt, tách task, Cloud Function proxy, bộ test tiếng Việt | Bùi Trung Quân |
| Backend & Notification | Firebase Auth / Firestore, ranking logic, notification, offline | Phạm Tấn Thành |
| Research, QA & Docs | Phỏng vấn, test, Wiki, board, nộp bài | Ngô Quý Chính (Leader) |

## Công nghệ

- Frontend: React + TypeScript.

## Backlog

Mỗi task nên có một Issue trên GitHub, gán người và milestone. Cột Truy vết lấy từ [[Traceability]].

| ID | Task | Feature / Story | Vai trò | Milestone | Trạng thái |
|---|---|---|---|---|---|
| T01 | Màn hình Capture (text) | F1 / US1 | Mobile UI | MVP Release | Có khung (nhánh `feature/mvp-scaffold`) |
| T02 | Tích hợp speech-to-text, xử lý từ chối quyền micro | F2 / US2 | Mobile UI | MVP Release | Chưa bắt đầu |
| T03 | Cloud Function proxy gọi LLM, giấu API key | F3 / US3 | AI + Backend | MVP Release | Chưa bắt đầu |
| T04 | Thiết kế prompt và bộ test 30 câu tiếng Việt, đo độ chính xác | F3 / US3 | AI Integration | MVP Release | Có mock heuristic |
| T05 | Màn hình xác nhận / sửa task | F4 / US4 | Mobile UI | MVP Release | Chưa bắt đầu |
| T06 | Logic xếp hạng và tạo lý do | F5 / US5 | Backend | MVP Release | Chưa bắt đầu |
| T07 | Màn hình Top 3 (kéo thả đổi thứ tự) | F5 / US5 | Mobile UI | MVP Release | Có khung |
| T08 | Lưu task, đánh dấu hoàn thành (Firestore) | F6 / US6 | Backend | MVP Release | Chưa bắt đầu |
| T09 | Notification việc gấp | F7 / US7 | Backend | MVP Release | Chưa bắt đầu |
| T10 | Xử lý lỗi, offline queue cho capture | F2, F3 / US2, US3 | Backend + UI | Beta | Chưa bắt đầu |
| T11 | Widget Top 3 Android (Kotlin) | F8 / US8 | Mobile UI | MVP Release | Đã có bản demo trong `android-widget/` |
| T12 | Phỏng vấn 8 sinh viên, ghi kết quả vào Wiki | Evidence A1 | Research | A1 | Đã làm 5/8 buổi (20/10/2026) |
| T13 | Hoàn thiện Wiki, Business Canvas 3×3, kiểm tra link | Tài liệu | Research & Docs | A1 | Đang làm |
| T14 | Test (unit, widget test) cho luồng chính | F1–F7 | Research & QA | MVP Release | Có 2 widget test |

## Công việc Assignment 2

| ID | Việc | Phụ trách | Trạng thái |
|---|---|---|---|
| D01 | Thiết kế Figma, design system và prototype | Phạm Tấn Thành | Đã có prototype, cần sửa một số điểm về khả năng truy cập |
| D02 | Kiểm thử prototype với ít nhất 3 người ngoài nhóm | Cả nhóm | Chưa thực hiện, đã có kịch bản ([[Usability Testing]]) |
| D03 | Case study Behance | Cả nhóm | Đang soạn trong Figma |
| D04 | Landing page | Ngô Quý Chính | Đã đăng trên GitHub Pages |
| D05 | Cập nhật wiki cho Assignment 2 | Cả nhóm | Đang làm |

## Việc cần làm cho phần Project Foundation

- [ ] Mọi thành viên đã join GitHub Org (hiện còn một lời mời chưa được chấp nhận).
- [ ] Project board có các cột Backlog / To Do / In Progress / Review / Done.
- [ ] Tạo Issue cho T01–T14, gán người và milestone.
- [ ] Project board và Wiki ở chế độ public.
- [ ] Kiểm tra toàn bộ link trước khi nộp.

## Quy ước làm việc

- Tạo nhánh từ `develop`, đặt tên `feature/...`, `fix/...`, `docs/...`.
- Mỗi PR cần ít nhất 1 người review. Không push thẳng vào `main`.
