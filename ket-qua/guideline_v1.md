# Guideline v1 · Nhóm DTH (Day 24)

Tài liệu cập nhật áp dụng cho **Vòng 2 (T6)** và **bản nhãn khóa v1** (24 frame, 5 lớp: `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`; tầm kiểm soát 50 m).

## 1. Changelog từ v0 → v1

| Mã đề xuất | Mục sửa | Nội dung thay đổi | Căn cứ |
| :--- | :--- | :--- | :--- |
| **`CR-01`** | `R4` (Hộp ma / rỗng) | Cấm tuyệt đối cuboid đặt đè lên xe ego (tâm cách gốc `(0, 0)` `< 1,5 m`, `z` nằm trên nóc xe). | `R_EGO_GHOST` bắt trúng `L2 #17099` và phát hiện 3 hộp ma bị sót ở `L1` (`#39031`, `#39046`, `#39049`). |
| **`CR-02`** | `R3` (Kích thước Car) | Xe van trần cao đã xác minh trên camera được giữ nhãn `Car` tới `h ≤ 2,75 m` (ghi chú xác minh trong audit). | `L1 s01f54 #39012` (`h = 2,72 m`) là xe van thật bị `R_SIZE` báo nhầm. |
| **`CR-03`** | Quy trình cổng QC & `R2` | Bắt buộc chạy `ket-qua/checks.py` trước khi chuyền máy ở mỗi lượt Vòng 2; tinh chỉnh `R_YAW_PCA` chỉ gắn cờ khi đủ điểm hai cạnh. | `10/10` cờ `R_YAW_PCA` ở Vòng 1 là cờ nhầm do che khuất cạnh đuôi; `49` cờ `R_DAY` chưa được ghi nhận ở `L3`/`L4`. |

## 2. Năm quy tắc đo được (Rule ID)

| Rule ID | Tiêu chí | Ngưỡng / Cách đo | Mã lỗi nếu vi phạm |
| :--- | :--- | :--- | :--- |
| **R1** | **Đáy hộp chạm mặt đường** | Sai lệch đáy hộp so với mặt đường (`ground_z`) ≤ `0,20 m` (kiểm ở góc nhìn Side). | `E1` (Lơ lửng / lún đất) |
| **R2** | **Hướng đầu (`yaw`) đúng** | Mũi tên hướng đầu khớp hướng chuyển động / đèn pha trên camera; lệch ≤ `30°` (ngược đầu > `90°` là lỗi nặng). | `E2` (Sai hướng / ngược đầu) |
| **R3** | **Kích thước & tâm khít thân vật** | Sai lệch từng chiều (`l`, `w`, `h`) ≤ `15%` so với dải chuẩn (riêng `Car` dạng van cao được phép `h ≤ 2,75 m` khi có bằng chứng camera per `CR-02`); BEV-IoU ≥ `0,70`. | `E3` (Lệch kích thước / tâm) |
| **R4** | **Độ phủ điểm, hộp ma ego & bỏ sót** | Mọi vật trong 50 m có ≥ `5` điểm (hoặc thấy rõ trên camera) đều phải có cuboid; cấm hộp `< 3` điểm và **cấm hộp ma đè ego** `< 1,5 m` quanh `(0, 0)` per `CR-01`. | `E4` (Hộp ma / rỗng / ego), `E5` (Bỏ sót vật) |
| **R5** | **Đúng lớp & thuộc tính che khuất** | Đúng 1 trong 5 lớp chuẩn; cập nhật `occluded` (`0`/`1`/`2`) theo camera và điểm LiDAR. | `E6` (Sai lớp / sai occluded) |

## 3. Cổng QC bắt buộc ở Vòng 2 (`CR-03`)

1. Sau khi lưu trên CVAT ở mỗi lượt (`T`, `K1`, `K2`), tác giả/người kiểm **xuất snapshot và chạy `ket-qua/checks.py`** trước khi chuyền máy.
2. Ghi nhận số cờ, các cờ đã xử lý và lý do giữ lại (nếu là cờ nhầm đã xác minh) vào `ket-qua/audit_log_r2.csv`.
3. Đổi chỗ K1 và K2 theo `ket-qua/schedule_r2.csv`, giữ nguyên tác giả và bộ 6 frame của từng phần việc.
