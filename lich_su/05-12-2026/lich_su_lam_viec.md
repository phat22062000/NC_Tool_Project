# Lịch sử làm việc 05-12-2026

## Báo lỗi khi gặp đối tượng lạ (ca 26-074047, SUS 2)
Yêu cầu: đối tượng không thuộc quy tắc đã thiết lập (ví dụ 1 LINE màu vàng trong 26-074047) phải báo lỗi thay vì chỉ thông báo. Trước đây tool bỏ qua và ghi "Bỏ qua 1 đối tượng màu khác".

Đã sửa:
- `src\Core.cs` (đọc DXF): các đối tượng sau được gom lại rồi báo lỗi, không tạo NC: LINE, ARC, CIRCLE, LWPOLYLINE, SPLINE màu khác by layer, xanh lá, đỏ; POINT màu khác by layer và xanh lá (POINT đỏ trước đây chỉ cảnh báo); INSERT thiếu định nghĩa khối; mọi loại đối tượng chưa có quy tắc (trước đây bị bỏ qua không báo gì). Không tính đường nét đứt (đường uốn), TEXT, đối tượng ở paper space. Thông báo liệt kê tối đa 10 đối tượng kèm loại, số màu, tên màu và tọa độ trong DXF gốc.
- `src\Program.cs`, `src\Ui.cs`: thông báo lỗi nhiều dòng được tách mỗi dòng một mục trong khung thông báo; danh sách file chỉ hiện dòng đầu.

Kiểm tra: 26-074047 báo lỗi `LINE màu 2 (vàng) tại (224.444, 0.415)`, không tạo NC. Ba DXF khác trong Fix_Update (26-073589, 26-073707, 26-074232) vẫn chuyển được. Vi_Du_1..29 không đổi (Vi_Du_2 vẫn là ca lệch đã biết). Đã cập nhật `Quy_Tac_NC_Tool.md` (mục 1, bảng và mục 1.10) và dashboard. Chưa build bộ cài, chưa đẩy GitHub.

## 3 ca Fix_Update (26-074232, 26-073589, 26-073707)
Bản tool trước cho ra đúng như file F. Quy tắc đã thử trên bản sao trước, bạn đã duyệt và xác nhận 26-073707 là SUS (tên file ghi SS-t2, nhưng mẫu T dùng piercing 6, joint 0.7).

- **26-074232 (SUS 6), lỗ hình thoi bo R1:** lỗ có mọi cạnh thẳng xiên và chỉ có bo góc R ≤ 5 nay tính là lỗ nghiêng: vào giữa cạnh ngắn nhất, bằng nhau thì thấp nhất, vẫn bằng thì trái nhất → (20.015, 20.015). Kích thước xét joint của lỗ nghiêng đo theo hướng cạnh (khoảng 14.1 mm < 15) nên không có joint (4.3.6, 5.1).
- **26-073589 (SUS 4), phôi bánh răng:** phôi gần vuông có các cung R70 cùng tâm khung bao, bán kính xấp xỉ nửa khung bao, điểm 225° nằm trên cung → đục theo quy tắc phôi tròn tại (14.629, 14.629) (4.4.6). Hai lỗ φ4.2 cách gốc bằng nhau: cắt lỗ thấp hơn trước (3.5).
- **26-073707 (SUS 2), 4 lỗ hình quạt:** lỗ có cung lõm R > 5 vào giữa cạnh thẳng dài nhất, bằng nhau thì cạnh ngay trước cung lõm theo chiều cắt (4.3.10). Quy tắc này rút từ 4 lỗ đối xứng của một ca, cần kiểm tra thêm khi gặp lỗ cung lõm khác.

Kết quả: 3 ca khớp T từng dòng (trừ dòng tên file). Đã thêm Vi_Du_30 (SUS-t4), Vi_Du_31 (SUS-t2), Vi_Du_32 (SUS-t6). Vi_Du_1..32 khớp, Vi_Du_2 vẫn là ca lệch đã biết. Đã cập nhật `Quy_Tac_NC_Tool.md` và dashboard. Chưa build bộ cài, chưa đẩy GitHub.
