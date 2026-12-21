# Hướng dẫn build MeLửa-dyne v1.2.4 (ARA2 VST3 cho Cubase) trên GitHub

Mỗi bản update sẽ **tự động đổi tên cả thư mục `.vst3` lẫn file `.zip` artifact theo version** (bản này là `MeLuadyne_v1.2.4_ARA2_VST3_Windows_x64.zip` và bên trong là `MeLuadyne_v1.2.4.vst3`), giúp không bị trùng tên hay ghi đè/xóa mất bản cũ.

## Có gì mới ở v1.2.4
- **Làm lại bảng `Leveling Macro (Cân đều âm lượng)` & `Correct Pitch Macro` (VST3)** giống hệt giao diện Web: giao diện tối `#1c1f26`, thanh trượt cam, số lượng nốt, `Nâng nốt nhỏ lớn lên` màu xanh lá, `Hạ nốt lớn nhỏ lại` màu cam, thanh chia trên `Âm gió (Sibilant)`.
- **Fix lại nút khóa Scale (`#`) trên Web & VST3**: bật khóa → chỉ dịch vào đúng scale; tắt khóa → dịch theo từng nửa cung chromatic; đè **`Alt`** → kéo tự do micro-pitch.
- **Bảng cài đặt phím tắt công cụ (Web & VST3)**: gán phím tùy chỉnh cho toàn bộ 14 công cụ, tự hoán đổi nếu trùng phím, có nút `Mặc định`, tự động lưu offline (`localStorage` / `PropertiesFile`).
- **Kéo màn hình kiểu Cubase bằng chuột giữa (Web & VST3)**: giữ nút chuột giữa ở bất kỳ công cụ nào cũng di chuyển màn hình X/Y và hiện con trỏ bàn tay đang nắm.
- **Nâng cấp chất lượng âm thanh (Web & VST3 DSP)**: nội suy parabol tìm chu kỳ chính xác (Web), grain 36ms overlap ~83%, tìm pha tương quan 2 bước, lọc formant kép 2-band, bộ lọc anti-alias Butterworth bậc 2 và soft-knee tanh ceiling limiter mượt hơn (`kSubBlock = 64`).
- **Đổi `PLUGIN_CODE` thành `ML25` & `BUNDLE_ID` riêng (`v124`)** để cài song song với các bản trước mà không bị đè.

## Cài đặt vào Cubase
1. Tải artifact **`MeLuadyne_v1.2.4_ARA2_VST3_Windows_x64.zip`** từ GitHub → tab **Actions**.
2. Giải nén sẽ được thư mục `MeLuadyne_v1.2.4_ARA2_VST3_Windows_x64/MeLuadyne_v1.2.4.vst3`.
3. Copy thư mục **`MeLuadyne_v1.2.4.vst3`** vào:
   - **Windows**: `C:\Program Files\Common Files\VST3\`
4. Mở Cubase → **Studio → VST Plug-in Manager → Rescan**.
5. Chọn 1 Audio Event vocal → **Audio → Extensions → MeLuadyne_v1.2.4**.

