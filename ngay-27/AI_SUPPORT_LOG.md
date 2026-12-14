# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài | AI đề xuất bài D (LogiX-VN), tôi hỏi lại rồi chốt bài B | Từ chối bài D: giá, CAC và tỷ lệ rời bỏ đều là giả định, ngưỡng sẽ thiếu gốc |
| Giữ ngưỡng không bị lệch vì số tháng đầu | AI chính đã lỡ mở Khối 2 trước khi có ngưỡng. Một agent khác, chưa xem Khối 2, viết nháp mô hình, chỉ số, ngưỡng, luật và cổng | Agent làm trên bản sao đã bỏ trang Khối 2. Ngưỡng commit lúc 12:34 ngày 14/12/2026, trước khi tô màu |
| Chọn 8 chỉ số và viết thẻ đèn | AI viết nháp theo bản tóm tắt deck tôi gửi, tôi duyệt | Không lấy 3 chỉ số của deck: số cơ hội so với chỉ tiêu, hợp đồng chết ở khâu duyệt an toàn, mức phụ thuộc một khách. Cả 3 vẫn có trong bảng Trạm 1 |
| Đặt ngưỡng L1, L2, O1 | AI viết nháp. Tôi phát hiện có lỗi logic và yêu cầu kiểm lại, AI tìm ra chỗ các đèn mâu thuẫn nhau | Ví dụ O1 ở 36.000đ vẫn vàng trong khi hoàn vốn đã 14 tháng, tức G2 đỏ. Đã tính lại bằng Python. Mức đỏ L1 nới từ 38 lên 60 ngày theo đề xuất của AI đã biết Khối 2; agent chưa xem số kiểm và đồng ý. Nếu giữ 38 ngày thì L1 tháng đầu là ĐỎ, không phải VÀNG |
| Ngưỡng đỏ của O3 | AI chính đề xuất nới lên 19 tuần, agent kia phản đối, tôi thử lại và chọn giữ 15 tuần | Từ chối 19 tuần: hai vòng bán cần 46,6 tuần trong khi tiền chỉ đủ 39 tuần |
| Viết 5 luật, guardrail, 3 cổng | AI viết nháp và tự phản biện, tôi duyệt các chỗ sửa | Bỏ mốc 31.000đ và 25 giờ vì đèn đỏ mà không có việc làm. Luật 2 đổi từ 2 lần đo sang 1 lần theo đề xuất của AI đã biết Khối 2; nếu giữ 2 lần thì luật này chưa chạy ở tháng đầu |
| Tô màu dashboard | AI tính và điền | Ngưỡng giữ nguyên như bản đã commit. L2 dùng số theo tuần nên ghi là tạm tính; 5 chỉ số không có số để XÁM |
