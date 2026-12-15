# Tái lập số liệu — Nhóm <tên>

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

## Gộp 5 sequence
 
| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0,0 điểm % | 5683 / 6816 | Khớp số công bố. Đo đúng giao thức: BEV IoU ≥ 0,3, gộp tử số và mẫu số của 5 sequence rồi mới chia. |
| Recall | v2 | 79,8% | 79,8% | 0,0 điểm % | 5438 / 6816 | Khớp số công bố, cùng giao thức. Recall giảm 3,6 điểm % so với v1 (TP giảm 245 trên cùng 6816 hộp nhãn). |
| Precision | v1 | 96,8% | 96,8% | 0,0 điểm % | 5683 / 5869 | Khớp số công bố, cùng giao thức. |
| Precision | v2 | 95,9% | 95,9% | 0,0 điểm % | 5438 / 5673 | Khớp số công bố, cùng giao thức. Precision giảm 0,9 điểm % so với v1. |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện | Khớp. Số đếm sự kiện đổi ID, cộng 5 sequence: 18 + 0 + 12 + 10 + 9. Chạy mặc định, không dùng `--consecutive-idsw`. |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện | Khớp. 25 + 11 + 22 + 20 + 16. IDSW tăng 45 sự kiện (gần gấp đôi) so với v1. |
| Frag | v1 | 207 | 207 | 0 | 207 sự kiện | Khớp. Số đếm sự kiện đứt đoạn track, cộng 5 sequence: 57 + 26 + 33 + 50 + 41. |
| Frag | v2 | 225 | 225 | 0 | 225 sự kiện | Khớp. 62 + 32 + 34 + 54 + 43. Frag tăng 18 sự kiện so với v1. |
 
Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện, ghi số đếm và cách đếm vào cột bằng chứng.
 
## Theo sequence (v1)
 
| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |
 
## Theo sequence (v2)
 
| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |
## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (mặc định của `evalkit`, trùng giao thức đội mô hình công bố).
- Cách khớp: tham lam, cặp IoU cao nhất khớp trước.
- Có xét class không: Không.
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia (không lấy trung bình các tỉ lệ theo sequence).
- Nếu có số không khớp công bố: không có số nào lệch, nên chưa cần đổi `--iou` hay `--consecutive-idsw`.