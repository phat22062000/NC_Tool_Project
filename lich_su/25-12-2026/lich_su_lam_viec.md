# Lịch sử làm việc 25-12-2026

## 3 ca Fix_Update (26-077091, 26-077403, 26-079864)
Bản tool trước cho ra đúng như file F ở cả 3 ca. Phân tích F so với T, đề xuất R1, R2, R3 và bạn đồng ý áp dụng.

- **R1, lỗ không joint sát biên (26-077091):** rãnh đứng c-c 6 mm, đỉnh cung trên cách biên 2.75 mm. Code trước chỉ kiểm tra 3 mm khi lỗ có joint. Nay lỗ không joint có phần nhô cũng đổi sang phần nhô cùng bán kính đủ 3 mm. Thứ tự cắt tự đúng nhờ mục 3.5 (hai rãnh cách đều 33.347 mm, Y nhỏ trước).
- **R2, lỗ ổ khóa có cạnh thẳng (26-077403):** R3 + 2 cạnh thẳng + R5, tâm-tâm 7.5 mm, khung bao 15.5 mm. Trước đây rơi vào nhánh "lỗ hình khác ≥ 15" nên có joint. Thêm `KeyholeCC`: tâm-tâm ≥ 10 mới có joint. Thứ tự 8 lỗ khác nhau chỉ là hệ quả của joint (điểm kết thúc lệch 0.7 mm làm hai lỗ không còn cách đều).
- **R3, kegaki tiếp tuyến với biên (26-079864):** điểm kéo dài 3 mm nằm trên cạnh biên thì không kéo dài, đục tại đầu chạm biên. Giữ nguyên phần chọn đầu và các ca cũ.

Kết quả: 26-077091 và 26-077403 khớp T từng dòng (trừ dòng tên file). 26-079864 khớp T về điểm đục và đường cắt, **chỉ lệch thứ tự hai khối kegaki** (T cắt kegaki trên trước, quy tắc gần nhất cho kegaki dưới trước; chưa có quy tắc, ghi ở mục 10.5), nên chưa thêm thành ví dụ đối chiếu. Đã thêm Vi_Du_41, 42. Biên dịch bằng `mcs` trên Linux, chạy lại Vi_Du_1..40: 39/40 khớp, Vi_Du_2 vẫn là ca lệch đã biết (kết quả cũ và mới giống nhau). Đã cập nhật `Quy_Tac_NC_Tool.md` và dashboard. **Chưa build `NC_Tool.exe` và bộ cài** (cần chạy `build.ps1` trên Windows).
