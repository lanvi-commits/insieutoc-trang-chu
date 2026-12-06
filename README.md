# Bản sao trang chủ insieutoc.vn (để feedback)

Sao tĩnh trang chủ https://insieutoc.vn/ chụp ngày 06/12/2026, giữ nguyên HTML, CSS, JS, ảnh của site thật.
Link trong trang (menu, nút, bài viết) vẫn trỏ về site thật.

Chỉ sửa 3 chỗ không nhìn thấy, để bản sao không ảnh hưởng site thật:

1. `meta robots` đổi thành `noindex, nofollow` để Google không index bản trùng lặp.
2. Mã GTM `GTM-WJS4HTR` và GA4 `G-ZMJF8N7744` đổi thành mã giả, để lượt xem bản sao không đổ vào số liệu của khách (cả Yandex vì nó nạp qua GTM).
3. Form "Yêu cầu báo giá" (CF7) và form nổi My Sticky Elements trỏ sang địa chỉ chết, để gửi thử không thành lead thật.

Thêm 1 chỉnh kỹ thuật: `page.js` của theme gắn cứng ảnh icon "Zalo 2" bằng đường dẫn gốc `/wp-content/...`, đổi thành `wp-content/...` để ảnh hiện được dưới thư mục repo của GitHub Pages.

Lỗi sẵn có trên site thật cũng giữ nguyên, ví dụ `foogallery.min.css` 404.

## Bản sửa Semantic HTML (06/12/2026)

Từ commit này, trang đã sửa 5 lỗi ưu tiên của bản review Semantic HTML (script `semantic_fix.py` ở máy, chạy sau `patch.py`). Bản sao nguyên trạng giữ ở tag `ban-goc`.

1. H1 ẩn "In Siêu Tốc" → H1 hiển thị trên banner: "In Siêu Tốc VN – Chuyên in ấn nhanh giá rẻ, giao hàng tận nơi TP.HCM" (lấy từ thẻ title).
2. Slider Dịch vụ (3 bản) và Mẫu thiết kế (4 bản) gộp còn 1 bản, lấy bản desktop. Mobile hiển thị 2×2 mỗi slide. Thêm "Mẫu logo" (trước chỉ có ở bản tablet/mobile). Bỏ "In Nam card" và "Mẫu Stickerr" (chỉ có ở bản phụ).
3. Blog: H5 → H3, ngày đăng bọc `<time datetime>` có năm (lấy từ `article:published_time` của từng bài).
4. 17 thẻ dịch vụ + 8 mẫu + 9 bài blog + 4 bài báo chí → `<article>`; menu chính và menu mobile → `<nav>` (bỏ `role="navigation"` đặt sai trên khung header).
5. "Thông tin liên hệ chính thức" và "YÊU CẦU BÁO GIÁ" → H3; bỏ `<strong>` trong 17 H3. Cả 100 thẻ `<p>&nbsp;</p>` nằm trong các bản slider phụ nên đã mất khi gộp.

Kết quả: 1 H1 · 13 H2 · 40 H3 (trước 87 trong mã nguồn) · 0 H5 · không nhảy cấp · 38 `<article>` · 9 `<time>`. Desktop chỉ cao thêm 68px (dải H1).
