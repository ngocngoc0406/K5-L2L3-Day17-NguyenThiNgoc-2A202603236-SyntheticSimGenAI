# Ảnh sinh bằng AI

- Model / công cụ: **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, bản fp16, giấy phép CreativeML OpenRAIL-M), chạy bằng `diffusers` trên máy cá nhân (GPU RTX 3050 4 GB, bật `enable_model_cpu_offload`). Scheduler DPMSolverMultistep, 30 bước, guidance 7.5, ảnh 768×432, seed cố định cho từng ảnh. Model, prompt, negative prompt, seed của từng file giữ lại được ghi trong [`ai_images/provenance.json`](../ai_images/provenance.json). Nhãn box của 3 lớp `person`, `car`, `bus` ở [`ai_images/boxes.xml`](../ai_images/boxes.xml) (CVAT for images 1.1, mở lại được bằng `scripts/label_ai.py --resume`).
- Prompt (ghi các prompt đã dùng):
  - Hậu tố chung cho mọi prompt: `, realistic photo, wide angle, eye level from car hood, sharp focus, natural colors`
  - Negative prompt chung: `cartoon, illustration, painting, 3d render, anime, deformed, distorted, blurry, extra limbs, bad anatomy, melted car, warped wheels, text, watermark, logo, top view, aerial view`
  - G1: `dashcam photo, Vietnamese residential street, a small child stepping out from behind a parked yellow city bus, cars parked along the street, daytime`
  - G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian with umbrella crossing the road in front of the car, wet road reflections, street lights, cars`
  - G3: `dashcam photo, narrow Vietnamese alley, parked cars on both sides, people walking, houses with shops, daytime`
  - G4 (lượt 1): `dashcam photo, Vietnamese road in dense fog, a bus and cars ahead, a person walking on the roadside, early morning`
  - G4 (lượt 2, đã sửa vì lượt 1 phần lớn ra đường trống): `dashcam photo, Vietnamese city road in dense morning fog, a city bus and several cars driving ahead with headlights on, a person walking on the roadside, low visibility`
  - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians on crosswalk, Ho Chi Minh City`
- Số ảnh sinh ra: **43** (7 ảnh × 5 nhóm + 8 ảnh G4 lượt 2).            Số ảnh giữ lại: **27**, loại 16.

  | Nhóm | Sinh | Giữ | Lý do loại | Box (person / car / bus) |
  |---|---:|---:|---|---|
  | G1 trẻ em sau xe buýt | 7 | 5 | 1 ảnh trẻ em chụp cận từ vỉa hè, không phải góc dashcam; 1 ảnh không có bus, trẻ quá nhỏ | 4 / 4 / 5 |
  | G2 đêm mưa | 7 | 6 | 1 ảnh chỉ có vệt phản chiếu, không có vật thể | 11 / 16 / 1 |
  | G3 ngõ hẹp | 7 | 6 | 1 ngõ trống, không có người hay xe | 19 / 1 / 0 |
  | G4 sương mù | 15 | 5 | 10 ảnh chỉ là đường trống trong sương, không có xe hay người | 2 / 4 / 1 |
  | G5 tan tầm | 7 | 5 | 1 ảnh nhìn từ trên cao, không phải dashcam; 1 ảnh đám đông dày đặc, người biến dạng hàng loạt | 76 / 11 / 2 |
  | **Tổng** | **43** | **27** | | **112 / 36 / 9 = 157 box** |

  Trong 157 box: 15 box gắn `occluded` (bị vật gần hơn che trên 25%), 23 box chạm mép ảnh gắn `truncated=true`. Không gán xe máy hay xe đạp, nhưng người đang lái xe hai bánh được gán `person`. Bỏ qua vật nhỏ hơn khoảng 20 px, nên `g4_01` (hai người trong sương chỉ rộng khoảng 10 px) không có box nào và được giữ làm ảnh nền.
- Lỗi thường gặp ở ảnh AI:
  - **Bỏ qua chủ thể chính của prompt.** G1 hiếm khi có đúng cảnh "trẻ em bước ra từ sau xe buýt": hoặc có bus mà không có trẻ (g1_01, g1_03), hoặc trẻ đứng xa trên vỉa hè (g1_02), hoặc có trẻ mà không có bus (g1_04). Chỉ g1_05 gần đúng ý (trẻ đi xe đạp sát bus đang đỗ). G4 lượt 1 cho 5/7 ảnh đường trống: SD ưu tiên chữ "fog" và bỏ "bus, cars, person".
  - **Người và xe biến dạng:** mặt người nhòe hoặc dính nhau ở đám đông (g5_03, g5_04), xe đạp/xích lô méo ở hai bên đường (g5_01), xe trong ảnh đêm bị kéo vệt như chụp phơi sáng lâu nên khó xác định ranh giới từng xe (g2_02, g2_04).
  - **Chữ và logo giả:** biển hiệu, bảng số và chữ trên bus là ký tự vô nghĩa, có cả watermark giả (g5_02 góc phải dưới) dù đã có `watermark` trong negative prompt.
  - **Bối cảnh chưa đúng Việt Nam:** nhiều ảnh giống Myanmar/Ấn Độ (xe buýt kiểu lạ, trang phục), ngõ G3 giống phố cổ châu Âu sơn màu. Mật độ xe máy thấp hơn thực tế, trừ G5.
  - **Góc máy lệch:** một số ảnh nhìn từ vỉa hè hoặc từ trên cao dù prompt ghi "dashcam".
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** bối cảnh đa dạng và gần thực tế Việt Nam hơn nhiều (nhà ống, biển hiệu, xe máy, đám đông giờ tan tầm, ngõ hẹp). Có mưa rơi thật, mặt đường phản chiếu và sương mù rõ ràng (g2_05, g4_05), trong khi lô CARLA không có ảnh nào thấy mưa rơi. Người đa dạng hơn: trẻ em, người cầm ô, người lái xe máy, nhiều độ tuổi và trang phục, thay vì cùng một walker đồng phục kaki. Không có lỗi vật lý kiểu bus xuyên tường hay lơ lửng.
  - **Kém:** không kiểm soát được bố cục (không đặt được bus ở 10–12 m, không đảm bảo có người khuất sau bus) nên phải sinh dư và lọc mất khoảng 37%. Không có nhãn sẵn: phải gán box bằng tay, tốn công nhiều nhất ở G5 (76 người), và box có sai số, nhất là với xe bị nhòe vệt sáng ban đêm. CARLA thì có sẵn bbox, mask instance/semantic và visibility chính xác đến pixel. Ảnh AI có lỗi biến dạng và chữ giả mà mô hình phát hiện có thể học nhầm. Độ phân giải thấp hơn (768×432 so với 960×540) và không lặp lại được cảnh (không có chuỗi frame, không có camera chuẩn).
  - **Kết luận:** nên dùng CARLA cho ca cần kiểm soát hình học (khoảng cách, che khuất, nhãn chính xác), còn ảnh AI dùng để tăng đa dạng bối cảnh, thời tiết và ngoại hình người theo kiểu Việt Nam. Ảnh AI cần một lượt QC tay trước khi đưa vào tập huấn luyện.
