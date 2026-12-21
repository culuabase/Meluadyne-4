# Hướng dẫn build MeLửa-dyne v1.2.1 (ARA2 VST3 cho Cubase) trên GitHub

Mỗi bản update sẽ **tự động đổi tên cả thư mục `.vst3` lẫn file `.zip` artifact theo version** (bản này là `MeLuadyne_v1.2.1_ARA2_VST3_Windows_x64.zip` và bên trong là `MeLuadyne_v1.2.1.vst3`), giúp không bị trùng tên hay ghi đè/xóa mất bản cũ.

## Có gì mới ở v1.2.1
- **Sửa lỗi build GitHub Actions (MSVC `error C2039`)**: thay `src->getSampleLength()` bằng `src->getSampleCount()` trong `PluginEditor.cpp`.
- **Sửa lỗi nốt nhạc bị nhỏ lại sau khi cắt (Split)**: bảo toàn nguyên vẹn độ cao biên dạng `envPeaks`/`waveformPeaks`, nội suy chính xác đường `contour` ngay tại vết cắt và cập nhật `origMidi`/`targetMidi` đồng bộ ở cả Web và VST3.
- **Công cụ Zoom kính lúp kiểu Melodyne**: kéo ngang để zoom thời gian, kéo dọc để zoom cao độ ngay quanh điểm đặt chuột, nhấp để phóng to từng nấc (`Alt+click` để thu nhỏ), nháy đúp để vừa khung (`Fit`), kèm tâm ngắm mảnh khi kéo.
- **Thanh chỉnh độ cao nốt & tay nắm Zoom 2 chiều góc dưới phải (giống Melodyne)**:
  - Thanh trượt dọc với biểu tượng 3 sóng + hình thoi điều chỉnh trực tiếp chiều cao thân nốt (`40%`–`240%`, nháy đúp đặt lại `100%`) mà không làm méo đường pitch.
  - Tay nắm góc `◄ | ▼ ►` kéo ngang/dọc để zoom quanh giữa màn hình, nháy đúp để vừa khung.
- **Đổi `PLUGIN_CODE` thành `ML22` & `BUNDLE_ID` riêng (`v121`)** để cài song song với các bản trước mà không bị đè.

## Cài đặt vào Cubase
1. Tải artifact **`MeLuadyne_v1.2.1_ARA2_VST3_Windows_x64.zip`** từ GitHub → tab **Actions**.
2. Giải nén sẽ được thư mục `MeLuadyne_v1.2.1_ARA2_VST3_Windows_x64/MeLuadyne_v1.2.1.vst3`.
3. Copy thư mục **`MeLuadyne_v1.2.1.vst3`** vào:
   - **Windows**: `C:\Program Files\Common Files\VST3\`
4. Mở Cubase → **Studio → VST Plug-in Manager → Rescan**.
5. Chọn 1 Audio Event vocal → **Audio → Extensions → MeLuadyne_v1.2.1**.
