# Lịch sử làm việc ngày 26-12-2026

## Độ dày lớn hơn 25 mm thì báo lỗi (Excel và nhập tay)
- `MatTable.Load` (src/Excel.cs): hằng `MaxThick = 25`. Dòng có độ dày > 25 (sai số 1e-9) được ghi vào `Bad` giống dòng độ dày không hợp lệ, mã đó báo lỗi khi chuyển đổi, các mã khác không ảnh hưởng. Đúng 25 mm vẫn hợp lệ.
- Mục 1.11 và 2.3 của quy tắc cập nhật, thêm dòng lịch sử.
- Theo yêu cầu thêm: chặn cả nhập tay. `Core.MaxThick = 25` và kiểm tra trong `Core.Params` nên áp cho mọi nguồn (Excel, ô nhập tay, dòng lệnh). Ô nhập trên giao diện vẫn cho nhập đến 30 để người dùng thấy lỗi rõ thay vì bị cắt giá trị âm thầm.

Kiểm tra qua dòng lệnh: Excel 25.01 và 30 báo lỗi, các dòng khác vẫn đọc được; nhập tay SS 25.5 và 30 báo lỗi, SS 25 qua (rồi gặp quy tắc bo R3 vì DXF thử có góc nhọn), AL 3 chạy bình thường. Vi_Du_1..43 vẫn 42/43 khớp. Chưa build `NC_Tool.exe`: bản cần giao phải build bằng `build.ps1` trên Windows.

## Cập nhật NC_Tool.exe
Bản `mcs` hôm 25-12 không chạy trên Windows (mục lịch sử 25-12-2026), nên lần này build bằng Roslyn `csc.exe` (gói NuGet Microsoft.Net.Compilers.Toolset 4.8.0, chạy qua Mono) với đúng tham số của `build.ps1`. File tạo ra có manifest Windows nhúng sẵn như bản `csc` cũ và cùng danh sách thư viện (.NET 4.0). Qua dòng lệnh: 42/43 ví dụ khớp (Vi_Du_2 là ca lệch cũ), độ dày 30 báo lỗi đúng, giao diện mở được dưới Mono. **Chưa chạy thử trên Windows.** Nếu không chạy, build lại bằng `build.ps1` trên Windows.
