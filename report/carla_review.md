# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, đèn đường vàng, mặt đường hơi ẩm, có vài vệt phản sáng nhưng không thấy hạt mưa hay vệt mưa trong không khí, sương 12 gần như không thấy. Xe buýt Fuso Rosa trắng nằm vuông góc ngang đường, cách xe khoảng 10 m, đè lên vạch vàng giữa đường. Người đi bộ (đồng phục kaki) đứng giữa hai bánh xe buýt, bước ngang. Không thấy xe con phía trước như kịch bản yêu cầu, không có xe nào khác trong khung. Đúng S-01 về bố cục bus + người, sai về mưa và mật độ.
- Nhận xét nhãn: Box bus (224,73,579×242) sát thân xe, có lấn thêm khoảng 30 px bên phải vì tính cả gương chiếu hậu; mask bus khớp. Box person 42×128 sát, vis=1.00 đúng. 14 xe trong danh sách đều `null`/vis=0 (bị che hoàn toàn), lọc bỏ là đúng. Không thấy vật nào nhìn được mà thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa lên 70–80 và bật `precipitation_deposits` ≥ 50 để có vệt mưa và vũng nước rõ; đặt xe con dẫn đầu (lead car) ở 6–8 m cùng làn để thực sự thấy trong khung.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, đèn đường sáng phía trên, mặt đường ướt có phản xạ đèn rõ hơn ảnh 01 nhưng vẫn không có mưa rơi. Lỗi mô phỏng rõ: cây thông mọc xuyên qua nóc và cửa sổ xe buýt (bus spawn trùng chỗ cây). Đầu xe buýt sát bức tường đá bên phải. Người đi bộ đứng sát bánh trước, gần như dính vào bus. Không có xe con nào thấy được dù danh sách có 39 xe.
- Nhận xét nhãn: Box bus rộng 659 px, vis=0.94 vì tán cây che phần nóc; mask có lỗ chỗ cây, hợp lý về hình học nhưng chính cảnh thì phi thực tế. Box person 48×145 sát, vis=1.00 đúng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại ảnh này khỏi tập train (vật thể xuyên nhau). Khi đặt bus cần kiểm tra va chạm với static mesh (cây, tường) và dời spawn point; nên dùng spawn point trên làn đường thay vì đặt tay ngang đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đêm tại ngã tư rộng có cột đèn và đèn tín hiệu, mặt đường khô, gần như không có phản xạ nước, không có mưa. Bus nằm ngang giữa ngã tư, nhìn rõ toàn thân. Người đi bộ đứng trước bánh sau bus. Cảnh trống, không có xe khác. Sai kịch bản về thời tiết (mưa 42) và mật độ.
- Nhận xét nhãn: Box bus sát, vis=0.99; box person 40×120 sát, vis=1.00. 5 xe còn lại `null`, đúng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư rất trống: tăng mật độ xe thực tế bằng Traffic Manager (spawn 40 xe gần ego trong bán kính 80 m chứ không rải khắp bản đồ). Thêm mưa và đường ướt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, đèn đường, đường hơi ướt. Thân cây bên trái che phần đuôi bus. Người đi bộ đứng trên vỉa hè/mép đường cạnh đuôi bus, không thật sự băng qua trước bus. Có 1 xe con đỏ bên phải, phía sau bus, đang bật đèn. Không có mưa rơi.
- Nhận xét nhãn: Box bus 533×230, vis=0.93 (cây che), mask khoét đúng chỗ thân cây. Box person 44×123 đúng. Box car #16 (774,227,129×39) sát xe đỏ, vis=1.00. Box person nằm lọt trong box bus, nên đánh dấu quan hệ chồng lấn khi train. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh vì có thêm car và vật che (cây), nhưng người đứng trên vỉa hè không đúng hành vi "băng qua": cần đặt điểm đến của walker ở bên kia đường để có quỹ đạo cắt ngang làn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đêm, khu phố có chậu hoa, vỉa hè lát gạch. Bus rất gần (box rộng 713 px, ~8 m), bị nghiêng: bánh sau lơ lửng, bánh trước leo lên bậc vỉa hè, thân xuyên vào mép đường. Người đi bộ đứng trước bus. Phía xa có quầy hàng màu đỏ (không phải xe). Không có mưa.
- Nhận xét nhãn: Box bus 713×316 sát (gồm gương). Box person 46×156 đúng. Car #4 có box 77×5 px, vis=0.012, chỉ là một dải mỏng dưới gầm bus, nên lọc (cao 5 px, dưới ngưỡng 20 px). Quầy đỏ không phải xe nên không cần nhãn.
- Cần cải thiện kịch bản: Loại hoặc đánh dấu lỗi vật lý: bus spawn trên mép vỉa hè gây nghiêng. Đặt bus trên mặt đường phẳng, bật physics vài tick để xe tiếp đất trước khi chụp. Khoảng cách 8 m gần hơn yêu cầu 10–12 m.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm, khu nhà ở, mặt đường tối khô, không có phản xạ, không có mưa. Bus ngang đường, cách ~11 m, đúng góc. Người đi bộ đi trước bánh trước bus. Cảnh rất trống. Đúng bố cục S-01, sai thời tiết.
- Nhận xét nhãn: Box bus 628×255, box person 44×138 sát, vis đúng. 10 xe khác đều `null`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm mưa + `wetness` cao; đa dạng hóa người đi bộ (đổi blueprint walker, có người mặc áo mưa, cầm ô) vì người này trùng với các ảnh trước.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, đường ướt có vũng phản chiếu đèn, gần với đêm mưa nhất từ đầu lô nhưng vẫn không có hạt mưa. Bus ngang đường, bánh sau leo lên vỉa hè bên trái. Xe Tesla xanh đậu bên trái, người đi bộ đứng trước bus. Có đèn đỏ tín hiệu phía xa.
- Nhận xét nhãn: Box car #12 (0,233,207×71) vis=0.94 sát, bị cắt ở mép trái ảnh, nên thêm cờ `truncated`. Car #7 box 82×18 vis=0.18 chỉ thấy qua khe gầm bus: quá mỏng, nên lọc. Box bus và person sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh tốt về mặt đường ướt; giữ. Tăng mưa để có vệt mưa và giọt trên kính; nên đặt bus hoàn toàn trên lòng đường, không leo vỉa hè.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Không phải ngoài trời: bus nằm trong hầm/đường chui có trần bê tông, đèn huỳnh quang trắng, tường gạch men. Đầu sau bus xuyên vào cột bê tông bên trái. Sàn ướt bóng loáng dù ở trong hầm (mưa không thể rơi vào). Người đi bộ là nhân vật nữ, đứng cạnh đuôi bus. Sai kịch bản: không phải đường phố đêm mưa.
- Nhận xét nhãn: Box bus vis=0.99 dù cột bê tông chồng lên đuôi xe, thực tế bus xuyên vào cột chứ không bị che. Car #2 box 38×9 vis=0.03 chỉ là mép xe dưới gầm, nên lọc. Box person 49×138 đúng.
- Cần cải thiện kịch bản: Loại khỏi lô S-01 hoặc tách thành kịch bản "hầm". Lọc spawn point nằm trong tunnel của Town03; kiểm tra bus không giao với static mesh.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đêm, đường ướt có vệt phản sáng, khu nhà trắng. Bus rất gần (~9 m) và đầu xe gần như chạm tường nhà; bánh trước bus nằm trên mép vỉa hè. Người đi bộ đi giữa hai bánh, trước bus. Không có xe khác, không thấy mưa rơi.
- Nhận xét nhãn: Box bus 614×275 sát. Box person 43×133 vis=1.00 đúng. 6 xe `null`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cảnh lặp lại đúng một bố cục (bus ngang + 1 người) ở vị trí mới; nên random thêm góc bus (lệch 10–30° so với vuông góc) và khoảng cách 8–15 m để mô hình không học thuộc kích thước bus.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đêm, khu dân cư có bãi cỏ, đường cong. Bus nằm ngang phần đường cong, đầu xe chồm lên bãi cỏ. Người đi bộ đi sát bánh sau bus, gần như chạm. Đường khô, có ánh đèn pha chiếu lên cỏ. Không có mưa, không có xe khác.
- Nhận xét nhãn: Box bus vis=0.98 sát. Box person 45×129 nằm chồng lên bánh sau, mask tách đúng người với bánh xe. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đường cong khiến bus nằm lên cỏ: chọn spawn trên đoạn đường thẳng. Người đi bộ nên cách bus ≥ 1 m (khoảng hở thật khi băng qua trước xe).

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đêm, đường rộng, tường gạch và cây bên phải, có cột đèn. Mặt đường hơi ướt có vệt sáng. Bus ngang đường cách ~11 m, đầu xe lấn lên vỉa hè cỏ. Người đi bộ trước bus. Không có xe khác, chỉ 3 đối tượng trong danh sách.
- Nhận xét nhãn: Box bus 544×239 và person 38×115 sát. Không thiếu nhãn. Người khá nhỏ (115 px cao) nhưng vẫn rõ.
- Cần cải thiện kịch bản: Mật độ thực tế thấp hơn nhiều so với 40 xe/20 người; chỉ 3 actor trong frame. Cần spawn traffic quanh ego hoặc tăng `density` cục bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đêm, phố nhà tầng có cửa cuốn. Bus rất gần (box rộng 680 px, chiếm gần hết bề ngang), đường ướt nhẹ. Người đi bộ đứng trước bánh sau, chồng lên bánh. Không có xe nào thấy được dù danh sách có 35 xe.
- Nhận xét nhãn: Box bus (46,32,680×302) sát. Box person 52×146 đúng. 34 xe `null`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bus quá gần so với 10–12 m; chuẩn hóa khoảng cách. Người đứng ngay mép bus nên đặt lệch ra phía camera 1–2 m để có ca người "ló ra" khỏi bus.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, đường dốc cạnh tường đá, có vệt đèn pha chiếu sáng loá lên tường. Đầu bus xuyên vào tường đá. Đường ướt có phản xạ. Người đi bộ đứng trước bus. Phía sau bên trái bus có một xe con bị che phần lớn.
- Nhận xét nhãn: Car #17 box 23×29 vis=0.27: vừa trên ngưỡng 20 px nhưng bị che nhiều, nên giữ với cờ `occluded` hoặc lọc tùy chính sách (đề xuất lọc vì vis < 0.3). Car #2 box 80×6 vis=0.03 dưới gầm bus, lọc. Box bus và person sát.
- Cần cải thiện kịch bản: Bus xuyên tường: kiểm tra va chạm khi spawn. Vệt đèn trên tường gây cháy sáng, hữu ích cho ca ngược sáng nhưng nên ghi chú.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, đèn đường, đường hơi ướt. Bus ngang đường, cách ~11 m. Người đi bộ đi trước bus. Xe thể thao đỏ đỗ bên phải phía sau bus, bị cắt ở mép phải ảnh. Không có mưa.
- Nhận xét nhãn: Car #14 box (779,227,181×59) vis=0.97 sát nhưng chạm mép phải ảnh, cần cờ `truncated`. Box bus 615×263, person 48×140 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh ổn về nhãn. Nên có xe con chạy trong làn đối diện/cùng làn để mật độ giống giờ đêm thật, và thêm mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, đường ướt có vũng nước phản chiếu đèn khá rõ. Đầu bus sát/xuyên vào tường đá bên phải. Người đi bộ đứng sát đầu bus cạnh bánh trước. Không có xe khác thấy được dù danh sách có 42 xe.
- Nhận xét nhãn: Box bus 564×230 và person 38×122 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tường đá ở phải lặp lại nhiều ảnh (13, 15, 30): nhiều frame lấy cùng một đoạn đường. Nên chọn spawn point trải đều bản đồ, giới hạn ≤ 3 frame cho mỗi vị trí.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm, công viên có ghế đá, thùng rác, bụi cây. Có 2 người: người kaki đứng sát bánh trước bus và một phụ nữ áo xanh đứng trên vỉa hè bên phải, cạnh đầu bus, hoàn toàn không bị che. Đường ướt có vệt đèn. Kịch bản muốn người thứ hai "khuất sau bus" nhưng ở đây người thứ hai lộ hoàn toàn.
- Nhận xét nhãn: Box person #3 48×145 và person #7 (759,187,53×187) sát, vis=1.00 đúng. Box bus 629×271 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh có giá trị vì có 2 người với ngoại hình khác nhau. Để có ca "khuất sau bus", đặt người thứ hai ở phía bên kia bus (cách 1–2 m) để chỉ ló đầu/chân qua gầm hoặc qua đầu xe (vis 0.2–0.6).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đêm, tường gạch, cây. Bus rất gần, nghiêng: bánh sau phía xa lơ lửng, thân bus xoay lệch so với mặt đường. Người đi bộ đứng ở đuôi bus bên trái. Đường ướt nhẹ, không có xe khác, chỉ 3 actor.
- Nhận xét nhãn: Box bus 656×298 sát. Box person 53×148 đúng, chồng một phần lên bánh sau. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bus bị nghiêng do spawn chưa tiếp đất: chụp sau khi physics ổn định (≥ 20 tick). Tăng actor quanh ego.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, đường có mũi tên rẽ, hàng rào gỗ, cây xanh. Bus rất gần (box rộng 726 px). Đường ướt có phản sáng đèn. Người đi bộ đi trước bus. Không có xe khác, không có mưa.
- Nhận xét nhãn: Box bus 726×292 và person 52×163 sát, vis đúng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh sạch nhưng giống hệt các ảnh khác về bố cục. Cần biến thể: bus đi chéo, người chạy, người cầm ô, nhóm 2–3 người.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đêm ở ngã tư có đèn tín hiệu đỏ, nhà gạch đỏ. Bus ngang ngã tư, cách ~12 m. Người đi bộ đứng ngay vạch dừng, trước bus. Mặt đường có vết loang ướt. Không có xe nào khác dù ở ngã tư.
- Nhận xét nhãn: Box bus 582×237 sát. Box person 27×126 hẹp nhưng đúng (người quay nghiêng). Không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư mà không có xe chờ đèn là thiếu thực tế: spawn 3–5 xe dừng ở vạch hướng đối diện. Thêm mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đêm dưới cầu cạn/đường sắt trên cao (dầm thép phía trên), nhà phố hai bên. Đầu bus xuyên vào cột bê tông của cầu. Người đi bộ đứng trước bánh trước. Đường ướt nhẹ. Dưới cầu thì mưa sẽ bị che nên không đúng "đêm mưa".
- Nhận xét nhãn: Box bus 594×258 vis=0.99 dù cột chồng lên đầu xe (do xuyên, không phải che). Box person 41×128 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại khỏi S-01 hoặc gắn tag "dưới cầu". Lọc spawn point dưới cầu cạn; kiểm tra va chạm bus với cột.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, khu cảng có đèn vàng phía xa. Bus ngang đường, rất gần. Xe Tesla đen đậu sau đuôi bus bên trái, bật đèn pha. Người đi bộ đứng ở đuôi bus. Đường có vệt sáng phản xạ. Không có mưa.
- Nhận xét nhãn: Car #4 box (49,234,129×77) vis=0.58, bị đuôi bus che một nửa, nên giữ với cờ `occluded`. Car #2 box 6×2 vis=0.001 là nhiễu, phải lọc. Box bus và person sát.
- Cần cải thiện kịch bản: Ảnh tốt cho ca che khuất xe. Tăng mưa; thêm vài frame xe Tesla chạy ra khỏi bus để có chuỗi vis từ 0.3 đến 1.0.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại trong hầm: tường gạch men, đèn huỳnh quang, trần thấp. Cột bê tông lớn bên trái che đuôi bus. Đầu bus chạm tường hầm. Ánh sáng vàng nhợt, không có mưa (không thể có trong hầm). Người đi bộ trước bánh trước.
- Nhận xét nhãn: Box bus vis=0.86, mask khoét đúng phần cột che. Box person 44×137 đúng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại khỏi S-01 (không phải đêm mưa ngoài trời). Nếu muốn giữ ca hầm thì tách thành kịch bản riêng với ánh sáng hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới cầu cạn, có ghế đá, bụi cây, nhà gạch. Ánh sáng vàng ấm khá sáng. Đầu bus xuyên vào tòa nhà bên phải. Người đi bộ trước bus. Sàn hơi bóng. Không có xe khác, chỉ 3 actor. Không có mưa.
- Nhận xét nhãn: Box bus 683×282 sát. Box person 49×153 sát. Vật đen ở mép phải dưới là chân cột đèn, không cần nhãn.
- Cần cải thiện kịch bản: Loại hoặc dời spawn: bus giao với nhà. Lô có quá nhiều frame dưới cầu/hầm (08, 20, 22, 23, 24, 26), làm giảm số frame thật sự "đêm mưa".

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm, rất tối ở nửa trái. Cột bê tông lớn che giữa thân bus. Bánh trước bus lơ lửng trên mặt đường. Người đi bộ đứng trong bóng tối trước cột, gần như không phân biệt được với nền. Ánh sáng đèn hầm làm cháy sáng phía xa.
- Nhận xét nhãn: Box bus (109,59,628×274) vis=0.66, mask bị cột chia làm hai mảnh nhưng vẫn là một instance, đúng. Box person 53×150 vis=1.00 về hình học, nhưng trên ảnh gần như không thấy vì quá tối: visibility chỉ tính che khuất, không tính độ tương phản. Nên giữ như ca khó và gắn thêm cờ "low-light".
- Cần cải thiện kịch bản: Ca khó có giá trị (người tối, bus bị cột che) nhưng không thuộc S-01. Sửa bus lơ lửng; nếu giữ ca hầm thì ghi rõ trong kịch bản.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối nhất lô, khu dân cư, có vạch sang đường (zebra). Người đi bộ đi trên vạch sang đường, ngay trước bus. Xe con đỏ ló ra sau đầu bus bên phải. Đường ướt có vệt phản xạ đèn đỏ. Đây là frame khớp S-01 nhất về ánh sáng và hành vi người.
- Nhận xét nhãn: Car #6 box 57×36 vis=0.46, che một nửa, giữ với `occluded`. Car #2 box 3×3 vis=0.002, lọc. Box bus 547×248 và person 33×117 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Dùng frame này làm mẫu: chọn thêm điểm có vạch sang đường. Vẫn cần thêm mưa rơi và giọt trên kính.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu cạn, đèn vàng, mặt đường hơi ướt. Đầu bus xuyên vào tường gạch bên phải. Người đi bộ đứng trước bus. Phía xa trái có một xe rất nhỏ.
- Nhận xét nhãn: Car #4 box 9×4 vis=1.00: quá nhỏ (dưới 20×20 px), nên lọc. Box bus 654×279 và person 48×146 sát.
- Cần cải thiện kịch bản: Thêm điều kiện lọc theo kích thước box khi xuất nhãn (bỏ box < 20 px). Đổi spawn ra ngoài cầu cạn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, tường đen lớn bên trái che đuôi bus. Bus nằm chéo, bánh trước lơ lửng. Người đi bộ đứng ở mép tường, trong bóng tối, gần như không nhìn thấy trên ảnh RGB. Có vệt đèn xe ở chân tường. Đường ướt.
- Nhận xét nhãn: Box bus (342,78,492×243) vis=0.80, mask đúng phần lộ ra. Box person 29×131 vis=1.00 nhưng người gần như hòa vào tường tối; box cũng chỉ rộng 29 px. Giữ như ca khó, cần thêm cờ low-light.
- Cần cải thiện kịch bản: Ca "người ló ra từ chỗ tối" có giá trị; nên thêm vài frame người đã bước ra vùng sáng để mô hình học được cả chuỗi. Sửa bus lơ lửng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm, phố nhà tầng có cửa cuốn. Bus rất gần. Người kaki đứng sát đầu bus; một người thứ hai áo kẻ caro đứng trên vỉa hè bên phải xa. Đường ướt có phản sáng. Không có mưa, không có xe khác thấy được.
- Nhận xét nhãn: Person #3 box 53×152 sát. Person #29 box (904,207,40×92) vis=1.00, đúng nhưng chạm gần mép phải. Box bus 670×274 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Người thứ hai lại không bị bus che như kịch bản nêu. Thêm frame người đi ra từ sau bus (vis thấp). Tăng xe đỗ dọc phố.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đêm, ngã tư có đèn tín hiệu, cột đèn đứng ngay trước đầu bus. Đường khô, không có phản xạ, không có mưa. Người đi bộ đứng trước bánh sau bus. Không có xe khác.
- Nhận xét nhãn: Box bus 598×245 vis=0.98, cột đèn che một dải ở đầu xe, mask tách đúng. Box person 40×131 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đường khô hoàn toàn trái với mưa 42: kiểm tra lại weather thực sự được áp dụng (đọc lại `world.get_weather()` sau khi set) và ghi `applied` như ở `sim/pilot/applied.yaml`.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, cạnh tường đá có vệt đèn pha cháy sáng; đầu bus xuyên vào tường. Cột đèn bên trái. Đường ướt nhẹ. Người đi bộ trước bánh trước bus. Không có mưa, không có xe khác thấy được.
- Nhận xét nhãn: Car #2 box 81×11 vis=0.09 là phần xe sau gầm bus, nên lọc. Box bus 539×226 và person 38×117 sát.
- Cần cải thiện kịch bản: Lại đúng đoạn tường đá như ảnh 13, 15: giảm frame trùng vị trí. Kiểm tra va chạm bus/tường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không có mưa thật.** Cả 30 ảnh không có hạt/vệt mưa trong không khí, không có giọt trên kính; chỉ một phần ảnh có mặt đường ướt, vũng phản chiếu (07, 15, 25…), còn nhiều ảnh đường khô hẳn (03, 06, 29). Mưa 42 và sương 12 trong kịch bản gần như không thể hiện. Ngoài ra 7 ảnh nằm trong hầm hoặc dưới cầu cạn (08, 20, 22, 23, 24, 26, 27), nơi mưa không thể rơi tới.
  2. **Bus đặt sai vật lý và lặp bố cục.** Bus luôn nằm vuông góc ngang đường, nhìn ngang, chiếm 490–730 px bề ngang (cùng một tư thế ở cả 30 ảnh). Khoảng 12 ảnh bus xuyên vào cây, tường, cột, nhà (02, 08, 09, 13, 15, 20, 22, 23, 24, 26, 30…) hoặc nghiêng, lơ lửng bánh, leo vỉa hè (05, 10, 17, 24, 27). Một số đoạn đường lặp lại (tường đá ở 13, 15, 30).
  3. **Người và mật độ không đa dạng.** Người chính ở cả 30 ảnh đều mặc cùng bộ đồng phục kaki (chỉ khác mặt/tóc giữa vài ảnh), luôn đứng/đi trước bus với dáng gần giống nhau. Chỉ 2 ảnh có người thứ hai (16, 28) và cả hai đều lộ hoàn toàn, không có ca "khuất sau bus". Danh sách nhãn có tới 40 xe nhưng chỉ ~8 ảnh thấy xe con, "xe con phía trước" không xuất hiện ở frame nào (luôn `null`). Về nhãn: box và mask sát vật, không thấy vật nào thiếu nhãn, nhưng có 9 box rác cần lọc (dải xe dưới gầm bus vis < 0.1, box 2–11 px cao, box 9×4) và người trong bóng tối được ghi vis=1.00 dù gần như không nhìn thấy (24, 27).
- Tình huống còn thiếu: mưa rơi thực sự và giọt mưa trên kính; người thứ hai khuất một phần sau bus (vis 0.2–0.6) hoặc vừa bước ra từ sau bus; trẻ em, người cầm ô, mặc áo mưa, nhóm người, người chạy; bus đỗ dọc lề (đúng tình huống thật) thay vì nằm ngang đường; xe con dẫn đầu và xe đối diện có đèn pha gây chói; xe máy (phổ biến ở Việt Nam) và giao thông đông; các khoảng cách khác nhau (5–25 m) và góc bus khác nhau.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: `rain` 70–90, `precipitation_deposits` 60–80, `wetness` 80, `fog` 15–25, `sun_altitude` −15 đến −8; sau khi set đọc lại `world.get_weather()` và lưu `applied.yaml` để kiểm chứng.
  - Vị trí: chỉ dùng spawn point ngoài trời của Town03 (loại tunnel, dưới cầu), tối đa 3 frame/vị trí; ưu tiên chỗ có vạch sang đường như ảnh 25.
  - Bus: đỗ dọc lề phải (hướng song song làn) ở 8–15 m, góc lệch ngẫu nhiên 0–30°; kiểm tra va chạm với static mesh trước khi chụp, đợi ≥ 20 tick để xe tiếp đất.
  - Người: random 5–10 blueprint walker khác nhau (có trẻ em), 1–3 người/frame, ít nhất 30% frame có người khuất sau bus vis 0.2–0.6; quỹ đạo walker cắt ngang làn ego.
  - Xe: spawn 15–25 xe trong bán kính 80 m quanh ego bằng Traffic Manager, bắt buộc xe dẫn đầu cùng làn 6–10 m.
  - Nhãn: khi xuất bỏ box cao/rộng < 20 px hoặc vis < 0.1, thêm cờ `truncated` cho box chạm mép ảnh, thêm cờ low-light dựa trên độ sáng trung bình trong mask.
