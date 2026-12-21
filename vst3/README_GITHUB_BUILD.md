# Hướng dẫn build MeLửa-dyne v1.2.0 (ARA2 VST3 cho Cubase) trên GitHub

Mỗi bản update sẽ **tự động đổi tên cả thư mục `.vst3` lẫn file `.zip` artifact theo version** (bản này là `MeLuadyne_v1.2.0_ARA2_VST3_Windows_x64.zip` và bên trong là `MeLuadyne_v1.2.0.vst3`), giúp không bị trùng tên hay ghi đè/xóa mất bản cũ.

## Có gì mới ở v1.2.0
- **Đường pitch drift / modulation chi tiết giống Melodyne, không còn bị cắt trong nốt nhạc**:
  - Bỏ giới hạn kẹp cũ `±0.85` / `±0.95` nửa cung, mở rộng lên **`±6.0` nửa cung** để các cú luyến/vượt cao độ (scoop/overshoot) và rung ngân thoát ra ngoài thân nốt tự nhiên như Melodyne.
  - Tăng độ phân giải phân tích cao độ lên **hop 5ms** và tối đa **240 điểm/nốt**, chỉ lọc nhẹ 1 lượt (`0.12 / 0.76 / 0.12`) thay vì làm mượt nặng 3 lượt làm mất chi tiết.
  - Sửa bộ lọc median không xóa các cú scoop/overshoot thật trên 2.2 nửa cung; yêu cầu 4 frame liên tiếp mới cắt nốt legato để giữ trọn đường luyến.
  - Hiển thị **viền bóng nốt gốc** khi kéo nốt lệch cao độ, tăng mật độ vẽ đường cong (lên tới 360 đoạn/nốt), và vẽ nét **đỏ nâu đậm kèm viền sáng mảnh** tương phản cao trên cả nền sáng & tối.
- **Đổi `PLUGIN_CODE` thành `ML21` & `BUNDLE_ID` riêng (`v120`)** để cài song song với các bản trước mà không bị đè.

## Cài đặt vào Cubase
1. Tải artifact **`MeLuadyne_v1.2.0_ARA2_VST3_Windows_x64.zip`** từ GitHub → tab **Actions**.
2. Giải nén sẽ được thư mục `MeLuadyne_v1.2.0_ARA2_VST3_Windows_x64/MeLuadyne_v1.2.0.vst3`.
3. Copy thư mục **`MeLuadyne_v1.2.0.vst3`** vào:
   - **Windows**: `C:\Program Files\Common Files\VST3\`
4. Mở Cubase → **Studio → VST Plug-in Manager → Rescan**.
5. Chọn 1 Audio Event vocal → **Audio → Extensions → MeLuadyne_v1.2.0**.
