# Quyết định — Nhóm T045

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | Rework | Recall v1 83,4% (5683/6816) → v2 79,8% (5438/6816), giảm ở cả 5 sequence. Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), chiếm 210/245 hộp mất. IDSW 49 → 94. | Đội mô hình sửa phần phát hiện class 5 và phần giữ ID. Đo lại cùng giao thức: recall gộp ≥ 83,4%, recall class 5 ≥ 84,5%, IDSW ≤ 49. Dùng v1 trong lúc chờ. |
| Bộ nhãn sequence_01 | Hold | 3/10 episode trong mẫu là LBL | Đã đổi class 2 thành class 1 cho hai track (15 hộp nhãn), căn cứ theo kích thước. Trưởng sửa nhãn kiểm episode LBL còn lại theo điểm LiDAR, rồi chờ kết quả chấm nhãn. |
| Bộ nhãn sequence_02 | Hold | Mẫu chỉ có 1 episode, là MDL; chưa đủ để kết luận về nhãn | Lấy thêm episode của sequence này để kiểm nhãn |
| Bộ nhãn sequence_03 | Hold | 6/15 episode là PRC, 1/15 là LBL; recall thấp nhất ở cả v1 (75,2%) và v2 (71,4%) | Đội dữ liệu kiểm đồng bộ frame trước khi sửa nhãn hàng loạt |
| Bộ nhãn sequence_04 | Hold | 1/5 episode là LBL | Kiểm track LBL theo điểm LiDAR, lấy thêm episode. Chưa có thao tác sửa nào. |
| Bộ nhãn sequence_05 | Hold | 2/9 episode là LBL | Kiểm các track LBL theo điểm LiDAR. Chưa có thao tác sửa nào. |

## Trả lời kết luận của đội mô hình

Đội mô hình cho rằng nguyên nhân suy giảm là nhãn dữ liệu. Số liệu không ủng hộ kết luận này. Hai bản được chấm trên cùng 6816 hộp nhãn, và 86% mức giảm nằm ở class 5, nơi v1 vẫn khớp 441/522 hộp. Khi bỏ class 5, recall chỉ giảm 0,6 điểm. Nhãn vẫn có lỗi cần sửa (7/40 episode trong mẫu), nhưng nhóm chưa thấy dấu hiệu lỗi nhãn gây ra phần lớn mức giảm.

## Giới hạn và điều làm nhóm đổi quyết định

- Mẫu 40 episode ưu tiên một số loại lỗi và chỉ lấy từ v2, nên tỉ lệ nguyên nhân trong mẫu không dùng để chia phần recall bị giảm.
- Điều chưa chắc chắn nhất: vì sao v2 bỏ sót class 5. Phép đo cần làm: lấy mẫu ngẫu nhiên các hộp class 5 mà v1 khớp còn v2 trượt, kiểm số điểm LiDAR, class và kích thước nhãn của từng hộp.
- Hộp dưới 8 điểm LiDAR có recall khoảng 8% ở cả hai bản. Cần tách hộp 0 điểm với hộp 1–7 điểm để phân biệt SNS với LBL.
- Nhóm đổi quyết định về v2 nếu: sau khi sửa nhãn và đo lại cả hai bản trên cùng bộ nhãn mới, v2 có recall gộp và recall class 5 không thấp hơn v1, và IDSW không cao hơn v1.
