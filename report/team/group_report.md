# Báo cáo gửi đội mô hình — Nhóm T045

## Kết luận ngắn (2 câu)

Nhóm tái lập đúng mức giảm recall 3,6 điểm (83,4% → 79,8%), nhưng số liệu không ủng hộ kết luận "nguyên nhân là nhãn dữ liệu": 210/245 lượt khớp bị mất (86%) nằm ở class 5, nơi v1 khớp 441/522 hộp còn v2 chỉ khớp 231/522 trên cùng bộ nhãn. Nhóm đề nghị **Rework** bản v2, ưu tiên class 5 và phần giữ ID, và dùng v1 trong lúc chờ.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683/6816), v2 = 79,8% (5438/6816). Chênh lệch = 3,6 điểm phần trăm, tức giảm ròng 245 hộp khớp. Số của nhóm khớp số công bố. Với IoU ≥ 0,5, mức giảm vẫn là 3,5 điểm (5598 → 5359 trên 6816).

| Lát | Recall v1 | Recall v2 | Đổi (điểm) | Phần trong 245 hộp mất |
| --- | --- | --- | --- | --- |
| Class 5 | 84,5% (441/522) | 44,3% (231/522) | −40,2 | 210 (86%) |
| Bốn class còn lại | 83,3% (5242/6294) | 82,7% (5207/6294) | −0,6 | 35 (14%) |
| ≥ 8 điểm LiDAR | 94,6% (5610/5928) | 90,5% (5367/5928) | −4,1 | 243 (99%) |
| < 8 điểm LiDAR | 8,2% (73/888) | 8,0% (71/888) | −0,2 | 2 (1%) |

- **Nơi v2 kém đi:** class 5 giảm ở cả 5 sequence, từ 19,8 đến 48,3 điểm. Bỏ class 5 thì recall chỉ giảm 0,6 điểm.
- **Nơi cả hai bản đều kém:** hộp dưới 8 điểm LiDAR chiếm 815/1133 hộp v1 bỏ sót và 817/1378 hộp v2 bỏ sót, nhưng gần như không góp vào mức giảm.
- **Theo thời gian:** đầu, giữa và cuối sequence mất 117, 86 và 42 hộp. Vùng gần khoảng đứt chỉ mất 45 hộp (18%), nên khoảng đứt không giải thích được phần lớn mức giảm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 19 | 40 |
| LBL | 7 | 40 |
| SNS | 8 | 40 |
| PRC | 6 | 40 |

Bảng này chỉ mô tả mẫu: mẫu lấy từ v2 và ưu tiên episode id, cls, yaw, size cùng episode miss, fp dài. Các lát cho thấy mức giảm nghiêng về MDL, vì v1 khớp được phần lớn hộp class 5 trên cùng nhãn và cùng frame, và 243/245 hộp mất có từ 8 điểm LiDAR trở lên. Chưa đủ chứng cứ để quy chính xác phần chênh lệch cho từng nguyên nhân: 245 là số ròng, và nhóm chưa phân loại từng hộp v1 khớp mà v2 trượt.

## Căn cứ sửa nhãn

Nhóm dùng 2/30 thao tác, đều đổi class 2 thành class 1 ở sequence_01, tác động 15 hộp nhãn.

| Dòng | Thao tác | Số điểm LiDAR trong hộp | Kích thước hộp nhãn trung vị (dài × rộng × cao) |
| --- | --- | --- | --- |
| 1 | `set_class` 2 → 1, 10 hộp | Trung vị 139,5; nhỏ nhất 30; 10/10 frame có từ 8 điểm | 4,19 × 1,80 × 1,47 m |
| 2 | `set_class` 2 → 1, 5 hộp | Trung vị 58; nhỏ nhất 19; 5/5 frame có từ 8 điểm | 4,44 × 1,69 × 1,58 m |

- **Căn cứ chính là kích thước.** Trung vị các track tham chiếu là 4,43 × 1,78 × 1,57 m ở class 1 và 6,03 × 2,36 × 2,58 m ở class 2. Cả hai track đều gần class 1 hơn. Với mỗi track, 15/15 track có kích thước gần nhất đều thuộc class 1.
- **Dấu hiệu phụ:** v1 và v2 cùng dự đoán class 1 ở mọi lượt khớp (9/10 hộp của dòng 1, 5/5 hộp của dòng 2). Nhóm không dùng riêng dấu hiệu này để sửa nhãn.
- **Giới hạn:** kích thước lấy từ hộp nhãn. Số điểm cho thấy hộp có vật thật, nhưng nhóm chưa đo kích thước trực tiếp từ đám mây điểm.

Còn 5/7 episode LBL trong mẫu chưa sửa: 2 sai class, 1 `fp`, 1 `id`, 1 `miss`. Mọi số trong báo cáo đo trên nhãn gốc. Hai thao tác này không làm đổi recall gộp vì cách khớp không xét class. Chất lượng nhãn khôi phục: chờ coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL | Recall class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), chiếm 210/245 hộp mất. | Đội mô hình so dữ liệu huấn luyện, cấu hình và ngưỡng điểm tin cậy của class 5 giữa v1 và v2, rồi xem các hộp class 5 mà v1 khớp còn v2 trượt. | Cao |
| 2 | MDL | IDSW tăng từ 49 lên 94, tăng ở cả 5 sequence. Trong mẫu, 13/17 episode đổi ID được gán MDL. | Đội mô hình kiểm phần giữ ID của v2 so với v1, đặt ngưỡng IDSW trước khi phát hành. | Cao |
| 3 | PRC | 6/6 episode PRC của mẫu nằm ở sequence_03, nơi recall thấp nhất ở cả hai bản: 75,2% (869/1155) và 71,4% (825/1155). | Đội dữ liệu kiểm đồng bộ frame ở sequence_03, rồi đo lại cả hai bản. | Vừa |
| 4 | LBL | 7/40 episode do nhãn, trong đó 4 là sai class. Hai track ghi class 2 nhưng có kích thước gần class 1, 15/15 track gần nhất về kích thước đều là class 1. | Đội gán nhãn so kích thước từng track với trung vị của class để tìm thêm nhãn sai, rồi xác nhận bằng điểm LiDAR trước khi sửa. | Vừa |

## Recall có trọng số theo class

| Class nhãn | Trọng số | Số hộp nhãn | v1 khớp | v2 khớp |
| --- | --- | --- | --- | --- |
| 1 | 1 | 4597 | 3808 | 3787 |
| 2 | 1 | 222 | 202 | 202 |
| 3 | 1 | 155 | 125 | 125 |
| 4 | 2 | 1320 | 1107 | 1093 |
| 5 | 2 | 522 | 441 | 231 |

Lý do chọn trọng số: hộp nhãn class 4 và 5 nhỏ nhất (trung vị 2,3 × 0,8 × 1,4 m và 0,8 × 0,8 × 1,7 m), phù hợp với xe hai bánh và người đi bộ, nên bỏ sót chúng nguy hiểm hơn. Loại vật này nhóm suy từ kích thước. Giá trị 2 và 1 theo ví dụ trong hướng dẫn lab. Cùng bộ trọng số được dùng cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% |
| v2 | 6762 | 8658 | 78,1% |

Recall có trọng số giảm 5,4 điểm, so với 3,6 điểm của recall thường, vì phần giảm dồn vào class 5. IDSW báo riêng: v1 49 lần, v2 94 lần đổi ID.

## Quyết định: Rework — điều kiện: v2 đạt recall gộp ≥ 83,4%, recall class 5 ≥ 84,5% và IDSW ≤ 49 theo cùng giao thức

Chi tiết trong `ket-qua/decision.md`.
