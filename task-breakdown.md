# Chia task

Nguồn là bộ thiết kế LAB-4: 13 hạng mục D1–D13 ở mục 10 của `MARKET_DESIGN.md`. Kết quả: **14 epic, 37 story (issue), 119 task (sub-issue)**.

Mã `E11-S1` là story 1 của epic E11; `E11-T03` là task 3 của epic E11. Mã đứng đầu tên issue trên Project. Nội dung đầy đủ của từng mục có trên Project và ở `backlog/backlog.json`.

## 1. Nguyên tắc chia task

### 1.1 Ba cấp

| Cấp | Trên Project | Trả lời câu hỏi | Chia theo |
|---|---|---|---|
| **Epic** | Issue cha cao nhất | Nhóm nghiệp vụ nào? | Nghiệp vụ của chợ, không chia theo giai đoạn (thiết kế, code, test) |
| **Story** | **Issue**, con của epic | Ai làm được việc gì, để làm gì? | Một kết quả mà người dùng thấy và nghiệm thu được |
| **Task** | **Sub-issue**, con của story | Một người phải làm việc cụ thể nào? | Loại công việc: làm rõ, viết spec, backend, frontend, kiểm thử, hạ tầng |

Mỗi issue là **một user story**. Phần nền không có người dùng trực tiếp (database, môi trường, hiệu năng) thì dùng **technical story**: vẫn là issue, nhưng ghi lý do kỹ thuật thay cho câu "Là … tôi muốn …".

### 1.2 Từ spec ra story, từ story ra task

1. Lấy một chức năng (F-xxx) trong thiết kế. Mặc định **một chức năng là một story**.
2. **Tách** thành nhiều story khi người dùng, quy trình hoặc quy tắc khác nhau. Ví dụ F-004 thành bốn story vì 許可 và 承認 là hai quy trình khác nhau.
3. **Gộp** các chức năng nhỏ dùng chung một màn hình và luôn làm cùng nhau. Ví dụ F-006 và F-007 thành [#29 E05-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/29).
4. Chia story thành task theo tài liệu của nó:

| Trong spec có | Thì tạo task |
|---|---|
| API, xử lý trong detail design | Dev-BE |
| Screen spec | Dev-FE |
| Chức năng chưa có screen spec | Spec, đứng trước Dev |
| Câu hỏi chưa có trả lời làm thay đổi thiết kế | Clarify |
| Tiêu chí nghiệm thu, mã lỗi, ca biên | QA |
| Yêu cầu về môi trường, sao lưu, giám sát | Infra |

5. **Dừng chia** khi task do một người làm, tối đa 16 giờ và nghiệm thu được riêng. Quá 16 giờ thì tách tiếp theo quy tắc nghiệp vụ, không tách theo thêm, sửa, xóa.
6. Mọi task của story xong thì story xong. Không có task nào đứng ngoài story.

### 1.3 Dùng loại nào, viết gì

| Loại | Cấp | Dùng khi | Cách đặt tên | Nội dung bắt buộc | Người làm | Số lượng |
|---|---|---|---|---|---|---|
| **Epic** | Epic | Gom các story cùng nghiệp vụ | Tên nhóm nghiệp vụ | Mục tiêu · hạng mục D của LAB-4 | — | 14 |
| **User Story** | Issue | Người dùng làm được một việc trọn vẹn | Động từ + kết quả: "Nhận lô hàng kèm chứng từ" | Là … tôi muốn … để … · mã F · spec · tiêu chí nghiệm thu | — | 28 |
| **Technical Story** | Issue | Phần nền hoặc phi chức năng nhiều story cần | "Có …", "Đạt …" | Lý do kỹ thuật · spec · tiêu chí nghiệm thu | — | 9 |
| **Clarify** | Sub-issue | Phải có câu trả lời thì mới chốt được thiết kế | "Làm rõ …" | Mã câu hỏi QA · đang giả định gì · task bị ảnh hưởng | BrSE (hạ tầng: Infra) | 7 |
| **Spec** | Sub-issue | Thiết kế LAB-4 chưa đủ để lập trình | "Viết screen spec …", "Chốt cột …" | Phạm vi · mẫu tài liệu · người phải đọc lại | BrSE | 4 |
| **Dev-BE** | Sub-issue | API, hàm DB, lịch chạy | Tên xử lý: "Trừ hàng, lưu căn cứ và tính hạn trả" | Spec · việc cần làm · tiêu chí xong · phụ thuộc | BE | 45 |
| **Dev-FE** | Sub-issue | Màn hình, thành phần giao diện, hàng đợi trên máy | "Màn hình …", "Khu …" | Như Dev-BE, thêm phần nào của màn hình | FE | 29 |
| **QA** | Sub-issue | Kiểm một story, hoặc kiểm tải và tiếp cận | "Kiểm thử …" | Ca cần chạy · mã AC hoặc mã lỗi · dữ liệu mẫu | QA | 31 |
| **Infra** | Sub-issue | Môi trường, sao lưu, giám sát | Tên việc | Như Dev-BE, thêm cách kiểm trên staging | Infra | 3 |
| **Bug** | Sub-issue của story bị lỗi | Phát hiện lỗi khi kiểm thử | "[Bug] màn hình – hiện tượng" | Cách tái hiện · kết quả đúng · kết quả thật · mức độ | Người sửa | Chưa có |

Quy tắc dùng thêm:

- Tiêu đề task có dạng `[LOẠI] [mã task] tên việc`, kèm một nhãn cùng loại để lọc và đếm: `[DEV-FE]` – `dev-fe`, `[DEV-BE]` – `dev-be`, `[QA]` – `qa`, `[Clarify]` – `clarify`, `[Spec]` – `spec`, `[Infra]` – `infra`. Ví dụ: `[DEV-BE] [E11-T03] Biến 2 — Xác định giao dịch trả đủ đúng hạn`. Epic và story không thêm loại vào tiêu đề, chỉ có nhãn `epic`, `story`, `technical-story`.
- Unit test thuộc task Dev. Task QA là kiểm thử trên staging do người khác làm.
- Mỗi user story có đúng một task QA; technical story chỉ có khi cần.
- Task Clarify nằm trong story bị câu hỏi đó chặn. Task Dev vẫn làm được theo giả định, nhưng ghi mã câu hỏi ở mục "Chờ khách".

### 1.4 Định nghĩa xong

| Loại | Xong khi |
|---|---|
| Epic | Mọi story đã xong |
| Story | Mọi task đã xong · đạt tiêu chí nghiệm thu trên staging · không còn bug mức nặng |
| Clarify | Có câu trả lời ghi lại, hoặc khách đồng ý làm theo giả định · đã cập nhật `PREMISE.md` và task liên quan |
| Spec | Đủ mục theo mẫu · người làm backend và frontend đã đọc và không còn câu hỏi |
| Dev-BE, Dev-FE | Đạt tiêu chí trong task · có unit test · người khác đã review · chạy trên staging |
| QA | Mọi ca đã chạy trên staging · lỗi tìm được đã thành bug |
| Infra | Chạy được trên staging · có hướng dẫn để người khác làm lại |

### 1.5 Các trường trên Project

| Trường | Epic | Story | Task |
|---|---|---|---|
| Trạng thái | Có | Có | Có |
| Loại (bảng 1.3) | Có | Có | Có |
| Iteration | — | — | Có |
| Người phụ trách (giả định) | — | — | Có |
| SWP, giờ ước lượng | Cộng từ story | Cộng từ task | **Chỉ nhập ở đây** |

Chỉ nhập SWP và giờ ở task để cộng cả board không bị tính hai lần. Tổng của story và epic nằm ở `estimate.md`.

## 2. Spec → issue

Cách đọc: mỗi dòng là một **story (issue)**. Cột "Spec" là tài liệu LAB-4 mà story lấy yêu cầu; cột "Sub-issue" là các task làm ra story đó, xếp theo loại. Ví dụ dòng [#28 E05-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/28): lấy từ phần A của MK_LOT, cần hai task lập trình và một task kiểm thử.

Bảng dùng để kiểm hai chiều: mỗi phần spec đã có người làm chưa, và mỗi issue có căn cứ từ spec không.

| Spec (LAB-4) | Epic | Issue (story) | Sub-issue (task) | Phần spec chưa thành issue và vì sao |
|---|---|---|---|---|
| MARKET_DESIGN mục 7, 8; PREMISE P-14, S-05 | [#1 E01](https://github.com/hangpt-3457/lab5-market-backlog/issues/1) | **[#15 E01-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/15)** Có môi trường staging đạt yêu cầu vận hành | Clarify: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/53) · Infra: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/52) | — |
| MARKET_DB_DATABASE, api-conventions, error-codes, permission-matrix, ADR-002, ADR-006 | [#1 E01](https://github.com/hangpt-3457/lab5-market-backlog/issues/1) | **[#16 E01-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/16)** Có database, quyền và nhật ký làm nền (F-023) | BE: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/54), [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/56), [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/57), [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/58) · QA: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/55) | — |
| API-FILE-001, API-FILE-002 | [#1 E01](https://github.com/hangpt-3457/lab5-market-backlog/issues/1) | **[#17 E01-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/17)** Có phần đính kèm chứng từ dùng chung | BE: [T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/59) · FE: [T09](https://github.com/hangpt-3457/lab5-market-backlog/issues/60) | — |
| common-spec | [#1 E01](https://github.com/hangpt-3457/lab5-market-backlog/issues/1) | **[#18 E01-S4](https://github.com/hangpt-3457/lab5-market-backlog/issues/18)** Có khung màn hình và thao tác bàn phím chung | FE: [T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/61) | — |
| MARKET_DESIGN mục 10, bước 3; PREMISE S-06 | [#1 E01](https://github.com/hangpt-3457/lab5-market-backlog/issues/1) | **[#19 E01-S5](https://github.com/hangpt-3457/lab5-market-backlog/issues/19)** Có dữ liệu ban đầu cho ngày chạy đầu tiên | BE: [T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/62) | Chuyển dữ liệu lịch sử 7 năm: LAB-4 để ngoài phạm vi, chờ QA-002 |
| MARKET_DESIGN mục 7, API-AUTH | [#2 E02](https://github.com/hangpt-3457/lab5-market-backlog/issues/2) | **[#20 E02-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/20)** Đăng nhập an toàn (F-001) | Spec: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/63) · BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/64), [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/65) · FE: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/66) · QA: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/67) | — |
| API-USER, permission-matrix | [#2 E02](https://github.com/hangpt-3457/lab5-market-backlog/issues/2) | **[#21 E02-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/21)** Quản lý tài khoản và vai trò (F-002) | FE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/68) · QA: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/69) | — |
| MK_RULE_VERSION, API-RULE | [#3 E03](https://github.com/hangpt-3457/lab5-market-backlog/issues/3) | **[#22 E03-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/22)** Soạn và duyệt bản quy chế (F-018) | BE: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/70), [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/71) · FE: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/72), [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/73) · QA: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/74) | — |
| MARKET_DESIGN mục 3.1, ADR-005 | [#3 E03](https://github.com/hangpt-3457/lab5-market-backlog/issues/3) | **[#23 E03-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/23)** Mỗi ngày nghiệp vụ gắn đúng một bản quy chế (F-018) | BE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/75) · QA: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/76) | — |
| MK_PARTICIPANT_LIST, API-PARTY | [#4 E04](https://github.com/hangpt-3457/lab5-market-backlog/issues/4) | **[#24 E04-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/24)** Đăng ký và tra cứu người tham gia (F-003) | BE: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/77) · FE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/78) · QA: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/79) | — |
| MK_QUALIFICATION phần A, B, D; QUALIFICATION_DECIDE | [#4 E04](https://github.com/hangpt-3457/lab5-market-backlog/issues/4) | **[#25 E04-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/25)** Xét 許可 cho 仲卸 theo từng điều kiện (F-004) | Clarify: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/80) · BE: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/81), [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/82) · FE: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/83) · QA: [T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/84) | — |
| MK_QUALIFICATION phần C, D, E; QUALIFICATION_DECIDE | [#4 E04](https://github.com/hangpt-3457/lab5-market-backlog/issues/4) | **[#26 E04-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/26)** Duyệt 承認 cho 売買参加者 một bước, có mức mua (F-004) | BE: [T09](https://github.com/hangpt-3457/lab5-market-backlog/issues/85), [T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/86) · FE: [T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/87) · QA: [T12](https://github.com/hangpt-3457/lab5-market-backlog/issues/88) | — |
| MK_QUALIFICATION phần E, F | [#4 E04](https://github.com/hangpt-3457/lab5-market-backlog/issues/4) | **[#27 E04-S4](https://github.com/hangpt-3457/lab5-market-backlog/issues/27)** Dừng tư cách và xem lịch sử (F-004) | FE: [T13](https://github.com/hangpt-3457/lab5-market-backlog/issues/89) · QA: [T14](https://github.com/hangpt-3457/lab5-market-backlog/issues/90) | Cảnh báo hết hạn nằm ở [#44 E12-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/44) vì chạy theo lịch |
| MK_LOT phần A, API-LOT-001, API-LOT-002; PREMISE S-01 | [#5 E05](https://github.com/hangpt-3457/lab5-market-backlog/issues/5) | **[#28 E05-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/28)** Nhận lô hàng kèm chứng từ (F-005) | BE: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/91) · FE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/92) · QA: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/93) | Nhận lô khi mất mạng nằm ở [#34 E07-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/34) |
| MK_LOT phần B, C, D; API-LOT-003 đến 005 | [#5 E05](https://github.com/hangpt-3457/lab5-market-backlog/issues/5) | **[#29 E05-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/29)** Đánh giá, công bố và sửa lô (F-006, F-007) | BE: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/94) · FE: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/95) · QA: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/96) | — |
| MK_TRADE phần A, B; TRADE_CONFIRM; API-TRADE-001 đến 003 | [#6 E06](https://github.com/hangpt-3457/lab5-market-backlog/issues/6) | **[#30 E06-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/30)** Nhập và chốt giao dịch 相対, せり (F-008, F-010) | BE: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/97), [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/98), [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/99) · FE: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/100) · QA: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/101) | — |
| MK_TRADE phần C, D; API-TRADE-004 | [#6 E06](https://github.com/hangpt-3457/lab5-market-backlog/issues/6) | **[#31 E06-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/31)** Xem danh sách và hủy giao dịch trước khóa sổ (F-009) | BE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/102) · FE: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/103) · QA: [T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/104) | — |
| MK_DELIVERY phần A, B; DELIVERY_RECORD | [#7 E07](https://github.com/hangpt-3457/lab5-market-backlog/issues/7) | **[#32 E07-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/32)** Giao hàng từng phần (F-014) | Clarify: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/105) · BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/106) · FE: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/107) · QA: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/108) | — |
| MK_DELIVERY phần C, D; API-DEL-004, API-DEL-005 | [#7 E07](https://github.com/hangpt-3457/lab5-market-backlog/issues/7) | **[#33 E07-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/33)** Ghi và đóng ngoại lệ giao hàng (F-015) | BE: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/109) · FE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/110) · QA: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/111) | — |
| ADR-007, MARKET_DESIGN EV4 | [#7 E07](https://github.com/hangpt-3457/lab5-market-backlog/issues/7) | **[#34 E07-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/34)** Nhận lô và giao hàng khi mất mạng (NFR-AVL-02) | FE: [T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/112), [T09](https://github.com/hangpt-3457/lab5-market-backlog/issues/113), [T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/114) · QA: [T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/115) | Chốt giao dịch và khóa sổ khi mất mạng: thiết kế không cho phép (P-13) |
| API-DISP; PREMISE S-08 | [#8 E08](https://github.com/hangpt-3457/lab5-market-backlog/issues/8) | **[#35 E08-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/35)** Quản lý tranh chấp (F-013) | Spec: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/116) · BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/117) · FE: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/118) · QA: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/119) | — |
| MK_DAY_CLOSE, DAY_CLOSE, ADR-004 | [#8 E08](https://github.com/hangpt-3457/lab5-market-backlog/issues/8) | **[#36 E08-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/36)** Đối chiếu và khóa sổ ngày (F-012, F-016) | Clarify: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/120) · BE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/121), [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/122) · FE: [T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/124) · QA: [T09](https://github.com/hangpt-3457/lab5-market-backlog/issues/125) | Mở lại sổ: thiết kế không có chức năng này (P-10) |
| API-ACC-001, ADR-008 | [#8 E08](https://github.com/hangpt-3457/lab5-market-backlog/issues/8) | **[#37 E08-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/37)** Xuất dữ liệu cho phần mềm kế toán (F-022) | BE: [T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/123) · QA: [T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/126) | Kết nối tự động với phần mềm kế toán: LAB-4 chọn tệp tải tay (P-15) |
| MK_CORRECTION phần A, B; API-CORR-001, API-CORR-002; PREMISE S-03 | [#9 E09](https://github.com/hangpt-3457/lab5-market-backlog/issues/9) | **[#38 E09-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/38)** Đề nghị sửa giao dịch đã khóa (F-011) | Clarify: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/127) · BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/128) · FE: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/129) · QA: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/130) | Hủy hẳn giao dịch của ngày đã khóa: chưa có quy tắc, chờ QA-016 |
| MK_CORRECTION phần C; CORRECTION_DECIDE | [#9 E09](https://github.com/hangpt-3457/lab5-market-backlog/issues/9) | **[#39 E09-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/39)** Duyệt đề nghị và ghi chênh lệch (F-011) | BE: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/131) · FE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/132) · QA: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/133) | — |
| MK_INCENTIVE phần E; API-PAY; PREMISE S-02 | [#10 E10](https://github.com/hangpt-3457/lab5-market-backlog/issues/10) | **[#40 E10-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/40)** Ghi nhận thanh toán của người mua (F-017) | BE: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/134) · FE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/135) · QA: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/136) | — |
| MK_INCENTIVE phần A, B, C; INCENTIVE_CALC bước 4.2 đến 4.4 | [#11 E11](https://github.com/hangpt-3457/lab5-market-backlog/issues/11) | **[#41 E11-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/41)** Tính 完納奨励金 của một kỳ (F-017) | Clarify: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) · BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/138), [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/139), [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/140), [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/141) · FE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/142) · QA: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/143) | Chi trả tiền thưởng: thuộc phần mềm kế toán của khách |
| INCENTIVE_CALC bước 4.5 | [#11 E11](https://github.com/hangpt-3457/lab5-market-backlog/issues/11) | **[#42 E11-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/42)** Ghi chênh lệch 完納奨励金 của kỳ trước (F-017) | BE: [T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/144) · QA: [T09](https://github.com/hangpt-3457/lab5-market-backlog/issues/145) | — |
| MK_INCENTIVE phần D; API-INC-001 | [#11 E11](https://github.com/hangpt-3457/lab5-market-backlog/issues/11) | **[#43 E11-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/43)** Xem vì sao ra số tiền thưởng (F-017) | FE: [T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/146) · QA: [T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/147) | — |
| EV1, EV2, API-JOB, ADR-008 | [#12 E12](https://github.com/hangpt-3457/lab5-market-backlog/issues/12) | **[#44 E12-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/44)** Được cảnh báo qua email và trong ứng dụng (F-019) | Spec: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/148) · BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/149), [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/150) · QA: [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/151) | — |
| API-NTF; PREMISE S-04 | [#12 E12](https://github.com/hangpt-3457/lab5-market-backlog/issues/12) | **[#45 E12-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/45)** Xem, cài đặt và gửi lại thông báo (F-020) | BE: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/152) · FE: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/153) · QA: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/154) | — |
| API-RPT-001; PREMISE S-09 | [#13 E13](https://github.com/hangpt-3457/lab5-market-backlog/issues/13) | **[#46 E13-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/46)** Xem 12 báo cáo và tải CSV (F-021) | Spec: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/155) · BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/156), [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/157), [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/158) · FE: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/159) · QA: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/160) | — |
| API-AUDIT-001 | [#13 E13](https://github.com/hangpt-3457/lab5-market-backlog/issues/13) | **[#47 E13-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/47)** Tra cứu nhật ký thao tác (F-023) | BE: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/161) · FE: [T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/162) · QA: [T09](https://github.com/hangpt-3457/lab5-market-backlog/issues/163) | — |
| MARKET_DESIGN mục 8 (N1, N2) | [#14 E14](https://github.com/hangpt-3457/lab5-market-backlog/issues/14) | **[#48 E14-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/48)** Đạt hiệu năng ở giờ cao điểm | BE: [T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/165) · QA: [T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/164) | — |
| MARKET_DESIGN mục 8 (N3, N4) | [#14 E14](https://github.com/hangpt-3457/lab5-market-backlog/issues/14) | **[#49 E14-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/49)** Phục hồi được và biết ngay khi có sự cố | Infra: [T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/166), [T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/167) | — |
| EV5, N7, APPI; PREMISE S-07 | [#14 E14](https://github.com/hangpt-3457/lab5-market-backlog/issues/14) | **[#50 E14-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/50)** Lưu trữ và dữ liệu cá nhân đúng quy định | Clarify: [T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/169) · BE: [T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/168) | Phần lập trình cho APPI: tạo task sau khi task làm rõ chốt cách làm |
| MARKET_DESIGN mục 8 (N8) | [#14 E14](https://github.com/hangpt-3457/lab5-market-backlog/issues/14) | **[#51 E14-S4](https://github.com/hangpt-3457/lab5-market-backlog/issues/51)** Dùng được bằng bàn phím và đạt mức tiếp cận AA | QA: [T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/170) | — |

Tài liệu không có issue riêng: 8 ADR và 9 wireframe là căn cứ thiết kế, được trỏ tới trong phần Spec của story hoặc task.

Các phần có trong estimate LAB-1 nhưng không có trong thiết kế LAB-4 nên không có issue: chuyển dữ liệu cũ, UAT, đào tạo người dùng, tài liệu vận hành, hỗ trợ sau khi chạy thật, in ấn chứng từ, WAF và quản lý dự án. `estimate.md` sẽ loại các phần này khi so sánh với LAB-1.

## 3. Hạng mục chịu ràng buộc đặc thù của Product A

**完納奨励金** là tiền thưởng cho người mua trả đủ đúng hạn. Kết quả của một người phụ thuộc năm biến cùng lúc. Gộp vào một task thì khi số sai sẽ không biết sai ở biến nào, và cả task bị chặn vì một câu hỏi về tỷ lệ. Vì vậy phần này là epic E11 riêng gồm ba story, và mỗi biến là một task.

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| Biến 1: kỳ đã đóng hẳn, không tính trùng | [#138 E11-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/138) ([#41 E11-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/41)) | Là điều kiện đầu vào. Sai ở đây thì mọi số sau đều sai |
| Biến 2: trả **đủ** và **đúng hạn**, không có ngày gia hạn | [#139 E11-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/139) ([#41 E11-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/41)) | Nhiều tình huống nhất: trả nhiều lần, hủy lần trả, sửa giao dịch trước hoặc sau khi trả |
| Biến 3: tỷ lệ theo bậc và theo bản quy chế | [#140 E11-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/140) ([#41 E11-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/41)) | Khách chưa cung cấp bảng tỷ lệ (QA-013); tách ra để phần khác không phải chờ |
| Biến 4: công thức 110/100, cắt phần lẻ dưới 1 yên | [#141 E11-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/141) ([#41 E11-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/41)) | Cắt một lần hay hai lần cho kết quả khác nhau; cần kiểm chính xác từng yên |
| Biến 5: sửa sau khóa sổ tạo chênh lệch ở kỳ sau | [#144 E11-T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/144) ([#42 E11-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/42)) | Kỳ cũ không được đổi, phải tính lại theo quy chế cũ và không cộng trùng |
| Câu hỏi còn mở với khách | [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) ([#41 E11-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/41)) | Nếu trả lời chậm thì thấy ngay trên board |
| Người dùng phải xem và giải thích được con số | [#142 E11-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/142) ([#41 E11-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/41)), [#146 E11-T10](https://github.com/hangpt-3457/lab5-market-backlog/issues/146) ([#43 E11-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/43)) | Màn hình do người khác làm, sau khi có kết quả tính |
| Kiểm từng yên ở ca biên | [#143 E11-T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/143), [#145 E11-T09](https://github.com/hangpt-3457/lab5-market-backlog/issues/145), [#147 E11-T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/147) | Tính tay độc lập với người viết code |
| Ngày trả và số tiền trả là dữ liệu đầu vào | [#40 E10-S1](https://github.com/hangpt-3457/lab5-market-backlog/issues/40) | Để ở epic khác vì chỉ là ghi nhận, không có công thức thưởng |

**Phân biệt 許可 và 承認** cũng là ràng buộc riêng của Product A nên không có story chung kiểu "quản lý giấy phép".

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| 仲卸: 許可, xét từng điều kiện kèm chứng từ, gỡ dừng khi đủ điều kiện | [#25 E04-S2](https://github.com/hangpt-3457/lab5-market-backlog/issues/25) | Có bước xét điều kiện mà 承認 không có |
| 売買参加者: 承認 một bước, có mức mua mỗi ngày, muốn gỡ dừng phải 再審査 | [#26 E04-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/26) | Có mức mua và 再審査 mà 許可 không có |
| Không đi vòng được giữa hai quy trình | [#90 E04-T14](https://github.com/hangpt-3457/lab5-market-backlog/issues/90) ([#27 E04-S4](https://github.com/hangpt-3457/lab5-market-backlog/issues/27)) | Kiểm sự tách biệt sau khi cả hai đã xong |

## 4. Chỗ hở của spec LAB-4 phát hiện khi chia task

| Spec | Chỗ hở / mâu thuẫn | Xử lý |
|---|---|---|
| MK_LOT A-3, permission-matrix | Màn hình nhận lô cần danh sách 卸売業者, nhưng ROLE-001 không có quyền xem người tham gia và không API nào trả danh sách này | Đã sửa thiết kế: PREMISE S-01 |
| MK_INCENTIVE E-1, E-5 | Phải chọn giao dịch chưa trả đủ và chọn lần trả để hủy, nhưng không có API nào để tra | Đã sửa thiết kế: PREMISE S-02 |
| MK_CORRECTION A-1, A-2 | Tìm giao dịch của ngày đã khóa theo mã và xem giá trị hiện hành, nhưng API-TRADE-001 chỉ lọc theo ngày và trạng thái | Đã sửa thiết kế: PREMISE S-03 |
| EV2, bảng `notifications` | Có thông báo trong ứng dụng và nút gửi lại dòng lỗi, nhưng danh sách API chỉ có phần cài đặt | Đã sửa thiết kế: PREMISE S-04 |
| MARKET_DESIGN mục 10, D1–D13 | Không hạng mục nào dựng môi trường và CI, dù mục 8 đòi kiểm thử trên staging | Đã sửa thiết kế: PREMISE S-05 |
| MARKET_DESIGN mục 10, bước 3 | Chỉ nói nhập người tham gia, không nói 許可, 承認 đang còn hiệu lực. Ngày đầu chạy thật thì mọi 仲卸 và 売買参加者 đều bị chặn mua | Đã sửa thiết kế: PREMISE S-06 |
| EV5, N7 | Có việc chuyển tệp sang kho lạnh nhưng không thuộc hạng mục nào | Đã sửa thiết kế: PREMISE S-07 |
| DAY_CLOSE bước 4.4, D9 | Khóa sổ cần biết tranh chấp đang mở để ghi 保留, nhưng D9 xếp tranh chấp sau khóa sổ và chưa có screen spec | Đã sửa thiết kế: PREMISE S-08 |
| INCENTIVE_CALC bước 4.3, 4.4 | Kỳ có hai bản quy chế thì tiền bị chia đôi trước khi xét bậc, người mua có thể rơi xuống bậc thấp hơn. Thiết kế chưa nêu đây là điều cần hỏi | Giả định: PREMISE G-01; hỏi khách ở [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) |
| INCENTIVE_CALC bước 4.4 | Thiết kế hiểu "ngưỡng" là số tiền, nhưng ca kiểm INC-EDGE-01 của khách viết theo nghĩa **tỷ lệ** giao dịch đạt ngưỡng | Giả định: PREMISE G-02; hỏi khách ở [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) |
| INCENTIVE_CALC bước 4.3, DELIVERY_RECORD | Khách đòi nêu rõ lần giao từng phần được phản ánh vào 完納奨励金 lúc nào. Thiết kế tính cả giao dịch chưa giao xong mà không nói ra | Giả định: PREMISE G-03; hỏi khách ở [#137 E11-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/137) |
| API-RPT-001, F-021 | Ghi "12 báo cáo cố định" nhưng không nêu tên, dù tài liệu khách có danh sách RPT-01 đến RPT-12 | Đã sửa thiết kế: PREMISE S-09; cột và cách tính chốt ở [#155 E13-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/155) |
| MARKET_DESIGN mục 7 (APPI) | Yêu cầu ẩn dữ liệu cá nhân nhưng chưa có API, màn hình hay người quyết định | Tạo issue làm rõ: [#169 E14-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/169) |
| PREMISE P-14 | Xếp việc kiểm gói dịch vụ trước D13, tức gần cuối dự án. Nếu gói không đạt thì phải đổi hạ tầng khi đã làm xong | Tạo issue làm rõ sớm: [#53 E01-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/53) |
| CORRECTION_DECIDE, QA-016 | Chưa có cách hủy hẳn một giao dịch của ngày đã khóa | Để mở: chưa biết quy tắc của khách nên chưa ước lượng được; hỏi ở [#127 E09-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/127) |
