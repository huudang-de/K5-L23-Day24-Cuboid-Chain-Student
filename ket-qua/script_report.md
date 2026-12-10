# Báo cáo Sprint Script · Vòng 1 (Nhóm DTH · Day 24)

- **Người phụ trách (Script lead):** `hungnv0903`
- **Tệp script:** `ket-qua/checks.py` (**7 luật**: 3 luật cơ sở + 4 luật mới)
- **Nguồn đối chiếu:** `ket-qua/audit_log_r1.csv` (20 dòng lỗi) trên 8 snapshot trước lượt sửa (`r1_L1_T`, `r1_L1_K1`, `r1_L2_T`, `r1_L2_K1`, `r1_L3_T`, `r1_L3_K1`, `r1_L4_T`, `r1_L4_K1`), sinh từ `scripts/script_eval.py`.
- **Dữ liệu số đo:** `ket-qua/script_eval_r1.json`, `ket-qua/flags_eval_r1.csv`.

---

## 1. Tổng hợp Recall và Precision tối thiểu (Vòng 1)

| Chỉ số | Giá trị | Tử số / Mẫu số | Ghi chú |
| :--- | ---: | :--- | :--- |
| **Recall tổng thể** | **0,941** | `16 / 17` | Khớp 16 trên 17 dòng audit có `box_id` trong snapshot T/K1 (3 dòng `E5` bỏ sót vật nằm ngoài mẫu vì chưa có hộp). |
| **Precision tối thiểu** | **0,160** | `16 / 100` | Cận dưới: trong 84 cờ `khop_audit=0` có nhiều lỗi thật chưa được ghi audit (ví dụ `L3` và `L4` thiếu ghi lỗi đáy `E1`, `L1` sót hộp ma đè ego). |

### 1.1 Bảng theo mã lỗi (`guideline_v0.md`)

| Mã lỗi | Ý nghĩa | Audit (`mẫu số recall`) | Cờ script (`mẫu số precision`) | Khớp (`tử số`) | Recall | Precision tối thiểu | Giải thích |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| `E1` | Sai đáy `z` | 10 | 59 | 10 | **1,000** (`10/10`) | **0,169** (`10/59`) | Bắt đủ 10/10 ca sai đáy trong audit; 49 cờ còn lại phần lớn ở `L3`, `L4` và các ca lệch `0,25–0,40 m` chưa ghi audit. |
| `E2` | Sai hướng `yaw` | 0 | 10 | 0 | **`null`** (`0/0`) | **0,000** (`0/10`) | `recall = null` do mẫu số audit bằng 0 (nhật ký vòng 1 không có dòng `E2`). |
| `E3` | Kích thước / tâm | 5 | 17 | 5 | **1,000** (`5/5`) | **0,294** (`5/17`) | Bắt đủ 5/5 ca sai kích thước trong audit. |
| `E4` | Hộp ma / rỗng / trùng | 2 | 7 | 1 | **0,500** (`1/2`) | **0,143** (`1/7`) | Bắt được ca hộp ma đè ego `17099` (`L2`); sót ca `17120` (`L2`, hộp nhiễu ở `(3,34; -25,10)` có `83` điểm nên vượt ngưỡng `< 5` điểm của `R_PTS`). |
| `E5` | Bỏ sót vật | 3 *(ngoài mẫu)* | 0 | 0 | — | — | 3 dòng `E5` nằm ở `audit_ngoai_mau` do không tồn tại hộp trong snapshot trước khi K1/K2 thêm mới. |
| `E6` | Sai lớp / `occluded` | 0 | 7 | 0 | **`null`** (`0/0`) | **0,000** (`0/7`) | `recall = null` do mẫu số audit bằng 0 (nhật ký vòng 1 không có dòng `E6`). |

### 1.2 Bảng theo từng luật trong `ket-qua/checks.py`

| Luật | Mã lỗi | Nguồn | Số cờ (`mẫu số`) | Khớp audit (`tử số`) | Precision tối thiểu | Nhận xét hiệu quả |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| `R_DAY` | `E1` | Cơ sở | 59 | 10 | **0,169** (`10/59`) | Bắt tốt nhất các ca đáy lơ lửng/lún đất (`10/10` recall). |
| `R_SIZE` | `E3` | Cơ sở | 17 | 5 | **0,294** (`5/17`) | Precision cao nhất trong các luật (`5/17`), phát hiện thêm nhiều ca sai kích thước ở `L3`, `L4`. |
| `R_EGO_GHOST` | `E4` | **Mới** | 7 | 1 | **0,143** (`1/7`) | Bắt trúng hộp ma đè ego `17099` (`L2`) và phát hiện thêm 3 hộp ma đè ego bị bỏ sót ở `L1` (`39031`, `39046`, `39049`). |
| `R_YAW_PCA` | `E2` | **Mới** | 10 | 0 | **0,000** (`0/10`) | Dễ báo nhầm ở các xe chỉ quét được cạnh đuôi/hình chữ L. |
| `R_CLASS_BOUNDARY` | `E6` | **Mới** | 7 | 0 | **0,000** (`0/7`) | Hay kích hoạt kèm trên xe van cao hoặc hộp đang bị kéo sai kích thước. |
| `R_PTS` | `E4` | Cơ sở | 0 | 0 | **`null`** (`0/0`) | `precision = null` do mẫu số bằng 0 (không có hộp `< 5` điểm trong 8 snapshot vòng 1). |
| `R_OVERLAP` | `E4` | **Mới** | 0 | 0 | **`null`** (`0/0`) | `precision = null` do mẫu số bằng 0 (không có cặp hộp trùng IoU `> 0,30` trong 8 snapshot vòng 1). |

---

## 2. Kết quả soi cờ `khop_audit=0` bằng `scripts/bev_viz.py`

Đã xuất ảnh BEV và góc nhìn ngang vào `ket-qua/bev/` (`16` hình cho `r1_L1_T`, `11` hình cho `r1_L3_T`, không commit ảnh BEV lên fork).

### 2.1 Ba ví dụ cờ bắt đúng (gồm ca khớp audit và ca lỗi thật người kiểm bỏ sót)
1. **`L2 · s01f41 #17099` (`khop_audit=1`) và `L1 · s03f01 #39031` (`khop_audit=0`) — `R_EGO_GHOST` (`E4`):**
   - `17099` có tâm cách gốc `(0, 0)` chỉ `0,42 m`; `39031` cách gốc `0,58 m` (cùng 2 ca tương tự ở `L1` là `39046` cách `0,84 m` và `39049` cách `0,43 m`).
   - Ảnh BEV và góc nhìn ngang của `s03f01 #39031` cho thấy hộp nằm ngay trên nóc xe ego (`z ≈ -0,25 m`, `523` điểm nhiễu nóc xe, phía dưới rỗng trên mặt đường `-1,77 m`). Đây là **lỗi thật bị bỏ sót** qua cả 3 lượt của `L1`.
2. **`L1 · s01f11 #38990` (`khop_audit=1`) — `R_DAY` (`E1`):**
   - Đáy hộp ở `-1,63 m` lún dưới mặt đường `-1,03 m` (`0,60 m` > ngưỡng `0,25 m`), khớp hoàn toàn với nhật ký của K1.
3. **`L3 · s03f24 #3742` (`khop_audit=0`) — `R_SIZE` (`E3`):**
   - Hộp `Pedestrian` có kích thước `0,78 × 1,31 × 1,84 m` (chiều rộng `1,31 m` vượt ngưỡng `1,035 m`). Trên ảnh BEV, cụm điểm người đi bộ nằm gọn một nửa hộp còn nửa hộp còn lại trống, chứng minh đây là **lỗi thật chưa được sửa**.

### 2.2 Hai ví dụ cờ nhầm (False Positive) và nguyên nhân
1. **`L1 · s01f54 #39001` và `L3 · s01f36 #3662` (`khop_audit=0`) — `R_YAW_PCA` (`E2`):**
   - Trên ảnh BEV của cả hai hộp, LiDAR chỉ quét được **một cạnh ngang ở đuôi xe** (cụm điểm hình chữ L lệch về cạnh rộng `w`), khiến trục chính PCA 2D xoay gần `90°` theo cản sau dù hộp đã đặt đúng hướng chạy trên đường.
2. **`L1 · s01f54 #39012` (`khop_audit=0` ở `E6`) và `L3 · s03f24 #3742` (`khop_audit=0` ở `E6`) — `R_CLASS_BOUNDARY` (`E6`):**
   - `#39012` (`h = 2,72 m`) đã được xác minh qua camera trong `audit_log_r1.csv` dòng 10 là xe van trần cao (`Car`), không phải `Truck`.
   - `#3742` là `Pedestrian` đúng lớp, chỉ bị kéo rộng thành `w = 1,31 m` nên kích hoạt nhầm luật ranh giới lớp.

### 2.3 Ca bị sót bởi script & luật chưa có ca thật trong dữ liệu
- **Ca sót `1/17` (`L2 · s02f09 #17120`, `E4`):** hộp nhiễu ngoài thân xe ego tại `(3,34; -25,10)` chứa `83` điểm cây/bụi nên `R_PTS` (`< 5` điểm) và `R_EGO_GHOST` (`< 1,5 m`) không bắt được `E4` (tuy nhiên `R_DAY` vẫn gắn cờ `E1` do đáy lệch `+0,31 m`).
- **Luật `R_OVERLAP` và `R_PTS` (`0/0`):** trong bộ snapshot Vòng 1 thực tế không có cặp cuboid nào chồng lấn `IoU > 0,30` hay hộp nào `< 5` điểm. Trên ca tự tạo kiểm thử độc lập (hai hộp `Car` `4,5 × 1,9 m` đặt lệch tâm `0,5 m` trên nền điểm rỗng), `BEV-IoU = 0,800`, cả `R_OVERLAP` và `R_PTS` đều gắn cờ `['E4']` đúng kỳ vọng (tách riêng ngoài số đo chính).

---

## 3. Hướng chỉnh sửa cho Vòng 2 (T6)
1. **Xóa 3 hộp ma đè ego ở `L1`** (`39031`, `39046`, `39049`) và **sửa các ca `E1`/`E3` thật ở `L3`**, đặc biệt `#3742` (`w = 1,31 m`).
2. **Tinh chỉnh `checks.py` trước cổng QC Vòng 2** (khi có `guideline_v1.md` / đơn đổi yêu cầu phút 145): tắt hoặc siết điều kiện mật độ hai đầu xe cho `R_YAW_PCA` để giảm cờ nhầm do che khuất chỉ thấy đuôi xe, và cập nhật ngưỡng `R_SIZE` / phạm vi theo đơn đổi yêu cầu của Coach.
