# TEAM · Track 5 · Day 08

- **Tên nhóm** NoNhanNguyen
- **Lớp** L3 Track 5
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub      | Họ và tên        | MSSV        | Phân công                                                                                                                                                                                                    |
| --: | ---------------- | ------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | BSFactor         | Nguyễn Nam Khánh  | 2A202603871 | Chu trình 1 (`bac-eu.csv`); Ca biên `tranh-luan.md` (`U02, U06`); Ma trận `U01, U02, U05, U06` & review cột EU; soát điều luật, merge `main` & chạy `labkit` (+ tùy chọn `su-co.csv`) |
|   2 | phamtuan2xx3-alt | Phạm Quang Tuấn   | 2A202603824 | Chu trình 2 (`so-sanh.csv`); Bước 1 vai `U01–U10`; Ma trận `U03, U04, U10`, ghép `ma-tran.csv` & chạy `kiem_ma_tran.py`; ghi chép `lab-8.md` & tổng hợp `TEAM.md`                      |
|   3 | nguyenquangtiep  | Nguyễn Quang Tiệp | 2A202603946 | Chu trình 3 (`nist.csv`); Ma trận `U07–U09` & review cột VN; Capstone `xep-loai-rui-ro.csv` & mục Ngày 8 trong `charter-v0.md`                                                                   |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần                              | Người gõ      | Người đọc    | Người chạy    |
| ---------------------------------- | ---------------- | ---------------- | ---------------- |
| Chu trình 1 · EU AI Act          | BSFactor         | phamtuan2xx3-alt | nguyenquangtiep  |
| Chu trình 2 · Luật AI Việt Nam | phamtuan2xx3-alt | nguyenquangtiep  | BSFactor         |
| Chu trình 3 · NIST AI RMF        | nguyenquangtiep  | BSFactor         | phamtuan2xx3-alt |
| Lab 8                              | phamtuan2xx3-alt | BSFactor         | nguyenquangtiep  |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @BSFactor

- Việc đã làm: Hoàn thành Chu trình 1 EU AI Act (`ngay-08/bac-eu.csv`, E1–E6 đạt `kiem_bac_eu.py` 0 lỗi/cảnh báo), phân tích hai ca biên `U02` (SafeScore) và `U06` (Phát hiện gian lận) trong `ngay-08/tranh-luan.md`, điền trọn gói lô A (`U01, U02, U05, U06`) trong `ngay-08/ma-tran.csv`, làm thêm bài mở rộng `ngay-08/su-co.csv` (`K1–K4` đạt `kiem_su_co.py`), và lập kế hoạch phân công song song (`PHAN_CONG.md`).
- Điều học được: Luật AI áp dụng theo nơi đầu ra hệ thống được sử dụng (bán DriverFast sang Berlin vẫn phải chỉ định đại diện ủy quyền `EU-AR` theo Điều 22); với các ca biên như SafeScore và phát hiện gian lận tự khóa tài khoản, ngoại lệ chống gian lận ở Phụ lục III điểm 5(b) không đương nhiên miễn trừ khỏi Phụ lục III điểm 4(b) về quản lý người lao động nên cần ghi rõ giả định và hỏi Pháp chế.

### @nguyenquangtiep

- Việc đã làm: Hoàn thành phân loại 8 hoạt động theo NIST AI RMF, xây dựng ma trận nghĩa vụ U07–U09, xếp loại rủi ro 7 hệ thống AI theo pháp luật Việt Nam và EU AI Act, hoàn thiện mục Tuân thủ pháp luật về AI trong Charter. Checker NIST và xếp loại đều không còn lỗi hình thức.
- Điều học được: Cùng một hệ thống AI có thể được xếp mức rủi ro khác nhau theo hai luật. Việc xác định đúng mục đích sử dụng, thị trường và vai trò của doanh nghiệp là cơ sở để lựa chọn nghĩa vụ tuân thủ phù hợp.

### @phamtuan2xx3-alt

- Việc đã làm: Hoàn thành Chu trình 2 (`ngay-08/so-sanh.csv`, S1–S3 đạt `kiem_so_sanh.py` không lỗi/cảnh báo), xác định `vai_caseco` cho `U01–U10` và điền trọn gói lô B (`U03` Chatbot hỗ trợ khách, `U04` FaceCheck, `U10` Quảng cáo “tài xế ảo”) trong `ngay-08/ma-tran.csv`, đồng thời hoàn thiện ghi chép `ngay-08/lab-8.md`.
- Điều học được: Phân biệt rõ vai `NHA_CUNG_CAP` và `BEN_TRIEN_KHAI` giúp tránh gắn nhầm nghĩa vụ (ví dụ với `U04` FaceCheck và `U10` Quảng cáo “tài xế ảo”); nhận ra xác minh sinh trắc 1:1 (`U04`) khác với nhận dạng sinh trắc từ xa trong Phụ lục III điểm 1(a), và thấy rõ khác biệt phạm vi giữa EU AI Act với Luật 134/2025 + QĐ 33/2026 trên các ca tuyển dụng và nơi làm việc.
