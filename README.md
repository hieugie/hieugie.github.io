# Website Âm Lịch (GitHub Pages)

Mã nguồn trang `https://hieugie.github.io/`: trang giới thiệu, chính sách quyền riêng tư, điều khoản, hướng dẫn xóa dữ liệu, hỗ trợ (Q08). Các nút trong app trỏ tới đây qua `android/app/src/main/java/vn/amlich/app/core/links/AppLinks.kt`.

| Trang | Đường dẫn | Dùng ở |
|---|---|---|
| Trang chủ | `/` | Website nhà phát triển trên Play Console, AdMob đọc `/app-ads.txt` ở đây |
| Chính sách quyền riêng tư | `/amlich/privacy.html` | Play Console → App content, AdMob GDPR message, app (Cài đặt, Paywall) |
| Điều khoản | `/amlich/terms.html` | App (Cài đặt, Paywall) |
| Xóa tài khoản và dữ liệu | `/amlich/delete-data.html` | Play Console → Data safety → Delete account URL, app (Dữ liệu của tôi) |
| Hỗ trợ | `/amlich/support.html` | App (Cài đặt), trang cửa hàng |

## Xem thử trên máy

```powershell
H:\nodejs\node.exe .claude\serve-site.js
```

Mở http://localhost:4173.

## Đăng lên GitHub Pages

Repo công khai `hieugie/hieugie.github.io` chỉ chứa nội dung thư mục này (repo `amlich` vẫn để Private). Mỗi lần sửa:

```powershell
$tmp = Join-Path $env:TEMP "amlich-site"; Remove-Item -Recurse -Force $tmp -ErrorAction SilentlyContinue
Copy-Item -Recurse H:\amlich\website $tmp
Set-Location $tmp; git init -b main; git add .; git commit -m "Cập nhật website"
git push --force https://github.com/hieugie/hieugie.github.io.git main
```

Lần đầu: vào repo trên GitHub → Settings → Pages → Source "Deploy from a branch", branch `main`, thư mục `/ (root)`.

## Việc còn lại

- Email hỗ trợ: hieudtse02895@gmail.com (trong các file `.html` và `AppLinks.SUPPORT_EMAIL`). Đổi email thì sửa cả hai nơi.
- Khi có AdMob: thêm file `app-ads.txt` ở thư mục này (gốc website).
- Khi đổi tính năng có xử lý dữ liệu (thêm SDK, thêm loại dữ liệu): cập nhật `privacy.html` và ngày hiệu lực. Nội dung pháp lý nên được người có chuyên môn xem lại (Q09).
