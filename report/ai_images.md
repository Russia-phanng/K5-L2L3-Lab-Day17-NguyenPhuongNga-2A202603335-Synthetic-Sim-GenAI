# Ảnh sinh bằng AI

- Model / công cụ: `stable-diffusion-v1-5/stable-diffusion-v1-5` (chạy trên Google Colab T4 GPU, `diffusers`, `torch.float16`, kích thước `768×432`).
- Prompt (ghi các prompt đã dùng):
  - **G1** (Trẻ em xuất hiện từ sau xe buýt đang đỗ): `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - **G2** (Đêm mưa, người băng qua đường): `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - **G3** (Ngõ hẹp ban ngày, nhiều người và xe đỗ): `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - **G4** (Sương mù hoặc ngược sáng): `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - **G5** (Giờ tan tầm đông đúc): `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 50 ảnh (10 ảnh/nhóm) · Số ảnh giữ lại: 25 ảnh (đủ 5 nhóm G1–G5, mỗi nhóm 5 ảnh).
- Lỗi thường gặp ở ảnh AI:
  - Chi tiết nhỏ như khuôn mặt người đi bộ, biển số xe, chữ trên biển hiệu/xe buýt bị mờ hoặc biến dạng nhẹ khi ở xa.
  - Một số ảnh có góc nhìn hơi lệch khỏi góc dashcam chuẩn (giống góc người đi bộ đứng chụp hoặc camera đặt cao) hoặc tỷ lệ giữa người và xe chưa thật tự nhiên.
  - Ở cảnh đông đúc (G5) hoặc ngõ hẹp (G3), xe máy và ô tô đôi khi bị dính liền hoặc hòa lẫn vào nhau.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn CARLA:** Bối cảnh đường phố Việt Nam tự nhiên và đa dạng hơn hẳn (ngõ hẹp, nhà ống, mật độ xe cộ đông đúc, sương mù, đêm mưa có phản xạ đèn và vệt mưa rõ rệt); nhân vật và phương tiện phong phú về màu sắc, trang phục, không bị lặp lại đơn điệu như 1 mẫu xe buýt vàng và 1 người áo đỏ ở lô CARLA.
  - **Kém CARLA:** Không có nhãn tự động chính xác tuyệt đối (phải tự gán tay `boxes.xml`, dễ bỏ sót hoặc khó vẽ sát khi vật bị mờ/biến dạng); không đảm bảo tính nhất quán vật lý/hình học 3D (đôi khi méo chi tiết, sai tỷ lệ), trong khi CARLA có sẵn bounding box, instance/semantic mask và visibility chính xác từng pixel.
