# Phiếu tự kiểm cá nhân · Day 24

**Họ tên:** Nguyễn Hữu Đăng  
**Nhóm:** DTH · **Ngày:** 11/12/2026

Đã đọc [bài bằng ảnh](../docs/lab/nhap-mon-day-24.html) và ghi kết luận theo bằng chứng trong đề.


| Ca                        | Kết luận của tôi                                              | Dấu hiệu tôi nhìn thấy                                                                                 | Việc cần kiểm thêm hoặc hành động kế tiếp                                                                                                                                       |
| ------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ảnh bãi xe · Hướng đầu    | Hộp chỉ mũi tên về cụm đèn đỏ của xe đen đang quay ngược đầu. | Cụm đèn đỏ là đèn hậu, tức đuôi xe.                                                                    | Xoay hộp để mũi tên hướng về đầu xe; giữ tâm và kích thước nếu chúng vẫn khớp. Xác nhận thêm bằng ảnh camera trước/sau.                                                         |
| Sơ đồ · Đáy hộp           | Hạ cả hộp để đáy chạm mặt đường.                              | Hình sai có khe hở dưới hộp; chiều cao hộp vẫn đúng.                                                   | Không kéo riêng cạnh đáy vì sẽ làm hộp cao thêm. Kiểm tra mặt đường bằng góc nhìn bên và cụm điểm LiDAR.                                                                        |
| Sơ đồ · Kích thước và tâm | Hộp giữa quá nhỏ; hộp bên phải bị lệch tâm.                   | Hộp giữa cắt vào hai đầu thân xe dù tâm đúng. Hộp bên phải đủ kích thước nhưng không nằm giữa thân xe. | Nới hộp giữa quanh thân xe (E3); dời nguyên hộp bên phải về tâm vật (E7). Với phần bị che, xem thêm góc camera hoặc cụm điểm.                                                   |
| Ảnh Hội An                | Gán **Pedestrian** cho người áo tím đang dắt xe.              | Người đứng cạnh xe, chân ở mặt đường và tay cầm ghi-đông; không ngồi điều khiển xe.                    | Nếu tư thế hoặc chân bị che, chờ kiểm thêm ảnh góc bên để phân biệt đang dắt với đang lái.                                                                                      |
| Lô A                      | **Release.**                                                  | Đủ 60 hộp và hạn ngạch mẫu; có 3 lỗi chính (3/60 = 5%), không có E5 và không còn ca chờ.               | Lưu căn cứ kiểm mẫu và quyết định vào hồ sơ.                                                                                                                                    |
| Lô B                      | **Rework.**                                                   | Quét frame xác minh có người ở 22 m nhưng chưa có hộp; đây là E5 trong phạm vi gán.                    | Thêm cuboid cho người, kiểm vị trí/kích thước và chạy lại bước QC liên quan trước khi nghiệm thu.                                                                               |
| Lô C                      | **Hold.**                                                     | Có vật nghi bị bỏ sót nhưng ảnh hiện tại chưa đủ để xác minh.                                          | Ghi frame và vị trí; lấy thêm góc camera hoặc cụm điểm LiDAR để xác nhận lớp, khoảng cách và việc vật có thuộc phạm vi gán hay không. Sau đó mới quyết định Release hay Rework. |


## Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu

Tôi sẽ không chọn **Cyclist** chỉ vì người đang chạm vào xe đạp: nếu họ đang đi bộ và dắt xe thì dùng **Pedestrian**. Khi chân hoặc tư thế bị che, tôi vẫn cần góc ảnh khác trước khi chốt nhãn.