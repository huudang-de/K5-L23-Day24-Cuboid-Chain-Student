# Báo cáo đối chiếu Gold · Nhóm DTH (`gold_report.md`)

- **Nhóm:** DTH (`L2B`)
- **Bộ nhãn v1 sau rework:** snapshot K2 tại commit `5794437d621fee6bffabddd223a632687228c198`: L1 `69`, L2 `56`, L3 `59`, L4 `36` cuboid — tổng **220 cuboid** trên **24 frame**, trong đó **210 cuboid trong phạm vi 50 m**.
- **QC5:** **Release**. Đã phân xử đủ 60 mẫu: 58 mẫu đạt, 2 lỗi chính E3, không còn ca chờ; tỷ lệ lỗi chính `2/60 = 3,3%`. Bốn frame quét lại không còn E5 nào được xác nhận. Các sửa đổi gồm SUV `17056`, Cyclist `17245`/`17246` và Pedestrian `3755`.
- **Đối chiếu Gold:** Bỏ qua trong phạm vi báo cáo hiện tại. Không sử dụng hoặc lưu dữ liệu Gold.

> Snapshot L2 sau rework được cập nhật trực tiếp trong CSV vì task CVAT của tác giả không khả dụng. ID `17245` và `17246` là ID của snapshot; đối chiếu trong CVAT trước lần xuất snapshot tiếp theo.
