# Cờ Vây · Thủy Mặc

Game cờ vây 19x19 phong cách thủy mặc: mực loang khi hạ quân, số nước chữ Hán, âm thanh đặt cờ, đấu máy, các thế cờ hay, nút khích tướng và chơi online hai người.

Các tùy chọn (chế độ chơi, sức máy, thế cờ, số nước, âm thanh) nằm trong nút **Cài đặt**.

Chỉ cần file `index.html` (đã nhúng sẵn toàn bộ ảnh). Chế độ đấu máy và hai người chơi ngay, không cần cấu hình.

## 1. Đăng lên GitHub Pages
1. Tạo repository mới trên GitHub (ví dụ `co-vay`).
2. Tải `index.html` lên nhánh `main`.
3. Vào **Settings → Pages**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, bấm Save.
4. Sau ít phút trang chạy tại `https://<tên-bạn>.github.io/co-vay/`.

## 2. Bật chơi online (Firebase, gói Spark miễn phí)
GitHub Pages chỉ phục vụ file tĩnh nên cần Firebase để lo tài khoản và đồng bộ nước đi.

1. Vào https://console.firebase.google.com, tạo dự án mới.
2. **Build → Authentication → Sign-in method**: bật **Google** và **Anonymous** (chơi khách).
3. **Authentication → Settings → Authorized domains**: thêm `<tên-bạn>.github.io`.
4. **Build → Firestore Database → Create database**. Mở tab **Rules**, dán nội dung file `firestore.rules`, bấm Publish.
5. **Project settings → Your apps → Web (</>)**: đăng ký ứng dụng web, copy đoạn `firebaseConfig`.
6. Mở `index.html`, tìm dòng `const FB_CONFIG={...}` và điền `apiKey`, `authDomain`, `projectId`, `appId`. Commit lại.

Khóa cấu hình Firebase của web app không phải bí mật. Quyền truy cập được bảo vệ bởi file rules.

## Cách chơi online
Chọn **Chơi online · 2 người**, đăng nhập Google hoặc chơi khách, bấm **Tạo phòng** rồi gửi mã 5 ký tự cho bạn bè. Người tạo phòng cầm Đen, người vào sau cầm Trắng.
