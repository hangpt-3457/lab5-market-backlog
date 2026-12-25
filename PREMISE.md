# Tiền đề — thay đổi so với LAB-4

Các thay đổi dưới đây phát hiện khi chia task. Bộ spec LAB-4 đã nộp giữ nguyên; bảng này là phần ghi đè lên nó. Phạm vi vẫn là 23 chức năng, không thêm màn hình nghiệp vụ mới.

## 1. Spec thêm, bỏ, sửa

| Mã | Spec | Thêm/Bỏ/Sửa | Trước → sau | Vì sao | Issue bị ảnh hưởng |
|---|---|---|---|---|---|
| S-01 | API-LOT-001 | Sửa | Chỉ trả danh sách lô → trả thêm `suppliers[]` gồm mã và tên 卸売業者 đang 有効 | Ô A-3 của MK_LOT không có nguồn dữ liệu; ROLE-001 không có quyền `participants.read` | [#91 E05-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/91), [#92 E05-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/92) |
| S-02 | API-PAY-003 `GET /api/payments` | Thêm | Không có → tra giao dịch chưa trả đủ và các lần trả của một giao dịch; quyền `incentives.manage` | Ô E-1 và nút E-5 của MK_INCENTIVE không có nguồn dữ liệu | [#134 E10-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/134), [#135 E10-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/135) |
| S-03 | API-TRADE-001 | Sửa | Lọc theo `day`, `status`, `page` → thêm `q` (mã giao dịch) và trả giá trị hiện hành gồm các chênh lệch | Ô A-1, A-2 của MK_CORRECTION cần tìm theo mã trong các ngày đã khóa | [#97 E06-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/97), [#129 E09-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/129) |
| S-04 | API-NTF-003 `GET /api/notifications`, API-NTF-004 `POST /api/notifications/resend` | Thêm | Không có → xem thông báo của mình; ROLE-007 xem và gửi lại dòng `failed` | EV2 có kênh trong ứng dụng và cách bù là gửi lại tay, nhưng chưa có API | [#152 E12-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/152), [#153 E12-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/153) |
| S-05 | MARKET_DESIGN mục 10 | Thêm | D1–D13 không có hạ tầng → thêm việc dựng dev, staging và CI | Mục 8 yêu cầu đo hiệu năng trên staging | [#52 E01-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/52) |
| S-06 | MARKET_DESIGN mục 10, bước 3 | Sửa | Nhập quy chế và người tham gia → nhập thêm 許可 và 承認 đang còn hiệu lực, kèm số và hạn | Không có tư cách thì `can_trade` chặn mọi giao dịch của 仲卸 và 売買参加者 ngay ngày đầu | [#62 E01-T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/62) |
| S-07 | MARKET_DESIGN EV5 | Sửa | Không thuộc hạng mục nào → đưa vào nhóm vận hành cùng D13 | Bị sót khi lập D1–D13 | [#168 E14-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/168) |
| S-08 | MARKET_DESIGN D9 | Sửa | Khóa sổ rồi tới tranh chấp → làm tranh chấp trước | DAY_CLOSE bước 4.4 đọc tranh chấp đang mở để ghi 保留 | [#35 E08-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/35), [#121 E08-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/121), [#122 E08-T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/122) |
| S-09 | API-RPT-001 | Sửa | "12 báo cáo cố định" → nêu rõ RPT-01 đến RPT-12: chín báo cáo hằng ngày (RPT-07 có thêm theo kỳ), hai báo cáo tháng, một báo cáo khi đổi quy chế | Ràng buộc RFP bị bỏ sót khi viết thiết kế; thiếu danh sách thì không chia được việc | [#46 E13-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/46) |

## 2. Giả định bổ sung

Các giả định P-01 đến P-17 của LAB-4 vẫn giữ nguyên. Chưa giả định nào dưới đây được khách xác nhận.

| Mã | Giả định | Chỗ spec/RFP để ngỏ | Ảnh hưởng tới issue/estimate |
|---|---|---|---|
| G-01 | Kỳ có hai bản quy chế thì cộng tiền và xét bậc **riêng theo từng bản**, như INCENTIVE_CALC đang viết | RFP không nói ngưỡng xét theo tổng cả kỳ hay theo từng bản | [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) hỏi khách. Nếu khách chọn tổng cả kỳ thì phải sửa [#140 E11-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/140), [#144 E11-T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/144) và ca kiểm ở [#143 E11-T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/143) |
| G-02 | Ngưỡng của bậc tỷ lệ là **số tiền hợp lệ** (yên, chưa thuế) trong kỳ | RFP không kèm bảng tỷ lệ; lời mô tả ca kiểm có thể hiểu là tỷ lệ giao dịch trả đúng hạn | [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) hỏi khách. Nếu là tỷ lệ thì phải làm lại [#140 E11-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/140), thêm cách tính mẫu số, sửa form bậc ở [#72 E03-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/72) |
| G-03 | Giao dịch trả đủ đúng hạn được tính thưởng **dù hàng chưa giao xong** | RFP yêu cầu nêu rõ thời điểm phản ánh giao hàng vào 完納奨励金 nhưng không cho quy tắc | [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) hỏi khách. Nếu phải giao xong mới tính thì [#139 E11-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/139) thêm điều kiện và [#144 E11-T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/144) thêm ca chênh lệch |
| G-04 | Làm tiếp từ mã nguồn prototype LAB-2: giữ khung ứng dụng, viết lại phần quy tắc | LAB-4 ghi API nào giữ, sửa, mới nhưng không nói mức tái sử dụng | Giảm giờ ở phần khung, đăng nhập và tài khoản (E01, E02). E11 không được giảm vì LAB-2 chỉ mô phỏng |
| G-05 | Dịch vụ email gọi qua một API gửi thư thông thường | Chưa có nhà cung cấp | [#150 E12-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/150); nếu khách bắt dùng máy chủ thư nội bộ thì tăng giờ |

## 3. Hướng đã chốt

LAB-4 đã chốt phương án A (chỉ nhân viên của chợ đăng nhập), LAB-5 giữ nguyên. Các điểm chốt thêm:

| Vấn đề | Các phương án ở LAB-4 | Phương án chốt | Vì sao |
|---|---|---|---|
| Phạm vi của D11 | Một hạng mục gồm cả thanh toán và 完納奨励金 | Hai epic: E10 ghi nhận thanh toán, E11 tính thưởng | Đề bài yêu cầu tách 完納奨励金. Phần thanh toán không có công thức nên làm được ngay, không phải chờ QA-013 |
| Phạm vi của D12 | Một hạng mục gồm thông báo, báo cáo, nhật ký | Hai epic: E12 và E13 | Không phụ thuộc nhau và chờ câu hỏi khác nhau |
| Cắt phần lẻ của 完納奨励金 | Một lần ở cuối, hoặc cả sau khi nhân 110/100 (QA-013) | Tạm làm một lần ở cuối | Đúng với công thức đã ghi; [#141 E11-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/141) để riêng nên đổi cách cắt chỉ sửa một chỗ |
| Khi nào hỏi các câu còn hở | Trước từng hạng mục liên quan | Mỗi nhóm câu hỏi có task Clarify, làm từ sprint đầu | Câu trả lời chậm là rủi ro trễ lớn nhất, nên phải thấy được trên board |
