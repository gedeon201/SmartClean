> **SmartClean — tài liệu tham chiếu lịch sử (GonClean).** Các con số, mô hình API, trạng thái an toàn bản quyền và khả năng phát hành mô tả dưới đây thuộc prototype/đề xuất ban đầu, chưa phải kết quả kiểm thử. Bản thiết kế tham chiếu mới nhất và giới hạn kỹ thuật được nêu trong [README](README.md).

# Đặc Tả Giao Diện — GonClean (Liquid Glass · Tối Giản Chữ & An Toàn Bản Quyền)

> **Ngôn ngữ thiết kế (`Apple Liquid Glass` + `ui-ux-pro-max`):**
> 1. **Hiệu ứng Kính Lỏng Quang Học (`Liquid Glass`):** Đặt toàn bộ thẻ và thanh điều hướng trên nền ánh sáng lam khuếch tán (`Ambient Sapphire Light Mesh`), sử dụng lớp kính xuyên sáng `backdrop-filter: blur(26px–32px) saturate(190%–210%)` kết hợp viền khúc xạ sáng `1.5px` cạnh trên và phản xạ cạnh dưới — tạo chiều sâu lỏng trong suốt chuẩn iOS 26 (có chế độ dự phòng `@media (prefers-reduced-transparency: reduce)`).
> 2. **Cắt giảm hơn 60% văn bản thừa ("Ít chữ tối đa"):** Loại bỏ toàn bộ tiêu đề phụ, câu mô tả giải thích, nhãn chữ đè trên ảnh và tiêu đề nhóm lặp lại. Mọi màn hình chỉ giữ lại **con số cốt lõi + ảnh chụp thật + biểu tượng Duo-Tone sắc nét**.
> 3. **An toàn bản quyền 100% trên cả 7/7 màn hình:** Không dùng xấp thư mục tai lệch, không dùng cặp ảnh xoay nghiêng, không dùng 3 vòng tròn đồng tâm hay bộ 3 nút Tinder của mẫu gốc [gonclean-original.html](prototype/gonclean-original.html).

---

## 1. Hệ Thống File Bàn Giao

| Phiên bản | Đường dẫn | Mục đích |
| :--- | :--- | :--- |
| **Liquid Glass Edition (Bản chính thức)** | [gonclean-design-reference.html](prototype/gonclean-design-reference.html) | Prototype 7 màn hình Liquid Glass tối giản chữ, nhúng sẵn ảnh chụp thật 100% offline, tích hợp chú thích số `①..④` và khu vực đối chiếu trực tiếp từng màn với Mẫu gốc V1. |
| **Mẫu gốc tham chiếu (V1)** | [gonclean-original.html](prototype/gonclean-original.html) | Lưu nguyên trạng bản tham chiếu ban đầu để đối chiếu pháp lý. |
| **Kế hoạch Kỹ thuật iOS → macOS** | [iOS-macOS-Storage-Tool-Plan.md](iOS-macOS-Storage-Tool-Plan.md) | Kiến trúc Swift 6, SwiftUI (`.glassEffect()`), quét cục bộ và truyền file `iPhone ↔ Mac`. |

---

## 2. Cấu Trúc 7 Màn Hình (Liquid Glass · Tối Giản Chữ)

### 01. Khởi động (`Launch`)
* Chỉ giữ **3 thành phần duy nhất**: Khối thấu kính khẩu độ Liquid Glass (`118pt`) ở trung tâm, tên thương hiệu **`GonClean`**, và viên kính **`100% Offline`** dưới đáy.

### 02. Bộ nhớ (`Home` — Ổ Lưu Trữ iPhone & Nút Kính Tâm Điểm)
* **Thẻ Ổ Lưu Trữ iPhone (`145,41 / 256 GB` · `Trống 110,59 GB`):** Mượn trực giác màn hình *Ổ lưu trữ iPhone* trên iOS 26 với thanh phân vùng 4 màu (`● Ứng dụng`, `● Ảnh`, `● iOS`, `● Hệ thống`) và dung lượng còn trống hiển thị ngay trong rãnh sáng; tự động co lại thành `126,01 / 256 GB` (`Trống 129,99 GB`) sau khi dọn.
* **Nút Dọn Dẹp Tâm Điểm Liquid Glass (`Dọn dẹp ngay · Giải phóng 19,4 GB`):** Khối kính Sapphire xuyên sáng `76pt` nổi bật nhất toàn màn hình, có vòm phản quang cong đỉnh phím, ánh hắt xanh dưới đáy, vệt sáng pha lê lướt nhẹ và 2 thấu kính tròn đối xứng trái/phải.
* **Danh Sách Ứng Dụng Xếp Theo Dung Lượng (`Kích cỡ ↓`):** Sắp xếp từ lớn xuống nhỏ (`Ảnh 24,99 GB`, `TikTok 14,11 GB`, `Telegram 4,40 GB`, `CapCut 4,22 GB`, `Facebook 4,08 GB`, `Messenger 3,78 GB`, `Spotify 2,11 GB`, `YouTube 1,86 GB`), bỏ sạch dòng phụ rườm rà; hỗ trợ đảo chiều sắp xếp `Kích cỡ ↓/↑`, chạm `Ảnh` mở thẳng lọc ảnh, chạm các ứng dụng khác mở ngăn kéo kính hướng dẫn dọn cache.
  > **Lưu ý kỹ thuật iOS Sandbox:** Trên iOS, Apple cấp API trực tiếp để đọc tổng/trống dung lượng máy (`URLResourceValues`) và đọc/xóa trực tiếp **Ảnh & Video** (`PhotoKit`), nhưng **không cho app thứ 3 đọc tự động số GB của từng app khác** (`TikTok`, `Telegram`...). Khi code bản Swift thực tế phát hành App Store, danh mục Ảnh/Video dọn tự động 1 chạm, còn danh sách ứng dụng nặng hoạt động theo cơ chế **lối tắt hướng dẫn xóa Cache** hoặc **đồng bộ dữ liệu chính xác từ app companion trên Mac**.

### 03. Kết quả dọn (`Summary`)
* Ấn chương kính xanh + **`+19,4 GB`** (`1.420 tệp`).
* Thẻ kính đối chiếu **`57% → 49%`** (`Trống 129,99 GB`) + 3 dòng siêu gọn **`Ảnh · -11,8 GB`**, **`Video · -6,1 GB`**, **`Tệp · -1,5 GB`**.
* Chú thích 3 từ `Hoàn tác 30 ngày` + Nút kính **`Hoàn tất`**.

### 04. Thư viện (`Library` — Ảnh Tràn Viền)
* Ảnh chụp thật **`Tháng 8`** tràn viền cỡ lớn kèm thanh kính lỏng nổi ở đáy (`52% · 1,42 GB` + nút **`Tiếp tục →`**).
* 3 viên kính lọc 2 từ: **`Liên tiếp`** · **`Màn hình`** · **`Ảnh cũ`**.
* Lưới ảnh thật `2×2` (**`Chuyến đi · 5,6 GB`**, **`Tháng 7 · 980 MB`**, **`Phố đêm · 2,3 GB`**, **`Cà phê · 3,1 GB`**) với dải kính mờ ở chân ảnh.

### 05. Lọc ảnh (`Loupe & Filmstrip`)
* Thanh kính đỉnh (`‹` · `Tháng 8 · 1/6` · Giỏ rác `🗑 0`).
* Khung ảnh sạch sẽ chỉ giữ **1 viên kính `4,8 MB`** góc trái trên và dải kính `IMG_5104 · HEIC` dưới chân ảnh.
* **Khay Filmstrip 5 khung ảnh thật** + 3 phím kính **`Bỏ`** · **`↺`** · **`Giữ`**.

### 06. Thống kê (`Activity`)
* Thẻ kính **`74,2 GB`** (`+12,4 GB`) + đường cong miền mượt 6 tháng (`T3 → T8`) + tỷ lệ **`Ảnh 54% · Video 33% · Tệp 13%`**.
* Thẻ chuỗi **`5 ngày`** với 7 viên ngọc kính (`T2 → CN`) + 4 thẻ cột mốc ngắn gọn (`10 GB`, `Video Pro`, `50 GB`, `100 GB`).

### 07. Cài đặt (`Settings`)
* Thẻ kính đen Obsidian **`Pro · Trọn đời`** (`iPhone & Mac`) + nút kính **`Nâng cấp`**.
* 2 khối kính lỏng không tiêu đề nhóm rườm rà gồm công tắc gạt thật (**`Giữ ảnh Yêu thích`**, **`Nén HEVC giữ GPS`**) cùng **`Gửi file sang Mac`**, **`Ngôn ngữ`** (`VI / EN`) và **`100% Offline`**.
