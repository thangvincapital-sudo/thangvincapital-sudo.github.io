# Ghi chú thay đổi – website Đại Thắng

Trang: https://thangvincapital-sudo.github.io
Mới nhất ở trên cùng. Mỗi lần sửa trang thì ghi thêm một mục.

## 03/12/2026 (chiều) – Form đã nối Sổ khách + báo Zalo
- Form gửi thật về Google Apps Script: mỗi khách để lại số được ghi vào Google Sheet **"Sổ khách Đại Thắng"** và báo ngay về Zalo qua bot **"Báo khách Đại Thắng"** (tên, số điện thoại, tài chính, vị trí gần đúng, nguồn khách, giờ).
- Thêm dòng xin đồng ý dưới nút Gửi: "Bằng việc gửi, anh/chị đồng ý để Đại Thắng lưu thông tin và liên hệ tư vấn qua điện thoại/Zalo."
- Đã gửi thử từ Apps Script: tin Zalo và dòng trong Sheet hiện đúng.

## 03/12/2026 – Form nhận khách
- Thêm ô **"Tài chính dự kiến"** (không bắt buộc): Dưới 500 triệu · 500 triệu – 1 tỷ · 1 – 2 tỷ · 2 – 5 tỷ · Trên 5 tỷ.
- Website tự ghi **nguồn khách**: số lần vào web, nguồn lần đầu, nguồn lần này (theo đuôi `utm_...` của link, hoặc tự nhận Facebook / Google / TikTok), loại thiết bị, vị trí gần đúng (tỉnh/thành).
- Chuẩn bị nối form với **Google Sheet "Sổ khách" + tin báo Zalo** (Google Apps Script). Link nhận form `FORM_URL` **còn để trống**, nên hiện form vẫn chỉ hiện lời cảm ơn, chưa gửi đi đâu.
- Chống spam: ô ẩn bẫy bot; nút Gửi khóa lại trong lúc gửi; gửi lỗi mạng thì lưu lại và tự gửi lại lần sau khách vào web.
- Việc còn lại: dán link Web App của Apps Script vào `FORM_URL`, gửi thử 1 khách từ đầu đến cuối.

## 30/11/2026 – Đổi màu chủ đạo
- Đổi màu chủ đạo của trang sang đỏ vang.

## 30/11/2026 – Ra mắt trang
- Trang một trang (landing page) Đại Thắng – Đất nền sổ đỏ Cam Ranh: giới thiệu, 5 thế mạnh, dự án KDC Ba Ngòi, vì sao chọn Cam Ranh (có nguồn), video khu vực, giao dịch thực tế, form nhận bảng giá, nút Gọi/Zalo nổi.
