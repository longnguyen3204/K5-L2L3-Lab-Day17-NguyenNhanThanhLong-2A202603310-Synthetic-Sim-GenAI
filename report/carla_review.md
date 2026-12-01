# Báo cáo review lô ảnh CARLA

Kịch bản tham chiếu: [SCENARIO.md](../SCENARIO.md). Mỗi mục gồm ảnh RGB, overlay nhãn và nhận xét. Nhãn được đối chiếu theo [README nhãn CARLA](../labels_carla/README.md); `bbox_xywh: null` là đối tượng bị che hoàn toàn, không mặc định là lỗi.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![Nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm ngang, chiếm phần lớn khung hình; người đi bộ hiện rõ trước thân xe. Cảnh tối nhưng chủ thể đủ sáng.
- Nhận xét nhãn: Mask bus và person bám sát đối tượng; box người gọn. Xe khác bị che khuất hoàn toàn được để bbox null, phù hợp quy ước.
- Cần cải thiện kịch bản: Tạo thêm khoảng cách/góc tiếp cận khác nhau; tăng dấu hiệu mưa nhìn thấy được và thêm xe con lộ rõ.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![Nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt rất gần và gần như chắn hết đường; người đi bộ hiện rõ bên phải. Mặt đường có phản sáng, gợi mặt đường ướt.
- Nhận xét nhãn: Nhãn bus/person rõ và độ visibility cao; phần cây che nhẹ xe buýt được mask theo vùng nhìn thấy.
- Cần cải thiện kịch bản: Giảm số ảnh xe buýt lấp gần toàn khung; bổ sung biến thể người xuất hiện từ sau xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![Nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt ngang đường, người đi bộ băng qua phía trước; hậu cảnh giao lộ và đèn đường tạo chiều sâu.
- Nhận xét nhãn: Mask và box hai đối tượng chính rõ; nhãn lớp nhất quán với mục tiêu person/bus.
- Cần cải thiện kịch bản: Đưa thêm xe con vào vùng nhìn thấy và tăng khác biệt vị trí người đi bộ giữa các frame.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![Nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt chắn ngang, người đi bộ ở mé trái và xe con nhỏ ở xa; bố cục có vật cản tiền cảnh.
- Nhận xét nhãn: Nhãn bus, person và car phân tách được; xe con xa có box nhỏ nhưng vẫn nhận diện.
- Cần cải thiện kịch bản: Tăng kích thước/vị trí xe con ở một phần frame; đa dạng mức che khuất của người.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![Nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chiếm gần hết chiều ngang, người đi bộ ở trung tâm; cảnh đô thị ban đêm khá sáng.
- Nhận xét nhãn: Mask bus/person rõ; kiểm tra các vùng bị che dưới thân xe để tránh gán nhãn nền thành đối tượng.
- Cần cải thiện kịch bản: Thay đổi vị trí xe buýt và người, tránh lặp lại góc ngang thân xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![Nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt ngang khung hình, người đi bộ nổi bật trước xe; hậu cảnh khu dân cư và đường cong.
- Nhận xét nhãn: Nhãn đối tượng chính rõ, box người bao trọn dáng nhìn thấy.
- Cần cải thiện kịch bản: Thêm frame người mới vừa ló ra sau xe buýt và frame bị che một phần để tăng độ khó.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![Nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ gần trung tâm; xe con xuất hiện ở rìa/trước xe buýt.
- Nhận xét nhãn: Các đối tượng nhìn thấy được gắn nhãn riêng; đối tượng bị che hoàn toàn dùng bbox null.
- Cần cải thiện kịch bản: Tạo thêm tình huống xe con gần hơn và phân bố đối tượng đa dạng trong khung hình.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![Nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![Nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![Nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![Nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![Nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![Nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![Nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![Nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![Nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![Nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![Nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![Nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![Nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![Nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![Nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![Nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![Nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![Nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![Nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![Nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![Nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![Nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![Nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cảnh có vẻ như không gian hầm/đường có mái che; xe buýt và người đi bộ vẫn là chủ thể rõ.
- Nhận xét nhãn: Mask chính rõ; xe con chỉ lộ một phần nên box nhỏ, cần đối chiếu overlay với ảnh gốc.
- Cần cải thiện kịch bản: Bổ sung biến thể ngoài trời mưa để bám sát kịch bản, giảm các cảnh nền quá khác nhau.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Xe buýt chắn ngang và chiếm diện tích lớn khiến bố cục lặp lại; (2) mưa không thể hiện rõ bằng hạt mưa/tầm nhìn giảm, chủ yếu gợi qua mặt đường phản sáng; (3) xe con và người đi bộ phụ bị che khuất hoặc quá nhỏ nên ít mẫu hữu ích.
- Tình huống còn thiếu: Người đi bộ mới ló ra từ sau xe buýt; nhiều mức che khuất; xe con ở nhiều khoảng cách; các biến thể mưa rõ, sương và ánh sáng chập tối khác nhau.
- Đề xuất kịch bản cho lần chạy sau: Giữ cùng điều kiện CARLA nhưng lấy chuỗi vị trí camera tiến gần/đi ngang xe buýt, dịch chuyển người đi bộ qua nhiều vị trí và hướng đi; lấy thêm mẫu xe con lộ rõ, mẫu người bị che một phần và hoàn toàn; tăng cường độ mưa có thể quan sát, đồng thời thay đổi mật độ giao thông và nền đường. Chọn frame đa dạng theo vị trí, mức che khuất và khả năng nhìn thấy mưa để giảm trùng lặp.

