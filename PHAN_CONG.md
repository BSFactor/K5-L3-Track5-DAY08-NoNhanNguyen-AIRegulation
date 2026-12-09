# Kế Hoạch Phân Công Song Song (3 Thành Viên) · Track 5 · Ngày 8 (AI Regulation)

- **Nhóm:** NoNhanNguyen (`K5-L3-Track5-DAY08-NoNhanNguyen-AIRegulation`)
- **Thành viên (3 người, theo `TEAM.md`):**
  1. `@BSFactor` — Nguyễn Nam Khánh (`2A202603871`)
  2. `@phamtuan2xx3-alt` — Phạm Quang Tuấn (`2A202603824`)
  3. `@nguyenquangtiep` — Nguyễn Quang Tiệp (`2A202603946`)
- **Nguyên tắc phân công:** Tối đa hóa làm việc **song song trên 3 luồng độc lập** qua **3 đợt (Wave)**, mỗi file chỉ có **1 người giữ file chính** để tránh xung đột Git (`merge conflict`), có **2 điểm đồng bộ (Sync)** ngắn để thống nhất lập luận trước khi ghép bài và chạy kiểm tra cuối.

---

## 1. Sơ đồ luồng làm việc song song (3 người · 3 đợt)

```mermaid
flowchart LR
    subgraph P0["Chuẩn bị (0:00–0:10)"]
        S0["Cả 3 người: pull main,<br/>chạy check_setup.py, đọc nhanh 2 bản tóm tắt luật"]
    end

    subgraph W1["Đợt 1 · Song song 3 luồng độc lập (0:10–0:50)"]
        W1A["@BSFactor<br/>Chu trình 1: bac-eu.csv (10đ, đã xong)<br/>+ Ca biên: tranh-luan.md (10đ, U02 & U06)"]
        W1B["@phamtuan2xx3-alt<br/>Chu trình 2: so-sanh.csv (10đ)<br/>+ Bước 1 vai_caseco (U01–U10)"]
        W1C["@nguyenquangtiep<br/>Chu trình 3: nist.csv (10đ)<br/>+ Chuẩn bị Capstone danh-muc-ai.csv"]
    end

    SYNC1{"Sync 1 (5 phút)<br/>Chốt 3 chu trình &<br/>quy tắc chung EU/VN"}

    subgraph W2["Đợt 2 · Chia 3 lô Ma trận 55đ + Capstone song song (0:55–1:55)"]
        W2A["@BSFactor<br/>Ma trận lô A: U01 (xong), U05 (xong),<br/>U02, U06 + Review toàn bộ cột EU"]
        W2B["@phamtuan2xx3-alt<br/>Ma trận lô B: U03, U04, U10<br/>+ Ghép ma-tran.csv & chạy kiem_ma_tran.py"]
        W2C["@nguyenquangtiep<br/>Ma trận lô C: U07, U08, U09 (chỉ VN)<br/>+ Capstone: xep-loai-rui-ro.csv"]
    end

    SYNC2{"Sync 2 (5 phút)<br/>Chạy kiem_ma_tran.py & kiem_xep_loai.py,<br/>soát 3 lỗi chí mạng"}

    subgraph W3["Đợt 3 · Hoàn thiện, QA & Nộp bài (2:00–2:45)"]
        W3A["@BSFactor<br/>Soát căn cứ điều luật, merge main,<br/>chạy labkit (+ tùy chọn su-co.csv)"]
        W3B["@phamtuan2xx3-alt<br/>ngay-08/lab-8.md (5đ)<br/>+ Hoàn thiện TEAM.md"]
        W3C["@nguyenquangtiep<br/>charter-v0.md (mục Ngày 8)<br/>+ Review toàn bộ cột VN"]
    end

    P0 --> W1 --> SYNC1 --> W2 --> SYNC2 --> W3
```

---

## 2. Chi tiết phân công từng đợt

### Chuẩn bị chung (cả 3 thành viên · 10 phút đầu)
- Pull nhánh `main` của fork nhóm, chạy `python3 check_setup.py` (Windows PowerShell: `$env:PYTHONUTF8 = "1"; py check_setup.py`) đến khi thấy `Sẵn sàng`.
- Phân công đọc sâu nguồn trong `du-lieu/` (**tuyệt đối không sửa bất kỳ file nào trong `du-lieu/`**):
  - `@BSFactor`: đọc sâu `du-lieu/eu-ai-act-tom-tat.md`.
  - `@phamtuan2xx3-alt`: đọc sâu `du-lieu/nghia-vu.csv` và `du-lieu/the-tinh-huong.csv`.
  - `@nguyenquangtiep`: đọc sâu `du-lieu/luat-ai-vn-tom-tat.md` (nhất là danh mục QĐ 33/2026).

---

### Đợt 1 — 3 luồng độc lập hoàn toàn (0 xung đột file)

> Cả 3 Chu trình và khung Ca biên / Vai đều độc lập về file, có thể chạy **cùng lúc**.

| Thành viên | Nhiệm vụ chính | File đầu vào | File đầu ra (sở hữu) | Lệnh tự kiểm / Trạng thái |
|---|---|---|---|---|
| **`@BSFactor`** | 1. **Chu trình 1 · EU AI Act (10đ):** Xếp bậc và căn cứ `E1–E6`. *(Đã hoàn thành & pass 0 lỗi, 0 cảnh báo)*<br/>2. **Lab 8 · Bước 5 · Hai ca biên (10đ):** Viết lập luận 2 phía (xếp CAO vs không xếp CAO theo EU AI Act), kết luận nêu rõ giả định và câu hỏi cụ thể cho Pháp chế với `U02` (SafeScore) và `U06` (Phát hiện gian lận). Xóa mọi dấu `…`. | `du-lieu/tinh-huong-eu.csv`, `du-lieu/the-tinh-huong.csv`, `du-lieu/eu-ai-act-tom-tat.md` | `ngay-08/bac-eu.csv`, `ngay-08/tranh-luan.md` | `python3 scripts/kiem_bac_eu.py` *(đã đạt)*; soát tiêu chí Ca biên trong `RUBRIC.md` |
| **`@phamtuan2xx3-alt`** | 1. **Chu trình 2 · Luật AI Việt Nam (10đ):** Xếp bậc EU, mức VN, vai (`CA_HAI`) và mã nghĩa vụ cho `S1–S3`.<br/>2. **Lab 8 · Bước 1 · Vai CaseCo (10đ):** Xác định nháp `vai_caseco` cho `U01–U10` (chú ý CaseCo là **bên triển khai** với FaceCheck `U04`, Robotaxi `U09`, Quảng cáo `U10`) để cả nhóm thống nhất ở Sync 1. | `du-lieu/he-thong-so-sanh.csv`, `du-lieu/the-tinh-huong.csv`, `du-lieu/nghia-vu.csv`, 2 bản tóm tắt luật | `ngay-08/so-sanh.csv`, danh sách `vai_caseco` (`U01–U10`) | `python3 scripts/kiem_so_sanh.py` (không còn `✗`, đã rà hết `!`) |
| **`@nguyenquangtiep`** | 1. **Chu trình 3 · NIST AI RMF (10đ):** Xếp `N1–N8` vào 4 chức năng (`GOVERN`, `MAP`, `MEASURE`, `MANAGE`) kèm lý do 1 câu.<br/>2. **Chuẩn bị Capstone:** Kiểm tra có cần chép `danh-muc-ai.csv` và mục Ngày 2–7 của `charter-v0.md` từ fork Ngày 7 không (nếu dùng bản tham khảo sẵn có thì giữ nguyên 7 hệ thống `la_ai = CO`). | `du-lieu/hoat-dong-nist.csv`, `capstone/khung-ai/README.md`, `capstone/khung-ai/danh-muc-ai.csv` | `ngay-08/nist.csv` | `python3 scripts/kiem_nist.py` (in đủ 4 chức năng) |

#### Điểm đồng bộ 1 (5 phút)
1. Kiểm tra pass đủ 3 script Chu trình: `kiem_bac_eu.py`, `kiem_so_sanh.py`, `kiem_nist.py`.
2. Chốt cột `vai_caseco` cho `U01–U10` và thống nhất 4 nguyên tắc trước khi làm Ma trận:
   - Hệ thống chỉ dùng ở VN (`U07`, `U08`, `U09`) → `bac_eu = NGOAI_PHAM_VI`.
   - Hệ thống rủi ro cao CaseCo bán vào EU (`U01` DriverFast) → phải có `EU-AR` (đại diện tại EU).
   - Hành vi bị cấm (`U05` MoodCam) → `bac_eu = CAM` và **bắt buộc** `quyet_dinh = DUNG`.
   - Mức `CAO` ở VN chỉ áp dụng cho hệ thống thuộc danh mục **QĐ 33/2026** và phải ghi rõ lĩnh vực.

---

### Đợt 2 — Chia 3 lô Ma trận nghĩa vụ (55đ) + Làm song song Capstone

> `ngay-08/ma-tran.csv` có 10 thẻ độc lập nhau (`U01–U10`). Mỗi người làm trọn gói Bước 1–4 cho lô thẻ của mình rồi **`@phamtuan2xx3-alt`** ghép vào file duy nhất `ngay-08/ma-tran.csv` để tránh xung đột CSV.

| Thành viên | Lô công việc phụ trách | Trọng tâm lưu ý theo `RUBRIC.md` | Đầu ra |
|---|---|---|---|
| **`@BSFactor`** | **Ma trận lô A (4 thẻ):** `U01` (DriverFast — *đã xong*), `U05` (MoodCam — *đã xong*), **`U02` (SafeScore)**, **`U06` (Phát hiện gian lận)**.<br/>**Review chéo:** Kiểm tra toàn bộ cột EU (`bac_eu`, `can_cu_eu`, `nghia_vu_eu`) của cả 10 thẻ sau khi ghép. | - `U01`, `U05` đã điền và pass script.<br/>- `U02`, `U06` khớp 100% lập luận & giả định trong `ngay-08/tranh-luan.md`; ghi rõ `dieu_kien` kiểm soát / hỏi Pháp chế. | Dòng `U01, U02, U05, U06` gửi cho `@phamtuan2xx3-alt` |
| **`@phamtuan2xx3-alt`** *(Chủ file `ma-tran.csv`)* | **Ma trận lô B (3 thẻ):** **`U03` (Chatbot hỗ trợ khách)**, **`U04` (FaceCheck)**, **`U10` (Quảng cáo "tài xế ảo")**.<br/>**Tích hợp:** Ghép đủ `U01–U10` vào `ngay-08/ma-tran.csv`, chạy `python3 scripts/kiem_ma_tran.py`, đọc mục *"Hai luật xếp rất khác nhau"*. | - `U03`, `U10`: minh bạch theo Điều 50 EU (`EU-T50-*`) & mức `TRUNG_BINH` ở VN (`VN-MB`).<br/>- `U04`: xác minh khuôn mặt 1:1 mua của bên thứ ba → `vai_caseco = BEN_TRIEN_KHAI`, không phải nhận dạng sinh trắc từ xa Phụ lục III điểm 1(a). | `ngay-08/ma-tran.csv`, `ket-qua/ma-tran-nghia-vu.md` |
| **`@nguyenquangtiep`** | **Ma trận lô C (3 thẻ chỉ ở VN):** **`U07` (Định giá động)**, **`U08` (PayLater)**, **`U09` (Robotaxi)**.<br/>**Capstone phần 1:** Điền `capstone/khung-ai/xep-loai-rui-ro.csv` cho 7 hệ thống có `la_ai = CO` (`A01, A03, A05, A06, A08, A10, A11`). | - `U07–U09` chỉ dùng ở VN → `bac_eu = NGOAI_PHAM_VI`; `U08` (ngân hàng) & `U09` (giao thông) dẫn đúng **QĐ 33/2026 + lĩnh vực**; `U09` là `BEN_TRIEN_KHAI`.<br/>- Trong `xep-loai-rui-ro.csv`: giả định CaseCo mở sang **Ba Lan**, `owner_tuan_thu` **BẮT BUỘC là chức danh nghiệp vụ** (không phải IT/Data Engineering), `han` dạng `YYYY-MM`.<br/>- Tự kiểm: `python3 scripts/kiem_xep_loai.py`. | Dòng `U07, U08, U09` gửi cho `@phamtuan2xx3-alt`; `capstone/khung-ai/xep-loai-rui-ro.csv` |

#### Điểm đồng bộ 2 (5 phút)
1. Chạy `python3 scripts/kiem_ma_tran.py` và `python3 scripts/kiem_xep_loai.py`.
2. Đối chiếu nhất quán giữa `ma-tran.csv` ↔ `tranh-luan.md` (`U02`, `U06`) và `ma-tran.csv` ↔ `xep-loai-rui-ro.csv` (`A05, A06, A08, A10, A11`).
3. Soát **3 lỗi chí mạng** ở mục 5 bên dưới.

---

### Đợt 3 — Hoàn thiện Ghi chép, Charter, QA & Nộp bài (Song song 3 người)

| Thành viên | Nhiệm vụ chính | File đầu ra (sở hữu) | Tiêu chí hoàn thành |
|---|---|---|---|
| **`@phamtuan2xx3-alt`** | 1. **Lab 8 · Bước 6 · Ghi chép (5đ):** Hoàn thiện `ngay-08/lab-8.md` (tên nhóm, 3 thành viên có mặt, trả lời đủ 3 câu hỏi bằng **ví dụ cụ thể từ `ma-tran.csv`**, viết 1 câu hỏi mang sang Ngày 9, ghi nguồn kiểm chứng điều luật nếu có dùng trợ lý AI).<br/>2. **Hoàn thiện `TEAM.md`:** Điền tên nhóm/lớp và gom đủ 3 mục `INDIVIDUAL`. | `ngay-08/lab-8.md`, `TEAM.md` | Không còn dấu `…`; cả 3 câu trong `lab-8.md` có ví dụ cụ thể từ ma trận; đủ 3 mục `INDIVIDUAL` |
| **`@nguyenquangtiep`** | 1. **Capstone phần 2 · Charter Ngày 8:** Điền mục `## Tuân thủ pháp luật về AI` trong `capstone/van-hanh/charter-v0.md` đủ 5 gạch đầu dòng theo hướng dẫn, link `capstone/khung-ai/xep-loai-rui-ro.csv`.<br/>2. **Review chéo cột VN:** Soát toàn bộ `muc_vn`, `can_cu_vn`, `nghia_vu_vn` trong `ma-tran.csv` và `xep-loai-rui-ro.csv`. | `capstone/van-hanh/charter-v0.md` | Xóa dấu `…` ở mục Ngày 8; giữ nguyên `"Điền ở Ngày …"` ở các mục chưa học; số liệu khớp `xep-loai-rui-ro.csv` |
| **`@BSFactor`** *(Release / QA Lead)* | 1. **Soát điều luật (Legal QA):** Kiểm tra lại mọi số điều/phụ lục/QĐ 33/2026 trong tất cả file với 2 bản tóm tắt trong `du-lieu/`.<br/>2. **Tích hợp & Nộp bài:** Merge tất cả vào nhánh `main`, kiểm tra `git diff du-lieu/` rỗng, đảm bảo có `ket-qua/ma-tran-nghia-vu.md`, chạy `python3 -m labkit` và `python3 -m labkit --capstone`, đẩy lên fork và gửi link cho cả 3 bạn nộp LMS.<br/>3. **Mở rộng (tùy chọn, nếu dư giờ):** Làm `ngay-08/su-co.csv` (`K1–K4`) và chạy `python3 scripts/kiem_su_co.py`. | Nhánh `main` trên fork nhóm (`ngay-08/su-co.csv` tùy chọn) | `python3 -m labkit` in `Sẵn sàng nộp`; `python3 -m labkit --capstone` đạt; **không mở PR vào repo đề bài** |

---

## 3. Ma trận sở hữu file (Chống xung đột Git)

| File | Người giữ file chính (Owner) | Ghi chú |
|---|---|---|
| `ngay-08/bac-eu.csv` | `@BSFactor` | Đợt 1 *(đã hoàn thành)* |
| `ngay-08/tranh-luan.md` | `@BSFactor` | Đợt 1 + đồng bộ Đợt 2 với `U02, U06` |
| `ngay-08/su-co.csv` *(tùy chọn)* | `@BSFactor` | Đợt 3 (chỉ làm khi xong hết phần tính điểm) |
| `ngay-08/so-sanh.csv` | `@phamtuan2xx3-alt` | Đợt 1 |
| `ngay-08/ma-tran.csv` | `@phamtuan2xx3-alt` | Ghép 3 lô thẻ (`BSFactor`: U01,02,05,06 · `phamtuan2xx3-alt`: U03,04,10 · `nguyenquangtiep`: U07,08,09) |
| `ket-qua/ma-tran-nghia-vu.md` | `@phamtuan2xx3-alt` | Tự sinh khi chạy `python3 scripts/kiem_ma_tran.py` (phải commit & push) |
| `ngay-08/lab-8.md` | `@phamtuan2xx3-alt` | Đợt 3 |
| `TEAM.md` | `@phamtuan2xx3-alt` | Gom 3 mục `INDIVIDUAL` ở Đợt 3 |
| `ngay-08/nist.csv` | `@nguyenquangtiep` | Đợt 1 |
| `capstone/khung-ai/xep-loai-rui-ro.csv` | `@nguyenquangtiep` | Đợt 2 |
| `capstone/van-hanh/charter-v0.md` | `@nguyenquangtiep` | Đợt 3 (đồng bộ mục Ngày 2–7 từ fork Ngày 7 nếu có) |

> **Quy trình Git gợi ý:** Mỗi bạn làm trên nhánh riêng (vd `day08/bsfactor`, `day08/tuan`, `day08/tiep`) hoặc chỉ sửa đúng các file mình sở hữu rồi merge vào `main` của fork nhóm. Tuyệt đối **không sửa `du-lieu/`** và **không mở Pull Request vào repo đề bài**.

---

## 4. Bảng xoay vai theo quy định (`TEAM.md`)

Nhóm 3 người khớp đúng 3 vai **Người gõ / Người đọc / Người chạy**, xoay vòng sau mỗi chu trình:

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | `BSFactor` | `phamtuan2xx3-alt` | `nguyenquangtiep` |
| Chu trình 2 · Luật AI Việt Nam | `phamtuan2xx3-alt` | `nguyenquangtiep` | `BSFactor` |
| Chu trình 3 · NIST AI RMF | `nguyenquangtiep` | `BSFactor` | `phamtuan2xx3-alt` |
| Lab 8 | `phamtuan2xx3-alt` | `BSFactor` | `nguyenquangtiep` |

---

## 5. Checklist kiểm tra trước khi nộp (`RUBRIC.md`, `RULES.md`, `SUBMISSION.md`)

### Ba lỗi bị trừ ở mọi bài (phải kiểm tra = 0 vi phạm)
- [ ] **Không** để `owner_tuan_thu` là Data Engineering, IT hay tên một phòng ban — phải là **chức danh nghiệp vụ** cụ thể.
- [ ] **Không** sửa bất kỳ file nào trong `du-lieu/` (`git diff du-lieu/` phải rỗng).
- [ ] **Không** cho hệ thống bị cấm chạy tiếp — mọi hệ thống xếp `CAM` phải có `quyet_dinh = DUNG`.

### Các lệnh tự kiểm bắt buộc trước khi push `main`
- [ ] `python3 scripts/kiem_bac_eu.py` — không còn `✗`, không còn `!` về căn cứ *(đã pass)*.
- [ ] `python3 scripts/kiem_so_sanh.py` — không còn `✗`, đã rà hết `!`.
- [ ] `python3 scripts/kiem_nist.py` — in đủ 4 chức năng (`GOVERN`, `MAP`, `MEASURE`, `MANAGE`).
- [ ] `python3 scripts/kiem_ma_tran.py` — không còn `✗`, sinh mới `ket-qua/ma-tran-nghia-vu.md`.
- [ ] `python3 -m labkit` — in **`Sẵn sàng nộp`** (mốc cuối Lab 8).
- [ ] `python3 -m labkit --capstone` — đạt kiểm tra `xep-loai-rui-ro.csv` và mục Ngày 8 trong `charter-v0.md` (hạn **23:59 cùng ngày**).

### Việc cá nhân (cả 3 thành viên tự thực hiện)
- [ ] **2:45–3:00:** Làm **Phiếu ra lớp** cá nhân trên giấy (1 câu, 0/1/2 điểm).
- [ ] **LMS:** Mỗi thành viên tự nộp **link fork chung của nhóm** trên LMS.
- [ ] **Sau buổi học (LMS):** Hoàn thành bài tập cá nhân theo `docs/handouts/21-phieu-ra-lop-va-bai-ve-nha.md`.
