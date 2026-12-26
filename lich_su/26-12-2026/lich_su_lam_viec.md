# Lịch sử làm việc ngày 26-12-2026

## Độ dày trong Excel lớn hơn 25 mm thì báo lỗi
- `MatTable.Load` (src/Excel.cs): hằng `MaxThick = 25`. Dòng có độ dày > 25 (sai số 1e-9) được ghi vào `Bad` giống dòng độ dày không hợp lệ, mã đó báo lỗi khi chuyển đổi, các mã khác không ảnh hưởng. Đúng 25 mm vẫn hợp lệ.
- Mục 1.11 và 2.3 của quy tắc cập nhật, thêm dòng lịch sử.
- Chỉ áp cho Excel theo yêu cầu. Độ dày nhập tay trên giao diện chưa bị chặn.

Kiểm tra qua dòng lệnh với CSV thử: 25 qua bước đọc Excel, 25.01 và 30 báo lỗi đúng, các dòng khác trong cùng file vẫn đọc được. Chưa build `NC_Tool.exe`: bản cần giao phải build bằng `build.ps1` trên Windows.
