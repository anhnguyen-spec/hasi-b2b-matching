# hasi-b2b-matching

Landing page **B2S 2026 - Hội nghị Kết nối Cung - Cầu** (HASI · ITPC · Sở Công Thương TP.HCM).

- Trang tĩnh một file `index.html`, song ngữ VI/EN, không cần build.
- Deploy: Vercel (Framework Preset: Other, không có build command, output là thư mục gốc).

## Màn hình LED lịch B2B Matching (`/lich-b2b`)

- Trang `lich-b2b/index.html`: lịch gặp 1–1 ngày 11/12/2026 trên màn hình LED 16:9, tự chạy vòng (khung giờ hiện tại, khung giờ tiếp theo, lịch cả buổi).
- Bản chốt 00:45 ngày 11/12/2026: 424 cuộc gặp; cập nhật 10:50 ngày 11/12/2026 bổ sung lịch đã xác nhận của Nghệ Năng (426 cuộc gặp), 45 bên mua, khớp Google Trang tính "B2S 2026: Lich_B2B_chot_11-12-2026 19h30" và sơ đồ bàn chính thức (bàn 01–23, khu VIP, bàn chung 24–25).
- Lịch nhúng sẵn trong trang, không có số điện thoại, email.
- Ô số bàn trên thẻ ghi rõ chữ "Bàn" (khu VIP ghi "Khu VIP").
- Bấm vào ô giờ trên thanh thời gian để xem lịch khung khác; tự quay về khung giờ hiện tại sau 2 phút, hoặc bấm "Về khung giờ hiện tại" (Esc).
- Phím tắt: ← → chuyển màn, phím cách tạm dừng, F toàn màn hình. Tham số: `?t=13:20` xem thử giờ, `?giay=12` số giây mỗi màn.
