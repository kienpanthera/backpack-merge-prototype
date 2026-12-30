# ĐẶC TẢ KỸ THUẬT: TÁI HIỆN 1:1 ĐỒ HỌA PIXEL ART (OVERGEARED HERO)

## 1. BẢNG MÀU & PHONG CÁCH TỔNG THỂ (PIXEL ART 16-BIT)
- **Palette màu:**
  - Nền bóng đêm / Dungeon tím than: `#0b0718`, `#150e2a`, `#231644`, `#321e5c`.
  - Neon Cyan (Màu chủ đạo của Hero & Kiếm thần): `#00f0ff`, `#38bdf8`, `#0284c7`, `#0c4a6e`.
  - Tím da thuộc Balo & Hood quái: `#4a2862`, `#6b3a8c`, `#8b4fb8`, `#2d173d`.
  - Vàng kim / Đồng rèn: `#f59e0b`, `#eab308`, `#fef08a`, `#78350f`.
  - Đỏ máu & Khiên: `#ef4444`, `#b91c1c`, `#7f1d1d`.
  - Xanh lục bảo (Pedestal & Rings): `#10b981`, `#059669`, `#047857`.
- **Độ phân giải & Tỷ lệ:** Chuẩn màn hình dọc điện thoại (9:16 hoặc 420x840px), font chữ Pixel / Retro Monospace đục lỗ chuẩn game thùng arcade.

---

## 2. BỐ CỤC 3 TẦNG CHUẨN 1:1 THEO ẢNH GỐC

### 2.1. Tầng 1: Đấu trường bóng đêm & Nhân vật (Battle Arena - 35% chiều cao)
- **Top Header:**
  - Banner đá tím: `[14] EINGANG DES SCHATTENTURMS` kèm icon Bánh răng cài đặt ở góc phải.
  - Viên nhộng tím hiển thị tiến trình: `1/12`.
- **Nhân vật Hiệp sĩ Bóng đêm (Hero - Bên trái):**
  - Thân bóng đen (Shadow silhouette), mũ giáp có 2 sừng nhọn viền xanh neon cyan, khe mắt hình chữ nhật phát sáng trắng rực rỡ.
  - Áo choàng xanh cyan bay phía sau.
  - Tay phải cầm kiếm vát xanh-trắng phát quang kim loại.
  - Tay trái cầm Khiên Hiệp Sĩ (Heater Shield) màu xanh cyan có viền trắng.
  - Đứng trên **vòng tròn ma thuật xanh lục (pedestal ring)** tỏa ánh sáng xanh dưới sàn.
  - Kèm một Pet tím nhỏ hình giọt nước có tai ở bên cạnh.
  - **Thanh chỉ số kép phân đoạn kiểu pixel:**
    - Thanh trên: Giáp/Mana xanh dương chia từng ô pixel `🛡️ 1341`.
    - Thanh dưới: Máu đỏ chia từng ô pixel `❤️ 5167`.
- **Quái vật Rogue Yêu Tinh (Enemy - Bên phải):**
  - Thân hình chibi mặc áo choàng tím có mũ trùm đầu tai thú nhọn.
  - Tay giương cây cung gỗ có mũi tên sẵn sàng bắn.
  - Đứng trên vòng hào quang đỏ thẫm/tím.
  - Thanh máu đỏ chia ô pixel: `22.0K ❤️`.

### 2.2. Tầng 2: Balo du hành Bọc da tím (Backpack Satchel - 38% chiều cao)
- **Nắp túi da tím phía trên:**
  - Góc trái: Viên đá ma pháp `💎 5/5`.
  - 2 Thẻ bài Anh hùng/Familiar viền tím nạm sao `★★★` màu xanh cyan:
    1. Thẻ Cáo/Linh thú màu vàng cam.
    2. Thẻ Hiệp sĩ tóc trắng mũ giáp.
  - Nắp túi giữa có dập chìm huy hiệu dấu chân thú `🐾`.
- **Lưới Balo chính:**
  - Lưới **5 cột × 6 hàng** viền pixel tím đậm, nền ô tối `#18102b`.
  - Cột phụ thứ 6 bên phải màu xám có vạch kẻ xéo biểu thị vùng bị khóa chờ mở rộng.
- **Bộ Sprite Trang bị Pixel Art 16-bit nguyên bản:**
  - **Song đao/Trăng khuyết xanh ngọc (2x2):** 2 lưỡi liềm cong sắc lẹm nối chuôi nạm ngọc.
  - **Kiếm thánh thẳng đứng (1x2):** Cán vàng, chuôi chữ thập, lưỡi thép xanh sắc bén.
  - **Khiên đỏ (1x2):** Khiên hiệp sĩ hình khiên nhọn màu đỏ viền bạc.
  - **Vòng ngọc xanh (1x1):** Vòng ngọc lục bảo phát sáng.
  - **Găng tay thép (1x1):** Găng tay giáp sắt xám bạc.
  - **Bình máu đỏ (1x1):** Bình thủy tinh có chất lỏng đỏ nút bần.
  - **Mũ giáp cam (1x1):** Mũ sắt chiến binh màu cam đất.
  - **Ngọn đuốc xanh/Lửa xanh (1x1):** Bó đuốc ngọn lửa lục bập bùng.

### 2.3. Tầng 3: Sàn gỗ Tavern & Shop Bệ đá (Shop & Controls - 27% chiều cao)
- **Sàn gỗ quán rượu (Staging Area):**
  - Mặt sàn bằng các thanh gỗ nâu ấm áp, vệt sáng nến lung linh.
  - Các trang bị dự bị nằm trực tiếp trên sàn gỗ: Áo giáp hiệp sĩ màu nâu cam (2x2), Bình máu (1x1), Mũ giáp (1x1), và **Heo đất vàng phát sáng `🪙` (1x1)**!
- **Hệ thống 4 bệ đá mua sắm (Shop Pedestals):**
  - 4 bệ đá 3D hình khối chữ nhật viền kim loại:
    - Bệ 1: Có đệm vải xanh lục trên mặt bệ, giá `🪙 4` [icon khóa].
    - Bệ 2: Mặt bệ xám, giá `🪙 3` [icon khóa].
    - Bệ 3: Mặt bệ xám, giá `🪙 3` [icon khóa].
    - Bệ 4: Mặt bệ xám, giá `🪙 4` [icon khóa].
  - Thanh tỉ lệ xuất hiện phẩm chất đồ bên dưới: `80% (Xám) · 20% (Xanh) · 0% (Lam) · 0% (Tím)`.
  - Nút Nâng cấp Level Shop `🪙+1` và Nút Đổi trang bị (Reroll) `🪙 1`.
  - Khung hiển thị tổng số tiền vàng ở giữa: `🪙 9`.
- **Nút Bắt đầu Chiến đấu (Action Button):**
  - Nút chữ nhật to bản màu vàng kim / da bò `⚔️ KAMPF STARTEN` (hoặc `⚔️ CHIẾN ĐẤU`) với hoa văn kẻ ô da và viền nổi 3D.
  - Bên trái: Nút Bản đồ xanh lục `🗺️`.
  - Bên phải: Nút Sách phép thuật tím `📖`.
