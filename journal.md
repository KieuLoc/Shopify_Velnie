# Journal

## 2026-12-02
- Kiểm tra theme export: xác nhận đây là **Dawn 16.2.0** của Shopify (`theme_author: Shopify`).
- Folder name cho thấy đây là export từ store Velnie (`theme_export__velnie-com-theme-redesign__29NOV2026`), nên `settings_data.json` có thể đã customize theo shop.

## 2026-12-05
- Rebuild homepage theo mockup Velnie (GUI only).
- Thêm sections: `velnie-hero`, `velnie-collection-grid`, `velnie-personalized`, `velnie-testimonials`, `velnie-steps`, `velnie-newsletter` + `assets/velnie-home.css`.
- Cập nhật `templates/index.json`, announcement bar (rotate 3 messages), color schemes maroon/cream, footer tắt newsletter trùng.
- Cần gán ảnh/collection/product trong Theme Editor; wishlist heart chưa làm (cần logic/app).

## 2026-12-05 (tiếp)
- User hỏi cách push theme local lên store Velnie theme ID `195391947120`.
- Hiện có Shopify CLI `3.88.1`, chưa có git repo / `.shopify`.
- Flow khuyến nghị: `shopify theme push --theme 195391947120` (hoặc `--unpublished` tạo bản mới).
- User chọn **A push đè** theme `195391947120` và nhớ repo này luôn push theme đó.
- Đã tạo `shopify.theme.toml` env `velnie` + rule `.cursor/rules/shopify-theme-push.mdc`.
- Push thành công: theme **Theme Redesign** `#195391947120` trên `velnie.myshopify.com`.
- User hỏi thanh nav kiểu text ngang (New In, Best Sellers, …): làm được; chờ confirm để style GUI header + check menu Admin.
- User confirm style header: thêm `velnie-header.css`, load trong `header.liquid`, cream bg + menu text ngang centered.
- Push header thành công lên theme `#195391947120`.
- Init git + push all lên https://github.com/KieuLoc/Shopify_Velnie.git (`main`).
- Rule cập nhật: sau này sửa code → commit + push GitHub; deploy store → `shopify theme push -e velnie`.
- Fix logo “Velnie” bị wrap dọc: `white-space: nowrap` + grid `max-content minmax(0,1fr) max-content`.
- Copy từ Theme M `#192635634032`: logo `logo_dai.png` (width 140), header `top-left` + mega menu full-width bar.
- Đổi header về 1 hàng: logo trái + menu giữa + icons phải (`middle-left`).
- Fix logo đè menu: tăng column-gap, logo width 120, menu `space-between` + overflow hidden.
- Revert header về 2 dòng: logo+icons trên, menu full-width dưới (`top-left`).
- Thêm thanh search pill giữa header kiểu Macorner (`velnie-header-search`).
- Sign in + Cart: icon kèm chữ, badge đỏ luôn hiện (kể cả 0).
- User hỏi cách hiện sản phẩm ở Shop by Collection / Personalized: cần gán collection/product/ảnh trong Theme Editor.
- Homepage: toàn bộ ảnh section (collections/products/steps/reviews/bestsellers) set ratio vuông 1:1.
- Hero: kéo text + CTA sang góc trái.
- Homepage: nền trắng; collections portrait + radius; personalized 4 cột; bestsellers vuông radius.
- Push `index.json` ghi đè product picks Theme Editor → gắn lại collection/product handles; ignore `templates/index.json` trong `shopify.theme.toml` để không đè nữa.
- Hero mất ảnh → gắn lại `shopify://shop_images/banner.png` từ Theme M.

## 2026-12-15
- Real reviews: giảm khoảng trống trên (padding + bỏ margin `.section + .section`).
- Reviews carousel: bỏ `overflow-x` scroll trên track; chuyển sang `translateX` theo nút mũi tên; ảnh wrap `overflow:hidden` + `pointer-events:none` để không dính scroll riêng trên ảnh.
- Pull `templates/index.json` + `config/settings_data.json` từ theme Velnie `#195391947120` để giữ product/collection picks Theme Editor (không để local đè mất).

## 2026-12-16
- Collection cards (For Her…): title màu trắng + font Cormorant Garamond italic; CTA trắng; overlay tối hơn chút cho dễ đọc.
- Footer redesign theo mockup: section `velnie-footer` (newsletter maroon + 5 cột brand/SHOP/HELP/ABOUT/trust + bottom bar); `footer-group.json` trỏ sang section mới.
- Bỏ newsletter homepage trùng (`velnie-newsletter` không render nữa); chỉ giữ bar trong footer.
- Steps phía trên newsletter: layout ngang 3 cột + mũi tên → + title uppercase center + ảnh phải (theo mockup).
- Revert slim newsletter (nhầm phần); siết gọn section **Make It Personal in 3 Easy Steps** (padding/icon/ảnh thấp hơn).
- User nhắc: mỗi lần sửa → push GitHub `KieuLoc/Shopify_Velnie` (`main`). Đã push nốt `velnie-testimonials.liquid`.
- Steps: kéo full ngang như newsletter; icon túi/bút/tim nằm bên trái chữ từng bước.
- Steps layout lại theo mockup: grid 3 cột + mũi tên, icon căn giữa theo text, ảnh ~22% phải; newsletter padding gần mockup.
- Steps: title căn giữa chỉ trên khối 1–2–3 (không tính ảnh); ảnh chữ nhật thấp 16:10.
- Steps: bỏ `page-width` max — full ngang màn hình (padding cạnh) như bar newsletter.
- Fix newsletter bar bị lệch dọc sau full-width: revert override max-width, căn giữa copy + form, nowrap desktop.
- Homepage: collections + personalized + reviews + bestsellers kéo gần full ngang (`.velnie-full`).
- Collection cards: aspect `4/3` chữ nhật thấp (không còn 3/4 cao) theo mẫu SHOP BY COLLECTION.
- Bestsellers: override `.page-width-desktop` (Dawn grid) để gần full ngang như sections khác.
- Pull full theme từ Velnie `#195391947120` (không dùng `-e` để lấy cả `templates/index.json` + `settings_data.json` với product picks Theme Editor). Push sau này vẫn `shopify theme push -e velnie` (ignore JSON) để không đè sản phẩm.
