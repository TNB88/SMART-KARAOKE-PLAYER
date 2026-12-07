# SMART-KARAOKE-PLAYER

Kho phát hành và kiểm tra cập nhật tự động qua GitHub cho **Smart Karaoke Player PRO** (`com.smartkaraoke.playerpro`).

## Bản hiện hành

- `version_code`: `416`
- `version_name`: `3.56`
- File APK: `SmartKaraokePlayerPRO_v3.56.apk`
- SHA-256: `694fa86698296998c0404f811470029f89a7c93ec99a28ab2e73de441fc23e7e`

## Cơ chế hoạt động trong APK

1. **Tự động kiểm tra khi mở app**:
   - App đọc `https://raw.githubusercontent.com/TNB88/SMART-KARAOKE-PLAYER/main/update.json` (và dự phòng `version.txt` / `version_rtd.txt`).
   - Khi `version_code` trên GitHub **lớn hơn** `versionCode` đang cài trên máy, app tự hiện hộp thoại thông báo có bản mới.
   - Bấm **CẬP NHẬT NGAY**, app tự tải file APK trực tiếp ngay bên trong ứng dụng, kiểm tra SHA-256 và mở trình cài đặt Android.
2. **Kiểm tra thủ công trong Cài đặt**:
   - Mục **Cập nhật phần mềm** trong Cài đặt cũng đọc `version.txt` / `version_rtd.txt` từ chính repository này.

## Cách phát hành bản cập nhật mới sau này

1. Build & ký file APK mới bằng đúng keystore `fix-key.jks` (alias `fixkey`) để cài đè giữ nguyên dữ liệu/kích hoạt.
2. Copy file APK mới vào thư mục repository này (ví dụ `SmartKaraokePlayerPRO_v3.57.apk`). **Không dùng Git LFS** cho file `.apk`.
3. Tăng `version_code` lên số lớn hơn bản cũ (ví dụ `417`) trong cả 3 file:
   - `update.json` (sửa `version_code`, `version_name`, `title`, `message`, `apk_url`, `sha256`).
   - `version.txt` và `version_rtd.txt` theo định dạng `versionCode;versionName;apkUrl`.
4. Commit và `git push origin main`.
5. Kiểm tra link raw trả HTTP `200 OK` trước khi thông báo người dùng.
