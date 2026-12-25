# AI-report — LAB-5

Công cụ: Claude Code trong VS Code với bộ skill Takumi. Tôi yêu cầu AI dừng lại hỏi ý kiến trước mỗi bước, nên bước nào cũng có một điểm duyệt.

## 1. Đã dùng AI như thế nào

| Việc | Skill hoặc cách làm | Prompt của tôi | Kết quả |
|---|---|---|---|
| Chia task | Quy tắc chia Epic, Story, Task của bộ Takumi; AI đọc lại spec LAB-4 và RFP | "Hướng dẫn tôi làm lab05" kèm nguyên văn đề; "khi triển khai mỗi task trong 7 task trên hãy hỏi ý kiến tôi khi thực hiện" | [task-breakdown.md](task-breakdown.md), [PREMISE.md](PREMISE.md) |
| Sửa cách chia | Chia lại từ đầu theo story | "Tôi đang hiểu issue ở đây là tương ứng 1 user story có đúng không? Nếu vậy hãy ghi rõ quy tắc sử dụng template project…" | Epic → Story → Task, có bảng quy tắc cho từng loại |
| Tạo repo, Project, issue | AI viết script gọi GitHub API | Duyệt kế hoạch bước 2 | 170 issue đúng quan hệ cha con, đủ các trường |
| Thống nhất tiêu đề và nhãn | Script sửa hàng loạt | "những task nào gắn cho FE thì tiêu đề thêm [DEV-FE], gắn cho BE thì tiêu đề ghi [DEV-BE]… tương ứng label cũng gắn dev-fe, dev-be, qa, clarify để dễ thống kê" | 119 task có tiền tố và nhãn cùng loại |
| Chấm SWP | Skill `estimate-swp`: 5 trợ lý AI chấm song song, mỗi trợ lý 23–24 task, không được xem giờ nháp | Trả lời từng câu hỏi của skill cho 5 task mẫu | 534 SWP trước khi chốt, 580 sau khi chốt |
| Quy ra giờ | AI ước lượng từng task, rồi rà task có tỷ lệ giờ/SWP lệch xa | Duyệt cách làm ở bước 4 | 1.064 giờ, [estimate.md](estimate.md) |
| Ghi SWP và giờ lên Project | AI dùng script ghi qua GitHub API, sau đó đọc lại toàn bộ | Duyệt trước khi ghi | 119 task khớp cả SWP và giờ |
| Báo cáo tiến độ | AI xếp sprint theo phụ thuộc và sức làm, dựng kịch bản giả lập | Duyệt kế hoạch bước 5 | [progress-report.md](progress-report.md) |

Skill `estimate-swp` có thể tự gửi điểm sang hệ thống KPI nội bộ. Tính năng này đã tắt vì đây là bài tập.

## 2. Kiểm tra output của AI

**Phần tôi trực tiếp xem và quyết định**

| Bước | Tôi phát hiện hoặc quyết định | Xử lý |
|---|---|---|
| Chia task | Mô tả cách chia issue không rõ, "issue" lúc đầu là task kỹ thuật chứ không phải user story | Chia lại toàn bộ và viết lại quy tắc |
| Tạo issue | Tiêu đề không theo mẫu chung nên khó thống kê | Thêm tiền tố loại vào tiêu đề, dùng cùng tên với nhãn |
| Chấm SWP | Ba trong năm task mẫu bị chấm thấp: #105, #117, #160 | Nâng điểm, áp cho 16 task cùng nhóm |

**Phần kiểm bằng script hoặc AI tự đối chiếu**

| Kiểm gì | Lỗi tìm được | Xử lý |
|---|---|---|
| Đối chiếu spec với backlog | Màn hình cần dữ liệu nhưng không API nào trả; thiếu việc dựng môi trường; thứ tự khóa sổ và tranh chấp bị ngược | Ghi thành S-01 đến S-09 trong PREMISE |
| Đọc lại RFP | AI viết nhầm rằng tài liệu khách không có danh sách 12 báo cáo | Sửa thành S-09 |
| Đọc lại Project sau mỗi lần ghi | Không lệch | — |
| So giờ với SWP theo loại task | 25 task lệch xa, trong đó 7 task thiếu giờ | Tăng 15 giờ, giải thích phần giữ nguyên |
| Quét link, mã issue, mã PREMISE và từ nhạy cảm trước khi public | Không lệch | — |

**Phần chưa được người kiểm:** tôi chưa đọc hết nội dung của 119 task và chưa tự ước lượng lại giờ từng task. Hai phần này mới dừng ở mức AI làm và script kiểm.

## 3. Điểm đặc biệt

**Hiệu quả**

- AI tự tạo repo và Project, tự đăng toàn bộ issue lên Project. Việc này giảm rất nhiều công sức cho người quản lý dự án.

**Chưa tốt**

- Lúc đầu, AI mô tả cách chia issue không rõ ràng nên tôi phải hỏi lại, sau đó phải chia lại.
- AI tạo issue không theo một mẫu chung, nên khó thống kê. Lần sau nên đưa mẫu tiêu đề và nhãn ngay từ prompt đầu tiên.

**Chưa đánh giá được**

- Độ chính xác của giờ ước lượng. Tổng giờ thấp hơn LAB-1 77% ở phần so được, và chỉ có giờ thực tế mới cho biết bên nào gần đúng hơn.
- Điểm SWP của phần tính 完納奨励金. Nhóm này không có task mẫu nào nên chưa được chốt lại.
