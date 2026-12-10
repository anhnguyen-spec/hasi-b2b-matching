# hasi-b2b-matching

Landing page **B2S 2026 - Hội nghị Kết nối Cung - Cầu** (HASI · ITPC · Sở Công Thương TP.HCM).

- Trang tĩnh một file `index.html`, song ngữ VI/EN, không cần build.
- Deploy: Vercel (Framework Preset: Other, không có build command, output là thư mục gốc).

## Màn hình LED lịch B2B Matching (`/lich-b2b`)

> Đang tạm ngưng hiển thị công khai (10/12/2026). Trang `/lich-b2b` chỉ hiện thông báo.

- Trang `lich-b2b/index.html`: "B2S - B2B Matching 2026", trình chiếu lịch gặp 1–1 ngày 11/12/2026 trên LED 16:9, tự chạy vòng (lượt hiện tại, lượt tiếp theo, bàn còn trống).
- Lịch đã chốt được nhúng sẵn trong trang (không có số điện thoại, email).
- Bấm vào ô giờ trên dải thời gian (hoặc phím ↑ ↓) để xem lịch khung khác; tự quay về lượt hiện tại sau 2 phút hoặc bấm "Về lượt hiện tại" (Esc).
- Phím tắt: ← → chuyển màn, Cách tạm dừng, F toàn màn hình, M bảng tổng quan. Tham số: `?t=13:20` xem thử giờ, `?giay=12` số giây mỗi màn.
