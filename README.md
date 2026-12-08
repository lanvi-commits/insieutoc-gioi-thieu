# Bản sao trang Giới thiệu insieutoc.vn (để chỉnh sửa)

Sao tĩnh trang https://insieutoc.vn/gioi-thieu/ chụp ngày 07/12/2026, giữ nguyên HTML, CSS, JS, ảnh của site thật.
Link trong trang (menu, nút, bài viết) vẫn trỏ về site thật.

Chỉ sửa 3 chỗ không nhìn thấy, để bản sao không ảnh hưởng site thật:

1. `meta robots` đổi thành `noindex, nofollow` để Google không index bản trùng lặp.
2. Mã GTM `GTM-WJS4HTR` và GA4 `G-ZMJF8N7744` đổi thành mã giả, để lượt xem bản sao không đổ vào số liệu của khách (cả Yandex vì nó nạp qua GTM).
3. Form nổi My Sticky Elements trỏ sang địa chỉ chết, để gửi thử không thành lead thật (trang này không có form CF7).

Thêm 1 chỉnh kỹ thuật: `page.js` của theme gắn cứng ảnh icon "Zalo 2" bằng đường dẫn gốc `/wp-content/...`, đổi thành `wp-content/...` để ảnh hiện được dưới thư mục repo của GitHub Pages.

Lỗi sẵn có trên site thật cũng giữ nguyên, ví dụ `foogallery.min.css` 404.

Kiểm 07/12/2026: chiều cao desktop 1366px = 7.274px, bằng trang thật; mobile 390px từng khối cao bằng trang thật; 0 ảnh hỏng, 0 lỗi JS.

## Đã chỉnh

- 07/12/2026: bỏ breadcrumb thứ hai (dòng "Trang chủ / Giới thiệu" gõ tay ở đầu nội dung, không có schema, link `/` trỏ nhầm trên GitHub Pages); giữ breadcrumb của theme (có `BreadcrumbList`).
- 07/12/2026: đổi thứ tự khối theo flow user: Giới thiệu → Sứ mệnh → Tầm nhìn → Giá trị cốt lõi → Hành trình phát triển → Về CEO Phạm Đăng Hưng → Thành tựu đạt được → Định hướng phát triển công ty → Cảm nhận khách hàng → Khách hàng tiêu biểu → Các hoạt động tại In Siêu Tốc. Khối "Dịch vụ của chúng tôi" không có trong flow nên tạm để cuối. Bản gốc có thẻ `<div>` ảnh Hành trình không đóng, làm 4 khối Định hướng → Hoạt động nằm lọt trong nó (rộng 1000px); nay đóng đúng chỗ và bọc 4 khối đó trong khung 1000px để giữ nguyên bề rộng.
- 07/12/2026: trong khối Sứ mệnh/Tầm nhìn đưa **Tầm nhìn lên trước Sứ mệnh** (flow: Giới thiệu → Tầm nhìn → Sứ mệnh).
- 07/12/2026: **hero banner** (sketch user duyệt), chèn sau breadcrumb. Nền xanh nhạt #EAF5FE + font/nút theo hero bản sao trang chủ. Nội dung lấy từ chính trang: H1 "Giới thiệu về Công ty In Siêu Tốc VN" (theo thẻ title), câu đầu khối Giới thiệu, 3 chỉ số khối Thành tựu (200.000+ · 50.000+ · 10+ năm), 3 ảnh khối Các hoạt động; điểm Google 5,0/5 (364 lượt) theo số user gửi 06/12. Nút Chat Zalo 0903 79 68 29 + "Xem video giới thiệu" (cuộn tới video khối Giới thiệu). Tiêu đề cũ "Giới thiệu In Siêu Tốc" đổi H1 → H2, giữ nguyên cỡ chữ và in hoa. Mobile chỉ hiện 1 ảnh. Script dựng: `hero_fix.py` (ngoài repo).
- 07/12/2026: cỡ chữ hero theo hero trang chủ — H1 40/34/26px đậm 700 · mô tả 15px (mobile 14) · đánh giá 15px (mobile 13), sao 18px (mobile 16) · số chỉ số 20px đậm 800, nhãn 13px · nút 16px.
- 07/12/2026: H1 hero nhỏ lại (user "H1 hơi to"): 40/34/26 → 36/31/24px; các chữ khác giữ theo trang chủ.
- 07/12/2026 hero: bỏ dòng "Về chúng tôi", đánh giá Google lên trên H1 như trang chủ · đoạn mô tả dài thêm (câu năm 2022 + 3 nguyên tắc, câu danh sách dịch vụ — đều lấy từ trang) · tooltip ⓘ cho 3 chỉ số (câu khối Thành tựu; 10+ năm = ngày thành lập 15/1/2015 + GPKD ở footer) · 2 nút: "Nhận báo giá nhanh" đỏ bên trái (→ insieutoc.vn/bao-gia/) + "Chat Zalo" chỉ viền, bỏ nút Xem video · nút bo 12px như trang chủ.
- 07/12/2026: zoom ảnh khi rê chuột cho toàn bộ ảnh trang (scale 1.06, như trang chủ; chỉ máy có chuột, tắt khi bật giảm chuyển động); ảnh luôn phóng trong khung. Script `zoom_fix.py` (ngoài repo, chạy sau `hero_fix.py`).
- 07/12/2026: đánh giá Google trong hero = nguyên văn hero trang chủ (G + "Đánh giá Google" | Điểm 5,0/5 + link 364 lượt tới Google Maps + sao) · nút "Nhận báo giá nhanh" mở **popup báo giá như trang chủ** (cùng ô, cùng nút gửi đỏ; bản demo không gửi dữ liệu đi đâu) — script `popup_fix.py` lấy nguyên văn từ bản trang chủ trên GitHub · ô chỉ số: 50.000+ → 200.000+ → **12 năm** kinh nghiệm in ấn (theo trang chủ).
- 07/12/2026: hero gọn lại (user "hơi lớn"): đệm 48/52 → 32/36px, cột chữ rộng hơn (mô tả 7 → 5 dòng), ảnh 430 → 400px; desktop 622 → 549px, tablet 860 → 786px.
- 07/12/2026: bỏ khối **Thành tựu đạt được** (3 chỉ số đã có ở hero) · chuyển khối **Dịch vụ của chúng tôi** lên ngay dưới Hành trình phát triển. Thứ tự hiện tại: Hero → Giới thiệu → Tầm nhìn/Sứ mệnh → Giá trị cốt lõi → Hành trình → Dịch vụ → CEO → Định hướng → Cảm nhận → KH tiêu biểu → Hoạt động.
- 07/12/2026: khối Giới thiệu → **"Về chúng tôi"** (H2 canh trái), viết 2 đoạn văn; bỏ câu thành lập 2015 + đoạn năm 2022/3 nguyên tắc vì đã có ở hero; câu "tự tin đáp ứng…" gộp vào đoạn 1; video bo góc 24px + bóng; mobile video lên trên. · H1 hero nhỏ lại 32/28/22px (desktop vừa 1 dòng, hero 549 → 503px).
- 07/12/2026: breadcrumb gọn 72 → 42px (bớt khoảng trống trên hero) · H1 đổi thành "Giới thiệu Công ty In Siêu Tốc VN", desktop 36px (tablet 28, mobile 22), vừa 1 dòng.
- 07/12/2026: hero mobile (≤767px) đổi thứ tự: đánh giá → H1 → mô tả → **ảnh** → 3 chỉ số → 2 nút CTA (tablet giữ nguyên).
- 07/12/2026: H2 "Về chúng tôi" về cỡ H2 chuẩn của theme (25,6px desktop / 19,2px mobile), bằng các H2 khác.
- 07/12/2026: khối Tầm nhìn / Sứ mệnh làm lại: 2 thẻ trắng bo góc có icon (mắt / hồng tâm), ảnh bo góc 24px + bóng, cách cột chữ 32px; mobile icon nằm trên tiêu đề. Chữ giữ nguyên văn, chỉ thêm dấu cách thiếu "phục vụ. In Siêu Tốc". Script `mv_fix.py` (ngoài repo).
- 07/12/2026: **hoàn tác** khối Tầm nhìn / Sứ mệnh dạng thẻ (user "để như cũ"), khối về lại như trước commit d6886a9.
- 07/12/2026: mobile (≤849px) ẩn thanh trên cùng chỉ có email, như trang chủ · khối Về chúng tôi trên mobile: chữ trước, video sau.
- 07/12/2026: Giá trị cốt lõi — icon trong 3 ô icon trống sẵn có (tia chớp / huy hiệu / nhóm người), rê chuột thẻ nhích lên 6px + bóng + icon đổi nền xanh, thêm đoạn mô tả dưới H2 (ghép từ câu "ba nguyên tắc chính" + ý của 3 thẻ). Script `cv_fix.py` (ngoài repo).
- 07/12/2026: **Hành trình phát triển dạng section** thay 2 ảnh timeline (desktop + mobile): chữ chép nguyên văn từ ảnh, màu nhãn lấy đúng từ ảnh; desktop bậc thang 4 mốc + đường gấp khúc SVG, mobile trục giữa so le trái/phải. Năm là H3. Thêm mô tả dưới H2 (tóm từ 4 mốc). Script `tl_fix.py` (ngoài repo).
- 07/12/2026: hiệu ứng Hành trình phát triển — cuộn tới thì đường gấp khúc tự vẽ trái → phải, từng mốc hiện theo thứ tự (nhãn trượt lên, vạch nối mọc, chấm nảy, chữ hiện); mobile trục dọc vẽ từ trên xuống; rê chuột mốc thì nhãn nhích lên. Chỉ opacity/transform/clip-path (không xê dịch bố cục); tắt khi bật giảm chuyển động. Script `tl_anim_fix.py`.
- 07/12/2026: **Dịch vụ của chúng tôi** = thẻ ảnh như bản trang chủ (18 thẻ, nút Chi tiết / Báo giá, rê chuột hiện mô tả, tự trượt 5 giây, trang cuối quay về đầu) nhưng **slide 1 hàng** (trang chủ 2 hàng); nút Báo giá mở popup + điền sẵn tên dịch vụ; mô tả dưới H2 giới hạn 760px. Script `svc_fix.py` (lấy nguyên văn khối thẻ + JS từ bản trang chủ GitHub, chỉ lọc CSS `.ist-svc*`).
- 07/12/2026: đoạn mô tả ngay dưới H2 cùng cỡ mô tả dưới H1 hero (15px, cao dòng 1,7; mobile 14px): Giá trị cốt lõi, Hành trình, Dịch vụ, Định hướng, Cảm nhận, Khách hàng tiêu biểu, Hoạt động. Không đổi: Về chúng tôi, Tầm nhìn, Sứ mệnh.
- 07/12: Giá trị cốt lõi — rút khoảng trống phía trên khối (101px → 61px), thẻ ôm sát chữ (đệm 28/24px, bỏ lề dưới đoạn cuối).
- 07/12: Hành trình trên mobile trình bày ngang như desktop, vuốt ngang từng mốc (tl_mobile_fix.py).
- 07/12: Về CEO — rút khoảng trống phía trên (100px → 60px); desktop ảnh cao bằng cột chữ, bo 24px, 2 cột cách 40px (ceo_fix.py).
- 07/12: H2 "HÀNH TRÌNH PHÁT TRIỂN CỦA IN SIÊU TỐC" → "HÀNH TRÌNH PHÁT TRIỂN".
- 07/12: Định hướng phát triển — gom 3 mảnh rời về 1 section; mô tả canh giữa 760px, 3 ý thành 3 thẻ (icon + 01/02/03), đoạn kết thành hộp nhấn; chữ nguyên văn (dh_fix.py).
- 07/12: Cảm nhận khách hàng = khối đánh giá trang chủ (tab Đánh giá | Hình ảnh, 9 thẻ, slider), nút Xem thêm dùng onclick (rv_fix.py); rút khoảng cách Định hướng → Cảm nhận 70px → 40px.
- 07/12: Khách hàng tiêu biểu = 1 dòng logo chạy + mô tả khi rê như trang chủ, giữ vị trí khối (pt_fix.py); rút khoảng cách phía trên 90px → 60px.
- 07/12: H2 "KHÁCH HÀNG TIÊU BIỂU" → "KHÁCH HÀNG TIÊU BIỂU CỦA CHÚNG TÔI".
- 07/12: Mobile — rút khoảng CEO → Định hướng (96px → 56px) và logo → Hoạt động (90px → 50px); desktop giữ nguyên.
- 07/12: Alt ảnh — ảnh 337 khối Tầm nhìn (chỉ alt) + 5 ảnh Các hoạt động alt rỗng → alt mô tả; 6 ảnh Các hoạt động bọc figure + figcaption như trang chủ (alt_fix.py). Đổi tên file ảnh làm trên WordPress live.
- 07/12: Thêm khối "Liên hệ và yêu cầu báo giá in ấn" như trang chủ, cuối trang sau Các hoạt động (ct_fix.py). Form không gửi lead thật: kiểm Họ tên + SĐT rồi báo "Bản demo".
- 07/12: Khối liên hệ — nền xám tràn hết 2 bên như trang chủ (nội dung vẫn trong khung 1000px).
- 07/12: 5 khối cuối (Định hướng → Liên hệ) bỏ giới hạn 1000px, rộng bằng các khối trên (1170px); lưới thẻ + hộp nhấn Định hướng giãn theo.
- 07/12: Hero — 1 ảnh chìm dưới nền bên trái (ảnh xưởng Komori như trang chủ, mờ tan dần, chỉ màn ≥1200px) (bgart_fix.py).
- 07/12: Hero — thêm ảnh chìm bên phải đối xứng bên trái (ảnh máy cắt giấy như trang chủ).
- 07/12: Hành trình phát triển — timeline bỏ giới hạn 1000px, rộng bằng các khối khác.
- 07/12: H2 "CẢM NHẬN KHÁCH HÀNG" → "KHÁCH HÀNG NÓI GÌ VỀ CHÚNG TÔI".
- 07/12: Định hướng — nền xám tràn 2 bên + 2 ảnh chìm (≥1200px) (dhbg_fix.py).
- 07/12: Form liên hệ cùng cỡ trang chủ: bảng 1213px desktop / tràn mép mobile; thêm CSS CF7 nguyên văn (bỏ 21px dư phía trên form).
- 07/12: Mô tả dưới H2 khối Khách hàng nói gì + Các hoạt động giới hạn 760px (hết tràn 2 bên).
- 07/12: Định hướng — hộp nhấn đoạn kết nền trắng như 3 thẻ.
- 07/12: Form liên hệ đồng bộ lại CSS trang chủ mới nhất (tick cam kết: tròn vàng #FBBC04 + dấu tick trắng).
- 07/12: Mô tả khối Dịch vụ theo trang chủ mới: "7 dịch vụ in chính … cùng 11 ấn phẩm văn phòng, quảng cáo khác…".

## Sửa trang

Toàn bộ nội dung nằm trong `index.html`. Ảnh ở `wp-content/uploads/`.
- 07/12: Nền hero xanh nhạt đậm 1 nấc #EAF5FE → #DCEEFC (quầng #CFEAFB → #C6E4FA) như bản trang chủ (hero_fix.py; token trong #ist-gt-popup-css do popup_fix.py chép từ trang chủ — dựng lại với trang chủ mới là ra đúng màu này).
- 07/12: Mobile (≤767px) rút khoảng Hành trình → Dịch vụ: bỏ đệm dưới 40px của Hành trình, đệm trên Dịch vụ 30 → 20px (thẻ timeline cao nhất → H2: 74 → 24px; thẻ cuối: 176 → 126px — phần còn lại do bậc thang so le 40px/thẻ, giữ để khớp đường SVG). Rule nằm trong khối mobile #ist-gt-tl-css (tl_mobile_fix.py).
- 07/12: Thẻ Dịch vụ cùng cỡ trang chủ: hàng row-1436533406 rộng min(1213px,100vw) canh giữa + đệm cột 9,8px (= .row-small trang chủ). Trước đó khối nằm trong khung 1170px đệm 15px nên thẻ nhỏ hơn (390: 144 → 163px; 1366: 269 → 282px). Rule trong #ist-gt-svc-css (svc_fix.py).
- 07/12: Mobile (≤767px) timeline Hành trình để ngang bình thường, bỏ bậc thang: 4 mốc cùng hàng (đệm trên thẻ = 0), đường SVG bậc thang ẩn, thay bằng đường thẳng 1px #111 nối tâm chấm đầu → cuối (12,5% → 87,5%, cùng hiệu ứng vẽ dần). Khối Hành trình mobile 650 → 551px. Desktop/tablet ≥768px giữ bậc thang. Rule #gt-tl-flat trong khối mobile #ist-gt-tl-css (tl_mobile_fix.py).
- 08/12: Hành trình phát triển có `<time>` (review lần 2, P3 #4): năm ở 4 H3 → `<time datetime="2015">` …, khoảng năm bọc thêm `<span>` (H3 là flex, thiếu span sẽ mất dấu cách quanh " - "); "Nay" để chữ thường; ngày thành lập trong đoạn văn → `<time datetime="2015-01-15">15/01/2015</time>`. Giao diện không đổi (đo lại 390/1366). Script: time_fix.py (chạy sau tl_fix.py).
- 08/12: nút Zalo ở hero → **"Chat Zalo nhận báo giá"**, nền trắng, viền xanh, chữ xanh đậm, bỏ icon (như bản In Catalogue). Nút Zalo khối Liên hệ cuối trang giữ nguyên. Script `zalo_fix.py` (chạy sau time_fix.py).
- 08/12: ảnh nền chìm hero bỏ `loading="lazy"`: bọc `<picture>` — màn <1200px nhận GIF 1×1 data URI (không tải ảnh), desktop tải ngay với `fetchpriority="low"` (ảnh chính hero vẫn ưu tiên). Lý do: đo 08/12 bản In Catalogue, ảnh nền chìm là phần tử LCP desktop, lazy làm LCP chậm ~0,5 s. Script `lcp_bgart_fix.py` (chạy cuối chuỗi, thẳng trên HEAD được). Trang Giới thiệu: ảnh nền không phải phần tử LCP nên LCP không đổi; mobile vẫn không tải. Ảnh chìm khối Định hướng (dưới màn đầu) giữ lazy.
