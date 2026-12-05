# CoverKit

Ứng dụng web xử lý nhạc cover chạy **100% phía client** (không backend, không upload dữ liệu): đổi metadata ID3 (MP3) / LIST-INFO (WAV), đổi tên file theo mẫu, tạo Content ID, hiệu chỉnh pitch/tempo nhẹ, đóng gói ZIP.

## Deploy lên Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/DuongTienDung77/cover-kit)

Hoặc thủ công:

1. Vào https://vercel.com/new → **Import Git Repository** → chọn repo này
2. Framework Preset: **Other** — mọi thứ để mặc định (trang tĩnh 1 file, không cần build)
3. Bấm **Deploy** → mở link `https://<tên-project>.vercel.app`

Hoặc dùng Vercel CLI:

```bash
npm i -g vercel
vercel --prod
```

## Sử dụng

- Mở link Vercel là dùng được ngay trên máy tính lẫn điện thoại.
- Trên điện thoại: menu trình duyệt → **Thêm vào Màn hình chính** để dùng như app.
- Xuất MP3 (lamejs) cần mạng ở lần đầu; nếu offline ứng dụng tự xuất WAV.
- Hướng dẫn đóng gói APK (Capacitor/Cordova) nằm ngay trong app — mở mục **"Hướng dẫn dùng trên điện thoại & đóng gói APK"**.

## Cấu trúc

- `index.html` — toàn bộ ứng dụng (~50 KB, một file duy nhất)
