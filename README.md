# SMART-KARAOKE-PLAYER

Kho phát hành và kiểm tra cập nhật tự động qua GitHub cho **Smart Karaoke Player PRO** (com.smartkaraoke.playerpro).

## Bản hiện hành

- ersion_code: 419
- ersion_name: 3.56
- File APK: SmartKaraokePlayerPRO_v3.56.apk
- SHA-256: $sha

## Tính năng mới nổi bật (v419)

1. **Web Remote tích hợp sẵn & nút MÃ QR trên TV (http://<IP_BOX>:8765)**:
   - Sửa chuẩn thao tác **Qua bài** (H()), **Hát lại** (d0()), **Phát/Dừng** (U()) và tự phát hàng chờ khi chọn 2–4+ bài liên tiếp, khắc phục triệt để lỗi bấm qua bài bị dừng về màn hình chờ.
   - Căn gọn 3 nút **MÃ QR | ĐỔI BÀI | KARA: BẬT** sát bên trái cụm phím 1..Z, giữ rộng khung chữ tìm kiếm TV bên trái không bị che ký tự.
   - Quét mã QR trên màn hình TV bằng Camera hoặc mở trực tiếp Chrome / Safari trên điện thoại (tương thích mọi máy kể cả Android 17 & iPhone, không cần cài thêm app ngoài).
   - Hỗ trợ tìm bài hát **YouTube Online** (Karaoke & MV/Nhạc gốc), tìm **Kho 35K bài Cloud**, **Gợi ý bài mới ngẫu nhiên**, xem & sửa danh sách đang chờ (+ Chọn, ⬆ Ưu tiên, ✕ Xoá), và điều khiển phát/dừng/qua bài/hát lại/tách lời/âm lượng.
   - Giữ nguyên 100% các cổng điều khiển truyền thống (UDP 1122, TCP 6789, HTTP 6768/6879).
2. **Tìm kiếm thông minh trên TV (TvCloudSearch + ĐỔI BÀI + KARA: BẬT/TẮT)**, chuyển chất lượng **4K / 1080p**, tương thích **Dune RTD** và dữ liệu Cloud sẵn có.

## Cơ chế tự động cập nhật trong APK

1. **Tự động kiểm tra khi mở app**:
   - App đọc https://raw.githubusercontent.com/TNB88/SMART-KARAOKE-PLAYER/main/update.json (và dự phòng ersion.txt / ersion_rtd.txt).
   - Khi ersion_code trên GitHub **lớn hơn** ersionCode đang cài trên máy, app tự hiện hộp thoại thông báo có bản mới.
   - Bấm **CẬP NHẬT NGAY**, app tự tải file APK trực tiếp ngay bên trong ứng dụng, kiểm tra SHA-256 và mở trình cài đặt Android.
2. **Kiểm tra thủ công trong Cài đặt**:
   - Mục **Cập nhật phần mềm** trong Cài đặt cũng đọc ersion.txt / ersion_rtd.txt từ chính repository này.
