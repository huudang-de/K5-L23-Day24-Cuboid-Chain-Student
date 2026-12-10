# Báo cáo đối chiếu Gold · Nhóm DTH (`gold_report.md`)

- **Nhóm:** DTH (`L2B`)
- **Bộ nhãn v1 đóng băng sau rework:** các snapshot K2 tại commit `5794437d621fee6bffabddd223a632687228c198`: `r2_L1_K2.csv` (`69` hộp), `r2_L2_K2.csv` (`56` hộp), `r2_L3_K2.csv` (`59` hộp), `r2_L4_K2.csv` (`36` hộp) — tổng **220 cuboid** trên **24 frame**, trong đó **210 cuboid trong phạm vi 50 m**.
- **Trạng thái QC5:** **Hold**. Rework đã bổ sung SUV `17056`, hai Cyclist `17245`/`17246` ở L2 `s01f22` và Pedestrian `3755` ở L3 `s03f33`. Không còn E5 nào được xác nhận trong bốn frame quét lại; còn 21 cuboid mẫu chờ phân xử và hạn ngạch frame khó của Coach chưa được kiểm chứng.
- **Trạng thái đối chiếu Gold:** Chờ Coach mở/công bố bảng điểm. Ghi số F1 theo lớp, số ca ngược đầu > 90°, sai số đáy trung bình và sai số kích thước trung bình sau khi nhận kết quả; không lưu tệp Gold thô trong fork Public.

> Snapshot L2 sau rework được cập nhật trực tiếp trong CSV vì task CVAT của tác giả không khả dụng tại thời điểm sửa. Các ID `17245` và `17246` là ID của snapshot; cần đối chiếu lại trong CVAT trước khi có lần xuất snapshot tiếp theo. Giữ nguyên commit `5794437` làm mốc so Gold cho bộ hiện tại.

| Hạng mục đối chiếu Gold | Giá trị nhóm (khi Coach công bố) | Ngưỡng đạt tối đa (`RUBRIC.md`) |
| :--- | :--- | :--- |
| F1 trung bình có trọng số theo lớp (BEV-IoU ≥ 0,50) | *Chờ Coach công bố* | `≥ 0,85` (`15` điểm) |
| Số ca ngược đầu (`> 90°`) | *Chờ Coach công bố* | `0` ca (`4` điểm) |
| Sai số đáy trung bình (`m`) | *Chờ Coach công bố* | `≤ 0,20 m` |
| Sai số kích thước trung bình (`%`) | *Chờ Coach công bố* | `≤ 15%` |
