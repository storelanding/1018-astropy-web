# Astropy

Website tĩnh tiếng Anh. Mở index.html để xem cục bộ. Không cần cài đặt hay chạy build. Metadata và nguồn ảnh nằm trong site.json. Ảnh chụp từ thiết kế Cosmic Dashboard v113. DM Sans và DM Serif Text được lưu cùng giấy phép trong assets/fonts.

## Triển khai

Chỉ triển khai các tệp trong Git. Không tải local.properties hoặc .code12 lên máy chủ.

- Vercel (đã chọn trong metadata) → Add New → Project → import repo → Framework Other. Để trống Build Command, Output Directory là `.`. Thêm miền tại Settings → Domains.
- Cloudflare Pages → Workers & Pages → Create → Pages → Connect to Git → chọn repo → Framework preset None. Để trống Build Command, Output Directory là `/`. Thêm miền tại Custom domains.

## Kiểm tra sau triển khai

Dùng tên miền website nhà phát triển đã khai báo trên Google Play thay cho `<tên miền>`.

- Privacy Policy URL — `https://<tên miền>/policies.html`
- Data deletion URL (Google Play → Data safety) — `https://<tên miền>/policies.html#delete-data`
- Điều khoản — `https://<tên miền>/terms.html`
- `https://<tên miền>/app-ads.txt` phải truy cập trực tiếp được. Hiện chỉ có dòng chú thích theo cấu hình.

Kiểm tra nút tải mở đúng trang Google Play theo package com.astropy.ai.live.spirit. Khi có siteUrl, bổ sung sitemap.xml và đường dẫn sitemap trong robots.txt.
