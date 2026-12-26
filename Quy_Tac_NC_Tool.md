# Quy tắc của DXF To NC Conversion Tool

Cập nhật lần cuối: 26-12-2026. File này được cập nhật mỗi khi có quy tắc mới.

## 1. Đầu vào DXF: đọc và phân loại

| Đối tượng (Layer 0) | Màu | Ý nghĩa | Mã NC |
|---|---|---|---|
| LINE, ARC, CIRCLE, LWPOLYLINE | by layer (hoặc trắng) | Biên dạng ngoài, lỗ | `M98P9010` |
| POINT | by layer | Lỗ trắng (không xuyên) | `M98P9016` |
| LINE, ARC (đường hở) | xanh lá (ACI 3) | Khe cắt | `M98P9010` |
| POINT | xanh lá | Piercing xuyên (đục một điểm) | `M98P9010` |
| LINE, ARC, CIRCLE | đỏ (ACI 1) | Kẻ dấu (kegaki) | `M98P9017` |
| Đường nét đứt (DASHED) | bất kỳ | Đường uốn, bỏ qua | không cắt |
| Màu khác | ngoài các màu trên (vàng, xanh lơ, xanh dương, tím, xám…) | **Báo lỗi** (từ 05-12-2026), không tạo NC | — |
| POINT | đỏ | **Báo lỗi** (không có quy tắc) | — |
| Loại đối tượng khác (MTEXT, DIMENSION, HATCH…) | bất kỳ | **Báo lỗi**, trừ đường nét đứt và đối tượng ở paper space | — |

1. LWPOLYLINE (kể cả cung bulge) được đổi thành LINE và ARC. Khối INSERT được bung thành đối tượng thường.
2. POLYLINE (cũ) và ELLIPSE: báo lỗi, cần Explode trước. INSERT tỉ lệ không đều hoặc đối xứng: báo lỗi.
3. Các đầu mút cách nhau không quá 0.02 mm được nối thành một điểm, **chỉ giữa các đối tượng cùng màu** (từ 04-11-2026). Kegaki (đỏ) không bị nối vào biên ngoài. Ca 26-065663: đoạn kegaki kết thúc cách đỉnh biên ngoài 0.01 mm (y = 12.49) là cố ý, nên đầu đó không chạm biên, không dùng làm điểm đục, và đường cắt dừng đúng tại y = 12.49. Mỗi điểm nối tối đa 2 đầu mút: nếu gộp sẽ tạo nút có 3 đầu mút thì không gộp. Nhờ vậy khe hở joint 0.005 mm của đường dẫn vào đã vẽ sẵn (mục 6.3) không bị lấp kín.
4. Đường hở màu by layer (biên ngoài hoặc lỗ không khép kín): báo lỗi kèm tọa độ chỗ hở. Đường hở chỉ hợp lệ với màu xanh lá (khe cắt) và đỏ (kẻ dấu).
5. Biên dạng ngoài là vòng kín lớn nhất. Nếu một CIRCLE by layer lớn hơn mọi vòng kín thì đó là phôi tròn.
6. Vòng kín xanh lá được xử lý như lỗ.
7. **SPLINE** (từ 24-10-2026): chuyển thành các đoạn thẳng `G01`, xử lý như LINE cùng màu và cùng layer (biên ngoài, lỗ, khe cắt, kegaki). Cách chia, khớp với `ViDu_Spline.nc`:
   - Đọc B-spline từ bậc, knot, điểm điều khiển (có trọng số thì tính như NURBS). Lấy tham số từ đầu đến cuối.
   - Chia đôi tham số theo đệ quy. Đoạn `[a, b]` được chia đôi khi độ võng lớn nhất so với dây cung `> 0.01 mm`. Độ võng đo tại 3 điểm ở 1/4, 1/2 và 3/4 tham số của đoạn.
   - Các đoạn thẳng nối tiếp tạo thành biên dạng cùng các LINE và ARC kề bên. Đầu mút lệch dưới 0.02 mm được nối như mục 3.
   - Spline chỉ có điểm fit, không có điểm điều khiển: nối thẳng các điểm fit. Spline nét đứt thì bỏ qua như đường uốn.
   - Có cảnh báo cho biết số spline và số đoạn thẳng đã tạo.
8. **Hệ tọa độ đối tượng (từ 28-10-2026):** CIRCLE, ARC, LWPOLYLINE và POINT có vector pháp tuyến (nhóm 210/220/230) khác (0, 0, 1) được đổi sang tọa độ thế giới theo thuật toán trục tùy ý của AutoCAD. Trường hợp thường gặp là vẽ trong UCS bị lật gương (230 = −1): hoành độ đổi dấu, cung đổi chiều. Ca 26-061922 có hai CIRCLE tại x = −321.8 và −171.8, thực tế nằm tại x = 321.8 và 171.8 trong phôi.
9. **Đoạn thẳng ngắn hơn dung sai nối (từ 28-10-2026):** khi nối đầu mút (mục 3), hai đầu của cùng một đoạn không bao giờ được gộp (và đầu mút khác màu không được gộp với nhau) vào cùng một điểm. Đoạn ngắn hơn 0.02 mm (ví dụ 0.008 mm ở góc khía) được giữ nguyên và xuất thành một dòng `G01` riêng, cung đi vào hoặc đi ra đoạn đó giữ nguyên điểm đầu cuối thật của mình. Các cặp đầu mút được gộp từ gần đến xa. Nếu gộp, đoạn thành chiều dài 0, nút có bậc 4 và tool báo biên dạng hở hoặc rẽ nhánh (ca 26-063561). Đoạn có đầu và cuối trùng nhau trong DXF gốc vẫn bị bỏ.
10. **Đối tượng lạ (từ 05-12-2026, ca 26-074047):** đối tượng không nằm trong bảng trên thì tool báo lỗi và không tạo NC (trước đây chỉ bỏ qua và cảnh báo). Gồm: LINE, ARC, CIRCLE, LWPOLYLINE, SPLINE có màu khác by layer, xanh lá, đỏ; POINT màu khác by layer và xanh lá (kể cả POINT đỏ); INSERT thiếu định nghĩa khối; mọi loại đối tượng chưa có quy tắc. Không tính: đường nét đứt (đường uốn), TEXT (dùng cho LJ/J), đối tượng ở paper space. Thông báo lỗi liệt kê tối đa 10 đối tượng kèm loại, số màu và tọa độ trong DXF gốc, ví dụ: `LINE màu 2 (vàng) tại (224.444, 0.415)`. Hãy xóa hoặc đổi màu rồi chuyển lại.
11. **Nguyên tắc chung: tình huống chưa có quy tắc thì báo lỗi, không tạo NC (từ 25-12-2026):** gặp điều bất thường mà bảng quy tắc không nói cách xử lý, tool báo lỗi kèm lý do và tọa độ, không tạo NC, thay vì chỉ cảnh báo rồi tự chọn một cách. Cảnh báo không chặn chỉ giữ cho việc đã có quy tắc và chỉ để thông báo: bỏ đường nét đứt, bỏ đoạn quá ngắn, bung INSERT, đổi spline thành đoạn thẳng, khách 824, đường dẫn vào vẽ sẵn, biên không có cạnh thẳng đứng chạm điểm trái nhất, phôi gần tròn, đổi điểm vào hoặc vị trí joint vì cách biên dạng khác < 3 mm, và trường hợp mọi vị trí đều ≤ 3 mm (mục 4.3.7, 5.4: chọn vị trí xa nhất). Các tình huống đã đổi từ cảnh báo thành lỗi:
    - **Khe cắt không xác định được đầu đục:** hai đầu cùng nằm trong vật liệu, hoặc cùng nằm ngoài phôi hoặc trong lỗ (mục 4.2.1 chỉ nói đục ở đầu không nằm trong vật liệu). Trước đây tool chọn đầu thứ nhất và cảnh báo. Thông báo lỗi nêu tọa độ hai đầu.
    - **Đường hở by layer còn sót khi tạo NC:** mục 1.4 đã chặn từ trước, nay thêm chốt chặn thứ hai (trước đây xử lý như khe cắt và cảnh báo).
    - **Hình dạng lỗ chưa có quy tắc điểm vào (rà nhánh dự phòng):** lỗ không có phần nhô, không phải tam giác, lỗ nghiêng hay lỗ có cung lõm (mục 4.3.1, 4.3.3, 4.3.6, 4.3.10) thì chỉ được là lỗ chữ nhật, chữ nhật bo góc hoặc đa giác có mọi cạnh thẳng song song Ox hoặc Oy (từ 4 cạnh, cung nếu có phải lồi; mục 4.3.4, ví dụ chữ L ở Vi_Du_35). Hình khác (ví dụ lục giác có cạnh xiên và cạnh ngang, lỗ chỉ gồm cung nhỏ) báo lỗi kèm vị trí và số đoạn; trước đây rơi về cách chọn "trái nhất hoặc thấp nhất" mà không báo gì.
    - **Quan hệ hình học giữa các biên dạng chưa có quy tắc:** lỗ hoặc vòng kín nằm ngoài hoặc cắt biên ngoài; lỗ nằm trong một lỗ khác (đảo vật liệu); hai lỗ cắt nhau. Báo lỗi kèm tọa độ trong DXF gốc, trước đây vẫn cắt như lỗ thường. Điểm nằm trong 0.01 mm của biên dạng kia coi là chạm, không tính. Cả 43 ví dụ đối chiếu không có trường hợp nào.
    - **Đối tượng chồng lên nhau (từ 25-12-2026):** hai LINE cùng nằm trên một đường thẳng và trùm nhau dài hơn 0.01 mm (kể cả trùng hoàn toàn, khác màu như kegaki đè lên biên); hai ARC hoặc ARC với CIRCLE cùng tâm, cùng bán kính (sai số 0.01 mm) và trùm góc dài hơn 0.01 mm; hai CIRCLE trùng; hai POINT trùng nhau (không tính POINT trùng điểm J hoặc LJ, mục 4.5.5). Hai đối tượng chỉ chạm nhau tại một điểm (nối đầu mút) không tính. Báo lỗi nêu loại, màu, độ dài chồng và tọa độ trong DXF gốc (tối đa 5 chỗ). Trước đây tool vẫn cắt hai lần, kegaki hoặc lỗ bị lặp.
    - **Hình không đặt tại gốc tọa độ (từ 25-12-2026):** góc dưới trái của biên ngoài (không tính đường dẫn vào vẽ sẵn của dày ≥ 19, mục 6.3; ca spline theo mục 4.4.8) phải nằm tại (0, 0), sai số 0.01 mm. Lệch hơn thì báo lỗi nêu tọa độ góc hiện tại, trước đây tool tự dời gốc và chỉ cảnh báo. Cả 43 ví dụ đối chiếu đã nằm sẵn tại gốc.
    - **Dòng Excel sai:** độ dày hoặc vật liệu không hợp lệ, độ dày lớn hơn 25 mm (mục 2.3), hoặc một mã lặp nhiều dòng với vật liệu, độ dày hoặc khách hàng khác nhau. Mã đó báo lỗi khi chuyển đổi; trước đây bỏ dòng sai (hoặc lấy dòng đầu) rồi dùng vật liệu và độ dày nhập tay mà không chặn. Mã lặp có cùng thông số vẫn chỉ cảnh báo. Bạn chỉnh tay vật liệu hoặc độ dày của file đó trên giao diện thì vẫn chuyển được.
12. **Đối chiếu tọa độ NC với DXF (từ 25-12-2026):** sau khi tạo NC, tool đọc lại chính NC đó (G00, G01, G02, G03, `M98P`) và đối chiếu với DXF. Sai số cho phép 0.03 mm (dung sai nối đầu mút 0.02 mm cộng làm tròn 3 số lẻ). Sai một chỗ là báo lỗi, không tạo NC. Nội dung đối chiếu:
    - **DXF sang NC:** mọi LINE, ARC, CIRCLE (mọi màu, trừ nét đứt đã bỏ qua) phải có đường cắt NC nằm đúng trên nó. Ngoại lệ: khe joint ở cuối mỗi đường cắt (điểm thiếu cách điểm kết thúc đường cắt không quá độ rộng joint lớn nhất của vật liệu) và đoạn ngắn hơn 0.02 mm.
    - **POINT:** mỗi POINT phải có điểm đục trùng tọa độ (`M98P9016` cho POINT by layer, `M98P9010` cho POINT xanh lá), trừ POINT trùng điểm J hoặc LJ (mục 4.5.5).
    - **NC sang DXF:** mọi đoạn cắt NC phải nằm trên một đối tượng DXF. Ngoại lệ: tối đa 3 lệnh đầu của mỗi đường cắt là đường dẫn vào (`G01G41` từ điểm đục, đoạn kéo dài 3 mm của kegaki và khe cắt, đường dẫn cong R3 của dày ≥ 19). Các lệnh dẫn vào không bị kiểm tra vị trí.
    - Lỗi nêu tối đa 5 chỗ, mỗi chỗ có loại đối tượng, màu và tọa độ.
    - **Giới hạn:** đối chiếu với DXF đã đọc (spline đã chia thành đoạn thẳng, INSERT đã bung, LWPOLYLINE đã đổi thành LINE và ARC), không so lại với từng thực thể gốc trong file. Khe joint chỉ kiểm tra theo khoảng cách đến điểm kết thúc, không đo dọc đường. Kiểm tra này chặn lỗi của tool (mất đối tượng, lệch tọa độ, đường cắt thừa), không thay cho các quy tắc ở trên.

## 2. Vật liệu, độ dày và thông số

| Nhóm | Độ dày (mm) | Piercing ngoài | Joint ngoài | Piercing lỗ | Joint lỗ |
|---|---|---|---|---|---|
| SS | ≤ 3.2 | 3 | 0.8 | 6 | 0 |
| SS | 3.2 đến 9 | 6 | 1 | 6 | 0 |
| SS | 9 đến 16, và trên 16 dưới 19 | 10 | 1 | 10 | 0 |
| SS | ≥ 19 | cong (mục 6) | 3 | 10 | 0 |
| SUS | ≤ 8 | 6 | 0.7 | 6 | 0.7 |
| SUS | 8 đến 16, và trên 16 dưới 19 | 10 | 1 | 10 | 1 |
| SUS | ≥ 19 | cong (mục 6) | 3 | 10 | 1 |
| AL | ≤ 8 | 6 | 0.7 | 6 | 0.7 |
| AL | 8 đến 18 | 10 | 1 | 10 | 1 |
| AL | ≥ 19 | cong (mục 6) | 0.01 | 10 | 0 |
| CU | mọi độ dày | 6 | 0.7 | 6 | 0.7 |

1. Thông số lấy từ file Excel theo mã DXF (tên file). Tên vật liệu tự nhận nhóm: SS (SS400, SPHC, SPCC, SPHCP…), SUS (SUS, inox, 2B, HL, 304…), AL (A5052, **A1050, ＡＬその他**, nhôm…), CU (đồng và đồng thau: 銅, 黄銅, **真鍮**, シンチュウ, BRASS, COPPER, C1100, C2801, C2600, C2680, C3604). Đồng thau dùng đúng thông số của CU trong bảng trên (piercing ngoài 6, joint ngoài 0.7, piercing lỗ 6, joint lỗ 0.7, mọi độ dày). Trên giao diện, mục "CU – Đồng / Đồng thau" áp dụng cho cả hai. Chữ toàn góc (ＡＬ, ＳＵＳ…) được đổi sang chữ thường trước khi nhận dạng. Chữ `その他` đứng một mình không nhận dạng được.
2. Mã không có trong Excel dùng vật liệu và độ dày ở hai ô nhập tay, ghi "Nhập Tay". Mỗi file có thông số riêng. Đổi hai ô chỉ áp dụng cho file đang chọn.
3. Độ dày không hợp lệ hoặc nhóm không hợp lệ: báo lỗi (kể cả dòng Excel sai: báo lỗi khi chuyển mã đó, từ 25-12-2026, mục 1.11).
   - **Độ dày lớn hơn 25 mm: báo lỗi (từ 26-12-2026), cả Excel lẫn nhập tay.** Bảng thông số trên chỉ có quy tắc đến 25 mm, dày hơn thì chưa có quy tắc nên không tạo NC. Đúng 25 mm vẫn hợp lệ. Mã đó báo lỗi khi chuyển đổi, nêu số dòng, mã và độ dày (ví dụ "Excel Dòng 4 (26-000001): độ dày 30 mm lớn hơn giới hạn 25 mm"), các mã khác trong Excel vẫn chuyển bình thường. Độ dày nhập tay trên giao diện (ô nhập vẫn cho nhập đến 30) hoặc từ dòng lệnh cũng bị chặn ở bước tạo NC, thông báo "Độ dày 30 mm lớn hơn giới hạn 25 mm, chưa có quy tắc".
4. "Joint lỗ 0" của SS nghĩa là đường cắt khép kín nhưng vẫn áp dụng quy tắc vị trí joint (mục 5).
5. **Khách hàng đặc biệt (từ 14-11-2026):** tool đọc cột khách hàng của file Excel (tiêu đề `得意先`, `客先`, `顧客`, `Khách hàng` hoặc `Customer`; ở mẫu CAD依頼書 cột G là mã số, cột H là tên). Mỗi khách có thể có quy tắc riêng, áp dụng cho mọi vật liệu và độ dày:
   - **Khách 824 (武野工業): không tạo joint cho lỗ bên trong**, kể cả SUS, AL và CU. Độ rộng joint lỗ bằng 0, đường cắt lỗ khép kín như SS; vị trí điểm vào và thứ tự thử vị trí (mục 5) giữ nguyên. Joint của biên ngoài không đổi. Có cảnh báo "Khách hàng 824: không tạo joint cho lỗ bên trong".
   - Khi bạn chỉnh tay vật liệu hoặc độ dày của một file có trong Excel, khách hàng vẫn lấy từ dòng Excel đó. File không có trong Excel (nhập tay hoàn toàn) coi như không có khách hàng đặc biệt.
   - Dùng dòng lệnh: thêm mã khách làm tham số cuối, ví dụ `NC_Tool.exe --convert in.dxf out.nc SUS 1.5 824`.

## 3. Thứ tự đường cắt

1. Lỗ trắng (`9016`).
2. Kẻ dấu (`9017`).
3. Piercing xuyên màu xanh lá.
4. Khe cắt (xanh lá).
5. Các lỗ, theo diện tích tăng dần. Cùng diện tích thì chọn lỗ gần vị trí hiện tại nhất. **Diện tích chênh nhau dưới 6% và dưới 5 mm² được coi là cùng diện tích** (6% từ 14-11-2026, thêm điều kiện dưới 5 mm² từ 15-12-2026, ca 26-067424: lỗ dài cong 52.4 mm² và hai lỗ dài thẳng 49.6 mm² chênh 5.6%, mẫu T cắt lỗ dài cong, là lỗ gần nhất, trước). Điều kiện dưới 5 mm² vì lỗ chênh nhiều mm² phải cắt đúng theo diện tích tăng dần: ca 26-074231 (rãnh cong 191.1 mm² cắt trước hình thoi 199.4 mm², chênh 4.3% nhưng 8.3 mm²), ca 26-074752 (lỗ chữ nhật 12167 mm² trước 12800 mm², chênh 5.2%), Vi_Du_26 (hai lỗ tròn 3.1 và 8.0 mm²). Ngưỡng 5 mm² là giá trị chọn giữa 2.8 (ca 26-067424) và 8.3, cần xem lại khi có thêm ca. **Nhiều lỗ cách vị trí hiện tại bằng nhau** (sai số 0.001 mm) thì chọn lỗ có điểm đục Y nhỏ hơn, rồi X nhỏ hơn (từ 05-12-2026, ca 26-073589: hai lỗ φ4.2 tại (48.369, 68.369) và (68.369, 48.369) cách gốc bằng nhau, T cắt lỗ thấp hơn trước).
6. Biên ngoài, cắt cuối cùng.

Trong cùng một nhóm, các đối tượng khác nhau được cắt theo thứ tự gần vị trí hiện tại nhất, bắt đầu từ gốc (0, 0).

## 4. Điểm vào và đường cắt từng loại đối tượng

### 4.1 Kẻ dấu (đỏ)
1. Vòng kín: đục tại đỉnh gần gốc (0, 0) nhất, cắt **ngược** chiều kim đồng hồ, **không có `G41`** (đục ngay đỉnh nên không có đường dẫn vào). Quy tắc này theo ca 26-061939 và áp dụng cho mọi vật liệu, mọi độ dày (đã sửa `Vi_Du_1.nc` cho khớp ngày 21-10-2026).
2. Đường tròn đỏ: đục tại góc 225° (góc dưới trái), cắt `G02` một vòng ngay sau `M98P9017`, không có dòng `G01G41`. (Mẫu 26-064456T có dòng `G01G41` do nhầm, bạn đã xác nhận đúng là không có.)
3. Đường hở: đục tại đầu chạm biên ngoài, kéo dài 3 mm **ngược chiều đoạn đầu của đường kegaki** (không theo pháp tuyến của biên; ca 26-062203 chạm cạnh vát, đoạn đầu nằm ngang nên đục tại (−2, 4)). Nếu kegaki vuông góc biên thì hai cách cho cùng kết quả. Đầu nằm trên cung bo góc của biên ngoài (cách cung dưới 0.001 mm) cũng tính là chạm biên (ca 26-063986: kegaki bắt đầu tại (0.268, 1) trên cung R2, đục tại (−2.732, 1)). Nếu không đầu nào chạm biên thì đục tại đầu gần gốc nhất. Dẫn vào bằng `G01` thường, không `G41`.
   - **Cả hai đầu chạm biên (từ 28-11-2026, ca 26-069514):** đục ở đầu nằm trên **cạnh bao ngoài cùng của phôi** (x nhỏ nhất, x lớn nhất, y nhỏ nhất hoặc y lớn nhất), để đoạn kéo dài 3 mm đi ra hẳn ngoài phôi chứ không rơi vào rãnh khía. Ca 26-069514: kegaki từ (98, 16.75) trên cạnh trong của rãnh khía tới (98, 25) trên cạnh trên, đục tại (98, 28) rồi cắt xuống. Nếu cả hai đầu cùng nằm hoặc cùng không nằm trên cạnh bao thì chọn đầu có điểm đục gần gốc nhất.
   - **Kegaki tiếp tuyến với biên: không kéo dài (từ 25-12-2026, ca 26-079864):** nếu điểm kéo dài 3 mm nằm trên hoặc trong biên ngoài (cách biên ≤ 0.01 mm) thì không kéo dài, đục ngay tại đầu chạm biên và dòng đầu tiên sau `M98P9017` là đoạn kegaki đầu tiên (không có `G01` dẫn vào). Ca 26-079864: hai kegaki chữ U (cung R6.4 + đoạn thẳng) có hai đầu nằm trên cạnh x = 0 và x = 100, cung đầu tiếp tuyến với cạnh nên đoạn kéo dài sẽ chạy dọc chính cạnh biên (0, 34.4); mẫu T đục tại (0, 31.4) và (0, 68.6), cắt luôn cung. Cả hai đầu cùng nằm trên cạnh bao nên vẫn chọn đầu gần gốc (đầu trái). Thứ tự hai kegaki theo quy tắc gần nhất (mục 3): kegaki dưới (y = 25) trước, kegaki trên sau (mẫu T ban đầu để ngược thứ tự do sai sót, bạn đã xác nhận quy tắc cũ đúng). Các ca có điểm kéo dài nằm ngoài phôi (26-062203, 26-063986, 26-069514) không đổi.
4. **Mọi kegaki, gồm đường thẳng, cung, vòng kín và đường tròn (từ 22-10-2026):** sau khi bật tia đánh dấu (`M98P9017`) không dùng bù dao `G41`. Dòng đầu tiên sau `M98P9017` là `G01` hoặc `G02` thường. Đã sửa `Vi_Du_1.nc` (1 khối) và `Vi_Du_2.nc` (3 khối).

### 4.2 Khe cắt (xanh lá)
1. Đục tại đầu **không nằm trong vật liệu**: đầu nằm ngoài chi tiết, hoặc nằm trong một lỗ (từ 15-12-2026, ca 26-074752: khe ở góc lỗ chữ nhật, đục ở đầu trong lỗ rồi cắt về phía vật liệu). Cắt qua khe tới đầu kia, **không có `G41`** (từ 28-10-2026, theo ca 26-061922: sau `M98P9010` là `G01` thường). Nhiều khe thì chọn khe gần vị trí hiện tại nhất.
2. **Đầu đục chạm biên ngoài (từ 15-12-2026, ca 26-075801, 26-075805):** nếu đầu đục nằm đúng trên biên ngoài thì đục lùi 3 mm ra ngoài theo hướng ngược đoạn đầu của khe, sau `M98P9010` là `G01` tới điểm chạm biên rồi đi tiếp theo khe, vẫn không `G41`. Giống cách xử lý kegaki chạm biên (mục 4.1.3). Kích thước tiêu đề tính cả điểm đục lùi. Khe có đầu nằm hẳn ngoài phôi giữ nguyên.

### 4.3 Lỗ
1. **Điểm vào ưu tiên:** phần nhô nhỏ của lỗ, tức nửa tròn (tổng góc ≥ 170°), bán kính nhỏ nhất. Điểm vào là đỉnh của phần nhô. Từ 28-11-2026 cung bo của đỉnh nhọn (tổng góc 150–170°) không còn tính là phần nhô (ca 26-069742: lỗ hình nêm, cung R3 ở đỉnh quét 162°, mẫu T vào giữa cạnh đáy). Trước đây ngưỡng là 150°.
2. Nhiều phần nhô cùng bán kính: lỗ nằm ngang vào đầu trái. Lỗ nằm đứng: **lỗ không có joint** (rãnh ngắn, mục 5.1) vào đầu **trên** (ca 26-067424: rãnh đứng tâm-tâm 6 mm vào đầu trên, đục tại tâm cung trên); **lỗ có joint** vào đầu **thấp** (Vi_Du_1). Lỗ nằm ngang khi bề rộng ≥ bề cao, tính theo kích thước thật. Thứ tự các phần nhô theo bán kính rồi theo trục như trên, **không** theo hướng so với tâm lỗ (hướng trái, phải, dưới, trên chỉ dùng khi phải đổi vị trí do cách biên dạng khác < 3 mm).
3. **Lỗ hình tam giác** (có 3 cạnh thẳng dài, kể cả có bo góc) **xét theo trục** (từ 28-11-2026, ca 26-069742): lỗ đứng (cao > rộng) vào giữa cạnh quay xuống dưới nhiều nhất (cạnh đáy); lỗ ngang hoặc vuông (rộng ≥ cao) vào giữa cạnh quay sang trái nhiều nhất. Hai cạnh quay như nhau thì lấy cạnh dài hơn. Ca 26-069742: lỗ nêm hẹp cao vào giữa cạnh đáy (339.982, 12); lỗ tam giác vuông 98 × 98 vào giữa cạnh huyền quay về trái (263.479, 63.369). Trước đây quy tắc là "giữa cạnh thẳng dài nhất".
4. **Lỗ không có phần nhô (chữ nhật, chữ nhật bo góc, vuông) xét theo trục trước:** lỗ ngang hoặc vuông (rộng ≥ cao) vào giữa cạnh trái; lỗ đứng (cao > rộng) vào giữa cạnh đáy. Thứ tự trái, phải, đáy, đỉnh ở mục 5 chỉ dùng để chọn vị trí khác khi vị trí theo trục cách biên dạng khác ≤ 3 mm.
5. **Điểm vào không bao giờ trùng đỉnh hoặc đầu đoạn:** nếu trùng (kể cả lệch dưới 0.001 mm do DXF) thì dời sang giữa cạnh. Không xuất đoạn cung dài 0. Sai số vị trí trái nhất hoặc thấp nhất khi so điểm vào là 0.01 mm.
6. **Lỗ nghiêng (ca 26-062754, 26-065394):** lỗ toàn cạnh thẳng, không cạnh nào song song Ox hoặc Oy, không có phần nhô nhỏ và không phải tam giác (ví dụ hình chữ nhật xoay). Từ 05-12-2026 lỗ có bo góc R ≤ 5 cũng tính là lỗ nghiêng nếu mọi cạnh thẳng đều xiên (ca 26-074232: lỗ hình thoi bo R1). Vào giữa **cạnh ngắn nhất** (sai số 0.01 mm); các cạnh ngắn bằng nhau thì lấy cạnh thấp nhất (trung điểm có Y nhỏ nhất, sai số 0.01 mm); **chỉ xét cạnh có chiều dài ≥ piercing lỗ** (6 mm với SS dày 6), nếu không có cạnh nào đủ dài thì xét mọi cạnh (từ 15-12-2026, ca 26-076799: lỗ 7 cạnh có cạnh 4 mm và hai cạnh 6 mm, T bỏ cạnh 4 mm, chọn cạnh 6 mm thấp hơn, giữa cạnh tại (17.176, 17.003); ngưỡng suy ra từ một ca, T chỉ cho biết nằm giữa 4 và 6 mm); vẫn bằng nhau thì lấy cạnh **trái nhất** (ca 26-074232: hai cạnh dưới của hình thoi cao bằng nhau, vào cạnh dưới-trái tại (20.015, 20.015)). Đục vào trong lỗ vuông góc với cạnh đó. Trước 03-11-2026 quy tắc là "cạnh xuất phát từ đỉnh thấp nhất", trùng với quy tắc này ở ca 26-062754 nhưng sai ở ca 26-065394.
8. **Khoảng đục khi vào giữa cạnh thẳng (từ 15-12-2026, ca 26-074987, 26-076739):** khoảng đục = nhỏ hơn giữa piercing lỗ và **nửa chiều dài cạnh vào**, trong đó chiều dài cạnh cộng thêm đoạn tiếp tuyến R·tan(góc quét/2) của cung bo góc R ≤ 5 ở hai đầu cạnh. Ca 26-074987: cạnh vào 5.36 mm nên đục cách 2.68 mm (không phải 5.97 theo khung bao). Ca 26-076739: cạnh 6 mm nên đục cách 3 mm. Lỗ chữ nhật vào giữa cạnh không đổi vì chiều dài cạnh bằng kích thước khung bao; lỗ nêm Vi_Du_29 vẫn cách 10 vì cạnh đáy cộng bo góc dài 25.4 mm.
   **Điểm đục trong lỗ:** nếu bán kính của phần nhô nhỏ hơn piercing lỗ thì đục ở tâm cung đó. Ngược lại đục cách điểm vào bằng nhỏ hơn giữa piercing lỗ và nửa bề rộng vuông góc với hướng đục. Hướng đục đi vào trong lỗ.
7. **Lỗ tròn:** điểm vào thử lần lượt bên trái, bên phải, phía dưới, phía trên và lấy vị trí đầu tiên cách biên dạng khác (biên ngoài và lỗ khác) **từ 3 mm trở lên** (từ 14-11-2026 tính cả đúng 3 mm; ca 26-067249: lỗ cách mép đúng 3 mm vẫn vào bên trái). Mọi lỗ tròn đều áp dụng, kể cả lỗ nhỏ không có joint. Nếu cả bốn vị trí đều ≤ 3 mm thì vào bên trái (lỗ có joint thì chọn vị trí xa nhất). Ca 26-063378: lỗ φ6 tâm (5, 11) cách mép trái 2 mm nên vào bên phải tại (8, 11), piercing tại tâm.
9. Lỗ cắt ngược chiều kim đồng hồ, `G01G41` tới điểm vào. Lỗ tròn cắt `G03`.
10. **Lỗ có cung lõm (từ 05-12-2026, ca 26-073707):** lỗ không có phần nhô, không phải tam giác hay lỗ nghiêng, mà có cung lõm R > 5 (cung ôm quanh phần vật liệu, cắt `G02` trong lỗ; ví dụ lỗ hình quạt vành khăn). Vào giữa cạnh thẳng dài nhất. Nhiều cạnh dài bằng nhau (sai số 0.01 mm) thì lấy cạnh đứng **ngay trước cung lõm** theo chiều cắt ngược chiều kim đồng hồ, bỏ qua các cung bo góc lồi nhỏ hơn cung lõm. Ca 26-073707: 4 lỗ quạt đối xứng, lỗ trên-phải vào cạnh trái, trên-trái vào cạnh đáy, dưới-trái vào cạnh phải, dưới-phải vào cạnh trên. Quy tắc này đứng trước quy tắc theo trục (4.3.4). Rút ra từ 4 lỗ đối xứng của một ca, nên cần kiểm tra thêm khi gặp lỗ có cung lõm khác.
11. **Lỗ không joint có phần nhô: đầu ưu tiên sát biên thì đổi đầu (từ 25-12-2026, ca 26-077091):** với lỗ không có joint và có phần nhô (ví dụ rãnh đứng tâm-tâm 6 mm), nếu điểm vào ưu tiên (mục 4.3.2) cách biên dạng khác dưới 3 mm thì chuyển sang phần nhô cùng bán kính còn lại, miễn là đủ 3 mm trở lên. Không có vị trí nào đủ 3 mm thì giữ thứ tự ưu tiên. Có cảnh báo khi đổi. Ca 26-077091 (SS dày 1.6, biên cao 40): hai rãnh đứng c-c 6 mm tại x = 35.36. Rãnh dưới vào đầu trên (35.36, 13.25) như thường. Rãnh trên có đỉnh cung y = 37.25 cách biên y = 40 chỉ 2.75 mm nên vào đầu dưới (35.36, 26.75), đục tại tâm cung (35.36, 29). Thứ tự cắt không cần quy tắc mới: sau khi đổi đầu, hai rãnh cách vị trí hiện tại bằng nhau (33.347 mm) nên mục 3.5 chọn rãnh có Y nhỏ hơn trước. Lỗ có joint đã có cơ chế riêng ở mục 5.3. Chỉ rút ra từ một ca, giả thuyết khác (vào đầu hướng về tâm phôi) cho cùng kết quả.

### 4.4 Biên ngoài (cắt chiều kim đồng hồ, bù `G41`)
Piercing ngoài nằm ngoài biên, cách đúng bằng piercing ngoài, dẫn vào vuông góc với biên.

1. **Cạnh trái thẳng đứng (dọc Oy, sát Oy), không tính bo R và vát C:**
   - Dài ≤ 100 mm: đục giữa cạnh.
   - Dài > 100 mm: đục cách đầu dưới của cạnh 40 mm.
   - Có nhiều cạnh thẳng đứng sát Oy: chọn cạnh **thấp nhất** (Y nhỏ nhất), không chọn cạnh dài nhất. Nếu cạnh thấp nhất ngắn hơn 10 mm thì áp dụng mục 4.4.2 (cạnh đáy). Ca 26-063416: cạnh trái bị hai rãnh cắt làm ba đoạn 4.5, 70 và 4.5 mm; đoạn thấp nhất 4.5 mm nên đục ở cạnh đáy dài 160.8 mm, cách đầu trái 40 mm.
   - Có nhiều cạnh đáy thẳng nằm trên Ox: chọn cạnh **trái nhất** (không chọn cạnh dài nhất), giống cách chọn cạnh trái thấp nhất ở mục 4.4.1. Ca 26-065395: đáy có đoạn 8.0 mm ở góc trái và đoạn 27.5 mm sau rãnh cắt; đục ở đoạn 8.0 mm, tại giữa cạnh (4.503, −3).
2. **Cạnh trái dưới 10 mm:** đục ở cạnh dưới nằm trên trục Ox, nằm ngoài biên, cách đoạn thẳng đó một khoảng bằng piercing ngoài:
   - Cạnh dưới ≤ 100 mm: đục giữa cạnh dưới.
   - Cạnh dưới > 100 mm: đục cách đầu trái 40 mm.
3. Đường cắt dừng trước điểm vào một đoạn bằng joint ngoài.
4. **Không tự xoay hình (từ 14-11-2026):** DXF để hướng nào thì giữ nguyên hướng đó, không thử xoay 90°, 180°, 270° để tìm cạnh thẳng đứng như trước. Nếu không có cạnh thẳng đứng sát Oy thì áp dụng quy tắc phôi cong hoặc xiên (mục 7 bên dưới). Phôi phải nằm sẵn tại gốc (0, 0): góc dưới trái của biên ngoài lệch gốc quá 0.01 mm thì báo lỗi, tool không tự dời nữa (từ 25-12-2026, mục 1.11).
   - **Dung sai:** cạnh được coi là thẳng đứng sát Oy (hoặc nằm ngang sát Ox) khi lệch không quá 0.01 mm. DXF hay có nhiễu cỡ 0.0001 mm làm cạnh hơi nghiêng; trước đây dung sai 0.0001 mm khiến tool xoay nhầm phôi (ca 26-062063). Kiểm tra gốc tọa độ cũng dùng dung sai 0.01 mm: lệch từ 0.01 mm trở xuống coi là đúng gốc. (Dung sai này vẫn dùng để nhận cạnh thẳng đứng, nhưng không còn dẫn đến việc xoay.)
5. **Phôi tròn:** đục tại góc 225°, cắt một vòng `G02`, dừng trước điểm vào một đoạn joint ngoài.
6. **Phôi gần tròn:** nếu đoạn trái nhất của biên ngoài là cung lớn (các cung cùng tâm, cùng bán kính quét tổng ≥ 180°) và điểm 225° của cung nằm trên cung, áp dụng quy tắc phôi tròn của mục 4.4.5: đục tại góc 225° của cung, cách ngoài theo hướng tâm, cắt `G02`, dừng trước điểm vào một đoạn joint ngoài. Có cảnh báo.
   - **Phôi dạng bánh răng (từ 05-12-2026, ca 26-073589):** cũng áp dụng quy tắc 225° khi phôi gần vuông (rộng và cao chênh ≤ 5%) và có cung R > 5 cùng tâm với tâm khung bao (lệch < 0.5 mm), bán kính xấp xỉ nửa khung bao (lệch ≤ 5%), và điểm 225° nằm trên một cung đó. Không cần tổng góc ≥ 180° hay điểm trái nhất nằm trên cung. Ca 26-073589: các đỉnh răng là cung R70 (tổng chỉ khoảng 61°), điểm trái nhất nằm trên bo góc R0.5; đục tại (14.629, 14.629), vào (18.872, 18.872).
7. **Phôi cong hoặc xiên (không xoay ra cạnh thẳng đứng nào, không thuộc mục 6):** lấy cạnh nằm ngay phía dưới đỉnh trái nhất (đoạn đi trước đỉnh đó theo chiều kim đồng hồ, bỏ qua cung bo R ≤ 5). Cạnh dài ≤ 100 mm: vào giữa cạnh. Cạnh dài > 100 mm: vào cách đầu gần đỉnh trái 40 mm, đo theo đường thẳng. Đục ngoài theo pháp tuyến ngoài của cạnh. Riêng cạnh **thẳng** dài hơn 100 mm: vào cách **đỉnh dưới** của cạnh 40 mm (đỉnh là giao của cạnh với cạnh kề phía dưới, bỏ qua cung bo góc R ≤ 5), không tính từ đầu trên. Ca 26-064456: cạnh trái nghiêng dài 199 mm, vào tại (36.1, 38.867), cách đỉnh dưới 40 mm.
8. **Biên không có cạnh thẳng đứng chạm điểm trái nhất (đường cong, hoặc cạnh trái xiên; ca ViDu_Spline_1, 26-068005, 26-068007):** nếu không có cạnh thẳng đứng nào chạm điểm trái nhất của biên ngoài (điểm đó nằm trên spline, cung hoặc cạnh xiên), đồng thời có cạnh đáy thẳng nằm trên Ox dài từ 10 mm trở lên, thì không xoay phôi và đục ở cạnh đáy theo quy tắc cạnh đáy ở mục 4.4.2: đáy ≤ 100 mm đục giữa cạnh, đáy > 100 mm đục cách đầu trái 40 mm, đục ngoài biên theo piercing ngoài, đường cắt đi sang trái (chiều kim đồng hồ) và dừng trước điểm vào một đoạn joint ngoài. Gốc tọa độ: có spline thì lấy theo bao của các điểm điều khiển spline cùng các đường khác (ở ca ViDu_Spline_1 gốc không đổi); chỉ có cung thì theo bao thông thường. Hình phải nằm sẵn tại gốc theo cách tính đó, lệch quá 0.01 mm thì báo lỗi (mục 1.11). Có cảnh báo. Kích thước ở tiêu đề tính cả gốc (0, 0). Quy tắc này đứng trước quy tắc phôi cong ở mục 4.4.7, nhưng không áp dụng khi không có cạnh đáy thẳng trên Ox. Mở rộng cho cung theo yêu cầu ngày 24-10-2026, mở rộng cho cạnh trái xiên ngày 14-11-2026: ca 26-068005 (SS 3.2, đáy 40.229 → vào giữa cạnh đáy tại (80.229, −3) theo mục 4.4.2, vì không còn xoay phôi) và 26-068007 (SS 6, vào tại (33.347, −6)).

### 4.5 Phôi dài hẹp (cạnh ngắn ≤ 100, cạnh dài ≥ 1000)
1. Bắt buộc có một điểm đánh dấu `LJ` và ít nhất một điểm `J` (TEXT kèm POINT, nằm trên cạnh dài). Thiếu một hoặc cả hai: báo lỗi nêu rõ tên điểm thiếu.
2. Có thể có nhiều điểm `J`. Xếp `LJ` và các `J` theo chiều kim đồng hồ trên biên ngoài, bắt đầu từ `LJ`. Mỗi cặp điểm liên tiếp là một đường cắt, nên số đường cắt bằng số điểm đánh dấu (1 LJ + n J = n + 1 đường). Đều chạy chiều kim đồng hồ.
3. Đường bắt đầu tại `LJ`: đục ngoài, dẫn vuông góc vào, cắt quanh biên, dừng cách điểm đánh dấu kế tiếp một đoạn joint ngoài.
4. Đường bắt đầu tại một `J`: chạy dọc cạnh, dừng cách điểm đánh dấu kế tiếp một đoạn joint ngoài. Đường của `J` cuối cùng dừng cách `LJ` một đoạn joint ngoài.
5. Mọi POINT trùng vị trí `J` hoặc `LJ` (kể cả nhiều J) không bị hiểu là lỗ trắng.

## 5. Joint lỗ và vị trí joint

1. **Lỗ có joint khi:**
   - Lỗ tròn Ø ≥ 50.
   - Lỗ dài (hai nửa tròn và hai cạnh thẳng): tâm đến tâm ≥ 10.
   - Lỗ dài cong (hai đầu bo tròn cùng bán kính, hai cạnh là cung; ca 26-063771): chiều dài trục ≥ 10, tính bằng trung bình độ dài hai cạnh. Với lỗ dài thẳng chiều dài trục chính là tâm đến tâm.
   - Lỗ chỉ gồm cung, không có cạnh thẳng, không phải lỗ dài (ví dụ lỗ "ổ khóa": vòng R8 giao vòng R3.5; ca 26-076146, từ 15-12-2026): xử lý như lỗ dài, khoảng cách **tâm đến tâm xa nhất giữa các cung ≥ 10** mới có joint. Ca 26-076146: tâm (162.5, 12.5) và (169.5, 12.5) cách nhau 7 mm nên không có joint, lỗ chữ nhật cùng file vẫn có joint 0.7 (không phải quy tắc khách 824).
   - **Lỗ ổ khóa có cạnh thẳng (từ 25-12-2026, ca 26-077403):** lỗ gồm đúng hai nhóm cung lồi (mỗi nhóm cùng tâm, cùng bán kính) nối bằng hai cạnh thẳng, bán kính hai đầu khác nhau (nếu bằng nhau và đều khoảng 180° thì là lỗ dài ở trên): xử lý như lỗ dài, **tâm đến tâm của hai nhóm cung ≥ 10** mới có joint. Ca 26-077403 (AL dày 3): 8 lỗ gồm cung R3 (180°), hai cạnh thẳng 3.5 mm và cung R5 (286°), tâm cách nhau 7.5 mm nên không có joint, dù khung bao 15.5 mm vượt ngưỡng 15 của lỗ hình khác (tool trước cho joint 0.7). Điểm vào (đỉnh cung R3 bên trái, đục tại tâm cung) không đổi. Thứ tự cắt 8 lỗ là hệ quả: không joint thì điểm kết thúc lỗ đúng tại điểm vào, hai lỗ cách đều (13, 13) và (13, 583) cách bằng nhau nên mục 3.5 chọn Y nhỏ trước. Lỗ chữ nhật 45 × 61 cùng file vẫn có joint 0.7.
   - Lỗ vuông hoặc lỗ hình khác: cạnh lớn nhất ≥ 15. Lỗ nghiêng (mục 4.3.6) đo kích thước theo hướng cạnh của lỗ, không theo Ox/Oy (từ 05-12-2026, ca 26-074232: hình thoi có khung bao theo trục 18.5 mm nhưng cạnh thật khoảng 14.1 mm nên không có joint).
2. Độ rộng joint lỗ theo bảng mục 2. Với SS bằng 0 nhưng vẫn áp dụng quy tắc vị trí.
3. **Thứ tự ưu tiên vị trí joint (cao xuống thấp):**
   1. Cách các biên dạng xung quanh (biên ngoài và lỗ khác) hơn 3 mm.
   2. Bên trái.
   3. Bên phải.
   4. Phía dưới.
   5. Phía trên.
4. Vị trí cách các biên dạng khác 3 mm trở xuống bị loại trước. Nếu mọi vị trí đều gần thì chọn vị trí xa nhất và ghi cảnh báo.
5. Với lỗ tròn, thử lần lượt trái, phải, dưới, trên.
6. Với lỗ có phần nhô nhỏ, vẫn ưu tiên phần nhô trước, rồi mới áp dụng thứ tự trái, phải, dưới, trên. Lỗ không có phần nhô thì ưu tiên vị trí theo trục (mục 4.3.4) trước, rồi mới đến trung điểm các cạnh và cung theo thứ tự trái, phải, dưới, trên.
7. Đường cắt lỗ dừng trước điểm vào một đoạn bằng joint lỗ.

## 6. Dày từ 19 mm: đục piercing cong

Áp dụng cho biên ngoài thẳng, phôi tròn và phôi cong. Vị trí đặt piercing theo mục 4.4, chỉ khác kiểu dẫn vào.

| Nhóm | Dẫn vào | Joint ngoài |
|---|---|---|
| SS | Đục cách biên 10 mm. Thẳng 7 mm rồi cung R3 ngược chiều kim đồng hồ, vào tiếp tuyến tại điểm vào. | 3: đường cắt dừng cách điểm vào 3 mm dọc cạnh |
| SUS | Đục cách biên 10 mm và lệch 10 mm dọc biên. Thẳng 10 mm về điểm chuẩn, thẳng 7 mm vào, cung R3. Điểm vào lệch +3 mm theo chiều cắt so với điểm chuẩn. | 3 |
| AL | Giống SUS. | 0.01 |

1. **SS dày từ 19:** DXF phải bo hết các góc nhọn (trong và ngoài, kể cả mặt vát). Còn góc nhọn thì báo lỗi kèm tọa độ. SUS và AL không có kiểm tra này.
2. Piercing lỗ là 10 mm cho cả ba nhóm. Joint lỗ: SS 0, SUS 1, AL 0.
3. **Đường dẫn vào đã vẽ sẵn trong DXF (từ 07-11-2026, ca ViDu_AL_t19):** DXF có thể đã vẽ sẵn đường dẫn vào piercing cong (hai đoạn thẳng nối với một cung R3) cùng khe hở joint ngay trên biên ngoài. Khi đó biên ngoài là một đường hở, có đúng hai đầu mút, và tool không báo lỗi hở mà cắt đúng theo đường vẽ:
   - Điểm đục là đầu tự do xa tâm nhất của đường hở (đầu nằm ngoài phôi, ví dụ (−10, 60)). Đường cắt bắt đầu bằng `G01G41` đi theo từng đoạn đã vẽ và kết thúc tại đầu kia (ví dụ (0, 52.995)). Độ rộng joint chính là khe hở đã vẽ (0.005 mm ở ca mẫu), không tra theo bảng mục 2.
   - Không xoay phôi, không xét cạnh trái. Gốc tọa độ lấy theo phần biên ngoài sau đường dẫn vào, nên đường dẫn có thể nằm ngoài gốc (x âm). Kích thước ở tiêu đề tính cả điểm đục.
   - Áp dụng cho dày ≥ 19 của mọi nhóm (SS, SUS, AL). Bỏ kiểm tra góc nhọn của SS dày ≥ 19 với đường hở kiểu này. Các lỗ và đường cắt khác xử lý như bình thường.

## 7. Cấu trúc file NC

1. Định dạng: ASCII, xuống dòng CRLF, dòng cuối không có CRLF. Số bỏ 0 thừa, số nguyên vẫn có dấu chấm (`21.`, `0.`). Không có dấu cách giữa các từ lệnh.
2. Tiêu đề: `(TÊN.DXF / rộng X cao)`. Kích thước tính cả điểm đục ngoài.
3. Đầu file: `#501=106`, `M66`, `G90`, `G92X0.Y0.`.
4. Mỗi đường cắt: `G00…G40`, mã cắt, `G01G41…`, các đoạn cắt, `M121`, `M199`. Cuối file: `G01G40`, `M30`.
5. Cuối file: `CUTTING_LENGTH`, `RAPID_LENGTH` (từ gốc qua các điểm đục, không tính quay về), `TOTAL_LENGTH`, `BEAM_ON` (số lần đục).

## 8. Giao diện và quy trình

1. Kéo thả hoặc chọn file DXF. Chọn nhiều file bằng Shift hoặc Ctrl. File có lỗi hiện dấu X đỏ kèm lý do.
2. Chọn một file Excel danh sách vật liệu (3 cột: Mã DXF, Vật liệu, Độ dày, thêm cột Khách hàng nếu có; đọc được mẫu CAD依頼書). Excel tự đọc lại khi bạn sửa file.
3. Bấm **Lưu File .nc** hoặc **Lưu Tất Cả**: lưu file NC, gỡ file đã lưu khỏi danh sách (file DXF trên ổ đĩa giữ nguyên), bỏ chọn file Excel, rồi hiện hộp thoại thành công.
4. Hai ô Vật Liệu và Độ Dày tự hiện đúng thông số của file đang chọn. Đổi hai ô chỉ áp dụng cho file đang chọn.
5. Chế độ sáng hoặc tối được nhớ cho lần mở sau.

## 9. Ví dụ đối chiếu

NC của phần mềm khớp từng dòng với các ví dụ sau (trừ dòng tên file). Thư mục `Vi_Du`.

| Ví dụ | Nội dung |
|---|---|
| Vi_Du_1, 4 | SS dày 3.2, biên có lỗ (Vi_Du_1 đã sửa: 21-10-2026 kegaki vòng kín ngược chiều kim đồng hồ không G41, 28-10-2026 khe cắt không G41) |
| Vi_Du_3 | SUS dày 6, phôi dài hẹp có điểm J và LJ |
| Vi_Du_5 | SS dày 19, đục cong (đã sửa 19-10-2026: đường cắt dừng ở Y47, joint 3) |
| Vi_Du_6 | SUS dày 19, đục cong |
| Vi_Du_7 | AL dày 19, đục cong |
| Vi_Du_8 | Phôi tròn SS dày 6 |
| Vi_Du_9, 10 | Phôi cong SS dày 6 |
| Vi_Du_2 | SUS dày 6, nhiều lỗ: 17 trong 22 đoạn giống hệt. Các điểm vào khác (lỗ dài đứng, lỗ hình hoa) đã được bạn chấp nhận. |
| NC_Tool_Fix: 26-060780, 26-060781 | SS dày 6, lỗ chữ nhật bo góc dọc và ngang (mục 4.3.4, 4.3.5) |
| NC_Tool_Fix: 26-061080 | SS dày 2.3, hai cạnh trái bằng nhau chọn cạnh thấp (mục 4.4.1) |
| NC_Tool_Fix: 26-061298 | SS dày 6, dải dài hẹp có LJ và hai J (mục 4.5) |
| NC_Tool_Fix: 26-061341 | SS dày 4.5, phôi gần tròn (mục 4.4.6) |
| NC_Tool_Fix: 26-061939 | SS dày 19, kegaki vòng kín không G41 (mục 4.1.1), joint ngoài 3 (mục 2, 6) |
| NC_Tool_Fix: 26-062063 | SS dày 1.6, cạnh trái hơi nghiêng 0.0001 mm không được xoay (mục 4.4.4) |
| Vi_Du_11 (ViDu_Spline) | SS dày 6, biên ngoài có một spline, chia thành 164 đoạn thẳng (mục 1.7) |
| Vi_Du_12 (ViDu_Spline_1) | SS dày 6, spline lồi ra trái nhất, đục ở cạnh đáy 40 mm từ đầu trái (mục 4.4.8) |
| Vi_Du_13 (26-063986) | SS dày 6, kegaki hở chạm cung bo góc, đục kéo dài 3 mm (mục 4.1.3) |
| Vi_Du_14 (26-061922) | SS dày 3.2, CIRCLE vẽ trong UCS lật gương (mục 1.8), khe cắt không G41 (mục 4.2) |
| Vi_Du_15 (26-063771) | SUS dày 4, lỗ dài cong có joint 0.7 (mục 5.1) |
| Vi_Du_16 (26-063561) | SUS dày 1.5, phôi 1257 × 907 có 4 khía góc chứa đoạn 0.008 mm (mục 1.9) |
| Vi_Du_17 (26-063378) | SS dày 3.2, lỗ tròn φ6 sát mép trái vào bên phải (mục 4.3.7) |
| Vi_Du_18 (26-063416) | SS dày 1.6, cạnh trái bị rãnh cắt, chọn cạnh thấp nhất 4.5 mm rồi đục ở cạnh đáy (mục 4.4.1) |
| Vi_Du_19 (26-064456) | SS dày 2.3, phôi cong 1330 × 270, kegaki chạm cung, kegaki tròn không G41, vào cạnh trái nghiêng 40 mm từ đỉnh dưới (mục 4.1, 4.4.7) |
| Vi_Du_20 (26-065395) | SS dày 3.2, phôi cong đục ở cạnh đáy trái nhất, lỗ tròn vào bên trái (mục 4.4.2, 4.3.7) |
| Vi_Du_21 (26-065394) | SS dày 3.2, như trên, thêm lỗ chữ nhật nghiêng vào giữa cạnh ngắn nhất (mục 4.3.6) |
| Vi_Du_22 (26-065663) | SS dày 6, kegaki chữ L có một đầu cách biên 0.01 mm; chọn đúng đầu chạm biên để đục (mục 1.3, 4.1.3) |
| Vi_Du_23 (ViDu_AL_t19) | AL dày 19, DXF đã vẽ sẵn đường dẫn vào piercing cong và khe joint 0.005 mm, cắt đúng theo đường vẽ (mục 6.3) |
| Vi_Du_24 (26-068005) | SS dày 3.2, phôi cạnh trái xiên, không xoay, đục ở cạnh đáy trên Ox (mục 4.4.8), lỗ tròn φ32 vào bên trái |
| Vi_Du_25 (26-068007) | SS dày 6, phôi cạnh trái xiên + cung lớn, đục ở cạnh đáy 40 mm từ đầu trái (mục 4.4.8) |
| Vi_Du_26 (26-067249) | SS dày 1, lỗ tròn cách biên đúng 3 mm vẫn vào bên trái (mục 4.3.7) |
| Vi_Du_27 (26-067424) | SUS dày 3, rãnh đứng ngắn không joint vào đầu trên (4.3.2); lỗ dài cong cắt trước hai rãnh thẳng vì diện tích chênh < 6% (mục 3) |
| Vi_Du_28 (26-069514) | SUS dày 6, kegaki có hai đầu chạm biên, đục ở đầu trên cạnh bao ngoài cùng (mục 4.1.3) |
| Vi_Du_29 (26-069742) | SS dày 12, lỗ nêm có cung đỉnh 162° không tính phần nhô (4.3.1); lỗ tam giác xét theo trục (4.3.3) |
| Vi_Du_30 (26-073589) | SUS dày 4, phôi dạng bánh răng đục ở góc 225° (4.4.6); hai lỗ cách bằng nhau thì cắt lỗ thấp trước (3.5) |
| Vi_Du_31 (26-073707) | SUS dày 2 (tên file gốc ghi SS-t2, mẫu T dùng thông số SUS), 4 lỗ hình quạt có cung lõm (4.3.10) |
| Vi_Du_32 (26-074232) | SUS dày 6, lỗ hình thoi bo góc là lỗ nghiêng, vào cạnh dưới-trái, không joint (4.3.6, 5.1) |
| Vi_Du_33 (26-074231) | SS dày 3.2, rãnh cong cắt trước hình thoi vì diện tích 191.1 < 199.4 mm² (3.5) |
| Vi_Du_34 (26-074752) | SUS dày 5, 4 khe cắt trong lỗ đục ở đầu trong lỗ (4.2.1), lỗ cắt theo diện tích tăng dần (3.5) |
| Vi_Du_35 (26-074987) | AL dày 2, vào cạnh nhỏ 5.36 mm nên đục cách 2.68 mm (4.3.8) |
| Vi_Du_36 (26-075801) | SS dày 2.3, khe cắt chạm biên đục lùi 3 mm (4.2.2) |
| Vi_Du_37 (26-075805) | SS dày 2.3, như trên, phôi dạng đối xứng |
| Vi_Du_38 (26-076146) | AL dày 2, lỗ ổ khóa tâm-tâm 7 mm không joint (5.1) |
| Vi_Du_39 (26-076739) | SS dày 6, lỗ nghiêng vào cạnh 6 mm, đục cách 3 mm (4.3.8) |
| Vi_Du_40 (26-076799) | SS dày 6, lỗ 7 cạnh bỏ cạnh 4 mm, vào cạnh 6 mm thấp hơn (4.3.6) |
| Vi_Du_41 (26-077091) | SS dày 1.6, rãnh đứng sát biên trên vào đầu dưới (4.3.11), cắt rãnh thấp trước (3.5) |
| Vi_Du_42 (26-077403) | AL dày 3, 8 lỗ ổ khóa có cạnh thẳng tâm-tâm 7.5 mm không joint (5.1), lỗ chữ nhật vẫn có joint 0.7 |
| Vi_Du_43 (26-079864) | SS dày 6, hai kegaki chữ U tiếp tuyến với biên: đục ngay tại đầu chạm biên, không kéo dài (4.1.3); kegaki dưới cắt trước theo quy tắc gần nhất |
| NC_Tool_Fix: 26-062754 | Thông số CU (6, 0.7), lỗ chữ nhật xoay 45° vào giữa cạnh từ đỉnh thấp nhất (mục 4.3.6) |
| NC_Tool_Fix: 26-062203 | SS dày 6, kegaki hở chạm cạnh vát, kéo dài theo hướng đường (mục 4.1.3) |

## 10. Chưa hỗ trợ hoặc cần lưu ý

1. Phôi tròn: điểm vào cố định tại góc 225°, chưa có quy tắc đổi hướng khi gần biên khác.
2. Đồng (CU) không phân biệt độ dày, kể cả từ 19 mm trở lên (không đục cong).
3. Bo R tự động: phần mềm chỉ kiểm tra góc nhọn với SS dày từ 19, không tự bo.
4. Lỗ nhỏ hơn ngưỡng ở mục 5 không có joint (theo quy tắc), nhưng vẫn theo quy tắc điểm vào ở mục 4.3.
5. **Giới hạn của nguyên tắc báo lỗi (mục 1.11):** đã rà các nhánh dự phòng và chặn hai nhóm ở trên. Còn giữ như cũ vì đã có quy tắc hoặc chưa phân biệt được với trường hợp hợp lệ: (a) phôi cong hoặc xiên mà không tìm được đỉnh giao với cạnh kề dưới (mục 4.4.7) thì tính từ đầu cạnh, chưa ca nào xảy ra; (b) kegaki hở không đầu nào chạm biên thì đục ở đầu gần gốc (mục 4.1.3); (c) lỗ có joint mà mọi vị trí đều ≤ 3 mm thì chọn vị trí xa nhất (mục 5.4); (d) kegaki, khe cắt nằm ngoài phôi hoặc đè lên lỗ (chỉ kiểm tra chồng lên nhau theo đường, chưa kiểm tra cắt nhau). Gặp ca như vậy hãy gửi để thêm quy tắc hoặc thêm điều kiện báo lỗi.
## Lịch sử cập nhật

| Ngày | Nội dung |
|---|---|
| 18-10-2026 | Lập file tổng hợp từ toàn bộ quy tắc hiện có |
| 19-10-2026 | Thêm 5 quy tắc từ các ca NC_Tool_Fix: lỗ không có phần nhô xét theo trục trước (4.3.4); điểm vào không trùng đỉnh (4.3.5); nhiều cạnh trái bằng nhau chọn cạnh thấp nhất (4.4.1); phôi gần tròn dùng quy tắc 225° (4.4.6); nhiều điểm J (4.5) |
| 21-10-2026 | Thêm đồng thau 真鍮 vào nhóm CU (cùng thông số với đồng); trước đó cột vật liệu 真鍮 trong Excel không được nhận ra |
| 21-10-2026 | Thêm 4 quy tắc từ 3 ca NC_Tool_Fix: dung sai cạnh thẳng đứng 0.01 mm (4.4.4); kegaki hở kéo dài theo hướng đường (4.1.3); kegaki vòng kín ngược chiều kim đồng hồ, không G41 (4.1.1); SS dày ≥ 19 joint ngoài 3 (mục 2, 6), sửa Vi_Du_5 và Vi_Du_1 (kegaki vòng kín) cho khớp |
| 22-10-2026 | Mọi kegaki (hở, kín, tròn) bỏ `G41` sau khi bật tia đánh dấu (4.1.4); sửa Vi_Du_1 và Vi_Du_2 |
| 24-10-2026 | Thêm quy tắc lỗ nghiêng: vào giữa cạnh xuất phát từ đỉnh thấp nhất (4.3.6), theo ca 26-062754 |
| 24-10-2026 | Hỗ trợ SPLINE: chia thành đoạn thẳng bằng cách chia đôi tham số, võng ≤ 0.01 mm (mục 1.7), theo ViDu_Spline; thêm Vi_Du_11 |
| 24-10-2026 | Biên có đường cong (spline hoặc cung) lồi ra trái nhất: không xoay, đục ở cạnh đáy (4.4.8), theo ViDu_Spline_1; thêm Vi_Du_12 |
| 28-10-2026 | Thêm 4 quy tắc từ 3 ca NC_Tool_Fix: OCS/UCS lật gương cho CIRCLE, ARC, LWPOLYLINE, POINT (1.8); đầu kegaki trên cung bo góc tính là chạm biên (4.1.3); khe cắt bỏ G41 (4.2); lỗ dài cong có joint khi trục ≥ 10 (5.1). Sửa Vi_Du_1, thêm Vi_Du_13..15 |
| 28-10-2026 | Giữ đoạn ngắn hơn dung sai nối đầu mút, không gộp hai đầu của cùng một đoạn (1.9), sửa lỗi "biên dạng bị hở" ở ca 26-063561, thêm Vi_Du_16 |
| 01-11-2026 | Lỗ tròn thử vào trái, phải, dưới, trên theo khoảng cách > 3 mm (4.3.7); nhiều cạnh trái chọn cạnh thấp nhất thay vì dài nhất (4.4.1); cạnh thẳng > 100 mm của phôi cong vào 40 mm từ đỉnh dưới (4.4.7). Kegaki tròn vẫn không G41 (mẫu 26-064456T có dòng G01G41 do nhầm, đã xác nhận). Thêm Vi_Du_17..19 |
| 03-11-2026 | Lỗ nghiêng vào cạnh ngắn nhất, bằng nhau lấy cạnh thấp (4.3.6); nhiều cạnh đáy thì chọn cạnh trái nhất (4.4.2). Thêm Vi_Du_20, 21. (Mẫu T lần đầu của hai ca này có lỗ tròn vào bên phải do nhầm, mẫu gửi lại vào bên trái; không thêm quy tắc riêng cho lỗ tròn)
| 04-11-2026 | Nối đầu mút chỉ giữa các đối tượng cùng màu, kegaki không dính vào biên ngoài (1.3), theo ca 26-065663. Thêm Vi_Du_22 |
| 07-11-2026 | Dày ≥ 19: biên ngoài hở có sẵn đường dẫn vào piercing cong thì cắt theo đường vẽ (6.3); mỗi nút nối tối đa 2 đầu mút (1.3). Thêm Vi_Du_23 |
| 14-11-2026 | Thêm khách hàng đặc biệt đọc từ cột 得意先 của Excel: khách 824 không tạo joint cho lỗ bên trong, mọi vật liệu (mục 2.5) |
| 14-11-2026 | Vật liệu A1050 và ＡＬその他 tính như nhôm (mục 2.1); không tự xoay hình, giữ nguyên hướng DXF (mục 4.4.4) |
| 14-11-2026 | Theo 4 ca Fix_Update: biên không có cạnh thẳng đứng chạm điểm trái nhất (cả cạnh xiên) đục ở cạnh đáy (4.4.8); lỗ tròn cách biên đúng 3 mm vẫn dùng (4.3.7); lỗ rãnh đứng không joint vào đầu trên, có joint vào đầu dưới, phần nhô không xếp theo hướng tâm (4.3.2); diện tích chênh < 6% coi là bằng nhau khi xếp thứ tự lỗ (3.5). Thêm Vi_Du_24..27 |
| 28-11-2026 | Theo 2 ca Fix_Update: kegaki hai đầu chạm biên đục ở đầu trên cạnh bao ngoài cùng (4.1.3); phần nhô lỗ cần tổng góc ≥ 170°, cung bo đỉnh nhọn không tính (4.3.1); lỗ tam giác xét theo trục thay cho cạnh dài nhất (4.3.3). Thêm Vi_Du_28, 29 |
| 05-12-2026 | Đối tượng lạ (màu khác by layer/xanh lá/đỏ, POINT đỏ, loại đối tượng chưa có quy tắc, INSERT thiếu khối) báo lỗi thay vì bỏ qua (mục 1.10), theo ca 26-074047 có 1 LINE màu vàng |
| 05-12-2026 | Theo 3 ca Fix_Update: lỗ nghiêng nhận bo góc R ≤ 5, bằng nhau thì trái nhất (4.3.6) và đo kích thước theo hướng cạnh khi xét joint (5.1); lỗ có cung lõm vào cạnh thẳng dài nhất, bằng nhau thì cạnh ngay trước cung lõm (4.3.10); phôi dạng bánh răng dùng quy tắc 225° (4.4.6); lỗ cách bằng nhau thì cắt lỗ thấp trước (3.5). Thêm Vi_Du_30..32 |
| 15-12-2026 | Theo 8 ca Fix_Update: khe cắt đục ở đầu trong lỗ (4.2.1) và đục lùi 3 mm khi chạm biên (4.2.2); khoảng đục theo nửa chiều dài cạnh vào (4.3.8); lỗ nghiêng chỉ xét cạnh ≥ piercing lỗ (4.3.6); lỗ chỉ gồm cung xét theo tâm-tâm ≥ 10 (5.1); dung sai diện tích thêm điều kiện dưới 5 mm² (3.5). Thêm Vi_Du_33..40 |
| 25-12-2026 | Theo 3 ca Fix_Update: lỗ không joint có phần nhô sát biên < 3 mm đổi sang đầu còn lại (4.3.11); lỗ ổ khóa có cạnh thẳng xét tâm-tâm ≥ 10 mới có joint (5.1); kegaki tiếp tuyến với biên không kéo dài 3 mm (4.1.3). Thêm Vi_Du_41..43 |
| 25-12-2026 | Nguyên tắc chung: tình huống chưa có quy tắc thì báo lỗi, không tạo NC (mục 1.11). Đổi từ cảnh báo sang lỗi: khe cắt không xác định được đầu đục, đường hở by layer còn sót, dòng Excel sai hoặc mã lặp khác thông số |
| 25-12-2026 | Rà nhánh dự phòng: lỗ có hình dạng chưa có quy tắc điểm vào, lỗ ngoài hoặc cắt biên ngoài, lỗ trong lỗ, hai lỗ cắt nhau báo lỗi thay vì vẫn tạo NC (mục 1.11, 10.5) |
| 25-12-2026 | Thêm hai nhóm báo lỗi: đối tượng chồng lên nhau (LINE, ARC, CIRCLE, POINT trùng) và hình không đặt tại gốc tọa độ (không còn tự dời gốc, sai số 0.01 mm), mục 1.11, 4.4.4 |
| 25-12-2026 | Đối chiếu tọa độ NC với DXF sau khi tạo (mục 1.12): thiếu đối tượng, lệch quá 0.03 mm, thừa đường cắt hoặc thiếu điểm đục thì báo lỗi, không tạo NC |
| 26-12-2026 | Độ dày lớn hơn 25 mm (Excel và nhập tay) thì báo lỗi, không tạo NC (mục 1.11, 2.3) |
