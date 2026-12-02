# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh chập tối, mặt đường ướt phản chiếu ánh đèn nhưng không thấy hạt mưa hay sương mù như S-01 (mưa 42, sương 12). Xe buýt #1 chắn ngang đường, người đi bộ #3 đi ngay phía trước xe buýt; không có xe con hay người khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (vis=0.99) và `person #3` (vis=1.00) ôm sát vật, không thiếu nhãn vật thể nào trong khung hình.
- Cần cải thiện kịch bản: Tăng mật độ xe cộ và người đi bộ (hiện chỉ có 1 xe, 1 người so với mức tối đa 40 xe, 20 người của S-01), đồng thời bật hiệu ứng hạt mưa rõ hơn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Chập tối, mặt đường ướt. Xe buýt #1 đỗ ngang đường nhưng phần đuôi lấn lên vỉa hè và xuyên qua tán cây bên trái, thiếu tự nhiên. Người #3 đi sát đầu xe buýt.
- Nhận xét nhãn: Mask `bus #1` (vis=0.94) bị tán cây che một phần, box và mask của cả `bus #1` và `person #3` (vis=1.00) đều khớp thực tế.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision) khi spawn xe buýt để tránh đỗ xuyên cây/vỉa hè, bổ sung thêm người đi bộ khuất một phần sau xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư chập tối, mặt đường ướt phản sáng, không thấy hạt mưa. Xe buýt #1 nằm ngang giữa ngã tư, người #3 băng qua phía trước thân xe; không có xe con nào khác.
- Nhận xét nhãn: Nhãn `bus #1` (vis=0.99) và `person #3` (vis=1.00) chuẩn xác, sát viền đối tượng.
- Cần cải thiện kịch bản: Thêm ít nhất một xe con phía trước hoặc đang dừng chờ đèn đỏ tại ngã tư đúng theo mô tả S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Chập tối, đường ướt. Xe buýt #1 đỗ ngang đường, đuôi xe hơi lấn lên mép vỉa hè trái. Người #3 đi phía trước đuôi xe buýt, phía xa bên phải có một xe con #16.
- Nhận xét nhãn: `bus #1` (vis=0.93), `person #3` (vis=1.00) và `car #16` (vis=1.00) đều có box và mask sát vật.
- Cần cải thiện kịch bản: Thay đổi vị trí/hướng đi của người đi bộ (không chỉ đi trước đuôi xe buýt mà nên có frame người bước ra từ đầu xe) và tăng mật độ xe lưu thông.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Chập tối, đường ướt, xe buýt #1 ở cự ly gần chắn ngang đường, người #3 đi bộ phía trước. Mặt bên xe buýt có một xe con bị che gần như hoàn toàn.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) nhãn tốt. Tuy nhiên `car #16` có `vis=0.01`, chỉ là vệt mảnh dưới gầm xe buýt — nên lọc bỏ khi huấn luyện để tránh nhiễu.
- Cần cải thiện kịch bản: Lọc tự động các nhãn có `visibility < 0.1` và điều chỉnh vị trí xe con để không bị xe buýt che khuất hoàn toàn ở mọi góc.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường phố chập tối, mặt đường ướt nhưng không thấy mưa rơi. Xe buýt #1 đỗ ngang đường, người #3 đi bộ phía trước; không có xe khác hay người khuất sau xe.
- Nhận xét nhãn: Box và mask của `bus #1` (vis=0.98) và `person #3` (vis=1.00) chính xác, không bỏ sót vật thể.
- Cần cải thiện kịch bản: Đa dạng hóa trang phục/dáng người đi bộ (hiện vẫn lặp lại cùng một nhân vật áo đỏ) và thêm xe chạy tự do trên đường.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngã tư chập tối, mặt đường ướt. Xe buýt #1 chắn ngang, người #3 đi phía trước; bên trái có xe con #12, dưới gầm xe buýt lộ một phần xe con #7.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #12` (vis=0.94) nhãn sát. Riêng `car #7` (vis=0.18) chỉ thấy phần gầm/bánh xe dưới gầm xe buýt, cân nhắc giữ làm ca che khuất nặng hoặc lọc nếu ngưỡng vis > 0.2.
- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ trên vỉa hè hoặc đang chờ sang đường để tăng tính tự nhiên cho bối cảnh ngã tư.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm/đường ngầm, ánh sáng đèn hầm phản chiếu mạnh trên mặt đường ướt. Xe buýt #1 đỗ ngang chắn gần hết lòng đường hầm, người #3 đi phía trước.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) sát vật. `car #2` (vis=0.03) chỉ là vệt nhỏ dưới gầm xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Hạn chế spawn kịch bản người băng qua đường trước xe buýt đỗ ngang trong đường hầm vì thiếu thực tế giao thông.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối, đường ướt, không thấy hạt mưa. Xe buýt #1 đỗ ngang đường với phần đầu lấn lên vỉa hè bên phải, người #3 đi bộ phía trước.
- Nhận xét nhãn: Box và mask `bus #1` (vis=0.99) và `person #3` (vis=1.00) chuẩn xác, không có nhãn lỗi.
- Cần cải thiện kịch bản: Đặt xe buýt đúng làn đường, không đâm lên vỉa hè; thêm xe con phía trước hoặc người đi bộ khác.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong chập tối, mặt đường ướt. Xe buýt #1 đỗ ngang đường, đầu xe lấn lên bãi cỏ bên phải; người #3 đi bộ phía trước đuôi xe buýt.
- Nhận xét nhãn: Nhãn `bus #1` (vis=0.98) và `person #3` (vis=1.00) ôm sát đối tượng.
- Cần cải thiện kịch bản: Tránh đặt xe buýt ở góc cua hẹp lấn lề cỏ, đồng thời tăng cường hiệu ứng mưa và sương mù theo S-01.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Chập tối, mặt đường ướt phản sáng nhẹ, không thấy hạt mưa. Xe buýt #1 chắn ngang đường, người #3 đi phía trước; khung cảnh vắng vẻ, không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có box và mask chính xác.
- Cần cải thiện kịch bản: Tăng số lượng xe chạy tự do (S-01 cho phép tới 40 xe) và thêm người khuất sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu phố chập tối, đường ướt. Xe buýt #1 ở cự ly rất gần, đuôi xe lấn sát lề trái; người #3 đi bộ phía trước bánh sau xe buýt.
- Nhận xét nhãn: Nhãn `bus #1` (vis=0.98) và `person #3` (vis=1.00) sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa khoảng cách camera–xe buýt (hiện hơi gần, chiếm gần hết khung hình) và thay đổi mẫu người đi bộ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Chập tối, đường ướt. Xe buýt #1 đỗ ngang đường sát tường bên phải. Ngoài người #3 phía trước, có 2 xe con bị che khuất phía sau/dưới gầm xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) chuẩn. `car #17` (vis=0.27) lộ phần đầu bên trái xe buýt nên giữ; `car #7` (vis=0.02) chỉ là vệt mỏng dưới gầm xe buýt nên lọc bỏ.
- Cần cải thiện kịch bản: Tạo thêm các góc máy mà xe con lộ rõ hơn thay vì bị che gần hết dưới gầm xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Chập tối, đường ướt. Xe buýt #1 chắn ngang đường, người #3 đi phía trước; bên phải có một xe con #14 đang tiến ra mép ảnh.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #14` (vis=0.97) đều có box và mask sát vật.
- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ thứ hai khuất một phần sau xe buýt đúng như kịch bản S-01.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Chập tối, đường ướt, không thấy mưa rơi. Xe buýt #1 chắn ngang đường, người #3 đi sát đầu xe buýt; không có xe khác xung quanh.
- Nhận xét nhãn: Box và mask `bus #1` (vis=0.98) và `person #3` (vis=1.00) chính xác.
- Cần cải thiện kịch bản: Thêm xe chạy tự do và bật mưa/sương mù rõ hơn để đúng thông số thời tiết S-01.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư chập tối, đường ướt. Xe buýt #1 đỗ ngang đường, người #3 đi phía trước đầu xe, và có thêm người #7 đứng trên vỉa hè bên phải.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #7` (vis=1.00) đều được gán nhãn đầy đủ, sát vật.
- Cần cải thiện kịch bản: Cho người #7 tương tác tự nhiên hơn (ví dụ chuẩn bị bước xuống lòng đường) và bổ sung thêm xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Chập tối, đường ướt, không thấy hạt mưa. Xe buýt #1 chắn ngang đường, người #3 đi bộ phía trước đuôi xe; không có xe khác.
- Nhận xét nhãn: Nhãn `bus #1` (vis=0.98) và `person #3` (vis=1.00) chuẩn xác.
- Cần cải thiện kịch bản: Thay đổi mẫu xe buýt/màu sơn và trang phục người đi bộ để tránh lặp lại đơn điệu.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Chập tối, đường ướt. Xe buýt #1 chắn ngang đường, người #3 đi bộ phía trước; nền cảnh hàng rào trắng bên phải hơi đơn giản, thiếu xe cộ.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có box và mask sát vật.
- Cần cải thiện kịch bản: Tăng mật độ giao thông xung quanh và bổ sung hiệu ứng mưa rơi.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu giao thông, chập tối, đường ướt. Xe buýt #1 chắn ngang giữa ngã tư, người #3 đi bộ phía trước; không có xe khác.
- Nhận xét nhãn: Box và mask `bus #1` (vis=0.99) và `person #3` (vis=1.00) chính xác.
- Cần cải thiện kịch bản: Thêm xe đang dừng chờ đèn đỏ ở các làn đối diện để ngã tư trông thật hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường dưới gầm cầu vượt chập tối, mặt đường ướt. Xe buýt #1 đỗ ngang đường, đầu xe sát cột cầu bên phải; người #3 đi phía trước đầu xe.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe lưu thông và người đi bộ khuất sau cột cầu hoặc sau xe buýt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư chập tối, đường ướt. Xe buýt #1 chắn ngang, người #3 đi phía trước; bên trái lộ một nửa xe con #4, dưới gầm xe buýt có một xe con khác bị che gần hết.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `car #4` (vis=0.58) nhãn tốt. Riêng `car #2` (vis=0.00) chỉ còn vài pixel dưới gầm xe buýt, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các instance có `vis < 0.05` hoặc diện tích box quá nhỏ ngay từ bước xuất nhãn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong đường hầm, ánh sáng đèn hầm phản chiếu trên mặt đường ướt. Xe buýt #1 đỗ ngang chắn đường hầm, đuôi xe bị cột hầm bên trái che khuất một phần; người #3 đi phía trước.
- Nhận xét nhãn: `bus #1` (vis=0.86) bị che bởi cột hầm nên box và mask cắt đúng phần nhìn thấy; `person #3` (vis=1.00) chuẩn xác.
- Cần cải thiện kịch bản: Hạn chế spawn tình huống xe buýt quay ngang trong đường hầm, ưu tiên đường phố ngoài trời có mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới cầu vượt chập tối, mặt đường ướt. Xe buýt #1 chắn ngang đường, người #3 đi phía trước; không có xe khác.
- Nhận xét nhãn: Box và mask `bus #1` (vis=0.98) và `person #3` (vis=1.00) sát vật.
- Cần cải thiện kịch bản: Thêm xe con và người đi bộ khác để đạt mật độ theo S-01.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong đường hầm, cột hầm lớn che khuất phần giữa thân xe buýt #1. Người #3 đi bộ ngay phía trước cột hầm và xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.66) bị cột hầm chia đôi mask nhưng box vẫn bao trọn phần nhìn thấy, `person #3` (vis=1.00) chuẩn xác.
- Cần cải thiện kịch bản: Ca che khuất bởi cột khá thú vị, nhưng nên chuyển ra ngoài trời (cột đèn/cây xanh) thay vì trong hầm, đổi hướng bus 90 độ cho thật hơn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch kẻ người đi bộ, chập tối, đường ướt. Xe buýt #1 chắn ngang ngay sau vạch, người #3 đi phía trước; phía đầu xe buýt có xe con #6 lộ ra một phần.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #6` (vis=0.46) nhãn tốt. `car #2` (vis=0.00) ở gần bánh sau xe buýt chỉ là một điểm nhỏ, cần lọc bỏ.
- Cần cải thiện kịch bản: Cho người đi bộ đi đúng trên vạch kẻ sang đường và lọc bỏ nhãn `car #2` có vis=0.00.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới cầu vượt chập tối, đường ướt. Xe buýt #1 chắn ngang đường, đâm vào vỉa hè, người #3 đi phía trước; phía xa bên trái dưới gầm cầu có xe con #4 rất nhỏ.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) chuẩn. `car #4` (vis=1.00) ở quá xa, kích thước box rất nhỏ, cân nhắc lọc theo kích thước tối thiểu (< 20×20 px).
- Cần cải thiện kịch bản: Thêm xe ở cự ly trung bình thay vì chỉ có xe ở quá xa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường dốc/hầm chui tối, tường chắn cao hai bên. Xe buýt #1 đỗ ngang, đầu xe đâm vào tường, đuôi xe bị cắt/chắn (có thể do tối), người #3 đi phía trước đuôi xe.
- Nhận xét nhãn: `bus #1` (vis=0.80) bị tường bên trái che một phần, `person #3` (vis=1.00) sát vật.
- Cần cải thiện kịch bản: Tránh spawn xe buýt đỗ ngang trong hầm chui hẹp thiếu thực tế.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu phố chập tối, đường ướt. Xe buýt #1 chắn ngang đường, người #3 đi phía trước đầu xe, bên phải trên vỉa hè có thêm người #29 đứng quay lưng.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #29` (vis=1.00) đều được gán nhãn đầy đủ và sát vật.
- Cần cải thiện kịch bản: Thêm xe con lưu thông và bật hiệu ứng hạt mưa rõ hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư chập tối, đường ướt. Xe buýt #1 chắn ngang, đầu xe chạm sát cột đèn bên phải; người #3 đi phía trước thân xe.
- Nhận xét nhãn: Box và mask `bus #1` (vis=0.98) và `person #3` (vis=1.00) chính xác.
- Cần cải thiện kịch bản: Điều chỉnh vị trí xe buýt không sát cột đèn và bổ sung xe con, người đi bộ khác.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Chập tối, đường ướt. Xe buýt #1 chắn ngang đường, người #3 đi phía trước đầu xe; dưới gầm xe buýt có xe con #2 bị che gần hết.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) chuẩn. `car #2` (vis=0.09) chỉ thấy vệt nhỏ dưới gầm xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Lọc nhãn visibility thấp và tăng đa dạng cảnh quan, thời tiết mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Nhân vật và phương tiện đơn điệu, thiếu mật độ**: Gần như cả 30 ảnh chỉ lặp lại đúng 1 mẫu xe buýt vàng (`bus #1`) và 1 người đi bộ áo đỏ (`person #3`) với cùng một tư thế đi ngang; rất ít xe con và không có người khuất sau xe buýt như S-01 yêu cầu.
  2. **Vị trí xe buýt thiếu tự nhiên**: Xe buýt thường xuyên đỗ chắn ngang toàn bộ lòng đường, lấn lên vỉa hè, xuyên qua cây/cột hoặc quay ngang trong đường hầm hẹp.
  3. **Thời tiết chưa đạt S-01 & nhiễu nhãn visibility cực thấp**: Mặt đường có độ bóng ướt nhưng không thấy hạt mưa hay sương mù (S-01: mưa 42, sương 12); nhiều nhãn `car` dưới gầm xe buýt có `vis = 0.00–0.09` gây nhiễu nếu không lọc.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em) bất ngờ bước ra từ phía sau hoặc khuất một phần sau xe buýt đang đỗ.
  - Mưa lớn ban đêm có vệt mưa, đèn pha chói và phản xạ mặt đường rõ rệt.
  - Ngõ hẹp ban ngày, nhiều xe đỗ và người đi bộ, hoặc giờ tan tầm đông đúc nhiều xe máy/ô tô/xe buýt (đặc thù đường phố Việt Nam).
- Đề xuất kịch bản cho lần chạy sau:
  - Dùng nhiều seed và đa dạng hóa blueprint xe buýt, trang phục/độ tuổi người đi bộ; đặt xe buýt đỗ đúng làn sát lề thay vì quay ngang chắn đường.
  - Tăng số lượng xe chạy tự do (20–40 xe) và người đi bộ (10–20 người), trong đó có người đứng/bước ra từ sau xe buýt.
  - Bật hiệu ứng hạt mưa, sương mù rõ hơn và áp dụng bộ lọc tự động loại bỏ các box có `visibility < 0.15` hoặc kích thước dưới 20×20 px.
