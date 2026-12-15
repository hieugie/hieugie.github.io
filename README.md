# Trang chuyển hướng (GitHub Pages)

Website chính thức là https://lichthuanviet.vn. Các trang ở `https://hieugie.github.io/` chỉ còn chuyển hướng (meta refresh 0 giây kèm canonical, vì GitHub Pages không hỗ trợ 301) để link trong bản app cũ và kết quả tìm kiếm cũ vẫn dùng được.

| Trang cũ | Chuyển tới |
|---|---|
| `/` | `https://lichthuanviet.vn/` |
| `/amlich/privacy.html` | `https://lichthuanviet.vn/chinh-sach/quyen-rieng-tu` |
| `/amlich/terms.html` | `https://lichthuanviet.vn/chinh-sach/dieu-khoan` |
| `/amlich/delete-data.html` | `https://lichthuanviet.vn/chinh-sach/xoa-du-lieu` |
| `/amlich/support.html` | `https://lichthuanviet.vn/chinh-sach/ho-tro` |

- Không xóa các trang này và không chặn bằng `robots.txt`: bot phải đọc được trang thì mới thấy chuyển hướng.
- Giữ `googlec81fc707ee38fd14.html` (xác minh Search Console) và `sitemap.xml` (để bot quay lại các địa chỉ cũ).
- Sửa nội dung chính sách ở repo web: `app/src/content/policies.ts`.
- `app-ads.txt` của AdMob phải đặt ở gốc tên miền khai làm website nhà phát triển trên Play Console.
