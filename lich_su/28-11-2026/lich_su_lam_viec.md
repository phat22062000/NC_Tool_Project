# Lịch sử làm việc 28-11-2026

## 2 ca Fix_Update (26-069514, 26-069742)
Bản tool trước cho ra đúng như file F ở cả hai ca. Quy tắc đã nêu trước và bạn đã duyệt (chọn "theo trục" cho lỗ tam giác).

- **26-069514 (SUS 6), kegaki:** kegaki thứ hai đi từ (98, 16.75) trên cạnh trong rãnh khía lên (98, 25) trên cạnh trên, hai đầu đều chạm biên. Trước đây tool chọn đầu có điểm đục gần gốc nhất, nên đục ở (98, 13.75), rơi vào rãnh. Quy tắc mới: hai đầu cùng chạm biên thì đục ở đầu nằm trên cạnh bao ngoài cùng của phôi. T đục ở (98, 28). Kích thước tiêu đề tự thành 109 × 31 (mục 4.1.3).
- **26-069742 (SS 12), lỗ nêm:** cung R3 ở đỉnh nhọn quét 162°, trước đây bị coi là phần nhô (ngưỡng 150°). Quy tắc mới: phần nhô cần tổng góc từ 170° trở lên (4.3.1). Lỗ tam giác xét theo trục thay cho "cạnh dài nhất" (4.3.3): lỗ đứng vào cạnh đáy, lỗ ngang hoặc vuông vào cạnh quay sang trái nhất. Lỗ nêm vào giữa cạnh đáy (339.982, 12); lỗ tam giác vuông vẫn vào cạnh huyền như trước.

Thử trước trên bản sao: ngưỡng 170° và việc đổi quy tắc tam giác đều không làm thay đổi Vi_Du_1..27.

Kết quả: 2 ca khớp T từng dòng (trừ dòng tên file). Đã thêm làm Vi_Du_28, 29. Vi_Du_1..29 khớp, Vi_Du_2 vẫn là ca lệch đã biết (143 dòng). Code: `src\Core.cs` (`EntryCandidates`: ngưỡng phần nhô, chọn cạnh tam giác theo trục; kegaki: ưu tiên đầu trên cạnh bao). Đã cập nhật `Quy_Tac_NC_Tool.md` và dashboard. Chưa build bộ cài, chưa đẩy GitHub.
