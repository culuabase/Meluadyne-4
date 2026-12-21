# Hướng dẫn build MeLửa-dyne v1.2.3 (ARA2 VST3 cho Cubase) trên GitHub

Mỗi bản update sẽ **tự động đổi tên cả thư mục `.vst3` lẫn file `.zip` artifact theo version** (bản này là `MeLuadyne_v1.2.3_ARA2_VST3_Windows_x64.zip` và bên trong là `MeLuadyne_v1.2.3.vst3`), giúp không bị trùng tên hay ghi đè/xóa mất bản cũ.

## Có gì mới ở v1.2.3
- **Công cụ trên nốt kiểu Vovious chỉ hiện khi dùng `Main Tool` (VST3)**: chuyển sang Pitch, Formant, Amplitude, Timing, Split, Draw, Pan, Zoom sẽ ẩn overlay để thao tác gọn gàng không bấm nhầm.
- **Làm lại bảng chỉnh rung (Vibrato) trong VST3 giống hệt giao diện Web**: hiển thị preview sóng rung màu trắng với vạch vàng đánh dấu onset `%`, 5 preset (`Tự nhiên`, `Ballad`, `Pop`, `R&B`, `Tắt rung`), 6 thanh kéo màu cam (`Depth`, `Onset`, `Rate`, `Naturalness`, `Vào mượt`, `Lơi đuôi`), nút **`Vẽ line (Vovious)`**, `Đóng`, `Áp dụng`.
- **Time tool chỉ đẩy nốt kế bên (Web & VST3)**: kéo nốt sang trái/phải chỉ co/dãn duy nhất nốt liền kề (`prev.end` / `next.start`), không đẩy dây chuyền cả line phía sau.
- **Làm lại công cụ vẽ kiểu Vovious (Web & VST3)**: khử nhiễu + giản lược đường vẽ (RDP) thành các vòng tròn rỗng thưa gọn tại đỉnh/đáy, hỗ trợ kéo chỉnh từng điểm, nháy đúp điểm để xóa, nháy đúp đường để thêm điểm, kèm thanh **`[ ✕ | ✓ ]`** nổi ngay trên đầu đường vẽ.
- **Đổi `PLUGIN_CODE` thành `ML24` & `BUNDLE_ID` riêng (`v123`)** để cài song song với các bản trước mà không bị đè.

## Cài đặt vào Cubase
1. Tải artifact **`MeLuadyne_v1.2.3_ARA2_VST3_Windows_x64.zip`** từ GitHub → tab **Actions**.
2. Giải nén sẽ được thư mục `MeLuadyne_v1.2.3_ARA2_VST3_Windows_x64/MeLuadyne_v1.2.3.vst3`.
3. Copy thư mục **`MeLuadyne_v1.2.3.vst3`** vào:
   - **Windows**: `C:\Program Files\Common Files\VST3\`
4. Mở Cubase → **Studio → VST Plug-in Manager → Rescan**.
5. Chọn 1 Audio Event vocal → **Audio → Extensions → MeLuadyne_v1.2.3**.
