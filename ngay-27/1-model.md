# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp. Công ty khách ký hợp đồng năm và trả 120.000đ mỗi ghế mỗi tháng, tính theo số ghế trong hợp đồng.
- Ai dùng: Nhân viên của công ty khách, người được công ty phát ghế. Họ dùng app để ghi biên bản họp nhưng không tự trả tiền.
- Chạm người dùng cuối: Có, chạm trực tiếp. Không có trung gian vì Harbor Docs tự bán, tự triển khai, và nhân viên của khách mở thẳng app Harbor Docs.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ doanh nghiệp ký hợp đồng năm theo số ghế, người dùng thật là nhân viên của chính doanh nghiệp đó, và chúng tôi chạm được họ trực tiếp qua app Harbor Docs, không qua đối tác nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Ký xong bao nhiêu ngày thì khách thấy kết quả đo được (L1) | Chưa đo được, làm được trong 2 tuần | Ngày ký có trong CRM. Cần một mẫu báo cáo kết quả gửi người ký hợp đồng, và ghi lại ngày họ xác nhận đã xem. |
| Tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Chưa đo được, làm được trong 2 tuần | Cần ghi giá trị dự kiến của từng thương vụ đang mở trong CRM, và chốt chỉ tiêu doanh thu quý. |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Chưa đo được, làm được trong 2 tuần | Cần thêm ô "lý do mất" vào mỗi thương vụ trong CRM, rồi điền lại cho các thương vụ đã mất. |
| % khách chạy thử rồi ký thật (O4) | Chưa đo được, làm được trong 2 tuần | Cần ghi ngày bắt đầu, ngày kết thúc chạy thử và kết quả ký hay không ký cho từng khách trong CRM. |
| % người được cấp tài khoản thật sự dùng (L2) | Chưa đo được, làm được trong 2 tuần | Số ghế hợp đồng có trong CRM. Cần xuất từ app ngày tạo từng biên bản theo ghế trong 30 ngày gần nhất, đã bỏ họp thử. Cần cả ngày giá trị đầu tiên của L1 để biết khách nào được tính. |
| Một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Lấy từ hợp đồng đã ký: tiền ghế mỗi tháng của khách lớn nhất chia cho tiền ghế của mọi khách. |
| Chi phí AI mỗi ghế đang dùng (O1) | Đo được hôm nay | Khối 1: 30.000đ/ghế đang dùng/tháng. Số mới lấy từ bảng chi phí của nhà cung cấp mô hình chia cho số ghế đang dùng, nên phải chờ xuất được L2. |
| Giờ triển khai mỗi khách (O2) | Đo được hôm nay | Khối 1: khoảng 24 giờ kỹ sư, 12 triệu đồng. Số mới lấy từ bảng chấm giờ của kỹ sư. |
| Chu kỳ bán (O3) | Đo được hôm nay | Khối 1: trung bình 14 tuần. Số mới lấy từ ngày demo đầu tiên và ngày ký trong CRM. |
| Số ghế mỗi hợp đồng | Đo được hôm nay | Khối 1: trung bình 40 ghế. Số mới lấy từ hợp đồng đã ký. |
| CAC mỗi khách | Đo được hôm nay | Khối 1: 35 triệu đồng. Số mới lấy từ sổ chi phí bán hàng chia cho số khách ký. |
| Thời gian hoàn vốn (G2) | Đo được hôm nay | Tính từ Khối 1: vốn 47 triệu đồng chia cho lãi gộp mỗi tháng. Phải biết thêm số ghế đang dùng để ra số thật. |
| Số tháng tiền còn đủ chạy | Đo được hôm nay | Khối 1: 9 tháng. Số mới lấy từ số dư ngân hàng chia cho tiền tiêu ròng mỗi tháng. |
| Tỷ lệ ghế được gia hạn (G1) | Chưa biết cách đo | Biết công thức nhưng chưa có số liệu hợp đồng nào tới hạn. Hợp đồng dài một năm nên phải chờ kỳ gia hạn. Trước mắt nhìn L2 thay. |
| Doanh thu giữ lại từ khách cũ, gồm cả mua thêm ghế (NRR) | Chưa biết cách đo | Cùng lý do với G1. Cũng chưa có quy định ghi ghế mua thêm giữa kỳ vào hợp đồng nào. |
| Số giờ khách tiết kiệm được nhờ biên bản tự động | Chưa biết cách đo | Chưa biết trước đây khách mất bao nhiêu phút để viết một biên bản, nên không có mốc để so. |
