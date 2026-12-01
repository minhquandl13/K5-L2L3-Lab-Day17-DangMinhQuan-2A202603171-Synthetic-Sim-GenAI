# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion v1.5 chạy trên Google Colab (Runtime T4 GPU) cho các ảnh `g*_00`…`g*_04`; ảnh `g1_05.png` sinh bằng công cụ ảnh Seedream. _(Cần kiểm tra lại đúng model đã dùng nếu phiên Colab khác.)_
- **Prompt (ghi các prompt đã dùng, theo 5 nhóm trong SCENARIO.md):**

  | Nhóm | Prompt gợi ý |
  |---|---|
  | G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` |
  | G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` |
  | G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` |
  | G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` |
  | G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` |

  Các prompt được giữ nguyên ngữ cảnh góc nhìn dashcam; không thêm lớp lọc hay tham số phong cách đặc biệt.

- **Số ảnh sinh ra:** 26 (G1: 6, G2: 5, G3: 5, G4: 5, G5: 5).
  **Số ảnh giữ lại:** 26. Ảnh loại hỏng nặng (người/xe biến dạng, không phải góc nhìn đường phố): 0 ở khâu chọn ảnh. Tuy nhiên có **8 ảnh chất lượng quá thấp để gắn nhãn** — chỉ là bokeh/blur/sương mù, không tách được đối tượng: `g2_02.png`, `g2_04.png`, `g3_03.png`, `g3_04.png`, `g4_01.png`, `g4_02.png`, `g4_04.png`, `g5_03.png`.
- **Nhãn đã gán (`ai_images/boxes.xml`):** chạy YOLO (`yolo26m.pt`, ngưỡng confidence 0.50) gán nhãn tự động trước, rồi kiểm tra và dọn tay (xóa box nhầm, đổi nhãn xe van về `car`). Kết quả **82 box** tổng cộng — `person` 25, `car` 54, `bus` 3. Không gắn nhãn xe máy/xe đạp; người lái hai bánh được tính vào lớp `person` theo hướng dẫn.
- **Lỗi thường gặp ở ảnh AI:**
  - **Nước mưa ban đêm (G2):** ảnh ra mostly bokeh đèn đường và motion blur, người và xe mất hình, không còn đường viền để dựng box; mưa phản chiếu mạnh che cả cảnh.
  - **Biến dạng xe/người:** nhiều xe ở G5 chồng lên nhau, thân xe méo, biển số và chữ giả loãng; người ở cự ly gần bị kéo dài hoặc thừa chi tiết.
  - **Sương mù (G4):** xe và người bị fog nuốt hoàn toàn, đa số khung chỉ còn đường và cây; nhóm G4 gần như không có `bus` dù prompt có yêu cầu.
  - **Đa dạng cảnh thấp:** ngõ G3 và đường G1 lặp lại kiểu nhà ống dây điện; ít thấy cảnh đa dạng (chợ, cầu, bến xe).
  - **Tỷ lệ/khung hình:** vài ảnh góc máy hơi cao hoặc quá thấp so với dashcam gắn trên xe.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - *Hơn:* phủ được bối cảnh Việt Nam (nhà ống, ngõ hẹp, xe ba gác, biển hiệu tiếng Việt) và 5 nhóm cảnh G1–G5 mà lô CARLA S-01 chưa có; dễ mở rộng nhanh theo prompt, không cần mô phỏng lại.
  - *Kém:* vật thể không ổn định về hình học và tỷ lệ, người/xe dễ biến dạng; điều kiện tối/mưa/sương làm mất chi tiết; nhãn hộp chữ nhật do YOLO gán rồi dọn tay, độ sát vật thấp hơn nhãn mask tự sinh của CARLA; cảnh nền và thời tiết lặp lại, mật độ giao thông ở G5 bị "rừng xe" giả chứ không theo luồng phương tiện thật.
