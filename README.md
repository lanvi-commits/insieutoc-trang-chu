# Bản sao trang chủ insieutoc.vn (để feedback)

Sao tĩnh trang chủ https://insieutoc.vn/ chụp ngày 06/12/2026, giữ nguyên HTML, CSS, JS, ảnh của site thật.
Link trong trang (menu, nút, bài viết) vẫn trỏ về site thật.

Chỉ sửa 3 chỗ không nhìn thấy, để bản sao không ảnh hưởng site thật:

1. `meta robots` đổi thành `noindex, nofollow` để Google không index bản trùng lặp.
2. Mã GTM `GTM-WJS4HTR` và GA4 `G-ZMJF8N7744` đổi thành mã giả, để lượt xem bản sao không đổ vào số liệu của khách (cả Yandex vì nó nạp qua GTM).
3. Form "Yêu cầu báo giá" (CF7) và form nổi My Sticky Elements trỏ sang địa chỉ chết, để gửi thử không thành lead thật.

Thêm 1 chỉnh kỹ thuật: `page.js` của theme gắn cứng ảnh icon "Zalo 2" bằng đường dẫn gốc `/wp-content/...`, đổi thành `wp-content/...` để ảnh hiện được dưới thư mục repo của GitHub Pages.

Lỗi sẵn có trên site thật cũng giữ nguyên, ví dụ `foogallery.min.css` 404.
