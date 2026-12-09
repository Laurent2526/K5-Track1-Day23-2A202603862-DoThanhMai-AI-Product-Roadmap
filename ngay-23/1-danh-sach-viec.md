# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Mở rộng bộ đề đánh giá cho nhóm sản phẩm | Đủ bằng chứng về từng nhóm ca | Ta tin rằng mở rộng và soát chéo bộ đề cho nhóm sản phẩm sẽ phát hiện lỗi theo từng chiều xe và các ca thiếu thông tin. | Bộ đề có ≥ 200 ca có nhãn đã soát trước ngày 60. |
| 2 | Trích trường và soạn đáp có đối chiếu lịch cho nhân viên Zalo | Giảm sửa tay và tránh giờ sai | Ta tin rằng trích trường và soạn đáp theo lịch từng chiều cho nhân viên Zalo sẽ tăng tỷ lệ bản nháp dùng được. | Tỷ lệ gửi bản nháp nguyên văn ≥ 80% và 0 critical trên ≥ 300 ca thật trước ngày 90. |
| 3 | Thiết lập kiểm soát dữ liệu và minh bạch cho bộ phận vận hành | Khách nhận biết AI hỗ trợ và có đường chuyển người | Ta tin rằng gắn thông báo hỗ trợ AI và thiết lập kiểm soát dữ liệu cho bộ phận vận hành sẽ giúp khách biết vai trò AI và liên hệ được nhân viên. | Tỷ lệ hội thoại thử hiển thị thông báo và có đường chuyển người = 100% trước ngày 30, kiểm trên ≥ 30 ca mô phỏng. |
| 4 | Tự gửi câu hỏi bổ sung có điều kiện cho khách thiếu thông tin | Giảm thời gian chờ phản hồi | Ta tin rằng tự gửi câu hỏi bổ sung theo mẫu cho khách thiếu thông tin sẽ giảm thời gian chờ và giữ chất lượng bản nháp. | Trung vị đến phản hồi đầu ≤ 3 phút và tỷ lệ phải sửa < 5% trên ≥ 500 hội thoại trước ngày 150, đo trong thử nghiệm có duyệt. |
| 5 | Soạn mẫu FAQ và tóm tắt trao đổi cho nhân viên trực Zalo | Giảm việc đọc lại tin nhắn | Ta tin rằng dùng công cụ có sẵn để soạn mẫu FAQ và tóm tắt cho nhân viên trực Zalo sẽ giảm thời gian đọc lại trao đổi. | Thời gian đọc lại trung vị giảm ≥ 30% trên ≥ 30 hội thoại giả lập trước ngày 150. |
| 6 | Lập nhật ký bản nháp và bảng theo dõi cho trưởng ca | Phát hiện lỗi và tắc hàng đợi | Ta tin rằng ghi nhận bản nháp, sửa đổi và thời điểm gửi cho trưởng ca sẽ giúp phát hiện sớm lỗi lịch và ca chờ lâu. | Tỷ lệ ca thử ghi đủ phiên bản, giờ nhận, giờ gửi và kết quả duyệt ≥ 95% trên ≥ 100 ca trước ngày 30. |
| 7 | Thử luồng tự giữ chỗ có giám sát cho khách đủ thông tin | Giảm chờ và tránh xác nhận sai | Ta tin rằng chuẩn hóa luồng tự giữ chỗ có giám sát cho khách đủ thông tin sẽ giảm thời gian khách chờ và tránh xác nhận sai. | Trung vị thời gian giữ chỗ ≤ 2 phút và 0 critical trên ≥ 3.000 ca mô phỏng trước ngày 330. |

Mốc ngày tính từ khi bắt đầu kế hoạch. Ngày 330 của việc 7 dùng để kiểm chứng khả thi trên mô phỏng. Cổng Mức 3 dùng ca vận hành và dữ liệu đối chứng trước khi mở quyền tự giữ chỗ.

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 2 | 0,8 | 0,5 | 0,2 | 5,94 | 2 | Tự làm | Có 26 ca làm nền và sẵn sàng đánh giá 0,5. Đưa vào Bây giờ để đủ cỡ mẫu độc lập cho cổng. |
| 2 | 5 | 5 | 0,8 | 2 | 0,9 | 0,5 | 0,2 | 7,65 | 1 | Tự làm | Lịch theo chiều đã có, sẵn sàng dữ liệu 0,9. Bản v2 đạt 22/24 nên tự tin 0,8. Phụ thuộc lịch và quy trình riêng nên rủi ro bị nuốt 0,2. |
| 3 | 5 | 4 | 0,5 | 2 | 0,6 | 0,4 | 0,2 | 3,38 | 3 | Tự làm | Hạn cứng là thông báo và kiểm soát dữ liệu trước thử trên tin thật. Hồ sơ phân loại phải xong trước Mức 2. |
| 4 | 4 | 4 | 0,5 | 3 | 0,7 | 0,4 | 0,2 | 1,86 | 4 | Chờ | Sẵn sàng đánh giá 0,4 vì thiếu 500 hội thoại có duyệt và 1.000 ca an toàn. Xem lại ngày 150. |
| 5 | 3 | 2 | 0,5 | 1 | 0,7 | 0,4 | 0,9 | 1,28 | 5 | Mua | Rủi ro bị nuốt 0,9 vì FAQ và tóm tắt là tính năng chung. Chọn công cụ sẵn có sau khi đạt chuẩn dữ liệu và thử trên ca giả lập. |
| 6 | 4 | 3 | 0,5 | 3 | 0,6 | 0,4 | 0,4 | 1,20 | 6 | Tự làm | Làm cùng việc 2 từ đầu vì thiếu log sẽ không đo được cổng. Việc 4 và 5 chờ bằng chứng thử. |
| 7 | 2 | 4 | 0,5 | 5 | 0,3 | 0,4 | 0,1 | 0,51 | 7 | Chờ | Sẵn sàng dữ liệu 0,3 vì chưa tích hợp tồn chỗ. Xem lại ngày 330 để đánh giá mô phỏng. Chỉ mở lại khi đủ điều kiện ở tầng Sau này. |

- Vì sao việc hạng 1 đứng đầu: Việc 2 có độ phủ 5 và tác động 5 vì phục vụ luồng đặt vé chính qua Zalo. Công sức 2 nhờ dùng lại đặc tả và prompt v2, sẵn sàng dữ liệu 0,9 nhờ lịch theo chiều và rủi ro bị nuốt 0,2 vì cần tích hợp lịch riêng của nhà xe.
