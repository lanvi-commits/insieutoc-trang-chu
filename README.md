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

## Hero mới theo mẫu khách gửi (06/12/2026)

Script `hero_fix.py` (chạy sau `semantic_fix.py`) thay dải H1 bằng hero mới. Hero là **slide 1** của slider banner, 3 banner cũ là slide 2–4. Chỉ phần chữ (đánh giá Google, H1, đoạn giới thiệu, 6 điểm mạnh) trượt theo slide; khối video + 50.000+ khách hàng + form báo giá **đứng yên ngay dưới slider** ở mọi slide. Từ 768px, thanh video + 50.000+ khách hàng cách dãy chấm 26px (đệm cuối nền xanh 4px + đệm đầu khối 16px). Thanh này có thêm ô "12 năm / kinh nghiệm in ấn" (theo user; ngăn bằng vạch dọc); 3 chỉ số xếp thành 3 cột đều nhau: con số đậm cùng cỡ (50.000+ / 200.000+ / 12 năm, 20px; mobile 18px) + nhãn xám bên dưới, mỗi chỉ số có tooltip ⓘ (câu lấy nguyên từ insieutoc.vn); dưới 1200px ẩn 4 ảnh tròn, tablet ẩn 4 ảnh tròn và đưa nút Zalo xuống hàng riêng, mobile xếp dọc không vạch. Ảnh phóng nhẹ khi rê chuột (máy có chuột, tắt khi giảm chuyển động): thẻ dịch vụ, ảnh video, ảnh bài blog, ảnh bài báo chí. Nền slide hero xanh nhạt #EAF5FE; khối video + form đứng yên nằm trên nền trắng, form nền #EEF3FB. Màn ≥1200px có ảnh nền chìm 2 bên như mẫu, toàn ảnh xưởng thật, mờ 16–18%, nhạt dần vào phía chữ: bên phải máy offset Komori Lithrone G37 + máy in KTS tem nhãn; bên trái máy cắt giấy + máy in KTS nhãn bao bì. **Desktop (≥1024px) tự chuyển slide mỗi 6 giây, chạy vòng** (hết slide 4 quay về hero), rê chuột vào thì dừng; có thể chuyển tay bằng mũi tên/chấm. Tablet không tự chuyển (vuốt/chấm). Máy bật "giảm chuyển động" cũng không tự chuyển. **Mobile (≤767px) không có slider**: chỉ hiện hero, không chấm, không vuốt sang banner. Ở slide 1, dãy chấm nằm ngay dưới 6 điểm mạnh; sang slide 2–4 thì hiện lại dãy chấm của theme ở đáy banner. Nút slide: chấm gom trong viên nhộng trắng (slide đang xem = vạch dài xanh #1673DD, slide khác = chấm #7891B0), cùng một kiểu ở hero và banner; mũi tên là nút tròn trắng mũi xanh, rê chuột thì đảo màu, cách mép 72px để không bị cột liên hệ nổi bên phải che (từ 1025px). Khung form bo kín 4 góc. Header mobile (≤849px) bỏ thanh trên cùng chỉ chứa email (desktop giữ nguyên). Mobile: video + 50.000+ khách hàng nằm trên form; form rộng hết bề ngang, hàng cuối = nút "Nhận báo giá" dài + 2 nút vuông (gửi file, Zalo) như mẫu.

- Badge đánh giá Google: 5,0/5 (364 lượt đánh giá) (số thật từ Google, cập nhật 06/12/2026).
- H1 "In Siêu Tốc VN: In ấn nhanh, giá rẻ, giao tận nơi TP.HCM"; đoạn giới thiệu, 6 ưu điểm + chú thích ⓘ, "50.000+ khách hàng · 200.000+ đơn" đều lấy từ nội dung đang có trên trang.
- Video YouTube của kênh In Siêu Tốc VN (thumbnail lưu ở `assets/ist-hero/`), nút Chat Zalo 0903796829.
- Form báo giá nhanh: ấn phẩm (18 lựa chọn) · số lượng · SĐT/Zalo + gửi file (không bắt buộc) + nút Zalo. **Bản demo: không gửi dữ liệu đi đâu.** Nút Zalo dùng đúng logo của nút Zalo ở cột liên hệ sitewide (`uploads/2024/12/zalo-1.png` trên nền #007FF7). Đã bỏ dòng "Miễn phí · Không ràng buộc · Trả lời trong [X] phút".
- Màu theo site live (#1673DD); mọi cặp chữ/nền đạt WCAG AA; không tràn ngang ở 360 · 390 · 820 · 1440px; mọi vùng bấm ≥ 44px.

## Khối "Dịch vụ in ấn" — thẻ ảnh dọc (06/12/2026)

Script `services_fix.py` (chạy sau `hero_fix.py`) thay slider Flatsome của 17 thẻ dịch vụ bằng thẻ ảnh dọc theo mẫu khách gửi: ảnh 3:4, lớp tối dần ở đáy, tiêu đề in hoa trắng. Rê chuột/tab vào thẻ thì viền xanh #1673DD, hiện **đủ** câu mô tả (13px, không cắt dòng) + "Xem dịch vụ →" (màn cảm ứng hiện sẵn). Cả thẻ bấm được (link nằm ở H3, vùng bấm phủ toàn thẻ).

- Mọi tooltip ⓘ (6 ưu điểm + 3 chỉ số): rê chuột/tab để xem, điện thoại chạm để bật/tắt, chạm ra ngoài hoặc Esc thì đóng, tự dịch vào trong khi chạm mép màn hình.
- Đoạn mô tả dưới mọi heading section (căn giữa) rộng tối đa 800px như mục Blog của site.
- Tự trượt mỗi 5 giây, hết thì quay về đầu (desktop 1 cột/lần, mobile 1 trang 4 thẻ/lần). Dừng khi rê chuột/tab vào khối, đang mở mô tả thẻ (mobile), khối ngoài màn hình hoặc tab trình duyệt ẩn; vuốt/bấm mũi tên thì nghỉ 8 giây. Máy bật "giảm chuyển động" thì không tự trượt.
- Desktop: 8 thẻ (4 cột × 2 hàng), bề ngang full khung (thẳng lề với khối "Ấn phẩm nổi bật"), chiều cao thẻ theo chiều cao màn hình để 2 hàng vừa 1 màn; mũi tên trượt 1 cột, 10 thẻ còn lại hiện dần. Tablet: 6 thẻ (3 × 2). Mobile: 2 hàng × 2 cột (4 thẻ/trang), lộ mép cột kế tiếp để biết còn vuốt; thẻ chỉ giữ tiêu đề; **chạm lần 1 vào thẻ = thẻ tối lại, hiện câu đầu của mô tả (thẻ chỉ có 1 câu như In decal thì hiện đủ câu; màn ≤400px chữ 11px) + "Xem dịch vụ →"; chạm lần 2 (bất kỳ chỗ nào trên thẻ) mới mở trang dịch vụ** (chạm thẻ khác/ra ngoài thì đóng). Mọi thẻ có viền xanh rất nhạt để ảnh nền trắng (In hộp giấy) không lẫn vào trang; ảnh hộp giấy cắt bỏ dải địa chỉ in sẵn ở đáy. Khoảng trắng từ khối Dịch vụ tới "ẤN PHẨM NỔI BẬT" 50px. Vuốt hoặc bấm 2 mũi tên hai bên dãy chấm để chuyển từng trang 4 thẻ (18 thẻ = 5 trang, trang cuối 2 thẻ).
- 8 thẻ đầu = 7 dịch vụ chính theo thứ tự menu "Dịch vụ" (Decal, Tem nhãn, Catalogue, Túi giấy, Tờ rơi, Hộp giấy, Name card) + **In Brochure**; 10 thẻ còn lại giữ thứ tự cũ (trang cuối xếp theo cột để không trống ô). Ảnh, tiêu đề, mô tả lấy nguyên từ thẻ cũ; link bỏ phần neo `#gia_re`, `#tphcm`… Ảnh neo về phía có logo INSIEUTOC.VN để không bị cắt mất logo.
- **In Brochure:** site chưa có trang dịch vụ riêng (`/in-brochure/` = 404) → link tạm bài `/in-brochure-va-catalogue/`, ảnh + câu mô tả lấy từ bài đó. Cần trang dịch vụ thật.
- Slider tự viết (cuộn ngang + scroll-snap, JS thuần), không tự chạy; chấm vị trí cùng kiểu viên nhộng với slider hero.

Ảnh thẻ sáng thêm 6%; lớp tối chỉ là dải thấp ở đáy (desktop ~1/3, mobile ~45% vì tiêu đề tới 2 dòng), 2/3 trên không phủ; tiêu đề trắng vẫn đạt ≥4,7:1 trên cả 18 thẻ. Rê chuột (desktop) / chạm (mobile) mới phủ đậm để đọc mô tả; tablet cảm ứng giữ lớp đậm vì mô tả hiện sẵn. H1 hero không còn vệt tô dưới "In Siêu Tốc VN:" (chỉ chữ gradient xanh).

`services_fix.py` cũng **bỏ khối "MẪU THIẾT KẾ"** (user 06/12). Khoảng cách form báo giá → heading Dịch vụ rút từ 80px xuống 50px.

Script `featured_fix.py` (chạy sau `services_fix.py`) giữ nguyên 6 tab của khối "ẤN PHẨM NỔI BẬT" nhưng thay slider trong mỗi tab bằng đúng kiểu thẻ của khối Dịch vụ: 2 hàng (desktop 4 cột, tablet 3, mobile 2×2 có mép lộ), hover/tab hiện mô tả + "Xem chi tiết →" (mobile chạm lần 1 hiện mô tả, lần 2 mở trang), nút trượt + chấm ở cuối, tự trượt 5 giây chạy vòng. Tab ít thẻ vừa 1 trang thì xếp theo hàng (hàng đầu đủ 4 thẻ như tab đầu, canh trái) và ẩn nút trượt. Tên sản phẩm chữ thường 16px (tên dài tới 56 ký tự). Khoảng từ đoạn mô tả dưới heading tới dãy tab rút 60 → 32px. Heading: H2 "ẤN PHẨM NỔI BẬT" → H3 = 6 tên dịch vụ trên tab → H4 = 36 tên ấn phẩm trong thẻ (giao diện tab không đổi). Thứ tự tab như khối Dịch vụ: In decal → In tem nhãn → In catalogue → In túi giấy → In tờ rơi → In hộp giấy → **In name card** (tab thêm 07/12: 13 ấn phẩm SEO đã có trang). Dưới 1200px lề tab thu 20 → 12px, tablet chữ tab 15px để 7 tab vừa 1 hàng. Trong mỗi tab, ấn phẩm **xếp theo số key SEO giảm dần** (tab "Audit thúc đẩy [NEW]" file Kế hoạch SEO, đếm key theo URL Target; hoà thì tổng volume) — script `audit_order.py` (ngoài repo) ghi `featured_order.json`; ấn phẩm trong Audit chưa có bài viết hiện thẻ **"Chưa có link"** (ảnh thẻ dịch vụ cùng cụm, không link) để bổ sung link sau (8 thẻ: tờ rơi 3, túi giấy 5). Lọc SEO/non-SEO theo cột F tab "Cấu trúc website", **chỉ ấn phẩm SEO**, riêng Catalogue hiện hết 7 (SEO trước, 2 non-SEO spa/thời trang sau) — 07/12 bỏ 6 ấn phẩm non-SEO vốn có trên trang chủ gốc (tờ rơi A5, tờ rơi số lượng lớn, túi giấy in logo, hộp đựng giày từng bị bỏ rồi đưa lại vì Audit có key SEO) (danh sách ở `NON_SEO` trong script). Đã bổ sung 52 ấn phẩm SEO đã có trang trên site mà trang chủ chưa hiện → 108 thẻ (Decal 28, Tem nhãn 17, Catalogue 7, Túi giấy 14, Tờ rơi 14, Hộp giấy 14, Name card 14); bỏ "Túi giấy kraft trắng" (bài blog, 0 key) và "In decal dán tường" (user: non-SEO) — `EXCLUDE` trong audit_order.py; thêm "In Decal Bế Tròn" và "In Decal Kỹ Thuật Số" (key "in decal bế tròn"/"in decal kỹ thuật số" tính cho trang riêng — `KEY_URL`); thêm thẻ "In decal poster" → `/in-poster/` vào Tem nhãn (URL Target của key "in poster decal"); 26 ấn phẩm cũ còn lại giữ nguyên tên/link. Ấn phẩm SEO chưa có trang (sheet ghi "Chưa có, bổ sung") chưa đưa lên. Thứ tự nằm ở `featured_order.json` (ngoài repo). Mô tả = meta description của từng trang sản phẩm trên insieutoc.vn (lưu ở `featured_data.json` ngoài repo, tải 06/12/2026), chỉ đổi icon thành dấu chấm và bỏ câu kêu gọi cụt cuối. Ảnh = bản gốc 800px của 36 ảnh sản phẩm, đã tải vào `wp-content/uploads/` (5,3 MB). Một số ảnh gốc có dải địa chỉ in sẵn ở đáy.

Thứ tự dựng lại: `mirror.py` → `patch.py` → `semantic_fix.py` → `hero_fix.py` → `services_fix.py` → `featured_fix.py`.
