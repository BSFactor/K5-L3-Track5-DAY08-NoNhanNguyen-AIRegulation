# Kế Hoạch Phân Công Song Song · Track 5 · Ngày 8 (AI Regulation)

- **Nhóm:** NoNhanNguyen (`K5-L3-Track5-DAY08-NoNhanNguyen-AIRegulation`)
- **Thành viên (5 người, theo `TEAM.md`):**
  1. `@BSFactor`
  2. `@NguyenQuangDao`
  3. `@nguyenquangtiep`
  4. `@nguyentung04`
  5. `@phamtuan2xx3-alt`
- **Nguyên tắc phân công:** Tối đa hóa số việc chạy **song song hoàn toàn** giữa 5 thành viên theo **3 đợt (Wave)**, mỗi file chỉ có **1 người chịu trách nhiệm ghi/commit chính** để tránh xung đột Git (`merge conflict`), có **2 điểm đồng bộ (Sync)** ngắn để thống nhất lập luận pháp lý trước khi ghép bài và nộp.

---

## 1. Sơ đồ luồng làm việc song song (3 đợt)

```mermaid
flowchart LR
    subgraph P0["Chuẩn bị (0:00–0:10)"]
        S0["Cả 5 người: clone/pull main,<br/>chạy check_setup.py, đọc nhanh 2 bản tóm tắt luật"]
    end

    subgraph W1["Đợt 1 · Song song 5 luồng độc lập (0:10–0:45)"]
        W1A["@BSFactor<br/>Chu trình 1: bac-eu.csv (10đ)<br/>+ đồng bộ file Ngày 7"]
        W1B["@NguyenQuangDao<br/>Chu trình 2: so-sanh.csv (10đ)"]
        W1C["@nguyenquangtiep<br/>Chu trình 3: nist.csv (10đ)"]
        W1D["@nguyentung04<br/>Ca biên: tranh-luan.md (10đ)<br/>U02 SafeScore & U06 Gian lận"]
        W1E["@phamtuan2xx3-alt<br/>Bước 1 ma-tran.csv (vai U01–U10)<br/>+ khung TEAM.md"]
    end

    SYNC1{"Sync 1 (5 phút)<br/>Chốt 3 chu trình &<br/>quy tắc chung EU/VN"}

    subgraph W2["Đợt 2 · Chia lô Ma trận 55đ + Capstone song song (0:50–1:55)"]
        W2A["@BSFactor<br/>Ma trận: U01, U05<br/>+ Review toàn bộ cột EU"]
        W2B["@NguyenQuangDao<br/>Ma trận: U07, U08, U09<br/>+ Review toàn bộ cột VN"]
        W2C["@nguyentung04<br/>Ma trận: U02, U06<br/>(khớp tranh-luan.md)"]
        W2D["@phamtuan2xx3-alt<br/>Ma trận: U03, U04, U10<br/>+ Ghép ma-tran.csv & chạy script"]
        W2E["@nguyenquangtiep<br/>Capstone: xep-loai-rui-ro.csv<br/>(A01, A03, A05, A06, A08, A10, A11)"]
    end

    SYNC2{"Sync 2 (5 phút)<br/>Chạy kiem_ma_tran.py,<br/>soát 3 lỗi chí mạng"}

    subgraph W3["Đợt 3 · Hoàn thiện, QA & Nộp bài (2:00–2:45)"]
        W3A["@NguyenQuangDao<br/>ngay-08/lab-8.md (5đ)"]
        W3B["@nguyenquangtiep<br/>charter-v0.md (mục Ngày 8)"]
        W3C["@nguyentung04<br/>Soát căn cứ điều luật<br/>+ Tùy chọn: su-co.csv"]
        W3D["@phamtuan2xx3-alt<br/>Hoàn thiện TEAM.md<br/>(cả 5 điền INDIVIDUAL)"]
        W3E["@BSFactor<br/>Merge main, chạy labkit,<br/>đẩy fork & kiểm tra cuối"]
    end

    P0 --> W1 --> SYNC1 --> W2 --> SYNC2 --> W3
```

---

## 2. Chi tiết phân công từng đợt

### Chuẩn bị chung (cả 5 thành viên · 10 phút đầu)
- Pull nhánh `main` của fork nhóm, chạy `python3 check_setup.py` (Windows PowerShell: `$env:PYTHONUTF8 = "1"; py check_setup.py`) đến khi thấy `Sẵn sàng`.
- Đọc nhanh tài liệu dùng chung trong `du-lieu/` (**tuyệt đối không sửa bất kỳ file nào trong `du-lieu/`**):
  - `@BSFactor` & `@nguyentung04`: đọc sâu `du-lieu/eu-ai-act-tom-tat.md`.
  - `@NguyenQuangDao`: đọc sâu `du-lieu/luat-ai-vn-tom-tat.md`.
  - `@nguyenquangtiep` & `@phamtuan2xx3-alt`: đọc `du-lieu/nghia-vu.csv` và `du-lieu/the-tinh-huong.csv`.

---

### Đợt 1 — 5 luồng độc lập hoàn toàn (0 xung đột file)

> Thay vì làm nối tiếp Chu trình 1 → 2 → 3 → Ca biên, cả 5 đầu việc dưới đây **không phụ thuộc file nhau**, có thể thực hiện **cùng lúc**.

| Thành viên | Nhiệm vụ chính | File đầu vào | File đầu ra (sở hữu) | Lệnh tự kiểm |
|---|---|---|---|---|
| **`@BSFactor`** | **Chu trình 1 · EU AI Act (10đ):** Xếp bậc và ghi căn cứ điều/phụ lục cho `E1–E6`. Đồng thời kiểm tra có cần chép `danh-muc-ai.csv` và mục Ngày 2–7 của `charter-v0.md` từ fork Ngày 7 không. | `du-lieu/tinh-huong-eu.csv`, `du-lieu/eu-ai-act-tom-tat.md` | `ngay-08/bac-eu.csv` | `python3 scripts/kiem_bac_eu.py` (không còn `✗`, không còn `!` về căn cứ) |
| **`@NguyenQuangDao`** | **Chu trình 2 · Luật AI Việt Nam (10đ):** Xếp bậc EU, mức VN, vai và mã nghĩa vụ cho `S1–S3`. | `du-lieu/he-thong-so-sanh.csv`, `du-lieu/luat-ai-vn-tom-tat.md`, `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/nghia-vu.csv` | `ngay-08/so-sanh.csv` | `python3 scripts/kiem_so_sanh.py` (không còn `✗`, đã xem hết `!`) |
| **`@nguyenquangtiep`** | **Chu trình 3 · NIST AI RMF (10đ):** Xếp `N1–N8` vào 4 chức năng (`GOVERN`, `MAP`, `MEASURE`, `MANAGE`) kèm lý do 1 câu. | `du-lieu/hoat-dong-nist.csv` | `ngay-08/nist.csv` | `python3 scripts/kiem_nist.py` (in đủ 4 chức năng) |
| **`@nguyentung04`** | **Lab 8 · Bước 5 · Hai ca biên (10đ):** Viết lập luận mạnh nhất cho cả 2 phía (xếp CAO vs không xếp CAO theo EU AI Act), kết luận có nêu rõ giả định, và câu hỏi cụ thể cho Pháp chế cho `U02` (SafeScore) và `U06` (Phát hiện gian lận). Xóa mọi dấu `…`. | `du-lieu/the-tinh-huong.csv`, `du-lieu/eu-ai-act-tom-tat.md` | `ngay-08/tranh-luan.md` | Soát tiêu chí Ca biên trong `RUBRIC.md` |
| **`@phamtuan2xx3-alt`** | **Lab 8 · Bước 1 · Vai CaseCo (10đ):** Xác định cột `vai_caseco` cho `U01–U10` (chú ý đặc biệt CaseCo là **bên triển khai** với FaceCheck `U04`, Robotaxi `U09`, Quảng cáo `U10`), kèm bảng tóm tắt thị trường từng thẻ để cả nhóm dùng ở Đợt 2. Khởi tạo bảng phân công/vai trong `TEAM.md`. | `du-lieu/the-tinh-huong.csv`, `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md` | `ngay-08/ma-tran.csv` (cột `vai_caseco`), `TEAM.md` | Giải thích được vì sao CaseCo là bên triển khai với FaceCheck, Robotaxi, quảng cáo |

#### Điểm đồng bộ 1 (5 phút)
1. Cả nhóm kiểm tra nhanh kết quả pass của `kiem_bac_eu.py`, `kiem_so_sanh.py`, `kiem_nist.py`.
2. Chốt nhanh cột `vai_caseco` (`U01–U10`) từ `@phamtuan2xx3-alt` và thống nhất 4 nguyên tắc trước khi chia lô Ma trận:
   - Hệ thống chỉ dùng ở VN (`U07`, `U08`, `U09`) → `bac_eu = NGOAI_PHAM_VI`.
   - Hệ thống rủi ro cao CaseCo bán vào EU (ví dụ `U01` DriverFast) → phải có nghĩa vụ **đại diện tại EU**.
   - Hành vi bị cấm (kiểm tra kỹ `U05` MoodCam) → `bac_eu = CAM` và **bắt buộc** `quyet_dinh = DUNG`.
   - Mức `CAO` ở Việt Nam chỉ áp dụng cho hệ thống thuộc danh mục **QĐ 33/2026** và ghi rõ lĩnh vực.

---

### Đợt 2 — Chia lô Ma trận nghĩa vụ (55đ) + Làm song song Capstone

> `ngay-08/ma-tran.csv` có 10 thẻ độc lập nhau (`U01–U10`). Để tránh conflict CSV, **4 thành viên soạn song song 4 lô thẻ** (đủ các cột Bước 2–4: `bac_eu`, `can_cu_eu`, `muc_vn`, `can_cu_vn`, `nghia_vu_eu`, `nghia_vu_vn`, `quyet_dinh`, `dieu_kien`) rồi gửi cho **`@phamtuan2xx3-alt`** ghép vào file duy nhất `ngay-08/ma-tran.csv`. Song song lúc đó, **`@nguyenquangtiep`** làm luôn bảng xếp loại rủi ro Capstone.

| Thành viên | Lô công việc phụ trách | Trọng tâm lưu ý theo `RUBRIC.md` | Đầu ra |
|---|---|---|---|
| **`@BSFactor`** | **Ma trận lô A:** `U01` (DriverFast), `U05` (MoodCam).<br/>**Review chéo:** Kiểm tra toàn bộ cột EU (`bac_eu`, `can_cu_eu`, `nghia_vu_eu`) của cả `U01–U10` sau khi ghép. | - `U01`: bán sang Berlin → cần đại diện tại EU, Phụ lục III tuyển dụng.<br/>- `U05`: camera suy luận cảm xúc nơi làm việc ở Ba Lan → kiểm tra hành vi bị cấm (`CAM` → `DUNG`). | Dòng `U01`, `U05` gửi cho `@phamtuan2xx3-alt` |
| **`@NguyenQuangDao`** | **Ma trận lô B:** `U07` (Định giá động), `U08` (PayLater), `U09` (Robotaxi).<br/>**Review chéo:** Kiểm tra toàn bộ cột VN (`muc_vn`, `can_cu_vn`, `nghia_vu_vn`) của cả `U01–U10` sau khi ghép. | - Cả 3 thẻ chỉ ở VN → `bac_eu = NGOAI_PHAM_VI`.<br/>- `U08` (tín dụng ngân hàng), `U09` (xe tự lái giao thông): dẫn đúng **QĐ 33/2026 + lĩnh vực**.<br/>- `U09`: vai bên triển khai. | Dòng `U07`, `U08`, `U09` gửi cho `@phamtuan2xx3-alt` |
| **`@nguyentung04`** | **Ma trận lô C:** `U02` (SafeScore), `U06` (Phát hiện gian lận).<br/>**Đồng bộ:** Khớp 100% kết luận giữa `ngay-08/tranh-luan.md` và `ngay-08/ma-tran.csv`. | - Khai thác luôn phân tích sâu đã làm ở Đợt 1.<br/>- Cột `dieu_kien` nêu rõ điều kiện kiểm soát/hỏi Pháp chế khớp với giả định trong `tranh-luan.md`. | Dòng `U02`, `U06` gửi cho `@phamtuan2xx3-alt` + cập nhật `ngay-08/tranh-luan.md` |
| **`@phamtuan2xx3-alt`** *(Chủ file `ma-tran.csv`)* | **Ma trận lô D:** `U03` (Chatbot), `U04` (FaceCheck), `U10` (Quảng cáo "tài xế ảo").<br/>**Tích hợp:** Ghép đủ `U01–U10` vào `ngay-08/ma-tran.csv` và chạy `python3 scripts/kiem_ma_tran.py`. | - `U03`, `U10`: nghĩa vụ minh bạch (EU) & mức trung bình/gây nhầm lẫn về AI (VN).<br/>- `U04`: xác thực 1:1 mua từ bên thứ ba (vai bên triển khai).<br/>- Sinh file `ket-qua/ma-tran-nghia-vu.md` và đọc mục *"Hai luật xếp rất khác nhau"*. | `ngay-08/ma-tran.csv`, `ket-qua/ma-tran-nghia-vu.md` |
| **`@nguyenquangtiep`** | **Capstone · Xếp loại rủi ro:** Điền `capstone/khung-ai/xep-loai-rui-ro.csv` cho 7 hệ thống có `la_ai = CO` (`A01`, `A03`, `A05`, `A06`, `A08`, `A10`, `A11`). | - Giả định thị trường: VN + chuẩn bị mở ở **Ba Lan**.<br/>- `owner_tuan_thu` **BẮT BUỘC là chức danh nghiệp vụ** (không phải IT/Data Engineering/phòng ban).<br/>- `nghia_vu_chinh`: 1–5 mã từ `nghia-vu.csv` cách nhau bằng `;`; `han` dạng `YYYY-MM` (vd `2027-09`).<br/>- Tự kiểm: `python3 scripts/kiem_xep_loai.py`. | `capstone/khung-ai/xep-loai-rui-ro.csv` |

#### Điểm đồng bộ 2 (5 phút)
1. Chạy `python3 scripts/kiem_ma_tran.py` và `python3 scripts/kiem_xep_loai.py`.
2. Kiểm tra đối chiếu chéo giữa:
   - `ngay-08/ma-tran.csv` ↔ `ngay-08/tranh-luan.md` (`U02`, `U06`).
   - `ngay-08/ma-tran.csv` ↔ `capstone/khung-ai/xep-loai-rui-ro.csv` (các hệ thống trùng: DriverFast `A10`, SafeScore `A08`, FaceCheck `A11`, Chatbot `A06`, Gian lận `A05`).
3. Soát nhanh **3 lỗi bị trừ điểm ở mọi bài** (xem mục 5 bên dưới).

---

### Đợt 3 — Hoàn thiện Ghi chép, Charter, QA & Nộp bài (Song song 5 người)

| Thành viên | Nhiệm vụ chính | File đầu ra (sở hữu) | Tiêu chí hoàn thành |
|---|---|---|---|
| **`@NguyenQuangDao`** | **Lab 8 · Bước 6 · Ghi chép (5đ):** Hoàn thiện `ngay-08/lab-8.md` (ghi tên nhóm, thành viên, trả lời 3 câu hỏi bằng **ví dụ cụ thể từ `ma-tran.csv`**, viết 1 câu hỏi sang Ngày 9, và ghi nguồn kiểm chứng điều luật nếu có dùng trợ lý AI). | `ngay-08/lab-8.md` | Không còn dấu `…`; cả 3 câu có dẫn ví dụ cụ thể từ ma trận (khác nhau 2 luật, vai FaceCheck/Robotaxi, 1 nghĩa vụ ưu tiên trước 2/12/2027 cho DriverFast) |
| **`@nguyenquangtiep`** | **Capstone · Charter Ngày 8:** Điền mục `## Tuân thủ pháp luật về AI` trong `capstone/van-hanh/charter-v0.md` đủ 5 gạch đầu dòng theo mẫu hướng dẫn, gắn link `capstone/khung-ai/xep-loai-rui-ro.csv`. | `capstone/van-hanh/charter-v0.md` | Xóa dấu `…` ở mục Ngày 8; giữ nguyên dòng `"Điền ở Ngày …"` ở các mục chưa học; số liệu khớp 100% với `xep-loai-rui-ro.csv` |
| **`@nguyentung04`** | **Kiểm chứng điều luật (Legal QA):** Đối chiếu lại toàn bộ số điều/phụ lục/QĐ 33/2026 trong tất cả file CSV & MD với `du-lieu/eu-ai-act-tom-tat.md` và `du-lieu/luat-ai-vn-tom-tat.md` (chống lỗi trợ lý AI bịa số điều).<br/>**Mở rộng (tùy chọn, nếu dư giờ):** Điền `ngay-08/su-co.csv` (`K1–K4`) và chạy `python3 scripts/kiem_su_co.py`. | `ngay-08/su-co.csv` *(tùy chọn)* + báo lỗi điều luật (nếu có) | Mọi căn cứ đều có thật trong 2 bản tóm tắt luật; `su-co.csv` pass `kiem_su_co.py` (nếu làm) |
| **`@phamtuan2xx3-alt`** | **Hoàn thiện `TEAM.md`:** Điền đủ tên nhóm, lớp, bảng phân công, bảng vai 3 chu trình + Lab 8; nhắc cả 5 thành viên gửi phần `INDIVIDUAL` để cập nhật đầy đủ. | `TEAM.md` | Đủ 5 mục `INDIVIDUAL`; trên fork công khai **để trống Họ và tên, MSSV** |
| **`@BSFactor`** *(Release / QA Lead)* | **Tích hợp & Kiểm tra tổng thể:** Merge toàn bộ bài vào `main`, kiểm tra `git diff du-lieu/` rỗng, đảm bảo đã commit `ket-qua/ma-tran-nghia-vu.md`, chạy `python3 -m labkit` và `python3 -m labkit --capstone`, push `main` và gửi link fork cho cả nhóm nộp LMS. | Nhánh `main` trên fork nhóm | `python3 -m labkit` in `Sẵn sàng nộp`; `python3 -m labkit --capstone` đạt; **không mở PR vào repo đề bài** |

---

## 3. Ma trận sở hữu file (Chống xung đột Git)

| File | Người giữ file chính (Owner) | Ghi chú |
|---|---|---|
| `ngay-08/bac-eu.csv` | `@BSFactor` | Đợt 1 |
| `ngay-08/so-sanh.csv` | `@NguyenQuangDao` | Đợt 1 |
| `ngay-08/nist.csv` | `@nguyenquangtiep` | Đợt 1 |
| `ngay-08/tranh-luan.md` | `@nguyentung04` | Đợt 1 + đồng bộ Đợt 2 |
| `ngay-08/ma-tran.csv` | `@phamtuan2xx3-alt` | Ghép 4 lô thẻ từ `@BSFactor`, `@NguyenQuangDao`, `@nguyentung04`, `@phamtuan2xx3-alt` |
| `ket-qua/ma-tran-nghia-vu.md` | `@phamtuan2xx3-alt` | Tự sinh khi chạy `python3 scripts/kiem_ma_tran.py` (phải commit & push) |
| `ngay-08/lab-8.md` | `@NguyenQuangDao` | Đợt 3 |
| `ngay-08/su-co.csv` *(tùy chọn)* | `@nguyentung04` | Đợt 3 (chỉ làm khi xong hết phần tính điểm) |
| `capstone/khung-ai/xep-loai-rui-ro.csv` | `@nguyenquangtiep` | Đợt 2 |
| `capstone/van-hanh/charter-v0.md` | `@nguyenquangtiep` | Đợt 3 (phối hợp `@BSFactor` đồng bộ mục Ngày 2–7 nếu cần) |
| `TEAM.md` | `@phamtuan2xx3-alt` | Cập nhật cuối Đợt 3 (gom mục `INDIVIDUAL` của 5 bạn) |

> **Quy trình Git gợi ý:** Mỗi thành viên làm trên nhánh riêng (ví dụ `day08/<ten-github>`) hoặc chỉ sửa đúng các file mình sở hữu rồi push/merge vào `main` của fork nhóm. Tuyệt đối **không sửa `du-lieu/`** và **không mở Pull Request vào repo đề bài**.

---

## 4. Bảng xoay vai theo quy định (`TEAM.md`)

Gợi ý điền bảng vai trong `TEAM.md` để mỗi người đều luân phiên qua các vai **Người gõ / Người đọc / Người chạy**:

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | `@BSFactor` | `@nguyentung04` | `@phamtuan2xx3-alt` |
| Chu trình 2 · Luật AI Việt Nam | `@NguyenQuangDao` | `@BSFactor` | `@nguyenquangtiep` |
| Chu trình 3 · NIST AI RMF | `@nguyenquangtiep` | `@NguyenQuangDao` | `@nguyentung04` |
| Lab 8 | `@phamtuan2xx3-alt` | `@BSFactor` + `@NguyenQuangDao` | `@nguyentung04` + `@nguyenquangtiep` |

---

## 5. Checklist kiểm tra trước khi nộp (`RUBRIC.md`, `RULES.md`, `SUBMISSION.md`)

### Ba lỗi bị trừ ở mọi bài (phải kiểm tra = 0 vi phạm)
- [ ] **Không** để `owner_tuan_thu` là Data Engineering, IT hay tên một phòng ban — phải là **chức danh nghiệp vụ** cụ thể.
- [ ] **Không** sửa bất kỳ file nào trong `du-lieu/` (`git status` / `git diff du-lieu/` phải sạch).
- [ ] **Không** cho hệ thống bị cấm chạy tiếp — mọi hệ thống xếp `CAM` phải có `quyet_dinh = DUNG`.

### Các lệnh tự kiểm bắt buộc trước khi push `main`
- [ ] `python3 scripts/kiem_bac_eu.py` — không còn `✗`, không còn `!` về căn cứ.
- [ ] `python3 scripts/kiem_so_sanh.py` — không còn `✗`, đã rà hết `!`.
- [ ] `python3 scripts/kiem_nist.py` — in đủ 4 chức năng (`GOVERN`, `MAP`, `MEASURE`, `MANAGE`).
- [ ] `python3 scripts/kiem_ma_tran.py` — không còn `✗`, sinh mới `ket-qua/ma-tran-nghia-vu.md`.
- [ ] `python3 -m labkit` — in **`Sẵn sàng nộp`** (mốc cuối Lab 8).
- [ ] `python3 -m labkit --capstone` — đạt toàn bộ kiểm tra `xep-loai-rui-ro.csv` và mục Ngày 8 trong `charter-v0.md` (mốc Capstone, hạn **23:59 cùng ngày**).

### Việc cá nhân (cả 5 thành viên tự thực hiện, không làm hộ)
- [ ] **2:45–3:00:** Làm **Phiếu ra lớp** cá nhân trên giấy (1 câu, 0/1/2 điểm).
- [ ] **LMS:** Mỗi thành viên tự nộp **link fork chung của nhóm** trên LMS.
- [ ] **Sau buổi học (LMS):** Hoàn thành bài tập cá nhân theo `docs/handouts/21-phieu-ra-lop-va-bai-ve-nha.md`.
