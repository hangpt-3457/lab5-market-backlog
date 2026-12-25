# LAB-5 — Backlog, estimate và tiến độ

**水産物卸売市場業務支援システム** · Học viên: phung.thi.hang · Đề: Product A

## Tổng quan

| | |
|---|---|
| Bộ spec dùng làm gốc | LAB-4, nộp ngày 25/12/2026 |
| PREMISE có thay đổi không | Có: 9 thay đổi spec (S-01 đến S-09), 5 giả định mới (G-01 đến G-05), xem [PREMISE.md](PREMISE.md). Phạm vi vẫn là 23 chức năng |
| Số epic | 14 epic, 37 story, 119 task |
| Estimate | 580 SWP, 1.064 giờ, chưa gồm dự phòng, họp và UAT |
| Sprint giả lập | Sprint 1, từ 19/4 đến 2/5/2027, báo cáo cuối ngày 26/4 |

Đây là bài tập: người phụ trách, ngày tháng và tiến độ đều là giả định. Thư mục spec LAB-4 không nằm trong repo này; tài liệu chỉ nhắc tới mã spec.

## Link

| | |
|---|---|
| Repo | https://github.com/hangpt-3457/lab5-market-backlog |
| GitHub Project | https://github.com/users/hangpt-3457/projects/1 |
| Báo cáo HTML của skill chấm SWP | [swp-report/report.html](swp-report/report.html) (tải về rồi mở bằng trình duyệt) |

Project có ba view: [Backlog](https://github.com/users/hangpt-3457/projects/1/views/1) (cây epic → story → task), [Sprint 1](https://github.com/users/hangpt-3457/projects/1/views/2) (board theo trạng thái), [Task theo sprint](https://github.com/users/hangpt-3457/projects/1/views/3) (119 task kèm SWP và giờ).

Đã mở thử cả ba link trên bằng cửa sổ ẩn danh, không đăng nhập, ngày 25/12/2026: xem được.

## Cấu trúc repo

| File/thư mục | Nội dung |
|---|---|
| [README.md](README.md) | Trang này |
| [PREMISE.md](PREMISE.md) | Thay đổi và giả định bổ sung so với LAB-4 |
| [task-breakdown.md](task-breakdown.md) | Quy tắc chia epic, story, task; bảng spec → issue; ràng buộc đặc thù; chỗ hở của spec |
| [estimate.md](estimate.md) | SWP, cách quy ra giờ, tổng theo epic, so với LAB-1 |
| [progress-report.md](progress-report.md) | Trạng thái, burndown và rủi ro trễ của Sprint 1 |
| [AI-report.md](AI-report.md) | Cách dùng AI, cách kiểm kết quả, nhận xét |
| [burndown-sprint1.svg](burndown-sprint1.svg) | Biểu đồ dùng trong progress-report |
| [backlog/](backlog/) | `backlog.json`: dữ liệu gốc để tạo issue |
| [swp-report/](swp-report/) | Báo cáo HTML của skill `estimate-swp` |
| `.gitignore` | Bỏ qua file làm việc của công cụ AI |

Không có thư mục `skills/` vì bài này không viết hay sửa skill nào.

## Spec → epic

Mã S-xx và G-xx nằm trong [PREMISE.md](PREMISE.md); các mã còn lại là tài liệu LAB-4. Bảng chi tiết tới từng story ở [task-breakdown.md](task-breakdown.md), mục 2.

| Spec | Epic trên Project | Ghi chú |
|---|---|---|
| MARKET_DB_DATABASE, api-conventions, error-codes, permission-matrix, common-spec; API-FILE; ADR-002, ADR-006; PREMISE S-05, S-06 | [#1](https://github.com/hangpt-3457/lab5-market-backlog/issues/1) — [E01] Nền tảng kỹ thuật | Nghiệp vụ lỗi thì nhật ký cũng không ghi; thao tác bị chặn vẫn phải có dòng nhật ký |
| MARKET_DESIGN mục 7; API-AUTH, API-USER | [#2](https://github.com/hangpt-3457/lab5-market-backlog/issues/2) — [E02] Đăng nhập và tài khoản | Hai vai trò ROLE-007 và ROLE-008 bắt buộc MFA |
| MK_RULE_VERSION; API-RULE; ADR-005 | [#3](https://github.com/hangpt-3457/lab5-market-backlog/issues/3) — [E03] Quy chế có phiên bản và ngày nghiệp vụ | Mỗi ngày nghiệp vụ gắn đúng một bản quy chế; tối đa 4 lần đổi mỗi năm; người duyệt khác người soạn |
| MK_PARTICIPANT_LIST, MK_QUALIFICATION; QUALIFICATION_DECIDE; API-PARTY, API-QUAL; ADR-003 | [#4](https://github.com/hangpt-3457/lab5-market-backlog/issues/4) — [E04] Người tham gia, 許可 và 承認 | **許可 và 承認 là hai quy trình riêng**: 仲卸 xét từng điều kiện, 売買参加者 duyệt một bước và có mức mua |
| MK_LOT; API-LOT; PREMISE S-01 | [#5](https://github.com/hangpt-3457/lab5-market-backlog/issues/5) — [E05] Lô hàng | Gửi trùng không tạo hai lô; mọi lần sửa lô phải có lý do |
| MK_TRADE; TRADE_CONFIRM; API-TRADE; PREMISE S-03 | [#6](https://github.com/hangpt-3457/lab5-market-backlog/issues/6) — [E06] Giao dịch 相対 và せり | Không bán quá số khả dụng dù nhiều người chốt cùng lúc; kiểm tư cách đúng lúc chốt |
| MK_DELIVERY; DELIVERY_RECORD; API-DEL; ADR-007 | [#7](https://github.com/hangpt-3457/lab5-market-backlog/issues/7) — [E07] Giao hàng và làm việc khi mất mạng | Nhận lô và giao hàng vẫn làm được khi mất mạng, tối đa 24 giờ |
| MK_DAY_CLOSE; DAY_CLOSE; API-DAY, API-DISP, API-ACC; ADR-004, ADR-008; PREMISE S-08 | [#8](https://github.com/hangpt-3457/lab5-market-backlog/issues/8) — [E08] Khóa sổ, tranh chấp và dữ liệu kế toán | Ngày đã khóa thì không ai sửa được; làm tranh chấp trước khóa sổ |
| MK_CORRECTION; CORRECTION_DECIDE; API-CORR; ADR-004; PREMISE S-03 | [#9](https://github.com/hangpt-3457/lab5-market-backlog/issues/9) — [E09] Sửa sau khóa sổ | Sửa sau khóa sổ bằng bản chênh lệch có chứng cứ, không sửa số gốc |
| MK_INCENTIVE phần E; API-PAY; PREMISE S-02 | [#10](https://github.com/hangpt-3457/lab5-market-backlog/issues/10) — [E10] Ghi nhận thanh toán | Dữ liệu đầu vào của 完納奨励金; hủy bằng dòng âm, không xóa |
| MK_INCENTIVE phần A đến D; INCENTIVE_CALC; API-INC; PREMISE G-01, G-02, G-03 | [#11](https://github.com/hangpt-3457/lab5-market-backlog/issues/11) — [E11] 完納奨励金 — tiền thưởng trả đủ đúng hạn | **完納奨励金**: năm biến tính, mỗi biến một task, đúng từng yên; bảng tỷ lệ còn chờ khách |
| API-NTF, API-JOB; MARKET_DESIGN EV1, EV2; ADR-008; PREMISE S-04 | [#12](https://github.com/hangpt-3457/lab5-market-backlog/issues/12) — [E12] Thông báo | Lỗi gửi email không được làm hỏng nghiệp vụ; 許可 và 承認 cảnh báo riêng |
| API-RPT-001, API-AUDIT-001; PREMISE S-09 | [#13](https://github.com/hangpt-3457/lab5-market-backlog/issues/13) — [E13] Báo cáo và nhật ký | 12 báo cáo cố định RPT-01 đến RPT-12; báo cáo tiền thưởng giới hạn người xem |
| MARKET_DESIGN mục 8 (N1–N8), EV5; PREMISE S-07 | [#14](https://github.com/hangpt-3457/lab5-market-backlog/issues/14) — [E14] Vận hành và yêu cầu phi chức năng | Khôi phục trong 4 giờ, mất tối đa 15 phút dữ liệu; giữ chứng từ gốc 7 năm |
