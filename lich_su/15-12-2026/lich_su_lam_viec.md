# Lịch sử làm việc 15-12-2026

## 8 ca Fix_Update (26-074231, 26-074752, 26-074987, 26-075801, 26-075805, 26-076146, 26-076739, 26-076799)
Bản tool trước cho ra đúng như file F ở cả 8 ca. Quy tắc đã nêu trước và thử trên bản sao; bạn sửa quy tắc 5 (lỗ ổ khóa xét theo tâm-tâm < 10 thì không joint, như lỗ dài) rồi đồng ý áp dụng.

- **Khe cắt trong lỗ (26-074752):** khe đục ở đầu nằm trong lỗ hoặc ngoài phôi (trước đây chỉ xét ngoài phôi, khe trong lỗ chọn nhầm đầu). Lưu ý `Inside` cần vòng đã `Chain`.
- **Khe cắt chạm biên (26-075801, 26-075805):** đầu đục nằm đúng trên biên ngoài thì đục lùi 3 mm ra ngoài như kegaki; kích thước tiêu đề thành 136 × 45.
- **Khoảng đục trong lỗ (26-074987, 26-076739):** bằng nửa chiều dài cạnh vào, cộng tiếp tuyến của bo góc R ≤ 5 (cạnh nhỏ 5.36 → 2.68; cạnh nghiêng 6 → 3). Chỉ dùng nửa cạnh trần làm Vi_Du_29 lệch 3 dòng nên mới cộng tiếp tuyến.
- **Lỗ nghiêng (26-076799):** chỉ xét cạnh ≥ piercing lỗ (6 với SS), bỏ cạnh 4 mm, chọn cạnh 6 mm thấp hơn. Ngưỡng suy ra từ 1 ca.
- **Lỗ chỉ gồm cung (26-076146):** tâm-tâm xa nhất giữa các cung ≥ 10 mới có joint; ổ khóa tâm-tâm 7 mm không joint. Đã thử khả năng khách 824: sai vì lỗ chữ nhật cùng file vẫn có joint.
- **Thứ tự lỗ (26-074231, 26-074752):** cùng diện tích khi chênh dưới 6% VÀ dưới 5 mm². Dùng riêng 6% làm 074752 sai (5.2%), dùng riêng 5 mm² làm Vi_Du_26 sai.

Kết quả: 8 ca khớp T từng dòng (trừ dòng tên file). Đã thêm Vi_Du_33..40. Vi_Du_1..40 khớp, Vi_Du_2 vẫn là ca lệch đã biết (143 dòng). Code: `src\Core.cs`. Đã cập nhật `Quy_Tac_NC_Tool.md` và dashboard. Chưa build bộ cài, chưa đẩy GitHub.
