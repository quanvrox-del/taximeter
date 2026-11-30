# Taxi Meter - tạo file IPA

Mình không build trực tiếp được file .ipa vì cần macOS + Xcode. Gói này tự build trên GitHub (miễn phí).

1. Tạo repo mới trên github.com (private cũng được), upload TOÀN BỘ nội dung thư mục này
   (nhớ giữ thư mục .github/workflows).
2. Vào tab Actions > "Build IPA" > Run workflow. Chờ khoảng 3-5 phút.
3. Mở lần chạy xong, tải artifact "TaxiMeter-ipa" > giải nén ra TaxiMeter.ipa (chưa ký).
4. Cài trên máy jailbreak: chép vào Filza/Sileo rồi cài, cần AppSync Unified.
   Hoặc dùng TrollStore nếu máy hỗ trợ. Có thể ký giả: ldid -S.

Sửa giao diện: chỉnh TaxiMeter/index.html rồi push lại.
