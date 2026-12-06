# TVPHIM — Kho phát hành (Releases)

Đây là kho **chỉ dùng để phát hành APK** của ứng dụng TVPHIM (Android TV + Mobile).
Mã nguồn nằm ở repository riêng: [`haokiet97/tvphim_tv`](https://github.com/haokiet97/tvphim_tv).

## Tải ứng dụng

- 🌐 **Trang tải:** [tvphim_tv_release releases](https://github.com/haokiet97/tvphim_tv_release/releases/latest)
- 🖥️ **Android TV:** tải file `TVPHIM-TV-v<version>.apk`
- 📱 **Điện thoại / Tablet:** tải file `TVPHIM-Mobile-v<version>.apk`

Mỗi bản phát hành kèm file `.sha256` để kiểm tra toàn vẹn:
```
sha256sum -c TVPHIM-TV-v<version>.apk.sha256
```

## Cập nhật OTA

Ứng dụng tự động kiểm tra bản mới qua endpoint công khai:

```
GET https://api.github.com/repos/haokiet97/tvphim_tv_release/releases/latest
```

App chọn asset theo tiền tố tên file (`TVPHIM-TV-` hoặc `TVPHIM-Mobile-`),
xác thực **SHA-256** (lấy từ field `digest` của GitHub hoặc asset `*.apk.sha256`)
và **chỉ cài nếu `versionCode` mới > bản đang cài**.

> ⚠️ Mỗi lần phát hành **bắt buộc tăng `versionCode`** - nếu không, OTA sẽ tự chặn
> ("Bản cập nhật không mới hơn phiên bản hiện tại").

## Quy trình phát hành

Quy trình chi tiết ở kho mã nguồn: `docs/RELEASE_GUIDE.md`. Tóm tắt:

```bash
# Trong repo mã nguồn tvphim_tv
./scripts/release.sh --version 1.0.1 --bump-code     # build + bump versionCode
./scripts/publish-release.sh --version 1.0.1         # đẩy APK lên kho này
```

Trang tải tĩnh (GitHub Pages) nằm ở `index.html` trong kho này.

## Giấy phép

Xem [LICENSE](LICENSE).
