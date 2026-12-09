# 4 · Lịch rà soát và khám nghiệm trước

## A · Lịch rà soát

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Log đủ ≥ 95% trên ≥ 100 ca thử, thông báo AI và đường chuyển người xuất hiện ở 100% trên ≥ 30 ca mô phỏng. | Đạt cả hai thì cho thử trên tin thật dưới Mức 0. Nếu thiếu, sửa log và thông báo trước. | Trưởng nhóm sản phẩm |
| Ngày 60 | Bộ đề ≥ 200 ca. Trên ≥ 300 tin thật, tỷ lệ phải sửa ≤ 20% và 0 critical. | Đạt thì tiếp tục thử Mức 0 tới ngày 90. Nếu vượt ngưỡng hoặc thiếu mẫu, giữ Mức 0, khóa mở tuyến và sửa hoặc thu thêm mẫu. Nếu có critical thì dừng gửi theo gợi ý AI và báo ngay. | Quản lý vận hành |
| Ngày 90 | case_pass ≥ 90% trên ≥ 200 ca giữ riêng, gửi nguyên văn ≥ 80% và 0 critical trên ≥ 300 tin thật. Tổng chi phí thử dưới 5 triệu đồng. | Giao hồ sơ thử và bật Mức 1 nếu qua cổng. Nếu thiếu mẫu hoặc lệch chất lượng thì giữ Mức 0 và sửa. Dừng thử khi chạm trần ngân sách. | Trưởng nhóm sản phẩm |
| Có mô hình mới hoặc mô hình đang dùng bị báo ngừng | Chạy đối chiếu trên ≥ 200 ca giữ riêng, case_pass ≥ 90%, 0 critical và chi phí Mức 1 ≤ 817 đ/hội thoại. | Chỉ đưa mô hình ứng viên vào chế độ thử có người duyệt khi đạt. Đo lại cổng trước khi thay bản đang dùng. Chuyển về xử lý thủ công nếu mô hình cũ ngừng và ứng viên chưa đạt. | Trưởng nhóm sản phẩm |
| Giá mô hình thay đổi | Biên ước lượng ở Mức 2 ≥ 60%, tương đương chi phí mỗi hội thoại ≤ 800 đ với giá trị ước lượng 2.000 đ. | Tính lại biên. Nếu dưới ngưỡng, khoanh phạm vi, thử mô hình ít tốn hơn và chạy lại bộ đề trước khi đổi. | Quản lý vận hành |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Công cụ thay thế đạt case_pass ≥ 90% và 0 critical trên ≥ 200 ca đã che định danh, đọc đúng lịch theo chiều và hỗ trợ duyệt. | Chuyển FAQ hoặc tóm tắt sang dùng công cụ sẵn có khi đạt yêu cầu. Xét thay trợ lý đặt vé sau thử nghiệm có duyệt và cổng an toàn tương ứng. | Trưởng nhóm sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Tỷ lệ kiểm soát bắt buộc có bằng chứng = 100% và 0 mục quá hạn tính theo lịch tuân thủ. | Ghi hạn cứng và người phụ trách. Tạm dừng mở rộng tính năng bị ảnh hưởng khi còn thiếu bằng chứng hoặc quá hạn. | Đầu mối tuân thủ nhà xe |

## B · Khám nghiệm trước

Giả định sau 12 tháng dự án đã thất bại.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Lời đáp báo giờ ngoài lịch làm khách lỡ chuyến và mất tin tưởng. | Điều kiện dừng | [Bảng ba tầng, dòng 8, Bây giờ](3-lo-trinh-ba-tang.md) |
| 2 | Bộ đề quá ít ca đổi chiều, ngày mơ hồ và khách hỏi ngoài tuyến, khiến lỗi lọt qua cổng. | Việc tầng Bây giờ | [Bảng ba tầng, dòng 1, Bây giờ](3-lo-trinh-ba-tang.md) |
| 3 | Zalo phát hành trợ lý miễn phí có tích hợp lịch, khiến chi phí tự phát triển phần phổ thông khó thu hồi. | Rủi ro theo dõi | [Lịch rà soát, dòng đối thủ hoặc nền tảng](#a--lịch-rà-soát) |
