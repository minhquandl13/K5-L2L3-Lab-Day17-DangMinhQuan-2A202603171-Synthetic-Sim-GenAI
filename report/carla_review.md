# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, mặt đường khô, không thấy vệt mưa hay phản chiếu nước; xe buýt chiếm gần hết khung, đỗ sát và hướng cạnh bên; một người đi bộ ở phía trước giữa xe, thấy toàn thân. Không còn xe con nào lộ rõ. So với S-01: thời tiết mưa chưa đạt, khoảng cách xe buýt gần hơn mức 10–12 m.
- Nhận xét nhãn: Box bus sát thân, visibility 0.99; person sát người, visibility 1.00. Các xe con và người còn lại bị che hoàn toàn (bbox null), không cần giữ.
- Cần cải thiện kịch bản: Tăng cường hiệu ứng mưa và độ ẩm mặt đường; kéo xe buýt ra xa 10–12 m để thấy trọn đầu xe và khoảng trống phía trước.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xẩm/đêm, mặt đường ướt có phản chiếu, sát kịch bản mưa hơn; cây bên trái rủ che nóc bus; người đi bộ ở góc trước phải của bus, đang đi ngang.
- Nhận xét nhãn: Bus visibility 0.94 do cây che nóc, box vẫn sát; person visibility 1.00, box khít. Phần null còn lại là xe/người ngoài khung.
- Cần cải thiện kịch bản: Cắt cây chắn lên nóc xe hoặc dời camera; giữ mặt đường ướt, thêm vệt mưa trên kính chắn gió.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Chập tối có đèn đường, đường khô, chưa thấy mưa; bus cạnh bên giữa khung, người ở trước giữa xe; nền là dãy nhà và cột đèn bên phải.
- Nhận xét nhãn: Bus 0.99, person 1.00, box khít; không có xe con nhìn thấy.
- Cần cải thiện kịch bản: Thêm mức mưa 42 và mặt đường ướt; bổ sung 1–2 xe con ở làn đối diện để đạt mật độ giao thông.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối, đường bóng ướt; người đứng gần cây bên trái, thân cây che một phần người; xe con nhỏ ở mép phải khung; bus chính giữa.
- Nhận xét nhãn: Bus 0.93; person box sát nhưng người bị cây che một phần dù visibility ghi 1.00 — nên kiểm tra lại phần khuất; car #18 ở mép phải chỉ thấy một phần, bbox sát biên, giữ làm ca xe một phần.
- Cần cải thiện kịch bản: Dời cây ra khỏi vị trí người đi bộ; lấy thêm frame người vừa bước ra khỏi luống cây.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Quảng trường/đường rộng, hơi ẩm; bus rất sát và lớn, người giữa khung; bên phải xa có một xe đỏ nhỏ lộ một phần.
- Nhận xét nhãn: Bus 0.99, person 1.00; car #4 chỉ còn vệt 77×5 px, visibility 0.01 — nên lọc bỏ do quá nhỏ/che quá nhiều.
- Cần cải thiện kịch bản: Lùi bus ra xa; đưa xe con vào rõ ở làn trước thay vì để lọt góc khung.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Tối, đường hơi ẩm; bus cạnh bên, người ở góc trước phải; nền nhà mái đỏ bên phải. Không thấy xe con khác.
- Nhận xét nhãn: Bus 0.98, person 1.00, box khít; null chủ yếu là xe/người ngoài khung.
- Cần cải thiện kịch bản: Thêm xe con lưu thông; tăng độ rõ mưa phùn trong không khí.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, đường ướt phản chiếu; một xe con rõ ở làn trái; một vệt xe nhỏ dưới gầm bus; người trước giữa bus; nhà gạch đỏ bên phải.
- Nhận xét nhãn: Car #12 visibility 0.94 box sát; car #7 chỉ 82×18 px visibility 0.18 — biên, nên loại nếu ngưỡng diện tích/visibility thấp; bus 0.99, person 1.00.
- Cần cải thiện kịch bản: Để xe trái vào đủ khung; bỏ các vệt xe dưới gầm ở lần mô phỏng sau.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm/tường gạch trắng, đèn nhân tạo, mặt đường ướt phản chiếu — lệch với kịch bản phố mở chập tối mưa; người bên trái, bus giữa; gần như không còn xe khác.
- Nhận xét nhãn: Bus 0.99, person 1.00; car #27 chỉ 38×9 px visibility 0.03, lọc bỏ.
- Cần cải thiện kịch bản: Không dùng khung cảnh hầm cho lô S-01; đổi sang mặt phố Town03 mở, thêm trời chập tối và mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Tối, đường khô; bus cạnh bên, người trước phải; nhà nhiều cửa sổ điều hòa bên phải. Không thấy xe con.
- Nhận xét nhãn: Bus 0.99, person 1.00, box sát; số null ít.
- Cần cải thiện kịch bản: Làm ướt mặt đường; bổ sung xe con và người đi bộ nền để tăng mật độ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong dân cư, chập tối; người ở nửa trái trước bus; cỏ cây bên phải; mặt đường khô.
- Nhận xét nhãn: Bus 0.98, person 1.00; không có nhãn xe con nhìn thấy.
- Cần cải thiện kịch bản: Mở rộng tầm nhìn để thấy xe ở khúc cua; thêm mưa nhẹ và phản chiếu trên đường cong.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Khoảng trống mở, tối, vài vũng ẩm; bus giữa, người giữa-phải; cây trụi lá bên phải, tường gạch.
- Nhận xét nhãn: Bus 0.99, person 1.00, box khít.
- Cần cải thiện kịch bản: Thêm phương tiện nền; kiểm tra độ ẩm đường đồng nhất với kịch bản mưa.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố chung cư, tối; bus lớn gần, người sát bánh sau bên trái; mặt đường khô.
- Nhận xét nhãn: Bus 0.98, person 1.00; person đứng ngay cạnh bánh xe, box không bị thân bus che.
- Cần cải thiện kịch bản: Lùi bus ra xa; đặt người ở vạch ngang đường phía trước thay vì sát bánh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm đường ướt, tường đá bên phải; bus giữa, người giữa-phải; hai xe con đều nhỏ: một cạnh cây trái, một vệt dưới gầm bus.
- Nhận xét nhãn: Bus 0.99, person 1.00; car #7 visibility 0.27 (23×29) và car #2 visibility 0.03 (80×6) đều quá nhỏ/che nhiều — cân nhắc lọc.
- Cần cải thiện kịch bản: Đưa một xe con vào vị trí rõ ràng ở làn đối diện; cắt bỏ nhãn vệt gầm xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tối, đường khô; bus trái-giữa, người trước trái; xe con rõ ở mép phải khung.
- Nhận xét nhãn: Bus 0.99, person 1.00; car #14 visibility 0.97 nhưng box sát biên phải, xe bị cắt một phần — giữ với trạng thái occluded.
- Cần cải thiện kịch bản: Mở rộng FOV hoặc lùi camera để xe phải vào hẳn khung; làm đường ướt hơn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tối, đường ướt, tường đá dài bên phải; bus giữa-trái, người ở góc trước phải sát bus.
- Nhận xét nhãn: Bus 0.98, person 1.00; không có xe con nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe nền; tăng khoảng cách giữa người và đầu bus để tình huống phản xạ nguy hiểm rõ hơn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Chập tối, mặt đường hơi ẩm; hai người: người #3 đi trước bus, người #7 đứng vỉa hè phải cạnh ghế công viên; bus bên trái.
- Nhận xét nhãn: Bus 0.98; cả hai person đều visibility 1.00, box khít. Đây là frame có thêm người nền, nhưng người #7 ở vỉa hè chứ không khuất sau bus như mô tả.
- Cần cải thiện kịch bản: Bổ sung đúng ca người hiện một phần sau đầu/đuôi bus; giữ người vỉa hè làm nền.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bãi mở cạnh tường gạch phải, tối; bus lớn, người bên trái trước bánh sau; đường khô.
- Nhận xét nhãn: Bus 0.98, person 1.00; chỉ một null car.
- Cần cải thiện kịch bản: Đổi bãi trống ra phố có lòng đường và xe; thêm mưa.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Phố có hàng rào cây bên phải, tối; bus chiếm ngang khung, người giữa-phải; đường có vũng ẩm.
- Nhận xét nhãn: Bus 0.99, person 1.00, box sát thân.
- Cần cải thiện kịch bản: Giảm độ sát của bus (lùi xa); thêm xe con ở làn xa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đèn đỏ, mặt đường ướt; bus ngang khung, người giữa vạch; nhà gạch hai bên đèn đỏ.
- Nhận xét nhãn: Bus 0.99; person box hẹp 27×126 nhưng sát người, visibility 1.00. Không có xe con nhìn thấy dù là ngã tư.
- Cần cải thiện kịch bản: Thêm xe dừng đèn đỏ hai làn; giữ vạch ngang đường cho người.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu/bết bê tông, ánh sáng trời tối; bus giữa, người trước phải; cảnh lệch phố mở.
- Nhận xét nhãn: Bus 0.99, person 1.00; null xe/người nhiều.
- Cần cải thiện kịch bản: Chọn đoạn đường ngoài trời, không gầm cầu; đảm bảo ánh sáng chập tối −8° thay vì bóng hầm.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, đường ướt; xe con một phần ở mép trái, person bên trái trước bus; bus giữa; một vệt xe nhỏ dưới gầm.
- Nhận xét nhãn: Bus 0.98; car #4 visibility 0.58 (129×77) bị cắt mép trái, giữ occluded; car #2 visibility 0.00 (6×2) lọc bỏ; person 1.00.
- Cần cải thiện kịch bản: Cho xe trái vào hẳn khung; bỏ nhãn vệt 6×2 px.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm tường gạch trắng, cột tối che nửa trái bus; người bên phải; ánh sáng đèn hầm, không phải mưa ngoài trời.
- Nhận xét nhãn: Bus visibility 0.86 do cột che; person 1.00; box bus vẫn bao phần thấy được.
- Cần cải thiện kịch bản: Loại khung hầm; nếu giữ ca che, dùng cột đèn/cây ngoài trời thay vì cột hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Phố nhà gạch + bồn cây trái, tối; bus giữa, person giữa; đường hơi ẩm.
- Nhận xét nhãn: Bus 0.98, person 1.00; không có xe con nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe con lưu thông và người đi bộ hai bên vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Dưới hầm cầu nhiều trụ, trụ tối che giữa bus; người đứng trước trụ bên trái; mặt đường tối và ướt một phần.
- Nhận xét nhãn: Bus visibility 0.66 bị trụ che nửa; person 1.00. Box bus hợp lý với phần thấy được, nhưng thân bus bị che quá nhiều.
- Cần cải thiện kịch bản: Dời trụ ra khỏi vị trí xe/người; chuyển khung cảnh ra ngoài trời để ca che bằng cây hoặc xe khác.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vạch ngang đường (zebra) ban đêm; bus giữa, người đi trên vạch trước bus; xe con một phần bên phải; một vệt xe dưới gầm.
- Nhận xét nhãn: Bus 0.99, person 1.00; car #16 visibility 0.46 (57×36) giữ occluded; car #2 visibility 0.00 (3×3) lọc bỏ.
- Cần cải thiện kịch bản: Đưa xe phải vào rõ; đảm bảo người nằm trên vạch và hướng ngang đường đúng S-01.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới giàn giáo/cầu thép, đường dài; bus giữa, person giữa; một xe con tí hon ở mép trái xa.
- Nhận xét nhãn: Bus 0.99, person 1.00; car #4 chỉ 9×4 px visibility 1.00 nhưng diện tích dưới ngưỡng — lọc bỏ.
- Cần cải thiện kịch bản: Tránh khung giàn giáo; thêm xe cỡ thật ở xa để học được kích thước theo khoảng cách.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ngõ tối hai bên tường, bus dời nửa phải khung, người nhỏ ở mép trái; cảnh hẹp và tối hơn cả chập tối.
- Nhận xét nhãn: Bus visibility 0.80; person 29×131 visibility 1.00 nhưng hẹp và nằm sát mép; bbox hợp lý với phần thấy.
- Cần cải thiện kịch bản: Mở rộng khung ra phố chính; cân bằng ánh sáng về mức chập tối; thêm bus cách xa hơn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố chung cư bên phải, tối; hai người: #3 trước đầu bus, #7 đứng vỉa hè xa phải; bus trái-giữa.
- Nhận xét nhãn: Bus 0.98; hai person đều 1.00, box khít; người #7 ở xa nhưng vẫn trên ngưỡng.
- Cần cải thiện kịch bản: Thêm ca người bị bus che một phần; bổ sung xe con dọc phố.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đường mở đêm, cột đèn tín hiệu phải; bus giữa, person trái-giữa; đường hơi ẩm.
- Nhận xét nhãn: Bus 0.98, person 1.00; không có xe con.
- Cần cải thiện kịch bản: Thêm phương tiện hai làn; tăng phản chiếu nước đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá phải, cây trái, tối; bus giữa, người trước phải; một vệt xe dưới gầm bus.
- Nhận xét nhãn: Bus 0.98, person 1.00; car #2 visibility 0.09 (81×11) quá mỏng — lọc bỏ.
- Cần cải thiện kịch bản: Thay vệt gầm bằng xe con thật ở làn; thêm mưa để khớp mức rain 42.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 1) Thời tiết mưa chưa đạt: đa số đường khô hoặc chỉ hơi ẩm, khó thấy vệt mưa và sương mức 12; nhiều frame trong tường/hầm mất phản chiếu ngoài trời. 2) Mật độ giao thông và người nền thấp: phần lớn khung chỉ có 1 bus + 1 người, xe con nhìn thấy rõ hiếm (đa số bbox null hoặc vệt dưới 20×20 px); người gần như luôn hiện toàn thân trước bus. 3) Cảnh nền lệch kịch bản và khoảng cách bus sai: nhiều frame trong hầm/dưới gầm cầu/giàn giáo; bus đỗ rất sát, chiếm gần hết khung thay vì cách 10–12 m ngang đường; góc nhìn chưa đúng dashcam 1.6 m, pitch −5°.
- Tình huống còn thiếu: Người chỉ lộ nửa sau đầu/đuôi bus; người trẻ em và đa dạng trang phục; xe con, xe hai bánh ở làn đối diện; mưa trên kính và giọt nhòe; vạch ngang đường rõ; ngã tư có xe dừng đèn đỏ; các mức sáng chập tối khác nhau trong cùng kịch bản.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03, seed 1729 nhưng chọn các đoạn phố mở, loại hầm/gầm cầu; tăng khoảng cách bus về 10–12 m và góc pitch −5°; chỉnh rain 42, cloud 66, fog 12 để đường ướt và có vệt mưa; tăng spawn xe con/người nền; thêm 2–3 ca frame người bị bus che một phần; lọc nhãn xe dưới ngưỡng diện tích/visibility trước khi xuất.
