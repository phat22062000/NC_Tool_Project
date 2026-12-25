# Lịch sử làm việc 25-12-2026

## 3 ca Fix_Update (26-077091, 26-077403, 26-079864)
Bản tool trước cho ra đúng như file F ở cả 3 ca. Phân tích F so với T, đề xuất R1, R2, R3 và bạn đồng ý áp dụng.

- **R1, lỗ không joint sát biên (26-077091):** rãnh đứng c-c 6 mm, đỉnh cung trên cách biên 2.75 mm. Code trước chỉ kiểm tra 3 mm khi lỗ có joint. Nay lỗ không joint có phần nhô cũng đổi sang phần nhô cùng bán kính đủ 3 mm. Thứ tự cắt tự đúng nhờ mục 3.5 (hai rãnh cách đều 33.347 mm, Y nhỏ trước).
- **R2, lỗ ổ khóa có cạnh thẳng (26-077403):** R3 + 2 cạnh thẳng + R5, tâm-tâm 7.5 mm, khung bao 15.5 mm. Trước đây rơi vào nhánh "lỗ hình khác ≥ 15" nên có joint. Thêm `KeyholeCC`: tâm-tâm ≥ 10 mới có joint. Thứ tự 8 lỗ khác nhau chỉ là hệ quả của joint (điểm kết thúc lệch 0.7 mm làm hai lỗ không còn cách đều).
- **R3, kegaki tiếp tuyến với biên (26-079864):** điểm kéo dài 3 mm nằm trên cạnh biên thì không kéo dài, đục tại đầu chạm biên. Giữ nguyên phần chọn đầu và các ca cũ.

Kết quả: cả 3 ca khớp T từng dòng (trừ dòng tên file). Ca 26-079864: mẫu T ban đầu để kegaki trên cắt trước là sai sót của mẫu; bạn xác nhận quy tắc cũ (gần nhất, kegaki dưới trước) đúng nên không thêm quy tắc thứ tự, NC của tool bằng T sau khi đổi chỗ hai khối kegaki. Đã thêm Vi_Du_41..43. Biên dịch bằng `mcs` trên Linux, chạy lại Vi_Du_1..40: 39/40 khớp, Vi_Du_2 vẫn là ca lệch đã biết (kết quả cũ và mới giống nhau). Đã cập nhật `Quy_Tac_NC_Tool.md` và dashboard. **Chưa build `NC_Tool.exe` và bộ cài** (cần chạy `build.ps1` trên Windows).

## Nguyên tắc chung: chưa có quy tắc thì báo lỗi (mục 1.11)
Bạn yêu cầu mọi điều bất thường chưa có trong quy tắc phải báo lỗi và không chuyển đổi, thay vì chỉ cảnh báo bằng chữ. Đã rà toàn bộ chỗ phát cảnh báo trong `Core.cs` và `Excel.cs`, chia làm hai nhóm.

- **Giữ cảnh báo (đã có quy tắc, chỉ thông báo):** bỏ nét đứt, đoạn quá ngắn, bung INSERT, spline, dời gốc, khách 824, đường dẫn vẽ sẵn, biên không có cạnh thẳng đứng, phôi gần tròn, đổi điểm vào hoặc joint vì < 3 mm, mọi vị trí ≤ 3 mm chọn vị trí xa nhất (mục 5.4 nêu rõ).
- **Đổi thành lỗi:** khe cắt có hai đầu cùng trong vật liệu hoặc cùng ngoài (trước đây chọn đầu thứ nhất); đường hở by layer còn sót (mã chết, mục 1.4 đã chặn, thêm chốt chặn); dòng Excel độ dày hoặc vật liệu sai và mã lặp khác thông số (`MatTable.Bad`, `BadReason`, kiểm tra trong `Convert` và `--convert`).
- Sửa luôn chuỗi cảnh báo phôi gần tròn bị lỗi mã hóa ở `Core.cs`.

Kiểm tra: biên dịch toàn bộ `src` bằng `mcs` (có cả giao diện); Vi_Du_1..43 vẫn 42/43 khớp (Vi_Du_2 là ca lệch cũ); thử tay khe cắt hai đầu trong vật liệu báo lỗi, khe hợp lệ vẫn chạy; CSV có dòng sai độ dày, mã lặp khác thông số báo lỗi, mã lặp cùng thông số vẫn chạy. Giao diện chưa chạy thử (chỉ biên dịch). Giới hạn: các nhánh dự phòng không phát cảnh báo vẫn tạo NC (mục 10.5).
