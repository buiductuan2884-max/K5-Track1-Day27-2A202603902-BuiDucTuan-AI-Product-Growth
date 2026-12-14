# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Thời gian tới giá trị đầu tiên | < 30 ngày | 30 đến 60 ngày | > 60 ngày | NGÀNH: mức đèn bộ chỉ số B2B, deck Day 27 slide 37, deck không ghi nguồn công bố · kiểm tra 14/12/2026 | L1 báo trước cho gia hạn và Khối 1 không có số để tự tính, nên dùng mốc của deck: quá 60 ngày chưa thấy kết quả thì khách gần như chắc chắn không gia hạn. |
| L2 | Tỷ lệ ghế đang dùng | ≥ 81% | 52% đến dưới 81% | < 52% | TỰ TÍNH: xem phép tính L2 | Nếu khách chỉ gia hạn số ghế đang dùng thì L2 phải đạt đúng mức của G1; mức xanh 60% của deck thấp hơn vì chưa đủ để kỳ gia hạn trả CAC của một khách mới. |
| O1 | Chi phí AI mỗi ghế đang dùng | ≤ 22.000đ/tháng | trên 22.000đ đến 30.000đ/tháng | > 30.000đ/tháng | TỰ TÍNH: xem phép tính O1 | Tính cho lúc khách dùng hết ghế: tới 22.000đ thì hoàn vốn trong 12 tháng, trên 30.000đ thì tệ hơn Khối 1 và G2 sẽ sang đỏ. |
| O2 | Giờ triển khai mỗi khách | ≤ 16 giờ | trên 16 đến 24 giờ | > 24 giờ | TỰ TÍNH: xem phép tính O2 | Cùng cách đặt với O1, khi khách dùng hết ghế: tới 16 giờ thì hoàn vốn trong 12 tháng, trên 24 giờ thì tệ hơn Khối 1 và G2 sẽ sang đỏ. |
| O3 | Chu kỳ bán | ≤ 14 tuần | trên 14 đến 15 tuần | > 15 tuần | TỰ TÍNH: xem phép tính O3 | Quá 15 tuần thì 9 tháng tiền không đủ cho hai vòng bán; mức trung bình 19 tuần của ICONIQ 2026 là để so sánh, dùng làm ngưỡng thì Harbor Docs hết tiền trước. |
| O4 | Tỷ lệ chạy thử thành hợp đồng | > 50% | 35% đến 50% | < 35% | NGÀNH: ICONIQ 2026, chạy thử thành ký thật khoảng 50% (năm 2025 là 36%); mốc đỏ 35% theo mức đèn deck Day 27 slide 37 · kiểm tra 14/12/2026 | Khối 1 không có tỷ lệ này nên so với ngành: dưới 35% là kém cả mức 36% của năm 2025, phần lớn công chạy thử đổ vào khách không ký và CAC sẽ tăng. |
| G1 | Tỷ lệ ghế được gia hạn | ≥ 81% | 52% đến dưới 81% | < 52% | TỰ TÍNH: xem phép tính G1 | Từ 81%, lãi gộp một năm gia hạn trả được CAC của một khách mới; dưới 52% thì không đủ tiền mua lại số ghế đã mất. |
| G2 | Thời gian hoàn vốn | ≤ 12 tháng | trên 12 đến 13,1 tháng | > 13,1 tháng | TỰ TÍNH: xem phép tính G2 | 12 tháng là mục tiêu công ty; 13,1 tháng là mức xấu nhất theo Khối 1, khi mọi ghế đều dùng, nên vượt mức đó là chi phí, giá hoặc số ghế đã xấu đi. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### Số dùng chung

Lấy từ Khối 1, tính tại ngày 14/12/2026. Khách trả tiền theo ghế trong hợp đồng. Chi phí AI chỉ phát sinh ở ghế đang dùng.

- Tiền thu mỗi khách = 40 × 120.000đ = 4.800.000đ/tháng, không đổi theo mức dùng.
- Chi phí AI khi dùng hết 40 ghế = 40 × 30.000đ = 1.200.000đ/tháng.
- Vốn bỏ ra mỗi khách = 35 triệu (CAC) + 12 triệu (triển khai) = 47 triệu đồng.
- Một giờ kỹ sư = 12.000.000đ ÷ 24 = 500.000đ.
- Tiền còn đủ chạy = 9 × 52 ÷ 12 = 39 tuần.

### G2

Câu hỏi: khách 40 ghế có hoàn vốn trong 12 tháng không?

- Lãi gộp cần có = 47.000.000đ ÷ 12 ≈ 3.916.667đ/tháng.
- Chi phí AI tối đa = 4.800.000 − 3.916.667 = 883.333đ/tháng.
- Số ghế đang dùng tối đa = 883.333 ÷ 30.000 ≈ 29,44 ghế, tức 29,44 ÷ 40 = 73,6%.
- Mốc đỏ, khi dùng hết 40 ghế: 47.000.000 ÷ (4.800.000 − 1.200.000) = 47 ÷ 3,6 ≈ 13,06, làm tròn 13,1 tháng.

| Mức dùng | Lãi gộp mỗi tháng | Hoàn vốn | So với mục tiêu 12 tháng |
|---|---|---|---|
| 52% | 4.176.000đ | 11,3 tháng | Đạt |
| 60% | 4.080.000đ | 11,5 tháng | Đạt |
| 70% | 3.960.000đ | 11,9 tháng | Đạt |
| 73,6% | 3.916.800đ | 12,0 tháng | Vừa đạt |
| 81% | 3.828.000đ | 12,3 tháng | Không đạt |
| 100% | 3.600.000đ | 13,1 tháng | Không đạt |

Khách dùng ít thì hoàn vốn nhanh hơn trên giấy, nhưng dễ bỏ ghế khi gia hạn. Khách mới ký chưa dùng nhiều cũng làm G2 đẹp hơn thật. Vì vậy phải đọc G2 cùng L1 và L2: G2 xanh mà L2 đỏ không phải tin tốt.

Muốn khách dùng hết ghế mà vẫn hoàn vốn trong 12 tháng thì làm một trong ba việc: đưa O1 về mức xanh, đưa O2 về mức xanh, hoặc bán hợp đồng từ 44 ghế. Số ghế: 3.916.667 ÷ 90.000 ≈ 43,5, làm tròn lên 44.

### G1

Câu hỏi: khách phải giữ lại bao nhiêu ghế thì năm gia hạn mới có ích?

- Giả định: ghế giữ lại đều được dùng, giá không đổi, gia hạn không tốn thêm công bán và triển khai.
- Lãi gộp một năm nếu giữ đủ 40 ghế = 40 × (120.000 − 30.000) × 12 = 43.200.000đ.
- Mốc xanh, đủ trả CAC của một khách mới: 35.000.000 ÷ 43.200.000 ≈ 81%.
- Không lấy mốc trả cả CAC và triển khai, vì 47 ÷ 43,2 ≈ 109%, không khách nào đạt được.
- Mốc đỏ, lãi gộp ghế giữ lại bằng tiền mua lại ghế đã mất. Giả định mua lại đủ 40 ghế tốn 47 triệu đồng, mất bao nhiêu phần thì tốn bấy nhiêu phần.
- 43,2 × r = 47 × (1 − r), nên r = 47 ÷ (43,2 + 47) ≈ 52%.

### L2

Câu hỏi: hôm nay phải có bao nhiêu ghế đang dùng để kỳ gia hạn tới đạt mức của G1?

- Giả định: khi gia hạn, khách chỉ giữ số ghế đang dùng. Cần kiểm lại ở kỳ gia hạn đầu tiên.
- Mốc xanh, bằng mốc xanh của G1: 35 ÷ 43,2 ≈ 81%, tức 40 × 81% = 32,4 ghế đang dùng.
- Mốc đỏ, bằng mốc đỏ của G1: 47 ÷ (43,2 + 47) ≈ 52%, tức 40 × 52% = 20,8 ghế đang dùng.
- Không dùng mức xanh 60% của deck: 43,2 × 60% = 25,92 triệu đồng, chưa đủ trả CAC 35 triệu. Khi đó L2 xanh mà G1 chỉ vàng.
- Không dùng mức đỏ 30% của deck: lãi gộp ghế giữ lại 43,2 × 30% = 12,96 triệu; mua lại ghế mất 47 × 70% = 32,9 triệu. Đợi tới 30% là quá muộn.
- Kiểm với G2 khi L2 ở 81% và O1 ở 22.000đ: lãi gộp = 4.800.000 − 32,4 × 22.000 = 4.087.200đ; hoàn vốn 47.000.000 ÷ 4.087.200 ≈ 11,5 tháng. Vậy L2 và G2 cùng xanh được.

### O1

Câu hỏi: khách dùng hết 40 ghế thì chi phí AI mỗi ghế bao nhiêu là chịu được?

- Tính lúc dùng hết ghế vì đó là lúc tốn nhất. Khách dùng nhiều là điều ta muốn, nên chi phí phải chịu được lúc đó.
- Mốc xanh, hoàn vốn 12 tháng: 883.333 ÷ 40 ≈ 22.083đ, làm tròn xuống 22.000đ.
- Mốc đỏ: 30.000đ của Khối 1 cho hoàn vốn 13,06 tháng, sát mốc đỏ của G2. Cao hơn nữa là G2 sang đỏ.
- Kiểm với 31.000đ: 4.800.000 − 40 × 31.000 = 3.560.000đ; 47.000.000 ÷ 3.560.000 ≈ 13,2 tháng, G2 đỏ.
- Kiểm khi 10% số ghế dùng gấp ba: 30.000 × (90% + 10% × 3) = 36.000đ, O1 đỏ ngay.
- Khối 1 đang ở sát mép trên của mức vàng.

### O2

Câu hỏi: khách dùng hết 40 ghế thì công triển khai bao nhiêu giờ là chịu được?

- Mốc xanh, hoàn vốn 12 tháng: 3.600.000 × 12 − 35.000.000 = 8.200.000đ.
- 8.200.000 ÷ 500.000 = 16,4 giờ, làm tròn xuống 16 giờ.
- Mốc đỏ: 24 giờ của Khối 1 cho hoàn vốn 13,06 tháng, sát mốc đỏ của G2.
- Kiểm với 25 giờ: 35.000.000 + 25 × 500.000 = 47.500.000đ; 47.500.000 ÷ 3.600.000 ≈ 13,2 tháng, G2 đỏ.
- Kiểm khi O1 và O2 cùng ở mép vàng (30.000đ và 24 giờ): 47 ÷ 3,6 ≈ 13,06 tháng, G2 vẫn vàng.

### O3

Câu hỏi: chu kỳ bán dài nhất là bao nhiêu để 39 tuần tiền đủ cho hai vòng bán?

- Giả định: mỗi vòng gồm một chu kỳ bán (từ buổi demo đầu tiên tới ngày ký) rồi tới giá trị đầu tiên. Vòng hai bắt đầu sau khi khách vòng một có giá trị, để dùng khách đó làm bằng chứng. Vòng một tính từ ngày 14/12/2026.
- Mốc xanh: 14 tuần là số của Khối 1. Với L1 ở 30 ngày: 2 × (14 + 30 ÷ 7) ≈ 36,6 tuần. Kịp, còn dư 39 − 36,6 = 2,4 tuần.
- Mốc đỏ, dù L1 vẫn tốt ở 30 ngày: 39 ÷ 2 − 30 ÷ 7 ≈ 15,2, làm tròn xuống 15 tuần.
- Không dùng 19 tuần của ICONIQ 2026 làm mốc đỏ: 2 × (19 + 30 ÷ 7) ≈ 46,6 tuần, vượt xa 39 tuần.
- L1 và O3 dùng chung 39 tuần tiền. Ví dụ O3 14 tuần và L1 45 ngày: 2 × (14 + 45 ÷ 7) ≈ 40,9 tuần, quá tiền dù chưa đèn nào đỏ. Vì vậy phải cộng hai số lại khi xét tiền, không chỉ nhìn màu từng đèn.
- Mốc này dùng cho kế hoạch hai vòng bắt đầu từ 14/12/2026. Khi có thêm tiền hoặc đổi kế hoạch thì tính lại.
