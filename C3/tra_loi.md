# Trả lời S03-C3

## Kết quả lệnh so trước khi sửa
Chạy `node src/app.js 2026-12-11 | diff ban_luu.txt -` trong Git Bash:
```text
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```
Nguyên nhân: Agent đã đổi dấu gạch nối dài `–` (en-dash) thành dấu gạch nối ngắn `-` (hyphen) ở hằng số `SOON_TITLE`.

## Dòng đã sửa
Trong `src/report.js` (dòng 24):
- Trước: `const SOON_TITLE = 'Sắp đến hạn (thứ Bảy - thứ Hai):';`
- Sau: `const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';`

## Kết quả lệnh so sau khi sửa
Chạy `node src/app.js 2026-12-11 | diff ban_luu.txt -` trong Git Bash: không in gì (hai báo cáo giống nhau từng dòng).
Kiểm tra thêm báo cáo riêng của Bình (`node src/app.js 2026-12-11 Bình`) cũng hiển thị đúng tiêu đề `Sắp đến hạn (thứ Bảy – thứ Hai):` và giữ nguyên phần dùng chung (`line`, `SOON_TITLE`).
