# In Bill (Android)

App Android in lại bill (Phiếu thanh toán Bách Hóa Xanh) từ file Excel "Chi tiết phiếu xuất", gửi thẳng ra máy in nhiệt qua wifi (cổng 9100, lệnh ESC/POS), cùng cách làm với app In Tem Giá.

## Lấy file APK
Mỗi lần đẩy code lên nhánh `main`, GitHub Actions tự build. Vào mục **Releases**, tải `InBill.apk` về điện thoại rồi cài.

## Cách dùng
1. Mục **Dữ liệu**: nạp file Chi_Tiết_Phiếu_Xuất_....xlsx.
2. Mục **Cài đặt**: chọn máy in (hoặc nhập IP máy in bill), bấm Kiểm tra kết nối.
3. Mục **Phiếu xuất**: gõ mã phiếu hoặc quét mã, bấm Xem trước hoặc In bill.

Toàn bộ giao diện và cách vẽ bill nằm trong `app/src/main/assets/index.html`.
