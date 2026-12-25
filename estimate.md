# Estimate SWP và giờ

Báo cáo HTML của skill `estimate-swp`: [swp-report/report.html](swp-report/report.html). GitHub chỉ hiện mã nguồn của tệp này; tải về rồi mở bằng trình duyệt để xem.

**Kết quả:** 119 task, **580 SWP**, **1.064 giờ** (khoảng 133 ngày công, 8 giờ mỗi ngày). SWP và giờ chỉ nhập ở task; story và epic là tổng cộng lên, nên không bị tính hai lần.

## 1. Issue mẫu đã chốt

Skill chọn 5 issue mẫu theo quy tắc cố định: nhỏ nhất, mức giữa, lớn nhất, lệch xa nhất và ít chắc chắn nhất. Bảng ghi điểm trước và sau khi người phụ trách chốt.

| Issue | Skill chấm (Scope × Complexity → SWP) | Bạn chốt | Lý do |
|---|---|---|---|
| [#105 E07-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/105) Làm rõ số lần giao và khóa sổ khi còn hàng | 1 × 0 → 1 | **3** | Câu trả lời thường qua nhiều lượt trao đổi; có câu trả lời rồi phải cập nhật PREMISE, spec và các issue liên quan. |
| [#117 E08-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/117) API tranh chấp | 3 × 1 → 4 | **6** | Một API gồm cả hàm DB, phân quyền, mã lỗi, nhật ký; phải giữ đúng trạng thái và số tiền đã khóa; tính cả unit test và sửa theo review. |
| [#122 E08-T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/122) Hàm khóa sổ và chốt dòng 精算 | 5 × 5 → 15 | Giữ 15 | Đồng ý với điểm của skill, không sửa. |
| [#160 E13-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/160) Kiểm thử 12 báo cáo | 8 × 2 → 12 | **13** | Chưa có sẵn dữ liệu mẫu và kết quả tính tay; 12 báo cáo nhân với quyền xem của từng vai trò. |
| [#165 E14-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/165) Chỉnh hiệu năng theo kết quả tải | 3 × 3 → 6 | Giữ 6 | Đồng ý với điểm của skill, không sửa. |

`Scope × Complexity` là hai mức đầu vào của bảng tra điểm, không phải phép nhân; ví dụ 3 × 1 tra ra 4 SWP.

Điểm chốt được áp cho các task cùng nhóm, tức là cùng lĩnh vực, loại việc và đặc điểm khó:

- **#105** kéo theo 3 task làm rõ: [#80 E04-T04](https://github.com/hangpt-3457/lab5-market-backlog/issues/80), [#120 E08-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/120), [#127 E09-T01](https://github.com/hangpt-3457/lab5-market-backlog/issues/127).
- **#117** kéo theo 13 task backend, ví dụ [#82 E04-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/82) từ 5 lên 8 và [#131 E09-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/131) từ 8 lên 12.

Tổng tăng từ 534 lên 580 SWP; 19 task đổi điểm.

## 2. Cách quy ra giờ

**Phương pháp:** ước lượng giờ trực tiếp cho từng task, dựa vào việc cần làm và tiêu chí xong. Không nhân SWP với một hệ số.

**Vì sao:**

- Dự án chưa có số giờ thực tế, nên mọi hệ số giờ trên SWP lúc này đều là đoán.
- Lấy hệ số từ tổng công của LAB-1 thì phần so sánh ở mục 4 mất ý nghĩa, vì LAB-5 sẽ tự khớp với LAB-1.
- Cùng một điểm SWP, mỗi loại việc tốn giờ khác nhau, như bảng dưới cho thấy.

**Quy tắc áp cho mọi task:**

1. Giờ của task Dev gồm code, unit test và sửa theo review. Giờ của task QA gồm viết ca kiểm, chạy trên staging và kiểm lại sau khi sửa lỗi.
2. Không gồm họp, UAT và giờ dự phòng.
3. Giờ là số nguyên, tối đa 16 giờ mỗi task. Quá 16 giờ thì tách task.
4. Task nào có tỷ lệ giờ/SWP dưới 0,7 lần hoặc trên 1,5 lần trung vị của loại đó thì phải xem lại: sửa giờ, hoặc giữ và biết vì sao.

| Loại task | Số task | SWP | Giờ | Giờ/SWP |
|---|---|---|---|---|
| Dev-BE | 45 | 265 | 484 | 1,8 |
| Dev-FE | 29 | 108 | 306 | 2,8 |
| QA | 31 | 151 | 181 | 1,2 |
| Clarify | 7 | 23 | 27 | 1,2 |
| Spec | 4 | 17 | 32 | 1,9 |
| Infra | 3 | 16 | 34 | 2,1 |
| **Tổng** | **119** | **580** | **1.064** | **1,8** |

Quy tắc 4 chỉ ra 25 task. Bảy task được tăng giờ, tổng cộng thêm 15 giờ:

| Task | SWP | Giờ | Vì sao sửa |
|---|---|---|---|
| [#58 E01-T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/58) Áp ma trận 29 quyền cho 10 vai trò | 8 | 8 → **10** | 29 quyền × 10 vai trò phải có test tự động, cộng phần giới hạn trường dữ liệu |
| [#90 E04-T14](https://github.com/hangpt-3457/lab5-market-backlog/issues/90) Kiểm thử không đi vòng giữa 許可 và 承認 | 3 | 2 → **3** | Phải thử cả ở API lẫn ở DB |
| [#96 E05-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/96) Kiểm thử đánh giá, 公開, sửa lô | 8 | 5 → **8** | Ba phần màn hình, có ca hai người đánh giá cùng lúc |
| [#104 E06-T08](https://github.com/hangpt-3457/lab5-market-backlog/issues/104) Kiểm thử hủy và từ chối giao dịch | 5 | 3 → **5** | Hủy ở từng trạng thái, trước và sau khóa sổ |
| [#115 E07-T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/115) Kiểm thử mất mạng trên máy tính bảng | 8 | 5 → **8** | Chạy trên máy tính bảng thật, ngắt mạng ở từng bước |
| [#126 E08-T11](https://github.com/hangpt-3457/lab5-market-backlog/issues/126) Kiểm thử tệp kế toán | 3 | 2 → **3** | Có ca xuất lỗi và so nội dung hai tệp |
| [#160 E13-T06](https://github.com/hangpt-3457/lab5-market-backlog/issues/160) Kiểm thử 12 báo cáo | 13 | 9 → **12** | Phải tự dựng dữ liệu mẫu và tính tay cho 12 báo cáo |

18 task còn lại giữ nguyên giờ, phần lớn thuộc ba nhóm:

- **SWP tăng theo mẫu #117:** [#117 E08-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/117), [#152 E12-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/152) và vài task backend khác tăng điểm vì cùng nhóm, còn giờ đã tính đủ unit test và review từ đầu.
- **Chạm trần 16 giờ:** [#122 E08-T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/122) và [#131 E09-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/131). Hai task này không còn khoảng dư; nếu phát sinh thì tách.
- **SWP có thể thấp:** [#139 E11-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/139) cần 14 giờ nhưng chỉ được 3 SWP. Phần tính 完納奨励金 không có issue mẫu nào, nên điểm của nhóm này chưa được người chốt. Lập kế hoạch cho E11 thì dùng giờ, không dùng SWP.

Sau Sprint 1 sẽ có giờ thực tế để so lại và điều chỉnh cách tính này.

## 3. Tổng theo epic

Cột "Số issue" ghi tổng, trong ngoặc là số story + số task.

| Epic | Số issue | Tổng SWP | Tổng giờ | Ghi chú |
|---|---|---|---|---|
| [#1 E01](https://github.com/hangpt-3457/lab5-market-backlog/issues/1) — Nền tảng kỹ thuật | 16 (5 + 11) | 59 | 104 | Làm trước mọi epic khác. [#54 E01-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/54) có 27 bảng nhưng DDL đã viết và thử ở LAB-4 |
| [#2 E02](https://github.com/hangpt-3457/lab5-market-backlog/issues/2) — Đăng nhập và tài khoản | 9 (2 + 7) | 27 | 52 | Gồm viết screen spec còn thiếu cho LOGIN và USERS |
| [#3 E03](https://github.com/hangpt-3457/lab5-market-backlog/issues/3) — Quy chế có phiên bản và ngày nghiệp vụ | 9 (2 + 7) | 29 | 62 | Quy chế phải xong trước giao dịch và tiền thưởng |
| [#4 E04](https://github.com/hangpt-3457/lab5-market-backlog/issues/4) — Người tham gia, 許可 và 承認 | 18 (4 + 14) | 61 | 113 | Bốn story vì 許可 và 承認 là hai quy trình khác nhau |
| [#5 E05](https://github.com/hangpt-3457/lab5-market-backlog/issues/5) — Lô hàng | 8 (2 + 6) | 32 | 53 | Gồm API nhận lô chống ghi trùng |
| [#6 E06](https://github.com/hangpt-3457/lab5-market-backlog/issues/6) — Giao dịch 相対 và せり | 10 (2 + 8) | 44 | 84 | [#98 E06-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/98) và [#99 E06-T03](https://github.com/hangpt-3457/lab5-market-backlog/issues/99) là phần chống bán trùng |
| [#7 E07](https://github.com/hangpt-3457/lab5-market-backlog/issues/7) — Giao hàng và làm việc khi mất mạng | 14 (3 + 11) | 56 | 104 | 23 SWP là làm việc khi mất mạng ([#34 E07-S3](https://github.com/hangpt-3457/lab5-market-backlog/issues/34)) |
| [#8 E08](https://github.com/hangpt-3457/lab5-market-backlog/issues/8) — Khóa sổ, tranh chấp và dữ liệu kế toán | 14 (3 + 11) | 54 | 90 | [#122 E08-T07](https://github.com/hangpt-3457/lab5-market-backlog/issues/122) là task lớn nhất: 15 SWP, 16 giờ |
| [#9 E09](https://github.com/hangpt-3457/lab5-market-backlog/issues/9) — Sửa sau khóa sổ | 9 (2 + 7) | 37 | 59 | [#131 E09-T05](https://github.com/hangpt-3457/lab5-market-backlog/issues/131) chạm trần 16 giờ; phát sinh thêm thì phải tách |
| [#10 E10](https://github.com/hangpt-3457/lab5-market-backlog/issues/10) — Ghi nhận thanh toán | 4 (1 + 3) | 15 | 26 | Tách khỏi E11 vì không có công thức, làm được ngay |
| [#11 E11](https://github.com/hangpt-3457/lab5-market-backlog/issues/11) — 完納奨励金 — tiền thưởng trả đủ đúng hạn | 14 (3 + 11) | 41 | 88 | SWP có thể thấp hơn thực tế, xem mục 2 |
| [#12 E12](https://github.com/hangpt-3457/lab5-market-backlog/issues/12) — Thông báo | 9 (2 + 7) | 31 | 56 | Chờ khách trả lời sự kiện nào là Critical |
| [#13 E13](https://github.com/hangpt-3457/lab5-market-backlog/issues/13) — Báo cáo và nhật ký | 11 (2 + 9) | 53 | 95 | 12 báo cáo dùng chung một khung |
| [#14 E14](https://github.com/hangpt-3457/lab5-market-backlog/issues/14) — Vận hành và yêu cầu phi chức năng | 11 (4 + 7) | 41 | 78 | Giờ chỉnh hiệu năng ([#165 E14-T02](https://github.com/hangpt-3457/lab5-market-backlog/issues/165)) phụ thuộc kết quả kiểm tải |
| **Tổng** | **156 (37 + 119)** | **580** | **1.064** | Chưa gồm 14 issue epic |

## 4. So với LAB-1

LAB-1 tính 1.269 ngày công (MD) cho cả dự án, gồm nhiều phần không có trong backlog này: phân tích yêu cầu và thiết kế, thiết kế giao diện, chuyển dữ liệu cũ, UAT, đào tạo, quản lý dự án, hỗ trợ sau khi chạy, in chứng từ, WAF. Bảng dưới **chỉ so phần có ở cả hai bên**. LAB-5 đổi 8 giờ thành 1 MD và bỏ 59 giờ của task Clarify và Spec, vì LAB-1 xếp việc đó vào giai đoạn thiết kế.

| Phần | LAB-1 (MD) | LAB-5 (MD) | Chênh (MD) | Vì sao |
|---|---|---|---|---|
| Nền tảng (E01) | 76 | 12,5 | −63,5 (−84%) | LAB-1: Khung backend 10, khung frontend 12, phân quyền 12, nền nhật ký 15, môi trường 12, DB và kho tệp 8, CI/CD 7. Dùng lại khung ứng dụng LAB-2 (**G-04**); DDL và ma trận quyền đã có từ LAB-4. LAB-5 thêm môi trường và nạp dữ liệu đầu (**S-05**, **S-06**) |
| Đăng nhập, tài khoản (E02) | 40 | 5,5 | −34,5 (−86%) | LAB-1: F-001, F-002; bảo mật và MFA 18. LAB-2 đã có đăng nhập và màn hình tài khoản (**G-04**), chỉ thêm khóa tạm, hết phiên, MFA |
| Quy chế (E03) | 34 | 7,8 | −26,2 (−77%) | LAB-1: F-018; nền quản lý phiên bản 12. LAB-1 tính nền phiên bản riêng; LAB-4 gộp vào bảng quy chế nên không làm hai lần |
| Người tham gia, tư cách (E04) | 20 | 13,6 | −6,4 (−32%) | LAB-1: F-003, F-004. Chênh ít nhất: LAB-4 làm rõ 許可 và 承認 là hai quy trình riêng, nhiều việc hơn LAB-1 giả định |
| Lô hàng (E05) | 28 | 6,6 | −21,4 (−76%) | LAB-1: F-005, F-006, F-007. F-006 và F-007 dùng chung một màn hình và một API. API nhận lô có thêm việc (**S-01**) |
| Giao dịch (E06) | 46 | 10,5 | −35,5 (−77%) | LAB-1: F-008, F-009, F-010. LAB-1 tính 相対 và せり thành hai phần; thiết kế LAB-4 dùng chung màn hình và hàm chốt. Thêm tìm theo mã (**S-03**) |
| Giao hàng, mất mạng (E07) | 70 | 12,6 | −57,4 (−82%) | LAB-1: F-014, F-015; làm việc khi mất mạng 35. LAB-1 chưa biết cách làm phần mất mạng nên ước cao; LAB-4 đã chốt hàng đợi trên máy, chỉ cho hai thao tác |
| Khóa sổ, tranh chấp, kế toán (E08) | 57 | 10,1 | −46,9 (−82%) | LAB-1: F-012, F-013, F-016, F-022. Đối chiếu và khóa sổ chung một màn hình; xuất kế toán là tệp CSV, không nối trực tiếp. Thứ tự làm đổi (**S-08**) nhưng không thêm giờ |
| Sửa sau khóa sổ (E09) | 26 | 7,0 | −19,0 (−73%) | LAB-1: F-011. Luồng duyệt và cách ghi chênh lệch đã có thiết kế từng bước |
| Thanh toán, 完納奨励金 (E10, E11) | 35 | 13,8 | −21,2 (−61%) | LAB-1: F-017. Công thức đã tách thành năm phần có ví dụ số. Thêm API tra thanh toán (**S-02**). Còn rủi ro tăng nếu khách trả lời khác **G-01**, **G-02**, **G-03** |
| Thông báo (E12) | 17 | 6,0 | −11,0 (−65%) | LAB-1: F-019, F-020. Dùng dịch vụ email có sẵn (**G-05**), thêm xem và gửi lại (**S-04**) |
| Báo cáo, nhật ký (E13) | 39 | 10,6 | −28,4 (−73%) | LAB-1: F-021, F-023. 12 báo cáo dùng chung một khung lọc và CSV (**S-09**); màn hình nhật ký sửa từ LAB-2 (**G-04**) |
| Vận hành, phi chức năng (E14) | 59 | 9,0 | −50,0 (−85%) | LAB-1: Hiệu năng 10, APPI 8, tiếp cận 10, giám sát 8, sao lưu 15, kiểm tải 8. APPI mới có task làm rõ, chưa có task thực hiện; tiếp cận được làm trong từng màn hình. Chuyển kho lạnh (**S-07**) nằm ở đây, còn LAB-1 tính chung với kho tệp |
| **Tổng phần so được** | **547** | **125,6** | **−421,4 (−77%)** | Xem giải thích bên dưới |

### Vì sao chênh nhiều như vậy

1. **LAB-1 có sẵn 20% dự phòng, LAB-5 thì không.** Bỏ dự phòng, phần so được của LAB-1 còn khoảng 456 MD. Khoản này giải thích 91 trong 421 MD chênh.
2. **Hai lần tính ở hai thời điểm khác nhau.** LAB-1 tính từ RFP, theo từng chức năng, nhân hệ số độ khó tới 2 lần. LAB-5 tính sau khi có screen spec, API, DDL và cách xử lý từng bước.
3. **Dùng lại prototype LAB-2** (**G-04**): phần khung, đăng nhập, tài khoản và nhật ký không làm từ đầu. E11 không được giảm vì LAB-2 chỉ mô phỏng tiền thưởng.
4. **Thiết kế gộp việc:** hai cách giao dịch dùng chung một luồng chốt, 12 báo cáo dùng chung một khung, đối chiếu và khóa sổ chung một màn hình.

Ba lý do sau chưa tách được thành số MD riêng, vì chưa có giờ thực tế.

### Nên dùng con số nào

1.064 giờ là **mức làm việc thuần, nghiêng về phía lạc quan**, dùng để xếp task vào sprint. Không dùng con số này để báo giá hay cam kết ngày xong: nó chưa có dự phòng, họp, UAT và thời gian chờ khách. LAB-1 vẫn là căn cứ cho kế hoạch tổng cho tới khi có số thực tế của ít nhất một sprint.
