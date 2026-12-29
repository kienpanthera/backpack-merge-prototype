# TÀI LIỆU THIẾT KẾ & ĐẶC TẢ KỸ THUẬT: BACKPACK MERGE RPG PROTOTYPE
Dự án: Overgeared Backpack Merge RPG (Bản Prototype độc lập)
Nền tảng: Web Mobile HTML5 / Canvas / JavaScript (Chạy mượt cả trên PC & Mobile Touch)

---

## 1. MỤC TIÊU & TỔNG QUAN GAMEPLAY
Bản prototype tập trung kiểm chứng trải nghiệm cốt lõi của thể loại **Inventory Management + Merge + Auto-Battler**:
1. Người chơi có một **Balo (Backpack)** có kích thước ô giới hạn ($4 \times 5$ hoặc $5 \times 5$).
2. Các trang bị có hình dạng hình học khác nhau ($1 \times 1$, $1 \times 2$, $2 \times 2$).
3. Kéo thả 2 trang bị cùng loại & cùng Tier để **Merge** lên trang bị cấp cao hơn với chỉ số vượt trội.
4. Nhân vật (Hero) phía trên tự động chiến đấu với quái vật và Boss theo từng đợt (Waves).
5. Chỉ những trang bị được sắp xếp hợp lệ **bên trong Balo** mới cộng dồn chỉ số và hiệu ứng kích hoạt cho Hero.

---

## 2. PHÂN BỔ MÀN HÌNH (SCREEN LAYOUT)
- Tỷ lệ màn hình dọc: Chuẩn mobile (tương đương 9:16 hoặc responsive fit màn hình).
- **Phần trên (Upper - 42% chiều cao): BATTLE ARENA**
  - Background dungeon / sàn đấu cuộn nhẹ tạo cảm giác di chuyển.
  - Hero (bên trái): Thanh HP, Level, hoạt ảnh đánh (slash fx), số liệu thống kê (ATK, DEF, Crit, Speed).
  - Monster / Boss (bên phải): Thanh HP, tên quái vật, số đợt (Wave X / Y), hoạt ảnh trúng đòn, popup sát thương nhảy số.
  - Bảng chỉ số tổng quan (Total Stats): Tổng hợp từ tất cả trang bị đang đặt trong Balo.
- **Phần dưới (Lower - 58% chiều cao): BACKPACK & MERGE MANAGEMENT**
  - **Grid Balo:** Lưới $4 \times 5$ ô vuông. Các ô hiển thị viền rõ ràng, có hiệu ứng highlight màu xanh (hợp lệ) hoặc màu đỏ (xung đột/ngoài lưới) khi kéo thả vật phẩm.
  - **Khay hàng chờ (Stash Bar - 5 ô):** Nơi chứa các trang bị mới nhận được từ việc đánh quái hoặc mở hòm/mua shop. Đồ ở đây không cộng chỉ số cho Hero.
  - **Khu vực điều khiển (Action Bar):** Nút "Mở rương đồ" (Rút đồ ngẫu nhiên bằng Gold kiếm được), Nút "Tự động sắp xếp" (Quick Sort/Auto-place), và Nút bán/hủy đồ (Trash area).

---

## 3. CƠ CHẾ VẬT PHẨM & MERGE (ITEMS & EVOLUTION)
### Danh mục vật phẩm cơ bản:
1. **Kiếm sắt (Sword - Kích thước $1 \times 2$ dọc hoặc $1 \times 1$):**
   - Tier 1: Rỉ sét (+5 ATK, Tốc đánh 1.0s)
   - Tier 2: Kiếm hiệp sĩ (+12 ATK, +5% Crit)
   - Tier 3: Kiếm thánh (+28 ATK, +12% Crit, chém lan)
   - Tier 4: Kiếm rồng (+65 ATK, +20% Crit, đốt cháy kẻ địch)
2. **Khiên chắn (Shield - Kích thước $1 \times 2$ hoặc $2 \times 2$):**
   - Tier 1: Khiên gỗ (+30 HP, +2 Giáp)
   - Tier 2: Khiên sắt (+80 HP, +6 Giáp)
   - Tier 3: Khiên hộ vệ (+180 HP, +14 Giáp, phản đòn 10%)
3. **Mũ giáp / Áo giáp (Armor - Kích thước $2 \times 2$):**
   - Tăng lượng lớn HP và chỉ số phòng thủ giảm sát thương nhận vào.
4. **Bình thuốc / Đá quý (Relic / Potion - Kích thước $1 \times 1$):**
   - Ngọc Lửa: Tăng +20% sát thương cho vũ khí đặt ở ô liền kề.
   - Ngọc Hồi Phục: Tự động hồi máu mỗi 3 giây cho Hero.
   - Bình Tốc Độ: Giảm thời gian hồi chiêu của vũ khí gần nhất.

### Logic Ghép (Merge Rule):
- Kéo Item A (loại X, Tier N) thả đè lên Item B (loại X, Tier N).
- Nếu hợp lệ: Item B biến mất, Item A nâng cấp lên (loại X, Tier N+1), phát hiệu ứng hạt (particles flash) và âm thanh nâng cấp vui tai.
- Nếu khác loại hoặc khác Tier: Hoán đổi vị trí (Swap) hoặc đẩy ra ô trống gần nhất.

---

## 4. CƠ CHẾ CHIẾN ĐẤU TỰ ĐỘNG (AUTO-COMBAT & PROGRESSION)
- **Tốc độ đánh & Hồi chiêu (Cooldown Bar):** Mỗi vũ khí trong balo có thanh nạp hồi chiêu riêng. Khi đầy thanh, Hero tung đòn đánh tương ứng.
- **Tính toán sát thương:**
  `Sát thương thực nhận = Max(1, Sát thương Hero - Giáp Quái)`.
  Có tỷ lệ chí mạng nhân 1.5 - 2.0 lần sát thương.
- **Tiến trình:**
  - Wave 1-4: Quái thường (Goblin, Slime, Bộ xương).
  - Wave 5: Tiểu Boss (Orc Chieftain) máu dày.
  - Wave 10: Đại Boss (Dungeon Dragon) có kỹ năng đặc biệt.
  - Đánh bại mỗi quái cho Gold để mua đồ mới hoặc nâng cấp ô chứa balo.

---

## 5. YÊU CẦU KỸ THUẬT BÀN GIAO CHO CLAUDE CODE
1. **Toàn bộ source code:** Được đóng gói gọn gàng, tự chứa (self-contained) trong 1 file `index.html` tích hợp mã HTML, CSS và JavaScript hiện đại.
2. **Hỗ trợ cảm ứng (Touch & Mouse):** Xử lý trơn tru cả sự kiện chuột (mousedown, mousemove, mouseup) trên PC và sự kiện chạm đa điểm (touchstart, touchmove, touchend) trên iOS Safari / Android Chrome.
3. **Đồ họa & Âm thanh:**
   - Vẽ đồ họa Procedural Canvas / Pixel Art sắc nét, có màu sắc rõ ràng theo cấp độ Tier.
   - Tích hợp Web Audio API (âm thanh chém, tiếng keng khi merge, tiếng tiền rơi, nhạc nền retro synth nhẹ nhàng có nút bật/tắt).
4. **Kiểm thử độc lập:** Chạy trực tiếp qua trình duyệt web không cần server phức tạp.
