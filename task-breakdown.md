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
3. **Gộp** các chức năng nhỏ dùng chung một màn hình và luôn làm cùng nhau. Ví dụ F-006 và F-007 thành E05-S2.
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

Cách đọc: mỗi dòng là một **story (issue)**. Cột "Spec" là tài liệu LAB-4 mà story lấy yêu cầu; cột "Sub-issue" là các task làm ra story đó, xếp theo loại. Ví dụ dòng E05-S1: lấy từ phần A của MK_LOT, cần hai task lập trình và một task kiểm thử.

Bảng dùng để kiểm hai chiều: mỗi phần spec đã có người làm chưa, và mỗi issue có căn cứ từ spec không.

| Spec (LAB-4) | Epic | Issue (story) | Sub-issue (task) | Phần spec chưa thành issue và vì sao |
|---|---|---|---|---|
| MARKET_DESIGN mục 7, 8; PREMISE P-14, S-05 | E01 | **E01-S1** Có môi trường staging đạt yêu cầu vận hành | Clarify: T02 · Infra: T01 | — |
| MARKET_DB_DATABASE, api-conventions, error-codes, permission-matrix, ADR-002, ADR-006 | E01 | **E01-S2** Có database, quyền và nhật ký làm nền (F-023) | BE: T03, T05, T06, T07 · QA: T04 | — |
| API-FILE-001, API-FILE-002 | E01 | **E01-S3** Có phần đính kèm chứng từ dùng chung | BE: T08 · FE: T09 | — |
| common-spec | E01 | **E01-S4** Có khung màn hình và thao tác bàn phím chung | FE: T10 | — |
| MARKET_DESIGN mục 10, bước 3; PREMISE S-06 | E01 | **E01-S5** Có dữ liệu ban đầu cho ngày chạy đầu tiên | BE: T11 | Chuyển dữ liệu lịch sử 7 năm: LAB-4 để ngoài phạm vi, chờ QA-002 |
| MARKET_DESIGN mục 7, API-AUTH | E02 | **E02-S1** Đăng nhập an toàn (F-001) | Spec: T01 · BE: T02, T03 · FE: T04 · QA: T05 | — |
| API-USER, permission-matrix | E02 | **E02-S2** Quản lý tài khoản và vai trò (F-002) | FE: T06 · QA: T07 | — |
| MK_RULE_VERSION, API-RULE | E03 | **E03-S1** Soạn và duyệt bản quy chế (F-018) | BE: T01, T02 · FE: T03, T04 · QA: T05 | — |
| MARKET_DESIGN mục 3.1, ADR-005 | E03 | **E03-S2** Mỗi ngày nghiệp vụ gắn đúng một bản quy chế (F-018) | BE: T06 · QA: T07 | — |
| MK_PARTICIPANT_LIST, API-PARTY | E04 | **E04-S1** Đăng ký và tra cứu người tham gia (F-003) | BE: T01 · FE: T02 · QA: T03 | — |
| MK_QUALIFICATION phần A, B, D; QUALIFICATION_DECIDE | E04 | **E04-S2** Xét 許可 cho 仲卸 theo từng điều kiện (F-004) | Clarify: T04 · BE: T05, T06 · FE: T07 · QA: T08 | — |
| MK_QUALIFICATION phần C, D, E; QUALIFICATION_DECIDE | E04 | **E04-S3** Duyệt 承認 cho 売買参加者 một bước, có mức mua (F-004) | BE: T09, T10 · FE: T11 · QA: T12 | — |
| MK_QUALIFICATION phần E, F | E04 | **E04-S4** Dừng tư cách và xem lịch sử (F-004) | FE: T13 · QA: T14 | Cảnh báo hết hạn nằm ở E12-S1 vì chạy theo lịch |
| MK_LOT phần A, API-LOT-001, API-LOT-002; PREMISE S-01 | E05 | **E05-S1** Nhận lô hàng kèm chứng từ (F-005) | BE: T01 · FE: T02 · QA: T03 | Nhận lô khi mất mạng nằm ở E07-S3 |
| MK_LOT phần B, C, D; API-LOT-003 đến 005 | E05 | **E05-S2** Đánh giá, công bố và sửa lô (F-006, F-007) | BE: T04 · FE: T05 · QA: T06 | — |
| MK_TRADE phần A, B; TRADE_CONFIRM; API-TRADE-001 đến 003 | E06 | **E06-S1** Nhập và chốt giao dịch 相対, せり (F-008, F-010) | BE: T01, T02, T03 · FE: T04 · QA: T05 | — |
| MK_TRADE phần C, D; API-TRADE-004 | E06 | **E06-S2** Xem danh sách và hủy giao dịch trước khóa sổ (F-009) | BE: T06 · FE: T07 · QA: T08 | — |
| MK_DELIVERY phần A, B; DELIVERY_RECORD | E07 | **E07-S1** Giao hàng từng phần (F-014) | Clarify: T01 · BE: T02 · FE: T03 · QA: T04 | — |
| MK_DELIVERY phần C, D; API-DEL-004, API-DEL-005 | E07 | **E07-S2** Ghi và đóng ngoại lệ giao hàng (F-015) | BE: T05 · FE: T06 · QA: T07 | — |
| ADR-007, MARKET_DESIGN EV4 | E07 | **E07-S3** Nhận lô và giao hàng khi mất mạng (NFR-AVL-02) | FE: T08, T09, T10 · QA: T11 | Chốt giao dịch và khóa sổ khi mất mạng: thiết kế không cho phép (P-13) |
| API-DISP; PREMISE S-08 | E08 | **E08-S1** Quản lý tranh chấp (F-013) | Spec: T01 · BE: T02 · FE: T03 · QA: T04 | — |
| MK_DAY_CLOSE, DAY_CLOSE, ADR-004 | E08 | **E08-S2** Đối chiếu và khóa sổ ngày (F-012, F-016) | Clarify: T05 · BE: T06, T07 · FE: T08 · QA: T09 | Mở lại sổ: thiết kế không có chức năng này (P-10) |
| API-ACC-001, ADR-008 | E08 | **E08-S3** Xuất dữ liệu cho phần mềm kế toán (F-022) | BE: T10 · QA: T11 | Kết nối tự động với phần mềm kế toán: LAB-4 chọn tệp tải tay (P-15) |
| MK_CORRECTION phần A, B; API-CORR-001, API-CORR-002; PREMISE S-03 | E09 | **E09-S1** Đề nghị sửa giao dịch đã khóa (F-011) | Clarify: T01 · BE: T02 · FE: T03 · QA: T04 | Hủy hẳn giao dịch của ngày đã khóa: chưa có quy tắc, chờ QA-016 |
| MK_CORRECTION phần C; CORRECTION_DECIDE | E09 | **E09-S2** Duyệt đề nghị và ghi chênh lệch (F-011) | BE: T05 · FE: T06 · QA: T07 | — |
| MK_INCENTIVE phần E; API-PAY; PREMISE S-02 | E10 | **E10-S1** Ghi nhận thanh toán của người mua (F-017) | BE: T01 · FE: T02 · QA: T03 | — |
| MK_INCENTIVE phần A, B, C; INCENTIVE_CALC bước 4.2 đến 4.4 | E11 | **E11-S1** Tính 完納奨励金 của một kỳ (F-017) | Clarify: T01 · BE: T02, T03, T04, T05 · FE: T06 · QA: T07 | Chi trả tiền thưởng: thuộc phần mềm kế toán của khách |
| INCENTIVE_CALC bước 4.5 | E11 | **E11-S2** Ghi chênh lệch 完納奨励金 của kỳ trước (F-017) | BE: T08 · QA: T09 | — |
| MK_INCENTIVE phần D; API-INC-001 | E11 | **E11-S3** Xem vì sao ra số tiền thưởng (F-017) | FE: T10 · QA: T11 | — |
| EV1, EV2, API-JOB, ADR-008 | E12 | **E12-S1** Được cảnh báo qua email và trong ứng dụng (F-019) | Spec: T01 · BE: T02, T03 · QA: T04 | — |
| API-NTF; PREMISE S-04 | E12 | **E12-S2** Xem, cài đặt và gửi lại thông báo (F-020) | BE: T05 · FE: T06 · QA: T07 | — |
| API-RPT-001; PREMISE S-09 | E13 | **E13-S1** Xem 12 báo cáo và tải CSV (F-021) | Spec: T01 · BE: T02, T03, T04 · FE: T05 · QA: T06 | — |
| API-AUDIT-001 | E13 | **E13-S2** Tra cứu nhật ký thao tác (F-023) | BE: T07 · FE: T08 · QA: T09 | — |
| MARKET_DESIGN mục 8 (N1, N2) | E14 | **E14-S1** Đạt hiệu năng ở giờ cao điểm | BE: T02 · QA: T01 | — |
| MARKET_DESIGN mục 8 (N3, N4) | E14 | **E14-S2** Phục hồi được và biết ngay khi có sự cố | Infra: T03, T04 | — |
| EV5, N7, APPI; PREMISE S-07 | E14 | **E14-S3** Lưu trữ và dữ liệu cá nhân đúng quy định | Clarify: T06 · BE: T05 | Phần lập trình cho APPI: tạo task sau khi task làm rõ chốt cách làm |
| MARKET_DESIGN mục 8 (N8) | E14 | **E14-S4** Dùng được bằng bàn phím và đạt mức tiếp cận AA | QA: T07 | — |

Tài liệu không có issue riêng: 8 ADR và 9 wireframe là căn cứ thiết kế, được trỏ tới trong phần Spec của story hoặc task.

Các phần có trong estimate LAB-1 nhưng không có trong thiết kế LAB-4 nên không có issue: chuyển dữ liệu cũ, UAT, đào tạo người dùng, tài liệu vận hành, hỗ trợ sau khi chạy thật, in ấn chứng từ, WAF và quản lý dự án. `estimate.md` sẽ loại các phần này khi so sánh với LAB-1.

## 3. Hạng mục chịu ràng buộc đặc thù của Product A

**完納奨励金** là tiền thưởng cho người mua trả đủ đúng hạn. Kết quả của một người phụ thuộc năm biến cùng lúc. Gộp vào một task thì khi số sai sẽ không biết sai ở biến nào, và cả task bị chặn vì một câu hỏi về tỷ lệ. Vì vậy phần này là epic E11 riêng gồm ba story, và mỗi biến là một task.

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| Biến 1: kỳ đã đóng hẳn, không tính trùng | E11-T02 (E11-S1) | Là điều kiện đầu vào. Sai ở đây thì mọi số sau đều sai |
| Biến 2: trả **đủ** và **đúng hạn**, không có ngày gia hạn | E11-T03 (E11-S1) | Nhiều tình huống nhất: trả nhiều lần, hủy lần trả, sửa giao dịch trước hoặc sau khi trả |
| Biến 3: tỷ lệ theo bậc và theo bản quy chế | E11-T04 (E11-S1) | Khách chưa cung cấp bảng tỷ lệ (QA-013); tách ra để phần khác không phải chờ |
| Biến 4: công thức 110/100, cắt phần lẻ dưới 1 yên | E11-T05 (E11-S1) | Cắt một lần hay hai lần cho kết quả khác nhau; cần kiểm chính xác từng yên |
| Biến 5: sửa sau khóa sổ tạo chênh lệch ở kỳ sau | E11-T08 (E11-S2) | Kỳ cũ không được đổi, phải tính lại theo quy chế cũ và không cộng trùng |
| Câu hỏi còn mở với khách | E11-T01 (E11-S1) | Nếu trả lời chậm thì thấy ngay trên board |
| Người dùng phải xem và giải thích được con số | E11-T06 (E11-S1), E11-T10 (E11-S3) | Màn hình do người khác làm, sau khi có kết quả tính |
| Kiểm từng yên ở ca biên | E11-T07, E11-T09, E11-T11 | Tính tay độc lập với người viết code |
| Ngày trả và số tiền trả là dữ liệu đầu vào | E10-S1 | Để ở epic khác vì chỉ là ghi nhận, không có công thức thưởng |

**Phân biệt 許可 và 承認** cũng là ràng buộc riêng của Product A nên không có story chung kiểu "quản lý giấy phép".

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| 仲卸: 許可, xét từng điều kiện kèm chứng từ, gỡ dừng khi đủ điều kiện | E04-S2 | Có bước xét điều kiện mà 承認 không có |
| 売買参加者: 承認 một bước, có mức mua mỗi ngày, muốn gỡ dừng phải 再審査 | E04-S3 | Có mức mua và 再審査 mà 許可 không có |
| Không đi vòng được giữa hai quy trình | E04-T14 (E04-S4) | Kiểm sự tách biệt sau khi cả hai đã xong |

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
| INCENTIVE_CALC bước 4.3, 4.4 | Kỳ có hai bản quy chế thì tiền bị chia đôi trước khi xét bậc, người mua có thể rơi xuống bậc thấp hơn. Thiết kế chưa nêu đây là điều cần hỏi | Giả định: PREMISE G-01; hỏi khách ở E11-T01 |
| INCENTIVE_CALC bước 4.4 | Thiết kế hiểu "ngưỡng" là số tiền, nhưng ca kiểm INC-EDGE-01 của khách viết theo nghĩa **tỷ lệ** giao dịch đạt ngưỡng | Giả định: PREMISE G-02; hỏi khách ở E11-T01 |
| INCENTIVE_CALC bước 4.3, DELIVERY_RECORD | Khách đòi nêu rõ lần giao từng phần được phản ánh vào 完納奨励金 lúc nào. Thiết kế tính cả giao dịch chưa giao xong mà không nói ra | Giả định: PREMISE G-03; hỏi khách ở E11-T01 |
| API-RPT-001, F-021 | Ghi "12 báo cáo cố định" nhưng không nêu tên, dù tài liệu khách có danh sách RPT-01 đến RPT-12 | Đã sửa thiết kế: PREMISE S-09; cột và cách tính chốt ở E13-T01 |
| MARKET_DESIGN mục 7 (APPI) | Yêu cầu ẩn dữ liệu cá nhân nhưng chưa có API, màn hình hay người quyết định | Tạo issue làm rõ: E14-T06 |
| PREMISE P-14 | Xếp việc kiểm gói dịch vụ trước D13, tức gần cuối dự án. Nếu gói không đạt thì phải đổi hạ tầng khi đã làm xong | Tạo issue làm rõ sớm: E01-T02 |
| CORRECTION_DECIDE, QA-016 | Chưa có cách hủy hẳn một giao dịch của ngày đã khóa | Để mở: chưa biết quy tắc của khách nên chưa ước lượng được; hỏi ở E09-T01 |
