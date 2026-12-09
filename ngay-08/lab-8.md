# Lab 8: ghi chép của nhóm

**Nhóm:** NoNhanNguyen   **Thành viên có mặt:** Nguyễn Nam Khánh, Phạm Quang Tuấn, Nguyễn Quang Tiệp

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó?
   Chênh lệch lớn nhất là `U05` MoodCam (EU xếp `CAM`, VN xếp `THAP`), tiếp theo là nhóm tuyển dụng và quản lý lao động gồm `U01` DriverFast, `U02` SafeScore và `U06` Phát hiện gian lận (EU xếp `CAO`, VN xếp `THAP`, xem mục "Hai luật xếp rất khác nhau" trong `ket-qua/ma-tran-nghia-vu.md`). Lý do là EU AI Act đưa trực tiếp quyền người lao động vào Điều 5 (cấm suy luận cảm xúc nơi làm việc) và Phụ lục III điểm 4 (tuyển dụng, giám sát hành vi và hiệu suất), còn Luật 134/2025 và QĐ 33/2026 giới hạn mức `CAO` trong danh mục đóng 6 lĩnh vực hiện hành nên chưa bao gồm tuyển dụng hay quản lý lao động (chỉ áp dụng Luật 91/2025 và BLLĐ 2019).
2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào?
   CaseCo là bên triển khai (`BEN_TRIEN_KHAI`) với cả `U04` FaceCheck (mua của FaceCheck Pte. Ltd.) và `U09` Robotaxi (mua phần mềm lái của hãng nước ngoài). Vì không phải `NHA_CUNG_CAP`, CaseCo không phải làm hồ sơ kỹ thuật gốc, tự phân loại hay đánh giá sự phù hợp trước khi đưa ra thị trường (`VN-PL`, `VN-CA`, `VN-HS`), mà chịu trách nhiệm vận hành đúng hướng dẫn, bố trí người giám sát và can thiệp (`VN-HO`), báo cáo sự cố (`VN-SC`) và giải trình (`VN-GT`). Với `U09` Robotaxi (mức `CAO` ở VN theo QĐ 33/2026 lĩnh vực giao thông vận tải), nếu chạy đúng quy định mà vẫn gây thiệt hại thì bên triển khai phải bồi thường trước rồi mới yêu cầu nhà cung cấp hoàn trả; còn `U04` FaceCheck là xác minh 1:1 (`TOI_THIEU` ở EU, `THAP` ở VN) nên việc chính là bảo vệ dữ liệu sinh trắc theo GDPR và Điều 30 Luật 91/2025.
3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao?
   Nhóm chọn `EU-DG` (quản trị dữ liệu huấn luyện, kiểm định, kiểm thử theo Điều 10 EU AI Act). Với `U01` DriverFast, nếu dữ liệu đầu vào thiếu đại diện hoặc có thiên lệch giới, tuổi thì phải thu thập và huấn luyện lại mô hình từ đầu, tốn thời gian nhất và không thể xử lý gấp sát hạn 2/12/2027; đồng thời làm tốt `EU-DG` là cơ sở để làm hồ sơ kỹ thuật (`EU-TD`), đánh giá sự phù hợp (`EU-CA`) và tránh phân biệt đối xử theo khoản 8 Điều 3 BLLĐ 2019 ở Việt Nam.

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo (trưởng sản phẩm, Pháp chế hay hội đồng rủi ro AI) nên được quyền ký duyệt đưa một hệ thống rủi ro cao như `U01` DriverFast hoặc `U08` PayLater vào vận hành, và cần quy trình kiểm tra nào để dừng hệ thống kịp thời khi phát hiện thiên lệch hoặc sự cố?

> Nguồn đối chiếu điều luật: `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md`, `du-lieu/nghia-vu.csv`.
