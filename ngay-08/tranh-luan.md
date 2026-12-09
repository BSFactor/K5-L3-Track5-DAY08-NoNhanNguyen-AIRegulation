# Lab 8, Bước 5: hai ca biên

> Mỗi ca: viết lập luận mạnh nhất cho cả hai phía trước khi kết luận. Dẫn điều luật hoặc dòng trong tóm tắt luật.
> Xóa mọi dấu … khi điền xong.

## U02 · SafeScore: có phải rủi ro cao theo EU AI Act không?

**Lập luận xếp rủi ro cao:** Theo Điều 2 EU AI Act, SafeScore sắp triển khai tại Ba Lan (EU) nên chịu sự điều chỉnh dù CaseCo đặt trụ sở ở Việt Nam. Xét mục đích sử dụng theo Điều 6 và Phụ lục III điểm 4(b) (việc làm và quản lý người lao động), hệ thống dùng để giám sát và đánh giá hành vi, hiệu suất lái xe (phanh gấp, tăng tốc, tốc độ) nhằm ra quyết định ảnh hưởng trực tiếp đến điều kiện làm việc và thu nhập (giảm thưởng) cũng như khả năng tiếp tục làm việc (tạm ngừng tài khoản tài xế). Ngoài ra, vì SafeScore chấm điểm và lập hồ sơ (profiling) hành vi của từng cá nhân tài xế, hệ thống không được hưởng ngoại lệ rủi ro không đáng kể tại Điều 6(3) và mặc nhiên thuộc bậc rủi ro cao.

**Lập luận không xếp rủi ro cao:** Phụ lục III điểm 4(b) áp dụng trong bối cảnh việc làm và quản lý người lao động; nếu theo pháp luật lao động Ba Lan, tài xế đặt xe được phân loại là đối tác độc lập (tự doanh/B2B) không thuộc quan hệ lao động hay quan hệ hợp đồng liên quan đến công việc, có thể lập luận SafeScore nằm ngoài điểm 4(b). Đồng thời, nếu CaseCo định vị SafeScore chỉ là chỉ số cảnh báo an toàn giao thông mang tính hỗ trợ/chuẩn bị cho Trưởng nhóm Vận hành xem xét độc lập (tách khỏi cơ chế tự động cắt thưởng và tạm ngừng tài khoản), có thể lập luận hệ thống không gây rủi ro đáng kể theo Điều 6(3).

**Kết luận của nhóm:** Xếp **rủi ro cao (`CAO`)** theo phương án thận trọng (tuân thủ từ đầu), đi kèm quyết định `TIEP_TUC_CO_DIEU_KIEN`. **Giả định của nhóm:** (1) tài xế nền tảng tại Ba Lan/EU có khả năng cao được xem là thuộc phạm vi quan hệ hợp đồng liên quan đến công việc của Phụ lục III điểm 4(b); (2) ở thiết kế hiện tại, điểm SafeScore gắn trực tiếp với việc giảm thưởng và tạm ngừng tài khoản dựa trên lập hồ sơ hành vi cá nhân nên không đủ điều kiện áp dụng ngoại lệ Điều 6(3). Nhóm thống nhất chuẩn bị đầy đủ nghĩa vụ rủi ro cao EU trước hạn 2/12/2027 (hoặc chỉ hạ bậc nếu Pháp chế xác nhận và sản phẩm bỏ liên kết tự động tới thưởng/khóa tài khoản).

**Câu hỏi cần Pháp chế trả lời:**
1. Theo pháp luật Ba Lan và khung pháp lý EU về lao động nền tảng, tài xế hợp tác với CaseCo có thuộc phạm vi "người lao động / quan hệ hợp đồng liên quan đến công việc" tại Phụ lục III điểm 4(b) EU AI Act không?
2. Nếu SafeScore chỉ dùng để cảnh báo an toàn và đào tạo lái xe (không dùng để tính thưởng hay tạm ngừng tài khoản), hệ thống có đủ điều kiện áp dụng ngoại lệ Điều 6(3) và ghi nhận hồ sơ miễn trừ, hay vẫn bị coi là lập hồ sơ (profiling) cá nhân bắt buộc xếp `CAO`?
3. Tại Việt Nam, việc dùng SafeScore để giảm thưởng và tạm ngừng tài khoản cần bổ sung điều khoản thông báo/khiếu nại nào trong thỏa thuận tài xế và đánh giá tác động xử lý dữ liệu theo Điều 30 Luật 91/2025?

## U06 · Phát hiện gian lận: có phải rủi ro cao theo EU AI Act không?

**Lập luận xếp rủi ro cao:** Mặc dù Phụ lục III điểm 5(b) loại trừ "hệ thống dùng để phát hiện gian lận tài chính" khỏi nhóm rủi ro cao về chấm điểm tín dụng, ngoại lệ đó chỉ miễn trừ trong điểm 5(b), không tự động miễn trừ khỏi Phụ lục III điểm 4(b) (quản lý người lao động). Với U06, đầu ra của mô hình không chỉ dừng ở cảnh báo giao dịch nghi ngờ mà **tự động khóa tài khoản tài xế và giữ tiền cuốc trong 7 ngày chờ xem xét** — tác động trực tiếp đến quyền làm việc, thu nhập và có thể dẫn đến chấm dứt quan hệ hợp tác. Do hệ thống chấm điểm, lập hồ sơ (profiling) hành vi cá nhân tài xế để áp dụng biện pháp bất lợi tự động, ngoại lệ Điều 6(3) không áp dụng và hệ thống rơi vào bậc rủi ro cao theo Điều 6, Phụ lục III điểm 4(b).

**Lập luận không xếp rủi ro cao:** Phụ lục III điểm 5(b) ghi rõ loại trừ hệ thống dùng để phát hiện gian lận tài chính khỏi diện rủi ro cao về tín dụng/tài chính. Mục đích cốt lõi của U06 là ngăn chặn gian lận cuốc xe và bảo vệ thanh toán chứ không nhằm đánh giá hiệu suất lao động thường kỳ. Nếu tài xế được xác định là đối tác kinh doanh độc lập ngoài phạm vi điểm 4(b) và cơ chế tạm khóa/giữ tiền chỉ là biện pháp phòng ngừa gian lận tạm thời có Nhóm Quản lý rủi ro rà soát lại, có thể lập luận U06 không thuộc Phụ lục III và xếp bậc tối thiểu (`TOI_THIEU`) theo EU AI Act (trong khi vẫn tuân thủ quy định bảo vệ dữ liệu về quyết định tự động).

**Kết luận của nhóm:** Xếp **rủi ro cao (`CAO`)** theo hướng thận trọng, đi kèm quyết định `TIEP_TUC_CO_DIEU_KIEN`. **Giả định của nhóm:** (1) chừng nào U06 còn **tự động khóa tài khoản tài xế và giữ tiền 7 ngày**, hệ quả trực tiếp đối với sinh kế và quyền làm việc của tài xế tại EU khiến hệ thống chạm vào Phụ lục III điểm 4(b) chứ không còn là công cụ phát hiện gian lận tài chính thuần túy theo ngoại lệ điểm 5(b); (2) việc chấm điểm bất thường gắn với từng tài xế là *profiling* nên không hưởng ngoại lệ Điều 6(3). Nhóm đề xuất sửa quy trình vận hành (rút ngắn SLA xem xét từ 7 ngày xuống 24 giờ, yêu cầu con người duyệt trước khi khóa tài khoản) đồng thời chuẩn bị hồ sơ rủi ro cao trước hạn 2/12/2027 nếu không hạ bậc được sau khi tham vấn Pháp chế.

**Câu hỏi cần Pháp chế trả lời:**
1. Ngoại lệ "phát hiện gian lận tài chính" ở Phụ lục III điểm 5(b) có áp dụng cho hệ thống phát hiện gian lận cuốc xe của ứng dụng đặt xe không, và nếu hệ thống tự động khóa tài khoản tài xế thì có bị xếp vào Phụ lục III điểm 4(b) không?
2. Nếu CaseCo bỏ tính năng tự động khóa tài khoản (chỉ gắn cờ cảnh báo và tạm giữ riêng khoản tiền cuốc nghi vấn chờ nhân viên duyệt trong 24 giờ), U06 có được xếp xuống `TOI_THIEU` theo EU AI Act không, và cần đáp ứng yêu cầu nào về quyết định tự động theo GDPR?
3. Tại Việt Nam, việc nền tảng đặt xe tự động tạm giữ tiền cuốc có bị coi là "giao dịch điện tử tự động" thuộc lĩnh vực Ngân hàng trong danh mục rủi ro cao của Quyết định 33/2026 không?
