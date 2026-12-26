# Báo Cáo Reverse-Engineering Kỹ Thuật Sản Xuất Video Thời Trang Nữ Thịnh Hành (Phân Tích Bằng `rea-video`)

- **Công cụ phân tích**: [`JuneYaooo/rea-video`](https://github.com/JuneYaooo/rea-video) (Shot-by-shot CV forensics, tách stem âm thanh UVR MDX-Net + BandIt v2, quét OCR/ASS phụ đề từng mili-giây, đo tỷ lệ ánh sáng/màu sắc & kiểm định thị giác đa phương thức).
- **Tệp cấu hình Video Style chuẩn hóa đi kèm**: [video_style_presets.yaml](file:///d:/02.%20Project/11.%20Product/outfit/video_style_presets.yaml)
- **Thư mục video mẫu gốc (`1080x1920`, `30fps`)**: [sample_videos](file:///d:/02.%20Project/11.%20Product/outfit/sample_videos)
- **Thư mục gói `VIDEO.md` & Báo cáo HTML/PDF từng video**: [rea_video_exports](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports)

---

## Danh Sách 4 Video Mẫu & Gói Phân Tích `rea-video` Đã Xuất

| Mã mẫu | Phong cách đại diện | Tác giả & Hiệu quả thực tế trên Douyin | Video gốc (`.mp4`) | Gói Style (`VIDEO.md`) & Storyboard | Báo cáo trực quan (`PDF` / `HTML`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mẫu 01** | **Lookbook Nhịp Nhanh Khớp Beat** (`卡点换装合集`) | `@158的面条` <br> **80.3 vạn tim** · **36.5 vạn lưu (45.5%)** | [01_beat_sync_49_outfits.mp4](file:///d:/02.%20Project/11.%20Product/outfit/sample_videos/01_beat_sync_49_outfits.mp4) (`24.23s`) | [VIDEO.md](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/01_beat_sync_49_outfits/VIDEO.md) <br> [storyboard.jpg](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/01_beat_sync_49_outfits/storyboard.jpg) | [report.pdf](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/01_beat_sync_49_outfits/report.pdf) <br> [report.html](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/01_beat_sync_49_outfits/report.html) |
| **Mẫu 02** | **Biến Hình Khí Chất Tuổi 25+** (`25+显贵变装`) | `@郭一一` <br> **5.1 vạn tim** · **2.0 vạn lưu (38.5%)** | [02_25plus_luxury_transform.mp4](file:///d:/02.%20Project/11.%20Product/outfit/sample_videos/02_25plus_luxury_transform.mp4) (`10.50s`) | [VIDEO.md](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/02_25plus_luxury_transform/VIDEO.md) <br> [storyboard.jpg](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/02_25plus_luxury_transform/storyboard.jpg) | [report.pdf](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/02_25plus_luxury_transform/report.pdf) <br> [report.html](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/02_25plus_luxury_transform/report.html) |
| **Mẫu 03** | **Boutique Runway Công Sở Cao Trí Cảm** (`体制内高智感`) | `@一桶江山` <br> **3.5 vạn tim** · **6,244 share** | [03_commute_intellectual_aura.mp4](file:///d:/02.%20Project/11.%20Product/outfit/sample_videos/03_commute_intellectual_aura.mp4) (`31.97s`) | [VIDEO.md](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/03_commute_intellectual_aura/VIDEO.md) <br> [storyboard.jpg](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/03_commute_intellectual_aura/storyboard.jpg) | [report.pdf](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/03_commute_intellectual_aura/report.pdf) <br> [report.html](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/03_commute_intellectual_aura/report.html) |
| **Mẫu 04** | **Immersive Thử Đồ 1 Áo Phối Nhiều Kiểu** (`沉浸式一衣多搭`) | `@阿lin拯救花` <br> **29.3 vạn tim** · **14.1 vạn lưu (48.1%)** | [04_immersive_one_piece_multi_wear.mp4](file:///d:/02.%20Project/11.%20Product/outfit/sample_videos/04_immersive_one_piece_multi_wear.mp4) (`92.03s`) | [VIDEO.md](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/04_immersive_one_piece_multi_wear/VIDEO.md) <br> [storyboard.jpg](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/04_immersive_one_piece_multi_wear/storyboard.jpg) | [report.pdf](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/04_immersive_one_piece_multi_wear/report.pdf) <br> [report.html](file:///d:/02.%20Project/11.%20Product/outfit/rea_video_exports/04_immersive_one_piece_multi_wear/report.html) |

---

## PHẦN 1: 5 Phát Hiện "Bí Mật Hậu Trường" Chỉ Lộ Diện Khi Đo Bằng `rea-video`

Khi xem lướt bằng mắt thường trên điện thoại, người xem chỉ thấy "video mượt và cuốn". Nhưng khi `rea-video` tách từng frame (`30fps`) và đo sóng âm/OCR, **5 quy luật kỹ thuật chính xác đến từng phần trăm giây** đã lộ diện:

### 1. Định luật "Điểm Rơi 4.1 Giây" (`Frame @122` — The 4.1s Golden Drop)
Một sự trùng hợp đáng kinh ngạc từ file `video/rhythm.md` của 3 creator hoàn toàn độc lập:
- **Mẫu 01 (`@158的面条`)**: Cảnh mặc đồ ngủ ở nhà kéo dài từ Frame `@0` đến `@121` (`0.00s – 4.067s`), nhạc chỉ mồi nhẹ ở `3.49s` và **cắt sang bộ đồ đầu tiên đúng ở Frame `@122` (`4.067s`)**!
- **Mẫu 02 (`@郭一一`)**: Cảnh Before mặc áo thun trắng xuề xòa kéo dài từ Frame `@4` đến `@121` (`0.133s – 4.067s`), điểm thêm tiếng chuông `ding` ở `3.00s`, và **biến hình sang đồ sang trọng kèm flare cầu vồng đúng ở Frame `@122` (`4.067s`)**!
- **Mẫu 04 (`@阿lin拯救花`)**: Montage nhá hàng nhanh 7 bộ đồ thành phẩm ở đầu video kết thúc và chuyển vào phần mở hộp chiếc áo số 1 đúng ở **Frame `@129` (`4.33s`)**!

> **Giải mã thuật toán**: `4.0 – 4.3 giây` là khoảng thời gian vàng vừa đủ để một người dùng Douyin/TikTok đọc hết 2 dòng chữ Hook trên màn hình (trung bình 12–18 chữ) và não bộ kịp tò mò trước khi nhận "cú nổ" thị giác (Beat Drop). Cắt sớm ở `1.5s` người xem chưa kịp đọc Hook; kéo quá `5.5s` người xem đã vuốt qua!

### 2. Thủ thuật "Nhúng 4 Frame Poster Tạp Chí ở Giây `0.00`" (`Embedded 0.13s Cover Card`)
Trong **Mẫu 02**, `rea-video` phát hiện Shot `#1` chỉ kéo dài đúng **`0.133 giây` (4 khung hình, Frame `@0` đến `@3`)** và mang đặc tính đồ họa tĩnh (`static_hold` / `code_render`): một tấm poster cắt nền 7 dáng đứng của mẫu ghép kiểu tạp chí với tiêu đề `"Summer Luxurious Outfits"`.
- Khi video tự phát trên feed, `4 frame (0.13s)` trôi qua nhanh như một cái chớp mắt nên không hề làm gián đoạn mạch xem.
- Nhưng trên trang kết quả tìm kiếm (`Douyin Search`) và lưới trang cá nhân, Frame `@0` tự động hiển thị thành một **bìa tạp chí sắc nét**, đẩy tỷ lệ bấm vào xem (CTR) vượt trội.

### 3. Tại sao AI sơ bộ của `rea-video` tưởng nhầm bối cảnh thật là "3D Render"? — Bí mật của Bối cảnh Phẳng & Ánh sáng Tỷ lệ Thấp (`1.2:1 – 2.1:1`)
Trước khi kiểm định mắt thường, bộ đo pixel của `rea-video` chấm tới 83%–97% cảnh quay trong nhà của các hot Douyin có độ phẳng màu (`flat_ratio 14%–20%`, ít hơn 80–100 dải màu chính) giống hệt studio dựng 3D! Lý do là cả 4 kênh đều tuân thủ **3 nguyên tắc dọn bối cảnh cực gắt**:
1. **Khóa cứng nền sạch**: Chỉ đứng ở hành lang hẹp có **tường trắng kem/xám xi măng mịn + hai khung cửa gỗ hai bên** tạo đường dẫn dọc (`Frame-within-frame`), tuyệt đối không để đồ đạc lộn xộn phía sau.
2. **Thủ thuật "Bàn Console Ngang Đùi"** (Mẫu 03): Đặt một chiếc bàn gỗ thấp có mặt bàn cắt ngang đúng **tầm giữa đùi/hông** phía sau lưng người mẫu. Đường ngang này đánh lừa thị giác làm đôi chân trông dài thêm ~20%.
3. **Tỷ lệ tương phản sáng cực thấp (`Lighting Ratio 1.2:1 đến 2.1:1`, tức chênh lệch chỉ `0.3 – 1.1 stops`)**: Đèn chính (softbox hoặc cửa sổ lớn) đánh thẳng từ phía trước/chếch nhẹ 30° trên cao kết hợp tường trắng hắt sáng tự nhiên (bounce fill), triệt tiêu bóng đổ gắt dưới cằm và làm chất vải (lụa, dạ, len, phao) hiện lên mượt mà.

### 4. Quy luật Tương quan Ngược giữa "Tốc độ Cắt (`Cuts/min` + `BPM`)" và "Mục tiêu Chuyển đổi"
Dữ liệu đo đạc từ `rea-video` chia 4 video thành 3 nấc thang nhịp điệu rõ rệt theo mục đích kinh doanh:

| Mục tiêu Video | Nhịp cắt đo thực tế (`Cuts/min`) | Thời lượng trung bình / Shot | Nhịp nhạc (`BPM`) & Âm lượng (`dBFS`) | Cơ chế tâm lý người xem |
| :--- | :--- | :--- | :--- | :--- |
| **Kéo View & Lượt Lưu Khủng** (Mẫu 01 & 02) | **68.6 – 79.2 cuts/phút** *(riêng đoạn đổi đồ đạt 100–130 cuts/phút)* | **0.45s – 0.58s / bộ** *(12–18 frames)* | **128 – 136 BPM** (`-11` đến `-18 dBFS`), **0% thoại** | Não không kịp nhớ hết chi tiết -> buộc phải tua lại (Rewatch) và bấm **Lưu (`45.5%`)** để xem chậm. |
| **Định vị Thương hiệu Giá cao / Boutique** (Mẫu 03) | **30.0 cuts/phút** *(Đúng **8.0s / Look**)* | **1.88s / shot** *(0.7s – 2.4s)* | **106 BPM** R&B có lời hát (`-8.7 dBFS`), **0% thoại** | Nhịp chậm vừa phải để mắt cảm nhận độ rủ của vải, phom áo blazer khi xoay người hất tóc và sải bước. |
| **Chốt đơn Trực tiếp / Affiliate** (Mẫu 04) | **20.2 cuts/phút** | **2.97s / shot** *(quay chuẩn 24fps)* | **0% nhạc nền ồn**, **92.2% thoại liên tục** (`-11.0 dBFS`) | Giọng tâm sự liên tục như bạn thân thử đồ trong phòng ngủ tạo niềm tin tuyệt đối, giữ chân suốt 92 giây + **48.1% Lưu**. |

### 5. Thông số Chữ & Packaging Chuẩn Pixel (Trên Khung `1080x1920`)
Từ file `packaging/overlays.ass` và `video/packaging.md` do `rea-video` trích xuất, các kênh top Douyin **không bao giờ dùng chữ loè loẹt che quần áo**:
- **Chữ Hook mở đầu (`0.0s – 4.1s`)**: Đặt chính giữa màn hình (hoặc 1/3 trên nếu là montage nhá hàng), cỡ chữ cao **`3.8% – 4.5%` chiều cao khung hình (`72px – 86px`)**, chữ trắng đậm viền đen mảnh (`2–3px`), biến mất hoàn toàn ngay khi vào đoạn trình diễn đồ!
- **Nhãn phân chương (`look1..look4` hoặc `第一件 + Mã SP`)**: Ghim cố định góc trên bên trái (`x ~ 10%, y ~ 7%–10%`), cỡ chữ **`87px – 92px`** (font Serif sang trọng nếu là đồ công sở cao cấp; tag nhỏ gọn kèm mã hàng nếu là video bán hàng).
- **Watermark chỉ số cơ thể (`165/100` hoặc `1m58 - 47kg`)**: Cỡ nhỏ tinh tế **`2.6%` (`50px`)**, chữ trắng không nền, đặt lệch sát mép tường bên phải để không đè lên trang phục.
- **Phụ đề thoại (`Subtitles` cho video khẩu bố như Mẫu 04)**: Cỡ chữ nhỏ gọn **`3.0%` (`58px`)** đặt ở `y ~ 73%` (dưới đầu gối hoặc ngang ống chân, tránh đè lên áo khoác chủ lực!), tốc độ thoại nhanh `~1.2 câu/giây` (113 dòng trong 92 giây) kèm đổi màu từ khóa theo giọng đọc.

---

## PHẦN 2: Cẩm Nang Sản Xuất Từng Phong Cách (4 Blueprints Thực Chiến)

```mermaid
flowchart LR
    P1["Bước 1: Chuẩn bị Góc quay<br/>Hành lang tường sáng / Studio<br/>Tripod cao 100-115cm"] --> P2["Bước 2: Quay Cuốn Chiếu<br/>Dán băng dính vị trí chân<br/>Quay theo lớp từ trong ra ngoài"]
    P2 --> P3["Bước 3: Dựng Khung 4.1 Giây<br/>0.0-0.13s: Bìa Poster<br/>0.13-4.07s: Hook Đối lập / Teaser"]
    P3 --> P4["Bước 4: Cắt Nhịp Theo Mục Tiêu<br/>Viral: 0.45-0.58s/bộ @ 128-136 BPM<br/>Boutique: 8.0s/Look @ 106 BPM<br/>Bán hàng: 92% Voiceover + Cận vải"]
```

### Blueprint 1: Công thức Quay & Dựng Video "Beat-Sync 30–49 Bộ Đồ" (Theo Mẫu 01)
- **Thiết bị & Setup (Chi phí 0đ studio)**:
  - Điện thoại camera sau chính (`1x`, `1080p` hoặc `4K 30fps`), khóa nét & khóa sáng (`AE/AF Lock`) để ánh sáng không bị nhấp nháy khi đổi áo màu đen sang áo màu trắng!
  - Đặt tripod ở hành lang hẹp trong nhà, độ cao ống kính **`105cm` (ngang thắt lưng/bụng trên)**, hơi ngước lên `3°` để kéo chân cho mẫu nấm lùn `1m50–1m58`.
  - **Dán 2 miếng băng dính chữ T dưới sàn** đánh dấu đúng vị trí gót chân trái & phải.
- **Cách quay siêu tốc (Quay 35–49 bộ trong 90 phút)**:
  - Nhóm các bộ đồ có **cùng quần/chân váy hoặc cùng giày** quay liên tiếp nhau để giảm 60% thời gian thay đồ.
  - Mỗi bộ chỉ cần đứng vào đúng vạch băng dính, giữ dáng **2 giây** (hơi nghiêng đầu, đút túi quần hoặc cầm túi xách nhích nhẹ 1 nhịp, không đứng đơ như ảnh tĩnh).
- **Cách dựng trên CapCut / Premiere**:
  - `0.00s – 4.07s`: Quay 1 đoạn cận mặt mặc đồ ngủ ở nhà kẹp tóc/đeo kính, chèn chữ Hook `72px` ở giữa màn hình. Để âm thanh tự nhiên hoặc nhạc nhỏ dần, tới `3.5s` kéo nhạc lên.
  - Chọn nhạc **128 BPM** rõ tiếng trống. Dùng tính năng *Auto Beat (Tự động bắt nhịp)*, cắt cứng (Hard-cut, **tuyệt đối không chèn hiệu ứng chuyển cảnh loằng ngoằng hay nháy trắng**) mỗi phách 1 bộ đồ (`0.45s/bộ`) bắt đầu đúng từ `4.07s`.
  - Xuất thêm 1 ảnh ghép lưới `3x3` (9 bộ đẹp nhất) làm ảnh bìa.

### Blueprint 2: Công thức "Biến Hình Thức Tỉnh Tuổi 25+" (Theo Mẫu 02)
- **Cấu trúc 3 lớp trong `10.5 – 13 giây`**:
  1. **Frame `0 – 3` (`0.00s – 0.13s`)**: Chèn thiết kế Poster cắt nền 6–7 bộ đồ trên nền xám tạp chí (dùng tính năng *Tách nền / Cutout* trên CapCut/Canva).
  2. **`0.13s – 4.07s` (3.94s)**: Quay ở một góc phòng bình thường hơn, mặc áo phông rộng nhăn/quần nỉ ở nhà, buộc tóc vội. Chèn chữ Hook tâm lý tuổi 25+ (`86px`) + chèn 1 tiếng **`Ding`** thanh mảnh ở giây `3.0s` khi nhân vật như vừa "ngộ" ra điều gì đó.
  3. **`4.07s – hết video`**: Đổi sang góc hành lang sáng đẹp nhất, chèn 1 lớp *Overlay Lens Flare / Ánh nắng cầu vồng* mỏng ở đúng giây `4.07s`, sau đó cắt đều đặn **10–12 bộ đồ sang trọng với tốc độ `0.58s/bộ`** theo nhạc `136 BPM`. Ghim chỉ số chiều cao/cân nặng (`50px`) cố định bên tường phải.

### Blueprint 3: Công thức "Boutique Studio 8 Giây / Look" Cho Shop Thiết Kế & Đồ Công Sở Cao Cấp (Theo Mẫu 03)
- **Thiết kế bối cảnh "Đắt giá"**:
  - Tường xám nhạt hoặc kem mịn + thảm sàn màu trung tính + **1 chiếc bàn gỗ/kệ console thấp đặt sát tường ngay sau lưng mẫu (cao khoảng `65–75cm`, cắt ngang đùi)**.
  - Ánh sáng: 1 đèn Softbox lớn (`60x90cm` hoặc đèn cầu `Lantern`) đặt góc `45°` phía trước bên trái + 2 đèn rọi trần ánh vàng ấm (`3500K`) chiếu sượt qua tóc tạo độ bóng mượt.
- **Vũ đạo quay bắt buộc cho mỗi Look (Đúng `8.0 giây / Look` × 4 Looks = `32 giây`)**:
  - *Nhịp 1 (`0.0s – 2.2s`)*: Mặc lớp áo trong ôm vừa + quần âu/chân váy (khoe tỷ lệ eo - hông).
  - *Nhịp 2 (`2.2s – 3.5s`)*: Jump-cut khoác thêm Blazer/Áo khoác ngoài + xách túi.
  - *Nhịp 3 (`3.5s – 5.8s`)*: **Xoay người 180°–360° kèm hất tóc (`转身甩发`)** để khách thấy rõ phom lưng áo và độ bay của gấu quần/tóc.
  - *Nhịp 4 (`5.8s – 8.0s`)*: Bước tự tin 3–4 bước thẳng về phía ống kính (có thể đeo thêm kính râm ở Look cuối để tạo điểm nhấn khí chất `姐感`).
- **Hậu kỳ**: Chỉ để duy nhất chữ `look1` .. `look4` font có chân (Serif) ở góc trái trên (`88px`), nhạc R&B/Pop 105–110 BPM âm lượng dày (`-8.7 dBFS`).

### Blueprint 4: Công thức "Immersive 1 Món Phối Nhiều Kiểu + Thoại Bạn Thân" Để Chốt Đơn Lớn (Theo Mẫu 04)
- **Cấu trúc giữ chân video dài (`60 – 95 giây`) đạt 48% lượt lưu**:
  - **`0.00s – 4.30s` (Bắt buộc phải có — Teaser Kết Quả Trước!)**: Đừng vào đề bằng lời chào dài dòng! Cắt nhanh **6–7 bộ đồ hoàn chỉnh đẹp nhất (`0.6s/bộ`)** ngay 4.3 giây đầu kèm banner trên đỉnh màn hình nêu thẳng nỗi đau: *"POV: Ở nhà nghiên cứu cách phối [Tên SP] — Kín đáo/Hack dáng/Đi làm cả tuần (Bản 1 món phối nhiều kiểu)"*.
  - **Chia 3–4 Chương sản phẩm (mỗi chương ~20 giây, mỗi sản phẩm phối 2 kiểu)**:
    1. **Cú máy "Đưa vải sát ống kính" (`2 giây đầu mỗi chương`)**: Cầm chiếc áo/quần bước sát lại gần camera (`cách 30–40cm`) để hậu cảnh mờ đi, bóp nhẹ hoặc vuốt bề mặt vải cho người xem cảm nhận độ bông/độ mềm, đồng thời hiện tag nhỏ góc trái trên: `Mẫu 1 | Tên SP (Mã hàng)`.
    2. **Mặc từng lớp trước ống kính (`Way 1 — 8 đến 10 giây`)**: Lùi về thảm trong bộ đồ lót nền lịch sự (áo hai dây/áo giữ nhiệt + quần short/quần legging + dép bông ở nhà), mặc từng lớp áo sơ mi -> gile -> áo khoác -> cài cúc -> quàng khăn, cắt bỏ mọi khoảng chết bằng jump-cut sát theo lời thoại.
    3. **Kỹ thuật "Bắc cầu trang phục" (`Way 2 & Chuyển chương — 8 đến 10 giây`)**: Phối kiểu thứ 2 (thay quần/váy, rút dây gấu áo thay đổi tỷ lệ), sau đó **giữ nguyên bộ đồ lót bên trong của Sản phẩm 1 để khoác luôn Sản phẩm 2 lên** kèm câu thoại: *"Thật ra bộ đồ mặc trong vừa nãy khoác chiếc màu đen số 2 này lên cũng hợp cực kỳ luôn, chỉ cần đổi màu túi/mũ là xong!"*.
- **Thiết kế Âm thanh & Phụ đề tối ưu bán hàng**:
  - **Thu âm Voiceover hậu kỳ liên tục phủ >90% thời lượng video** với nhịp nói nhanh, thân mật như rủ bạn thân thử đồ, **tắt hẳn hoặc để nhạc nền cực nhỏ** để giọng nói dẫn dắt hoàn toàn tâm trí người mua.
  - Phụ đề cỡ `58px` đặt thấp ở `y ~ 73%` (không che áo!), mỗi dòng ngắn 6–12 chữ nhảy liên tục kèm highlight màu vào từ khóa ăn tiền (*"rất tôn eo"*, *"không lộ đùi"*, *"cực kỳ Hàn Quốc"*).

---

## PHẦN 3: Checklist Kiểm Tra Chất Lượng Trước Khi Xuất Bản (QC Theo Chuẩn `rea-video`)

Trước khi đăng bất kỳ video thời trang nữ 20–29 nào lên TikTok / Douyin / Reels, hãy đối chiếu 7 tiêu chí đo lường sau:

- [ ] **1. Kiểm tra mốc `4.1 giây` (`Frame @122`)**: Cú chuyển cảnh chính (Beat Drop / Biến hình / Bắt đầu vào món đồ số 1) đã rơi vào đúng khoảng `3.8s – 4.3s` chưa?
- [ ] **2. Khóa sáng & Khóa nét (`AE/AF Lock`)**: Khi người mẫu đổi từ đồ sáng màu sang đồ tối màu, độ sáng bức tường phía sau có bị nhấp nháy không? (Phải khóa cứng phơi sáng trên điện thoại).
- [ ] **3. Độ cao ống kính & Đường ngang hậu cảnh**: Máy đã đặt ở tầm `100–115cm` (ngang eo/ngực dưới) chưa? Có vật dụng nào cắt ngang cổ hoặc bắp chân làm dìm dáng không? (Ưu tiên đường ngang cắt ở hông/đùi trên).
- [ ] **4. Tỷ lệ ánh sáng phẳng-mềm (`1.2:1 – 2.1:1`)**: Mặt và phần ngực áo có bị bóng đổ đen một bên không? Nếu có, hãy xoay người hướng về nguồn sáng hoặc đặt thêm tấm xốp trắng phản sáng bên đối diện.
- [ ] **5. Kiểm soát mật độ chữ trên màn hình**:
  - Video Lookbook/Biến hình nhạc nhanh: Đã **tắt sạch chữ to ở giữa màn hình sau giây `4.1s`** chưa? (Chỉ giữ tag chiều cao/cân nặng `50px` hoặc `look1..4` góc trên).
  - Video Thoại/Bán hàng: Phụ đề (`58px`) đã hạ xuống vùng `70%–75%` khung hình để không đè lên sản phẩm chính chưa?
- [ ] **6. Tối ưu Bìa (`Thumbnail` / `4-Frame Cover`)**: Đã chọn ảnh bìa ghép lưới `2x3` / `3x3` hoặc nhúng `4 frames (0.13s)` poster cắt nền tạp chí ở đầu video chưa?
- [ ] **7. Cơ chế kích hoạt Lượt Lưu (`Save Trigger`)**: Video có cung cấp **"mật độ thông tin vượt quá trí nhớ ngắn hạn"** (12–49 bộ đồ lướt nhanh, hoặc 1 áo phối 6–8 công thức cụ thể) để buộc người xem phải bấm **Lưu** làm tài liệu tham khảo không?
