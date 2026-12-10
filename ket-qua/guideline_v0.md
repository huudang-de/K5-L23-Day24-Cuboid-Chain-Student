# Guideline v0 · Nhóm DTH (Day 24)

Tài liệu áp dụng cho vòng 1 (24 frame, 5 lớp: `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`; trong tầm kiểm soát 50 m).

## 1. Năm quy tắc đo được (Rule ID)

| Rule ID | Tiêu chí | Ngưỡng / Cách đo | Mã lỗi nếu vi phạm |
| :--- | :--- | :--- | :--- |
| **R1** | **Đáy hộp chạm mặt đường** | Sai lệch đáy hộp so với mặt đường (`ground_z`) ≤ `0,20 m` (kiểm ở góc nhìn Side). | `E1` (Lơ lửng / lún đất) |
| **R2** | **Hướng đầu (`yaw`) đúng** | Mũi tên hướng đầu khớp hướng chuyển động / đèn pha trên camera; lệch ≤ `30°` (ngược đầu > `90°` là lỗi nặng). | `E2` (Sai hướng / ngược đầu) |
| **R3** | **Kích thước & tâm khít thân vật** | Sai lệch từng chiều (`l`, `w`, `h`) ≤ `15%` so với cụm điểm + dải chuẩn; tâm khớp thân vật (BEV-IoU ≥ `0,70`). | `E3` (Lệch kích thước / tâm) |
| **R4** | **Độ phủ điểm & vật bị bỏ sót** | Mọi vật thuộc 5 lớp trong 50 m có ≥ `5` điểm LiDAR (hoặc thấy rõ trên camera) đều phải có cuboid; không gán hộp rỗng `< 3` điểm. | `E4` (Hộp rỗng / nhiễu), `E5` (Bỏ sót vật) |
| **R5** | **Đúng lớp & thuộc tính che khuất** | Đúng 1 trong 5 lớp chuẩn; cập nhật `occluded` (`0`/`1`/`2`) theo mức che khuất trên camera và điểm LiDAR. | `E6` (Sai lớp / sai occluded) |

## 2. Dải kích thước tham chiếu (mét: dài `l`, rộng `w`, cao `h`)

- **Car:** `l` 3,8–5,3 · `w` 1,7–2,1 · `h` 1,4–2,1
- **Truck:** `l` 2,0–16,0 · `w` 1,5–2,6 · `h` 0,8–4,1
- **Bus:** `l` 10,0–18,5 · `w` 2,5–3,1 · `h` 3,0–3,5
- **Cyclist:** `l` 1,6–3,5 · `w` 0,5–1,5 · `h` 1,4–2,0
- **Pedestrian:** `l` 0,3–0,9 · `w` 0,3–0,9 · `h` 0,9–1,95

## 3. Quy trình chuyền lượt & lưu bằng chứng

1. Dùng cuboid **Shape** trên CVAT 3D; chỉ giữ, sửa, thêm hoặc xóa khi có bằng chứng LiDAR/camera.
2. Xuất snapshot CSV ngay sau khi lưu ở mỗi lượt (`T`, `K1`, `K2`) trước khi chuyền máy.
3. Mọi ca sửa/thêm/xóa đều ghi vào `audit_log_r1.csv` kèm `Rule ID`, mã lỗi (`E1`–`E6`), mức độ và bằng chứng quan sát. Ca mơ hồ ghi bằng chứng và chuyển phân xử ở T4–T5.
