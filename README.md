# Khí máu Nhi khoa — App Android

Đây là project app Android thật (Capacitor + WebView) đóng gói từ công cụ phân tích khí máu nhi khoa.
Mã nguồn web app nằm ở `www/index.html` (toàn bộ logic tính toán chạy ngay trên máy, không cần internet).

## Cách lấy file APK để cài lên điện thoại (không cần biết lập trình)

### Cách 1 — Để Claude tự build cho bạn (khuyên dùng)
1. Vào claude.ai → Settings/Cài đặt → Connectors (Kết nối) → kết nối tài khoản **GitHub** của bạn.
2. Quay lại cuộc trò chuyện với Claude, nói "đã kết nối GitHub rồi".
3. Claude sẽ tạo repo, đẩy code lên, GitHub tự động build APK (khoảng 3-5 phút).
4. Claude tải file APK về và gửi thẳng cho bạn — bạn chỉ cần tải xuống điện thoại và cài.

### Cách 2 — Tự làm (nếu không muốn kết nối GitHub)
1. Tạo tài khoản GitHub miễn phí tại github.com (nếu chưa có).
2. Tạo một repository mới (ví dụ tên `khi-mau-nhi-khoa`), chọn **Public** hoặc **Private** đều được.
3. Tải toàn bộ thư mục project này lên repo đó (kéo-thả qua giao diện web GitHub, hoặc dùng Git).
4. Vào tab **Actions** của repo — GitHub sẽ tự chạy workflow "Build Android APK" (đã có sẵn trong `.github/workflows/android-build.yml`).
5. Đợi workflow chạy xong (dấu tích xanh), bấm vào lần chạy đó → mục **Artifacts** → tải file `khi-mau-nhi-khoa-debug-apk.zip` → giải nén ra được file `.apk`.

### Cài APK lên điện thoại Android
1. Chuyển file `.apk` vào điện thoại (qua email, Google Drive, USB, hoặc tải trực tiếp trên điện thoại nếu dùng Cách 2).
2. Mở file `.apk` bằng trình quản lý file trên điện thoại.
3. Android sẽ hỏi cho phép "Cài ứng dụng không rõ nguồn gốc" (Install unknown apps) — bật cho phép với ứng dụng bạn đang dùng để mở file (Chrome, Files, Gmail...).
4. Bấm **Cài đặt**. Xong — icon app sẽ xuất hiện trên màn hình chính.

> File APK này là bản **debug**, dùng để cài thử trực tiếp (sideload). Để phát hành chính thức lên **Google Play**, cần bản **release đã ký** (signed AAB) — xem phần bên dưới.

## Build thủ công trên máy tính của bạn (nếu có Android Studio)
```bash
npm install
npx cap sync android
cd android
./gradlew assembleDebug      # bản debug để cài thử
# hoặc
./gradlew bundleRelease      # bản release (AAB) để nộp Google Play — cần cấu hình keystore ký ứng dụng trước
```

## Để nộp lên Google Play (khi sẵn sàng)
1. Đăng ký tài khoản Google Play Console (phí 25 USD, nộp một lần): https://play.google.com/console
2. Tạo keystore để ký ứng dụng:
   ```bash
   keytool -genkey -v -keystore release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias abgtool
   ```
3. Cấu hình `android/app/build.gradle` với thông tin keystore (phần `signingConfigs`), rồi chạy `./gradlew bundleRelease` để ra file `.aab`.
4. Tạo listing mới trên Play Console, tải file `.aab` lên, điền mô tả/ảnh chụp màn hình/chính sách quyền riêng tư, gửi duyệt.
5. Google thường duyệt trong vài giờ đến vài ngày cho app mới.

## Để làm bản iOS (App Store)
Capacitor dùng chung một mã nguồn cho cả Android và iOS. Trên máy Mac có Xcode, chạy:
```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```
Sau đó build/ký/nộp App Store Connect như một app iOS thông thường (cần tài khoản Apple Developer 99 USD/năm).

## Cập nhật nội dung app sau này
Mọi logic và giao diện nằm trong `www/index.html`. Sửa file này, chạy lại `npx cap sync android`, rồi build lại APK — không cần sửa gì trong code Android.
