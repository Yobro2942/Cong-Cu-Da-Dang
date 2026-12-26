# 🧰 Tools v3.17 — Bộ Tiện Ích Web Đa Năng

Bộ công cụ web **tất-cả-trong-một** gồm **30 tiện ích** chạy trực tiếp trên trình duyệt (100% phía client, không gửi dữ liệu lên máy chủ riêng). Phù hợp triển khai nhanh trên **GitHub Pages (HTTPS)** để dùng mượt trên cả điện thoại và máy tính.

---

## ✨ Tính năng nổi bật

- **Giao diện hiện đại:** Chế độ tối (Dark Mode), popup kính mờ, hiệu ứng chuyển động **Morph** tùy chỉnh (`0.1s – 2.0s`).
- **Tìm kiếm công cụ thông minh:** Thanh tìm kiếm nhanh gợi ý top 5 công cụ phù hợp nhất, hỗ trợ điều hướng bằng phím mũi tên/`Enter` và hiệu ứng **morph 0.7s** mượt mà cả khi mở lẫn khi đóng (`searchMorphIn` / `searchMorphOut`).
- **Cá nhân hóa sâu:** Tùy chỉnh hình nền (link ảnh hoặc tải ảnh từ máy ≤ 20MB lưu bằng `IndexedDB`), tỉ lệ `9:16` / `16:9` / tự động, độ mờ & độ phủ tối, tự động cân bằng màu chữ theo độ sáng nền.
- **Đồng hồ theo vị trí:** Tự động cập nhật múi giờ thiết bị và tọa độ GPS.
- **Quản lý quyền tách biệt:** Có nút xin quyền riêng cho Vị trí (GPS), Camera, Thông báo, Clipboard, Bluetooth (BLE), Serial/USB và NFC.
- **Bảo mật & riêng tư:** Mọi thao tác xử lý ảnh, OCR, PDF, Base64 và chuyển đổi âm thanh đều chạy trực tiếp trên thiết bị của bạn.

---

## 🆕 Cập nhật trong bản v3.17

### ✨ Tính năng mới
- **Hiệu ứng Morph 0.7s khi đóng gợi ý tìm kiếm (`searchMorphOut`):** Khung gợi ý thu nhỏ, trượt lên, bo tròn dần và làm mờ mượt mà (đồng bộ theo cấu hình `--morph-dur`, mặc định `0.7s`) khi ẩn đi.
- **Quản lý ẩn/hiện đồng bộ (`hideSearchSuggestions` / `showSearchSuggestions`):** Áp dụng hiệu ứng đóng mượt cho cả 4 thao tác: xóa hết từ khóa, chạm/bấm ra ngoài khung tìm kiếm, nhấn `Esc` và chọn mở một công cụ.

### 🐛 Lỗi đã khắc phục
- **Khắc phục lỗi khung gợi ý biến mất đột ngột:** Loại bỏ việc gỡ class `.show` trực tiếp, thay bằng chuyển tiếp qua class `.hiding` có `pointer-events: none` trong lúc chạy animation.
- **Xử lý xung đột khi gõ lại nhanh:** Bổ sung `clearTimeout(searchHideTimer)` để hủy bộ đếm ẩn nếu nhập lại từ khóa ngay khi khung gợi ý đang đóng, tránh giật khung hoặc mất nội dung vừa gõ.

---

## 🛠️ Danh sách 30 công cụ

### 📷 Camera, QR & OCR
1. **Mở & Quét mã QR:** Quét trực tiếp bằng camera, hỗ trợ chọn ống kính (ưu tiên camera chính), Zoom, bật đèn Flash, tiếng bíp tùy chỉnh âm lượng & lưu lịch sử 5 mã gần nhất.
2. **Đọc mã QR từ ảnh:** Chọn ảnh có sẵn để giải mã QR.
3. **Tạo QR Web:** Chuyển URL thành mã QR và tải về PNG.
4. **Mã QR Wi-Fi:** Tạo QR tự động kết nối Wi-Fi (WPA/WEP/không mật khẩu).
5. **Tạo địa chỉ nhà QR:** Chuyển địa chỉ thành mã QR.
6. **Tạo IP bằng mã QR:** Lấy IPv4 / IPv6 công cộng và xuất mã QR.
7. **QR Map:** Tạo QR từ địa chỉ nhập tay hoặc tọa độ GPS hiện tại.
8. **QR Văn Bản:** Chuyển văn bản tiếng Việt (UTF-8) thành mã QR.
9. **Trích xuất chữ từ ảnh (OCR):** Chọn tệp hoặc chụp ảnh trực tiếp → nhận diện chữ (Tiếng Việt / Tiếng Anh) bằng `Tesseract.js`.
10. **Kính lúp / Camera rời:** Soi webcam rời hoặc camera nội soi USB/OTG, zoom số, lật ngang/dọc và chụp ảnh nhanh.

### 🌐 Mạng, Vị trí & Mã hóa
11. **Lấy địa chỉ IPv4:** Xem IPv4 công cộng nhanh chóng.
12. **Lấy địa chỉ IPv6:** Xem IPv6 công cộng.
13. **Địa chỉ / Vị trí hiện tại:** Lấy tọa độ GPS & mở nhanh trên Google Maps.
14. **Tạo đường đi bằng app:** Mở chỉ đường nhanh qua Apple Maps / Google Maps.
15. **Đo tốc độ mạng:** Liên kết nhanh tới `Fast.com` và `Speedtest.net`.
16. **Tạo link Base64:** Mã hóa URL sang Base64.
17. **Chuyển văn bản sang Base64:** Hỗ trợ đầy đủ tiếng Việt UTF-8.
18. **Giải mã Base64:** Chuyển chuỗi Base64 về văn bản gốc.
19. **Đổi file sang Base64:** Chuyển tệp (≤ 100MB) thành chuỗi Data URL Base64.
20. **Kiểm tra & Gợi ý mật khẩu:** Đo độ mạnh mật khẩu theo thang điểm 100 & gợi ý mật khẩu mạnh theo từ khóa.

### 🖼️ Tệp, Hình ảnh & Âm thanh
21. **Trình nén ảnh:** Giảm dung lượng ảnh JPG / PNG / WebP, xem trước & so sánh dung lượng trước/sau.
22. **Chuyển đổi định dạng tệp:** Chuyển ảnh `PNG ↔ JPG ↔ WebP` và tài liệu `TXT ↔ PDF`.
23. **Đổi đuôi / Đổi tên tệp:** Giữ nguyên dữ liệu gốc, đổi tên và phần mở rộng (`.ext`).
24. **Bộ chuyển đổi âm thanh (≤ 1GB):** Chuyển đổi file âm thanh (`MP3, WAV, M4A, OGG, FLAC, WebM...`) hoặc tách tiếng từ video (`MP4, MOV, WebM`) sang **WAV** hoặc **MP3** (`lamejs`, 128/192/320 kbps), tùy chỉnh tần số lấy mẫu, kênh `Mono/Stereo` và âm lượng `0–200%`.
25. **Bộ chọn màu sắc (Color Picker):** Chọn màu trực quan (HEX / RGB / HSL) và chấm lấy màu trực tiếp từ ảnh tải lên.
26. **Đổi đơn vị đa năng:** Độ dài, cân nặng, dung lượng dữ liệu, nhiệt độ và tốc độ.

### 🔌 Phần cứng (Web API)
27. **Đọc dữ liệu Serial (USB):** Kết nối Arduino / ESP32 / ESP8266 qua cáp USB/OTG (`Web Serial API`), gửi lệnh và lưu log `.txt`.
28. **Quét thiết bị Bluetooth (BLE):** Dò tìm thiết bị Bluetooth năng lượng thấp, đọc tên, ID và mức pin (nếu hỗ trợ).
29. **In nhiệt mini (BLE/QR):** Kết nối máy in nhiệt Bluetooth mini hỗ trợ ESC/POS để in ghi chú nhanh.
30. **Đọc & Ghi thẻ NFC:** Quét, ghi link URL / văn bản và Format (xóa trắng) thẻ NFC (`Web NFC API`).

---

## 🚀 Cách triển khai & sử dụng

1. Tải file `index-v3_17.html` lên repository GitHub (có thể đổi tên thành `index.html`).
2. Vào **Settings → Pages** trên GitHub và bật **GitHub Pages** để chạy trang qua giao thức **HTTPS**.
3. Mở đường dẫn trên trình duyệt (Safari / Chrome) và cấp quyền tương ứng khi sử dụng các công cụ cần phần cứng.

> **Lưu ý về quyền trình duyệt & phần cứng:**
> - **HTTPS là bắt buộc** để trình duyệt hiện hộp thoại xin quyền GPS, Camera, Clipboard và Bluetooth.
> - **Web Serial**, **Web Bluetooth** và **Web NFC** yêu cầu trình duyệt Chromium (Chrome trên PC hoặc Chrome Android có hỗ trợ phần cứng tương ứng).
> - **Bộ chuyển đổi âm thanh** hỗ trợ chọn file tối đa **1 GB**, tuy nhiên với file lớn (>150MB) trên điện thoại có thể tốn RAM và thời gian giải mã.

---

## 📦 Thư viện sử dụng (CDN)

- [QRCode.js](https://cdnjs.com/libraries/qrcodejs) — Tạo mã QR
- [jsQR](https://github.com/cozmo/jsQR) — Quét mã QR từ camera & ảnh
- [Tesseract.js](https://tesseract.projectnaptha.com/) — Nhận diện văn bản từ ảnh (OCR)
- [jsPDF](https://github.com/parallax/jsPDF) — Xuất văn bản sang PDF
- [PDF.js](https://mozilla.github.io/pdf.js/) — Trích xuất văn bản từ PDF
- [lamejs](https://github.com/zhuker/lamejs) — Mã hóa âm thanh sang MP3
- Google Fonts: `Roboto Mono` & `Space Mono`
