# ĐẶC TẢ KỸ THUẬT: ĐẠI TU ĐỒ HỌA, HIỆU ỨNG & GAME FEEL (OVERGEARED HERO PROTOTYPE)

## 1. MỤC TIÊU CỐT LÕI (CORE OBJECTIVE)
Chuyển đổi toàn bộ đồ họa và cảm giác chơi (Game Feel / Juiciness) sang chuẩn phong cách trò chơi Overgeared Hero:
- Từng frame hoạt ảnh đều có sức sống (alive & dynamic).
- Đồ họa sprite procedural chi tiết, mang phong cách thợ rèn / dark fantasy RPG cao cấp.
- Cảm giác va đập (Hit impact) có trọng lượng, rung màn hình (screen shake), khựng hình khi chém trúng (hit stop).
- Cảm giác kéo thả, hợp nhất (Merge) bùng nổ như đập búa vào đe rèn kim loại trong lò lửa.

---

## 2. CHI TIẾT ĐỒ HỌA SPRITE PROCEDURAL TỪNG FRAME

### 2.1. Nhân vật Hero (Chibi Knight Overgeared)
- **Sprite cấu tạo:**
  - Mũ giáp sắt sáng bóng có khe mắt phát sáng xanh ngọc bích, trên đỉnh mũ có chùm lông đỏ phất phơ theo chuyển động.
  - Áo giáp thân nạm viền vàng, áo choàng đỏ bay phấp phới phía sau theo nhịp thở.
  - Tay phải cầm thanh kiếm lớn (Greatsword), lưỡi kiếm kim loại ánh bạc có rãnh khắc cổ tự phát sáng.
  - Khi có Khiên trong balo: Tay trái cầm thêm khiên phòng hộ.
- **Hoạt ảnh Frame-by-Frame:**
  - **Idle (Chờ):** Nhấp nhô thở theo chu kỳ sin (bobbing up/down), áo choàng đu đưa nhẹ nhàng.
  - **Attack (Tung đòn):** Lùi nhẹ lấy đà 1 frame, sau đó chém bổ tới trước cực nhanh kèm vệt kiếm khí (sword arc trail) sáng lóa.
  - **Hit / Hurt:** Nhấp nháy trắng (flash brightness 2.5), thụt lùi nhẹ 4px.

### 2.2. Quái vật & Boss (Monsters & Bosses)
- **Wave 1-2: Slime Quái Thạch:**
  - Mắt tròn to ngây thơ, thân dạng thạch trong suốt có bọt khí nổi bên trong.
  - Hoạt ảnh: Nhún nhảy co giãn (Squash & Stretch) 2 nhịp nhảy 1 lần. Khi bị chém bị nén dẹp rồi bật lại.
- **Wave 3-4: Skeleton (Chiến Binh Bộ Xương):**
  - Khung xương trắng ngà, mắt phát ánh lửa đỏ rực, tay cầm kiếm gỉ và khiên vỡ.
  - Rung lắc khi bị trúng đòn, xương va vào nhau tạo tiếng lách cách.
- **Wave 5: Orc Chieftain (Tiểu Boss):**
  - Cơ bắp lực lưỡng màu xanh rêu, răng nanh chìa ra ngoài, đội mũ sừng thú, tay cầm búa tạ khổng lồ.
  - Tấn công: Dộng búa xuống đất làm nứt sàn và rung chuyển màn hình.
- **Wave 6-9: Hắc Pháp Sư & Quái Đá Golem:**
  - Golem đá khổng lồ mắt phát sáng cam dung nham; Pháp sư bay lơ lửng tung cầu hắc ám.
- **Wave 10: Dungeon Dragon (Đại Boss Long Tộc):**
  - Rồng đỏ hung tợn, đôi cánh đập liên tục tạo gió bụi, đuôi gai ngoe nguẩy.
  - Kỹ năng: Há miệng tích năng lượng rồi phun luồng lửa thiêu đốt toàn bộ đấu trường.

### 2.3. Balo & Lưới Ô (Backpack Matrix)
- Phong cách da thuộc cao cấp của thợ rèn:
  - Khung viền túi da có đường chỉ may kép màu kem vàng.
  - 4 góc đính kim loại mạ đồng khắc đinh tán hình bát giác.
  - Các ô lưới có hiệu ứng đổ bóng chìm (inset shadow) tạo chiều sâu 3D như ngăn túi da thật.
  - Khi rê đồ hợp lệ: Ô sáng viền ngọc lục bảo (Emerald Green) kèm hiệu ứng phát sáng nhẹ (soft pulse).
  - Khi rê đồ lên món trùng (chuẩn bị merge): Ô chuyển sang viền vàng kim óng ánh, món bên dưới rung lắc phấn khích (anticipation wobble).

### 2.4. Trang bị trong Balo (Overgeared Equipment Art)
- **Kiếm (Sword - 1x2):**
  - T1 Kiếm Sắt Gỉ: Mũi kiếm vát, lưỡi có vết mẻ.
  - T2 Kiếm Hiệp Sĩ: Lưỡi thép xanh phản quang, chuôi nạm ngọc xanh.
  - T3 Kiếm Thánh: Lưỡi kiếm tỏa hào quang vàng trắng, chuôi có cánh thiên thần.
  - T4 Kiếm Hỏa Long (Dragon Slayer): Lửa bập bùng cháy dọc thân kiếm, khắc vảy rồng đỏ rực.
- **Khiên (Shield - 1x2):**
  - T1 Khiên Gỗ tròn viền sắt.
  - T2 Khiên Sắt hoa văn đầu sư tử dập nổi.
  - T3 Khiên Hộ Vệ Thần Thánh phát sáng viền tím vương giả.
- **Áo Giáp (Armor - 2x2):**
  - Áo giáp hiệp sĩ toàn thân: Cầu vai đúc nổi kim loại dày, khiên ngực bảo vệ tim, dây đai thắt lưng da.
- **Ngọc Lửa (Fire Gem - 1x1):**
  - Viên ruby đỏ hình thoi phát sáng rực rỡ, liên tục tỏa ra các hạt tro tàn bay lên.
- **Bình Máu (Life Potion - 1x1):**
  - Bình thủy tinh tròn cổ thắt nơ da, bên trong là chất lỏng màu đỏ thẫm có bọt khí sủi tăm liên tục.

---

## 3. HIỆU ỨNG TƯƠNG TÁC & COMBAT FEEL (JUICINESS)
1. **Hit Stop (Frame Freeze):** Ngừng frame đấu trường 45ms khi Hero đánh chí mạng (CRIT) hoặc tiêu diệt Boss, làm đòn đánh có trọng lượng cực lớn.
2. **Screen Shake:** Rung chấn màn hình (biên độ 6-12px) khi Boss ra đòn hoặc khi kiếm chém trúng.
3. **Slash Arc & Spark Burst:** Mỗi nhát chém xuất hiện vệt kiếm khí bán nguyệt sáng rực (vệt chém mở góc 120 độ) kèm 10-15 hạt tia lửa kim loại bắn tung tóe.
4. **Parabolic Damage Numbers:** Số sát thương bay vồng lên hình cầu ốc, số thường màu trắng/vàng, số Crit màu đỏ viền vàng cực đại to gấp 2 lần có chữ "CRIT!".
5. **Coin Flying Particles:** Quái chết vỡ òa thành 5-8 đồng xu vàng bay cong vút về phía túi tiền góc trên, kèm chuỗi âm thanh "ting ting ting".
6. **Merge Blacksmith Strike:** Thả ghép 2 món đồ:
   - Màn hình chớp trắng 80ms.
   - Hình ảnh chiếc búa thợ rèn gõ xuống đe rèn.
   - Âm thanh vang tiếng "KENGGG!" sắc ngọt của kim loại được tôi luyện.
   - Hạt sao kim tuyến nổ tung 360 độ xung quanh món đồ mới nâng cấp.
