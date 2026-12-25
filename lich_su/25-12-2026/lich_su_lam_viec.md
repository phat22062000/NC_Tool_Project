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

## Rà nhánh dự phòng (mục 1.11, 10.5)
Đo bằng bản `Core.cs` gắn log chạy 43 ví dụ để biết nhánh nào đang được ví dụ dùng: lỗ chọn điểm vào bằng tầng 0..10 (phần nhô, tam giác, nghiêng, cung lõm), tầng 11 chỉ dùng cho lỗ có mọi cạnh thẳng song song trục (chữ nhật, chữ nhật bo góc, chữ L ở Vi_Du_35); nhánh "đỉnh giao" của phôi xiên chưa ca nào dùng; không ví dụ nào có lỗ ngoài biên, lỗ trong lỗ hay lỗ cắt nhau.

- **Hình dạng lỗ:** nếu không có tầng nào của 4.3.1/4.3.3/4.3.6/4.3.10 mà lỗ cũng không phải đa giác song song trục (từ 4 cạnh, cung lồi) thì báo lỗi.
- **Quan hệ hình học:** lỗ ngoài hoặc cắt biên ngoài, lỗ trong lỗ, hai lỗ cắt nhau báo lỗi (lấy mẫu điểm trên biên dạng, bỏ qua điểm cách biên dạng kia ≤ 0.01 mm).
- **Giữ nguyên:** những nhánh đã có quy tắc hoặc chưa phân biệt được với trường hợp hợp lệ, liệt kê ở mục 10.5.

Kiểm tra: Vi_Du_1..43 vẫn 42/43 khớp, Vi_Du_2 giống bản cũ; bảy DXF thử tay (lỗ chữ nhật + tròn hợp lệ chạy; lục giác, lỗ ngoài biên, lỗ cắt biên, lỗ trong lỗ, tròn trong lỗ, hai tròn cắt nhau báo lỗi đúng). Thời gian chạy 43 ví dụ không đổi đáng kể (khoảng 11 giây gồm cả khởi động mono). Chưa build `NC_Tool.exe`.

## Thêm hai nhóm báo lỗi: đối tượng chồng nhau, hình không ở gốc (mục 1.11)
- **Chồng nhau:** `FindOverlaps` chạy đầu `Generate` trên DXF gốc. LINE cùng đường (quét theo x), ARC/CIRCLE cùng tâm và bán kính (so khoảng góc), POINT trùng (bỏ POINT trùng J/LJ). Dung sai 0.01 mm, chạm một điểm không tính. Gồm cả khác màu.
- **Gốc tọa độ:** chỗ cảnh báo "Đã dời gốc tọa độ" đổi thành lỗi khi lệch > 0.01 mm. Đã đo trước: cả 43 ví dụ đều không bị dời nên không ảnh hưởng. Kiểm tra theo đúng cách tính gốc của từng nhánh (biên ngoài, đường dẫn vẽ sẵn, bao điểm điều khiển spline).
- Mục 4.4.4 và 4.4.8 sửa lại câu "tự dời về gốc"; bỏ "dời gốc" khỏi danh sách cảnh báo còn giữ.

Kiểm tra: Vi_Du_1..43 vẫn 42/43 khớp, Vi_Du_2 giống bản cũ, không ví dụ nào báo lỗi mới. Chín DXF thử tay: hợp lệ chạy; LINE trùng hoàn toàn, LINE chồng một phần, CIRCLE trùng, ARC chồng, POINT trùng, kegaki đỏ đè lên biên, hình đặt tại (100, 50) đều báo lỗi đúng; hai cung nửa vòng chạm nhau không báo chồng. Chưa build `NC_Tool.exe`.

## Đối chiếu tọa độ NC với DXF (mục 1.12)
Bạn yêu cầu đảm bảo tọa độ mọi đối tượng DXF khớp với NC. Thêm `VerifyNc` chạy cuối `Generate`: đọc lại phần thân NC (G00/G01/G02/G03, `M98P`), dựng đoạn cắt rồi đối chiếu hai chiều với DXF đã đọc bằng chỉ mục lưới (`GeoIndex`) để nhanh.

- DXF sang NC: lấy mẫu mỗi LINE, ARC, CIRCLE (mỗi 2 mm), điểm nào không nằm trong 0.03 mm của đường cắt NC thì báo lỗi, trừ khe joint cuối đường cắt. POINT phải có điểm đục đúng mã.
- NC sang DXF: mỗi đoạn cắt phải nằm trên DXF, cho phép tối đa 3 lệnh đầu của mỗi đường cắt là đường dẫn vào.
- Sai số 0.03 mm = nối đầu mút 0.02 mm + làm tròn 3 số lẻ.

Kiểm tra: Vi_Du_1..43 vẫn 42/43 khớp, không ví dụ nào bị báo lỗi, thời gian tăng khoảng 1 giây trên 43 file. Thử cố ý làm sai NC trên 3 ví dụ: dời một điểm 0.5 mm và xóa nguyên một khối cắt đều bị bắt (nêu đúng đối tượng và tọa độ thiếu); dời 0.02 mm thì cho qua vì nằm trong sai số. Giới hạn: đối chiếu với DXF đã đọc, không so lại từng thực thể gốc, nên lỗi ở bước đọc DXF (OCS, INSERT, spline) không bị bắt ở đây. Chưa build `NC_Tool.exe`.

## Tạo NC_Tool.exe
Máy làm việc là Linux nên không chạy được `build.ps1` (cần `csc.exe` của Windows). `NC_Tool.exe` được build bằng `mcs` (Mono) với cùng tham số (`-target:winexe`, `-codepage:65001`, icon `src\app.ico`, resource `xlsx_icon.png`, cùng danh sách thư viện). Tham chiếu thư viện giống hệt exe cũ (.NET 4.0). Đã chạy thử qua dòng lệnh `--convert` trên 43 ví dụ: 42/43 khớp (Vi_Du_2 là ca lệch cũ), ca lỗi trả mã thoát 1 kèm thông báo đúng. **Chưa chạy thử giao diện trên Windows.** Bộ cài `SetupToolNC\NC_Tool_Setup.exe` chưa tạo lại (cần IExpress của Windows, chạy `installer\build_installer.ps1`). Nếu exe này có vấn đề, chạy `build.ps1` trên Windows để tạo bản chuẩn từ cùng mã nguồn.

## Kết quả chạy thử exe trên Windows
`NC_Tool.exe` build bằng `mcs` (Mono) trên Linux không có phản ứng khi bấm đúp trên máy Windows của người dùng. Build lại bằng `build.ps1` (csc) trên máy đó thì chạy được. Nghi vấn: bản mcs thiếu manifest Windows nhúng sẵn, chưa xác nhận. **`NC_Tool.exe` đang nằm trong repo là bản mcs, không dùng làm bản giao.** Muốn có exe chuẩn: chạy `build.ps1` trên Windows. Mcs chỉ dùng để chạy hồi quy qua dòng lệnh. Bộ cài `SetupToolNC\NC_Tool_Setup.exe` trong repo vẫn là bản cũ, tạo lại bằng `installer\build_installer.ps1` sau khi build exe.
