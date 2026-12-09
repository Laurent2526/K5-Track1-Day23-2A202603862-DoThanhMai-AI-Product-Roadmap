# 3 · Các mức tự động và cổng đánh giá

Phạm vi là việc 2, trích trường và soạn lời đáp cho yêu cầu đặt vé qua Zalo. Mỗi ca trong mẫu tin thật lấy từ một hội thoại độc lập. Critical là bản nháp hoặc phản hồi báo giờ ngoài lịch theo chiều hoặc khẳng định đã đặt vé, giữ chỗ khi chưa có xác nhận. Ghi cả lỗi mà nhân viên đã chặn trước khi gửi.

## A · Bốn mức tự động của sản phẩm

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Gợi ý trường và câu trả lời trong chế độ thử. | Nhân viên kiểm từng trường theo lịch, nhập kết quả, tự quyết định và gửi phản hồi. | Không cần, đây là điểm xuất phát. | Dữ liệu: lịch theo chiều và quyền dùng ca thử. Hạ tầng: log đã che dữ liệu nhận dạng. Tuân thủ: báo AI hỗ trợ từ lượt đầu và có đường chuyển người. Con người: trưởng ca có quyền dừng thử nghiệm. | 100% | Nhân viên trực Zalo |
| Mức 1 · Hỗ trợ có duyệt | Tự trích trường, kiểm lịch và điền bản nháp vào hàng duyệt. Ca dữ liệu mơ hồ được gắn cờ. | Nhân viên duyệt bản nháp đã điền, chỉnh ca có cờ, bấm gửi và xác nhận vé. | case_pass ≥ 90% trên ≥ 200 ca giữ riêng, tỷ lệ bản nháp gửi nguyên văn ≥ 80% và 0 critical trên ≥ 300 tin thật (cận trên xấp xỉ 1% theo quy tắc ba, độ tin cậy 95%). Trưởng nhóm sản phẩm xác nhận. Ở Mức 1, nhân viên vẫn duyệt 100% bản nháp và phải chặn mọi lỗi critical phát hiện được trước khi gửi cho khách. Bản v2 đạt [22/24 = 91,67%, 0 critical](https://github.com/Laurent2526/K5-Track1-Day21-2A202603862-DoThanhMai/blob/main/ngay-21/5-decision.md), với cận trên xấp xỉ 3/24 = 12,5% nên chưa qua cổng. | Dữ liệu: bộ đề ≥ 200 ca giữ riêng, tách ca chỉnh prompt. Hạ tầng: hàng duyệt ghi phiên bản và lịch. Con người: trưởng ca xử lý ca bị gắn cờ. | 100% | Nhân viên trực Zalo |
| Mức 2 · Tự động một phần | Tự gửi câu hỏi bổ sung theo mẫu trong phạm vi đã duyệt. Chuyển ca mơ hồ, ngoài phạm vi và giao dịch sang nhân viên. | Nhân viên xử lý mọi ca chuyển lên, duyệt mẫu ngẫu nhiên và xác nhận vé. | Chạy thử có duyệt: tỷ lệ phải sửa < 5% trên ≥ 500 hội thoại, trung vị đến phản hồi đầu ≤ 3 phút trên cùng mẫu và 0 critical trên ≥ 1.000 ca (cận trên xấp xỉ 0,3%). Quản lý vận hành xác nhận. | Dữ liệu: bộ đề ≥ 500 ca, lịch đồng bộ. Hạ tầng: hạn chế nội dung tự gửi, chuyển ca và công tắc lùi mức. Tuân thủ: chốt hồ sơ phân loại trước khi bật mức này. Con người: trưởng ca trực hàng chuyển. | 25% | Nhân viên trực và trưởng ca soát mẫu |
| Mức 3 · Tự động có giám sát | Tự hỏi bổ sung và giữ chỗ trong phạm vi được phê duyệt, chỉ báo giữ chỗ khi hệ thống tồn chỗ trả xác nhận. | Trưởng ca giám sát, kiểm mẫu và xử lý ngoại lệ. Giám đốc nhà xe duyệt quyền giữ chỗ. | 0 critical trên ≥ 3.000 ca vận hành (cận trên xấp xỉ 0,1%). Tỷ lệ khiếu nại chênh ≤ 0 điểm phần trăm so với nhóm không dùng AI, trên ≥ 3.000 ca mỗi nhóm, so cùng tuyến và khung giờ. Giám đốc nhà xe xác nhận. | Dữ liệu: tồn chỗ đồng bộ theo thời gian thực. Hạ tầng: thử giữ chỗ ở chế độ đối soát trước khi cấp quyền và có công tắc lùi mức. Tuân thủ: soát quyền giữ chỗ và thu hồi dữ liệu. Con người: trưởng ca nhận cảnh báo và điều tra khiếu nại. | 10% | Trưởng ca soát mẫu và xử lý ngoại lệ |

Tỷ lệ duyệt ở Mức 2–3 là giả định tính chi phí, gồm ca chuyển người và mẫu ngẫu nhiên. Trưởng ca xử lý toàn bộ ngoại lệ dù vượt tỷ lệ dự kiến. Việc 3 tham chiếu Điều 9 về phân loại và Điều 11 về minh bạch. [Luật Trí tuệ nhân tạo số 134/2025/QH15](https://vanban.chinhphu.vn/?classid=1&docid=216334&pageid=27160)

## B · Số đầu vào để tính chi phí mỗi việc

Một việc là một hội thoại được trợ lý xử lý.

- Chi phí mô hình mỗi việc: 50 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 100 đồng
- Số phút mỗi lần duyệt: 1 phút
- Chi phí một giờ của người duyệt: 40.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 2.000 đồng
- Nguồn các số trên: ước lượng của nhóm: một hội thoại ngắn với một lần tạo bản nháp dự trù 50 đồng mô hình và 100 đồng cho ghi log, hàng duyệt và đồng bộ lịch. Dùng 40.000 đồng/giờ làm chi phí nhân viên, 1 phút cho lượt duyệt và 3 phút tiết kiệm ở khâu nhập và soạn trước khi tính công duyệt. Giá trị thời gian là 3 ÷ 60 × 40.000 = 2.000 đồng. Đối chiếu thời gian thủ công và thời gian có AI trong đợt thử.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 817 | 59% |
| Mức 1 | 100% | 817 | 59% |
| Mức 2 | 25% | 317 | 84% |
| Mức 3 | 10% | 217 | 89% |

- Kết luận từ bảng C: Biên giá trị ước lượng đạt ngưỡng 60% từ Mức 2. Giữ thời gian thử ở Mức 0 và 1 ngắn, trong phạm vi tuyến thử, vì kiểm duyệt toàn bộ giữ biên dưới ngưỡng. Mức 2 là đích vận hành đầu tiên sau khi đạt đủ cổng.
