# Báo cáo cải thiện Vòng 2 (member_report_v1.md)

- **Nhóm:** DTH (L2B)
- **Nguồn:** `audit_report_r1.json`, `audit_report_r2.json`, `script_eval_r1.json`, `script_eval_r2.json`, `flags_eval_r1.csv`, `flags_eval_r2.csv` và các snapshot T của hai vòng.
- **Cách tính:** Mật độ lỗi tác giả = số lỗi audit ghi cho snapshot T chia số cuboid trong snapshot T, nhân 10. Với L3, chỉ số đã chốt là số cuboid duy nhất bị `checks.py` gắn cờ trên `r*_L3_T.csv`. Mức đạt mục tiêu tính theo công thức trong `RUBRIC.md`, giới hạn trong khoảng 0–100%.

## 1. So sánh mục tiêu và kết quả từng thành viên

| Thành viên | Chỉ số đã chốt | Vòng 1 | Mục tiêu V2 | Vòng 2 | Mức đạt mục tiêu |
| :--- | :--- | ---: | ---: | ---: | ---: |
| `huudang-de` (L1) | Lỗi tác giả / 10 cuboid | 1,111 (8/72) | ≤0,280 | **0,145 (1/69)** | **100%** |
| `hungvu208` (L2) | Lỗi tác giả / 10 cuboid | 1,111 (6/54) | ≤0,380 | **0,189 (1/53)** | **100%** |
| `hungnv0903` (L3) | Cuboid bị gắn cờ trên T | 11 cuboid | ≤2 cuboid | **2 cuboid** | **100%** |
| `Tuan-Bach` (L4) | Lỗi tác giả / 10 cuboid | 0,968 (3/31) | ≤0,300 | **0,857 (3/35)** | **16,6%** |

> Số cuboid được đếm trực tiếp trong snapshot T; mẫu số Vòng 1 là 54 cho L2 và 31 cho L4. Mức đạt nhóm: trung bình 79,1%, tương đương **5,54/7,00 điểm** theo `RUBRIC.md`. L4 vẫn chưa đạt ngưỡng; mật độ giảm từ 0,968 xuống 0,857 lỗi/10 cuboid nhưng mục tiêu là ≤0,300.

## 2. Kết quả script và cổng QC

| Chỉ số | Vòng 1 | Vòng 2 | Thay đổi |
| :--- | ---: | ---: | ---: |
| Cờ trên 8 snapshot T + K1 | 100 | **41** | **−59%** |
| Cờ khớp audit | 16 | **23** | +7 |
| Precision tối thiểu | 0,160 (16/100) | **0,561 (23/41)** | +0,401 |
| Recall trong các lỗi audit có cuboid trong snapshot | 0,941 (16/17) | **0,793 (23/29)** | −0,148 |

Vòng 2 phát hiện đủ 17/17 lỗi E1 trong snapshot (recall 1,000), 5/8 lỗi E3 (0,625), 1/3 lỗi E2 (0,333), và 0/1 lỗi E6 (0,000). Một lỗi E5 không có cuboid trong snapshot được báo riêng là `audit_ngoai_mau` và không thuộc mẫu số recall 29. Precision là cận dưới vì các cờ không khớp audit chưa được xác nhận là lỗi giả.

| Luật Vòng 2 | Cờ | Khớp audit | Precision tối thiểu |
| :--- | ---: | ---: | ---: |
| `R_DAY` (E1) | 30 | 17 | 0,567 (17/30) |
| `R_SIZE` (E3) | 9 | 5 | 0,556 (5/9) |
| `R_YAW_PCA` (E2) | 2 | 1 | 0,500 (1/2) |

Các luật không phát cờ trong Vòng 2 được lược khỏi bảng. `R_EGO_GHOST`, `R_PTS`, `R_OVERLAP` và `R_CLASS_BOUNDARY` đều có mẫu số 0; precision tương ứng là `null` (0/0), không phải 0.

## 3. Điểm cần xử lý sau Vòng 2

- Giữ nguyên quyết định QC5 **Rework**: đã xác minh hai lỗi E5 nghiêm trọng ở L2 `s01f22` và L3 `s03f33`.
- Trên L4, K2 ghi nhận còn 1 lỗi E5 sau lượt K1 của `hungvu208`; xác nhận và xử lý trong đợt rework.
- L3 còn hai cờ E1 đã khớp audit trên `r2_L3_T` (`#3736`, `#3707`); đối chiếu audit và ghi rõ trạng thái xử lý trước khi khóa bản sửa.
- Rà soát lại mật độ lỗi L4 với tác giả, sau đó chạy lại QC5 trên bộ đã sửa.
- Danh sách frame khó từ Coach chưa có; mức phủ tối thiểu sáu mẫu trên các frame đó vẫn chưa được xác nhận.

## 4. Tái lập số liệu

```sh
python scripts/script_eval.py ket-qua/checks.py ket-qua/audit_log_r2.csv --snapshots ket-qua/snapshots --schedule ket-qua/schedule_r2.csv --data-vf "data/Data-VF" --round 2 --flags-out ket-qua/flags_eval_r2.csv --out ket-qua/script_eval_r2.json
python scripts/audit_report.py ket-qua/audit_log_r2.csv --schedule ket-qua/schedule_r2.csv --out ket-qua/audit_report_r2.json
```
