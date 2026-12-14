# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Thời gian tới giá trị đầu tiên · hiện 43,5 ngày · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Thời gian tới giá trị đầu tiên | 43,5 ngày = trung vị của 18, 25, 41, 46, 52, 67 (P6 chưa có, tính 46 ngày đã chờ). Tạm lấy ngày biên bản được dùng trong họp giao ban | Xanh < 30 ngày · Vàng 30 đến 60 ngày · Đỏ > 60 ngày | NGÀNH | G1, L2 | VÀNG |
| BÁO SỚM | L2 | Tỷ lệ ghế đang dùng | 50% = (71 + 64 + 55 + 38 + 22) ÷ 5, khách P1–P5. Tạm tính: số theo tuần, chưa có số 30 ngày và số ghế từng khách | Xanh ≥ 81% · Vàng 52% đến dưới 81% · Đỏ < 52% | TỰ TÍNH | G1 | ĐỎ |
| VẬN HÀNH | O1 | Chi phí AI mỗi ghế đang dùng | Chưa có hoá đơn AI tháng đầu | Xanh ≤ 22.000đ/tháng · Vàng trên 22.000đ đến 30.000đ/tháng · Đỏ > 30.000đ/tháng | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | Giờ triển khai mỗi khách | Chưa có bảng chấm giờ tháng đầu | Xanh ≤ 16 giờ · Vàng trên 16 đến 24 giờ · Đỏ > 24 giờ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | Chu kỳ bán | Chưa có ngày demo của từng khách | Xanh ≤ 14 tuần · Vàng trên 14 đến 15 tuần · Đỏ > 15 tuần | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O4 | Tỷ lệ chạy thử thành hợp đồng | 40% = 2 khách ký thật ÷ 5 khách chạy thử xong | Xanh > 50% · Vàng 35% đến 50% · Đỏ < 35% | NGÀNH | G2 | VÀNG |
| KẾT QUẢ | G1 | Tỷ lệ ghế được gia hạn | Chưa có hợp đồng nào tới hạn | Xanh ≥ 81% · Vàng 52% đến dưới 81% · Đỏ < 52% | TỰ TÍNH | – | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn | Chưa tính được vì thiếu O1 và O2 | Xanh ≤ 12 tháng · Vàng trên 12 đến 13,1 tháng · Đỏ > 13,1 tháng | TỰ TÍNH | – | XÁM |

## 5 luật (⏹ = luật ngừng)

1. **L1 ⏹** NẾU L1 > 60 ngày TRÊN 3 khách gần nhất đã ký đủ 60 ngày, ít nhất 2 khách vượt, THÌ dừng demo và chạy thử mới 2 tuần, cả đội gỡ cho khách đang kẹt, KHÔNG THÌ tuyển thêm người bán hay tìm thêm khách mới để bù.
2. **L2** NẾU L2 < 52% ở một khách TRONG 1 lần đo (đã gồm 30 ngày) VÀ khách đó có từ 20 ghế, THÌ gọi người ký trong 3 ngày làm việc và dự 2 cuộc họp thật của một phòng ban, KHÔNG THÌ giảm giá hay chào thêm ghế cho khách đó.
3. **O1** NẾU O1 > 30.000đ TRONG 30 ngày, tính riêng 7 ngày gần nhất cũng vượt, VÀ có ít nhất 30 ghế đang dùng, THÌ giới hạn 1 lần chạy lại mỗi cuộc họp và sửa nguyên nhân tốn nhất trong 2 tuần, KHÔNG THÌ tăng giá với mọi khách hay khuyên khách dùng ít lại.
4. **O2 ⏹** NẾU O2 > 24 giờ TRÊN 3 khách gần nhất, ít nhất 2 khách vượt, THÌ dừng làm riêng cho từng khách, chỉ triển khai gói chuẩn 16 giờ, KHÔNG THÌ tuyển thêm kỹ sư hay bỏ báo cáo cho người ký.
5. **O3 ⏹** NẾU O3 > 15 tuần TRÊN 3 thương vụ gần nhất, ít nhất 2 thương vụ vượt, THÌ dừng demo khi chưa có người ký tham dự và đóng thương vụ không có ngày quyết, KHÔNG THÌ giảm giá để khách ký sớm.

- GUARDRAIL: G2 chỉ là tin tốt khi L2 ≥ 81% và không giảm. Rút ngắn L1 thì L2 của khách đó sau 30 ngày không được dưới 52%. Hai vòng bán phải xong trước 13/09/2027: **hiện đã trễ 10 ngày**, vì 14/12/2026 + 2 × (14 tuần của Khối 1 + 43,5 ngày) = 23/09/2027, nên đóng băng khoản chi mới tới khi L1 giảm.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2, vì P5 chỉ dùng 22% và P4 chỉ dùng 38% số ghế, đều dưới 52%. Gọi người ký của P5 trong 3 ngày tới. Số này đo theo tuần và chưa có số ghế từng khách (tạm lấy 40 ghế của Khối 1), nên xuất thêm số 30 ngày trong cùng tuần để xác nhận. Luật 1 chưa chạy vì chỉ có P5 vượt 60 ngày (67 ngày).

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L1 · Cổng học: khách thật sự mất bao nhiêu ngày để thấy kết quả, và kẹt ở bước nào? | Có số ngày của 100% khách đã ký, ít nhất 3 khách, kể cả khách còn đang chờ | File L1 theo từng khách: ngày ký, ngày người ký xác nhận báo cáo, số ngày, bước bị kẹt | FIX: trong 1 tuần, gọi từng khách và ghép tay ngày ký với ngày xác nhận; ngừng làm tính năng mới tới khi file đủ |
| Ngày 60 (12/02/2027) | L1 · Khách đã ký có thấy kết quả kịp không? | Ít nhất 2/3 số khách đã ký đủ 60 ngày có giá trị đầu tiên trong vòng 60 ngày từ ngày ký, tính trên ít nhất 3 khách như vậy; dưới 3 khách thì tính là trượt | File L1 theo từng khách, kèm email hoặc xác nhận trong app của từng người ký | PIVOT: đổi thứ tự bán, làm 1 phòng ban và cho người ký xem báo cáo kết quả trước, rồi mới ký cả công ty |
| Ngày 90 (14/03/2027) | L2 · Khách đã thấy kết quả có dùng tiếp không? | L2 ≥ 52% ở từng khách, trên ít nhất 2 khách | File xuất từ app ngày 14/03/2027: từng khách, số ghế hợp đồng, số ghế đang dùng trong 30 ngày | PIVOT: đổi nhóm khách, chỉ bán cho công ty có họp cố định hằng tuần; ngừng bán cho nhóm còn lại |

- KILL CRITERIA: Nếu tới ngày 08/05/2027 chưa có ít nhất 1 khách mới ký sau 14/12/2026 đạt giá trị đầu tiên thì dừng bán Harbor Docs và giữ tiền còn lại để phục vụ khách đang có hợp đồng, vì thêm một vòng (14 tuần bán + 30 ngày) sẽ không kịp xong trước ngày hết tiền 13/09/2027.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ ghế đang dùng (30 ngày) | Xuất từ app số ghế có biên bản họp thật trong 30 ngày và số ghế hợp đồng của từng khách | 21/12/2026 |
| O1 · Chi phí AI mỗi ghế đang dùng | Hoá đơn 30 ngày của nhà cung cấp mô hình, chia cho số ghế đang dùng vừa xuất | 28/12/2026 |
| O2 · Giờ triển khai mỗi khách | Bảng chấm giờ của kỹ sư, tách theo từng khách từ ngày ký | 28/12/2026 |
| O3 · Chu kỳ bán | Ngày demo đầu tiên và ngày ký của K1, K2, cùng các thương vụ đang mở, lấy từ CRM | 28/12/2026 |
| G2 · Thời gian hoàn vốn | O1, O2 và chi phí bán hàng, sau khi chốt sổ tháng 12 | 05/01/2027 |
| G1 · Tỷ lệ ghế được gia hạn | Hợp đồng năm đầu tiên tới hạn; trước đó nhìn L2 | 14/12/2027 |
