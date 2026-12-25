# Báo cáo tiến độ — Sprint 1

> **Số liệu tiến độ là mô phỏng.** Dự án chưa chạy thật: trạng thái, ngày xong và người phụ trách đều do người viết giả định để luyện cách theo dõi.

| | |
|---|---|
| Iteration | Sprint 1 |
| Khoảng thời gian giả lập | 19/4/2027 đến 2/5/2027, 9 ngày làm việc (nghỉ lễ 30/4) |
| Thời điểm báo cáo | Cuối ngày 26/4/2027, hết ngày làm việc thứ 6 |
| Cam kết | 17 task, 80 SWP, 131 giờ |
| Mục tiêu sprint | Có môi trường và database để viết nghiệp vụ; các câu hỏi chặn thiết kế đã gửi khách |
| Đánh giá | **Chậm.** Xong 19/80 SWP (24%) khi đã qua 67% thời gian |

**Cách xếp sprint:** theo thứ tự phụ thuộc, mỗi người 5 giờ làm task mỗi ngày. Task nằm ở sprint mà nó dự kiến xong.

| Sprint | Thời gian | Số task | SWP | Giờ | Epic có việc |
|---|---|---|---|---|---|
| Sprint 1 | 19/4–2/5 | 17 | 80 | 131 | E01, E04, E07, E08, E09, E11, E13, E14 |
| Sprint 2 | 3/5–16/5 | 17 | 83 | 156 | E01, E02, E03, E04, E05, E12 |
| Sprint 3 | 17/5–30/5 | 19 | 84 | 176 | E02, E03, E04, E05, E06, E07, E12, E13 |
| Sprint 4 | 31/5–13/6 | 21 | 105 | 203 | E01, E02, E04, E06, E07, E08, E12, E13 |
| Sprint 5 | 14/6–27/6 | 22 | 107 | 189 | E04, E06, E07, E08, E09, E10, E11, E12, E13, E14 |
| Sprint 6 | 28/6–11/7 | 15 | 69 | 129 | E04, E08, E09, E10, E11, E13 |
| Sprint 7 | 12/7–25/7 | 8 | 52 | 80 | E11, E13, E14 |
| Sprint 8 | 26/7–8/8 | 0 | 0 | 0 | Để trống: sửa lỗi, dự phòng |

## 1. Trạng thái

| Trạng thái | Số issue | Tổng SWP | Ghi chú |
|---|---|---|---|
| Todo | 5 | 27 | [#55 E01-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/55), [#56 E01-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/56), [#116 E08-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/116), [#155 E13-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/155), [#167 E14-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/167) |
| In Progress | 3 | 17 | [#54 E01-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/54) bắt đầu 26/4, chậm 1 ngày. Còn [#166 E14-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/166), [#127 E09-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/127) |
| In Review | 1 | 6 | [#112 E07-T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/112) chờ người khác đọc code |
| Blocked | 3 | 11 | [#80 E04-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/80), [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) chờ khách trả lời; [#169 E14-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/169) chờ tư vấn pháp lý |
| Done | 5 | 19 | [#52 E01-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/52), [#53 E01-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/53), [#61 E01-T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/61), [#105 E07-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/105), [#120 E08-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/120) |
| **Tổng** | **17** | **80** | |

Chỉ đếm task, vì SWP nhập ở task. Trên board, story và epic lấy trạng thái theo task con: xong hết thì Done, chỉ có task bị chặn thì story là Blocked, có việc đang chạy thì In Progress.

## 2. Burndown

![Burndown Sprint 1: cuối ngày 26/4 còn 61 SWP, đường lý tưởng là 27 SWP](burndown-sprint1.svg)

| Ngày | Cuối ngày | Lý tưởng | Thực tế | Việc đáng chú ý |
|---|---|---|---|---|
| 0 | Đầu sprint | 80 | 80 |  |
| 1 | 19/4 | 71 | 77 | Xong [#53 E01-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/53) |
| 2 | 20/4 | 62 | 77 |  |
| 3 | 21/4 | 53 | 73 | Xong [#61 E01-T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/61) |
| 4 | 22/4 | 44 | 73 | Môi trường staging chưa xong như dự kiến |
| 5 | 23/4 | 36 | 64 | Xong [#52 E01-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/52) (chậm 1 ngày), [#105 E07-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/105) |
| 6 | 26/4 | 27 | 61 | Xong [#120 E08-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/120) |
| 7 | 27/4 | 18 | — |  |
| 8 | 28/4 | 9 | — |  |
| 9 | 29/4 | 0 | — | Hết sprint |

**Vì sao lệch 34 SWP so với đường lý tưởng:**

- **Bị chặn 11 SWP.** Ba task làm rõ đã gửi câu hỏi nhưng chưa có trả lời.
- **Môi trường staging chậm 1 ngày.** [#52 E01-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/52) chờ cấp quyền tài khoản, nên [#54 E01-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/54) bắt đầu muộn và đẩy lùi [#56 E01-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/56), [#55 E01-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/55).
- **Việc dồn vào cuối.** 23 SWP đang làm hoặc chờ review chưa được tính là xong, nên biểu đồ trông xấu hơn thực tế.

**Dự báo hết sprint:** xong khoảng 49 trong 80 SWP. [#56 E01-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/56) chỉ kịp nếu không phải sửa sau review. [#155 E13-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/155), [#167 E14-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/167) và ba task bị chặn nhiều khả năng chuyển sang Sprint 2.

## 3. Rủi ro trễ

Các mốc lấy từ lịch LAB-1: M-04 phát triển xong ngày 6/8, M-07 chạy chính thức ngày 1/11. Kế hoạch hiện tại xong ở Sprint 7, tức còn khoảng hai tuần dư trước M-04.

| Rủi ro | Issue | Ảnh hưởng tới mốc nào | Hành động | Ai làm, khi nào |
|---|---|---|---|---|
| Khách chưa trả lời điều kiện xét 許可, mức mua và cách đếm lần đổi quy chế; nghỉ Tuần lễ Vàng từ 29/4 đến 5/5 | [#80 E04-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/80), kéo theo [#70 E03-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/70), [#81 E04-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/81), [#82 E04-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/82) | Sprint 2 và 3; nếu qua 14/5 vẫn chưa có thì ăn vào khoảng dư của **M-04** | Xin khách đồng ý làm theo giả định trong PREMISE trước kỳ nghỉ. Để điều kiện xét ở dạng cấu hình, đổi không phải sửa code | BrSE-1 gửi ngày 27/4, chốt chiều 28/4 |
| Chuỗi nền tảng chậm 1 ngày. Đây là chuỗi dài nhất, mọi phần backend đều chờ | [#54 E01-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/54), [#56 E01-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/56), [#57 E01-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/57) | Chậm ngày nào thì **M-04** mất ngày đó trong khoảng dư | BE-2 chưa có task trong Sprint 1, nên review ngay trong ngày và viết trước bảng mã lỗi của lớp API | BE-1, BE-2 từ 27/4 đến 29/4 |
| Chưa có bảng tỷ lệ 完納奨励金 và cách cắt phần lẻ. Trả lời khác giả định thì phải tính lại | [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137), kéo theo [#140 E11-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/140), [#141 E11-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/141) (Sprint 6) | Chưa ảnh hưởng ngay. Qua 13/6 chưa có thì E11 trễ, chạm **M-04** | Gửi ba ví dụ bằng số để khách chỉ cần chọn. Mỗi biến tính là một task riêng nên chỉ sửa chỗ đổi | BrSE-1 gửi ngày 28/4, nhắc lại mỗi đầu sprint |
| BrSE quá tải: 8 trong 17 task của sprint do một người làm | [#116 E08-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/116), [#127 E09-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/127), [#155 E13-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/155) | [#156 E13-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/156) ở Sprint 3; chưa chạm **M-04** nếu báo cáo xong trong Sprint 2 | Chuyển [#155 E13-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/155) sang Sprint 2. Từ sau chừa một phần ba thời gian của BrSE để nhắc và trả lời khách | BrSE-1 đề xuất ngày 27/4, cả nhóm chốt ở buổi lập kế hoạch 4/5 |
| Chưa rõ cách ẩn dữ liệu cá nhân theo APPI, và chưa có task thực hiện | [#169 E14-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/169) | **M-07**: chưa có thì không nên chạy chính thức | Hẹn tư vấn pháp lý; có kết luận thì tạo task thực hiện và ước lượng thêm | BrSE-1 hẹn trước 29/4, tạo task trước 16/5 |
| Giờ ước lượng lạc quan: thấp hơn LAB-1 77% ở phần so được | Mọi task, rõ nhất ở E06, E08, E09, E11 | Vượt khoảng 20% giờ là hết khoảng dư trước **M-04** | Ghi giờ thực tế từ Sprint 1. Lệch quá 10% thì ước lượng lại phần còn lại | Cả nhóm ghi hằng ngày; BrSE-1 tổng hợp ngày 29/4 |

**Việc cần quyết ngay:** làm theo giả định trong PREMISE khi khách chưa trả lời kịp trước ngày 29/4. Nếu không, hai task backend về 許可 ở Sprint 2 và 3 phải chờ hết kỳ nghỉ.
