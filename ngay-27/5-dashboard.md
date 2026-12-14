# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: <!-- TODO: tên sản phẩm -->
- Loại: <!-- TODO: B2C / B2B / B2B2C, khớp 1-model.md -->
- Cập nhật: <!-- TODO: dd/mm/yyyy -->
- ĐÈN BẬT TRƯỚC: <!-- TODO: id · tên · hiện <số> · <MÀU> -->

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | <!-- TODO --> | | <!-- TODO: số từ Khối 2, kèm phép tính ngắn --> | <!-- TODO: chép từ 3-thresholds.md --> | <!-- NGÀNH / TỰ TÍNH / TỰ ĐO --> | <!-- id --> | <!-- TODO --> |
| BÁO SỚM | | | | | | | |
| VẬN HÀNH | | | | | | | |
| VẬN HÀNH | | | | | | | |
| VẬN HÀNH | | | | | | | |
| KẾT QUẢ | | | | | | | |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. <!-- TODO -->
2. <!-- TODO -->
3. <!-- TODO -->
4. <!-- TODO -->
5. <!-- TODO -->

- GUARDRAIL: <!-- TODO: chép từ 4-rules.md -->
- LUẬT CHẠY ĐẦU TIÊN: <!-- TODO: "Luật N", vì số nào trong Khối 2 vượt ngưỡng nào, trong khung thời gian của luật -->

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
| <!-- TODO: id · tên --> | <!-- TODO --> | <!-- TODO: dd/mm/yyyy --> |
| | | |
