# Báo cáo điểm yếu Vòng 1 & Mục tiêu Vòng 2 (`member_report_v0.md`)

- **Nhóm:** DTH (`L2B`) · **Nguồn số liệu:** `ket-qua/audit_report_r1.json`, `ket-qua/script_report.md`, `ket-qua/snapshots/r1_*`

## 1. Tổng hợp điểm yếu Vòng 1 (có số liệu)

| Thành viên | Vai T (phần) | Số hộp T | Lỗi tác giả (audit) | Mật độ lỗi T | Lỗi còn tồn sau K1 | Điểm yếu chính phát hiện ở Vòng 1 |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| `huudang-de` | `L1` | 72 | 8 (`6 E1`, `2 E3`) | **1,11 / 10 hộp** | 2 (`E5` ở `L4`) | Nhiều hộp đáy lệch mặt đường (`E1`) và sót **3 hộp ma đè xe ego** (`#39031`, `#39046`, `#39049`) bị `R_EGO_GHOST` phát hiện; khi làm K1 cho `L4` còn sót `2 E5`. |
| `hungvu208` | `L2` | 53 | 6 (`4 E1`, `1 E3`, `1 E5`) | **1,13 / 10 hộp** | 4 (`3 E1`, `1 E3` ở `L1`) | Lỗi đáy `E1` chiếm 4/6 lỗi tác giả; khi làm K1 cho `L1` bỏ sót 4 ca (`3 E1`, `1 E3`) để K2 phải sửa lại. |
| `hungnv0903` | `L3` | 61 | 0 *(thiếu ghi audit)* | **—** | 1 (`E5` ở `L2`) | Chưa ghi đầy đủ lỗi `E1`/`E3` của `L3` vào `audit_log_r1.csv`; `checks.py` phát hiện ca `Pedestrian` `#3742` (`w = 1,31 m`) và nhiều ca `E1` chưa sửa. |
| `Tuan-Bach` | `L4` | 33 | 3 (`1 E3`, `2 E5`) | **0,91 / 10 hộp** | 0 | Còn bỏ sót vật ở tầm trung (`2 E5`) và chưa ghi nhận hết các ca `E1` nhẹ do `R_DAY` báo ở `L4`. |

## 2. Hành động khắc phục & Mục tiêu cải thiện Vòng 2

Mỗi thành viên chốt **1 chỉ số và mục tiêu cụ thể** (đo lại trên cùng định nghĩa/đơn vị ở `member_report_v1.md`):

| Thành viên | Chỉ số theo dõi | Giá trị Vòng 1 | Mục tiêu Vòng 2 | Hành động đo được ở Vòng 2 |
| :--- | :--- | ---: | ---: | :--- |
| `huudang-de` | Mật độ lỗi tác giả (`L1`) | `1,11` lỗi / 10 hộp (`8/72`) | **≤ `0,28`** lỗi / 10 hộp (`≤ 2` lỗi) | Xóa sạch 3 hộp ma đè ego (`#39031`, `#39046`, `#39049`) và chạy `checks.py` trước khi chuyền K1. |
| `hungvu208` | Mật độ lỗi tác giả (`L2`) | `1,13` lỗi / 10 hộp (`6/53`) | **≤ `0,38`** lỗi / 10 hộp (`≤ 2` lỗi) | Kiểm tra đáy `z` ở góc nhìn Side cho toàn bộ xe đỗ trước khi lưu; giảm lỗi sót K1 từ `4` xuống `≤ 1`. |
| `hungnv0903` | Số cờ lỗi thật `E1`/`E3` tồn đọng trên `L3` (từ `checks.py`) | `11` cờ trên `r1_L3_T` (gồm `#3742`) | **≤ `2`** cờ tồn đọng | Sửa triệt để `#3742` (`Pedestrian`) và các ca `E1` thật trên `L3`, ghi đủ bằng chứng vào `audit_log_r2.csv`. |
| `Tuan-Bach` | Mật độ lỗi tác giả (`L4`) | `0,91` lỗi / 10 hộp (`3/33`) | **≤ `0,30`** lỗi / 10 hộp (`≤ 1` lỗi) | Quét lại camera từng frame ở `L4` để không sót `E5` và chạy cổng QC `checks.py` trước khi chuyền. |
