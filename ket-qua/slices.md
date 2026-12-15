# Cắt lát — Nhóm T045


Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số, ví dụ `71,2% (412/579)`. Lát có mẫu số dưới 30 thì ghi rõ là ít mẫu. Dùng cùng điều kiện lọc hộp nhãn cho v1 và v2. Một hộp được tính vào tử số khi `lab_match >= 0`. Xem ví dụ ở mục 5 của `docs/lab-day28.html`.

Toàn bộ (BEV IoU ≥ 0,3, gộp 5 sequence): recall v1 83,4% (5683/6816), v2 79,8% (5438/6816), giảm 3,6 điểm %, mất 245 TP. Không lát nào có mẫu số dưới 30.

Cách đo: đoạn Python theo ví dụ mục 5, dùng chung tập hộp nhãn cho v1 và v2, cộng tử số và mẫu số của 5 sequence rồi mới chia. Cột “TP mất” là tử số v1 trừ tử số v2 trong lát, kèm phần trăm so với tổng mất 245 TP. Các lát cùng nhóm (class, số điểm, đầu/giữa/cuối) chia hết 6816 hộp nhãn nên TP mất cộng lại bằng 245. Các nhóm khác nhau chồng lên nhau.

| Nhóm | Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Đổi (điểm %, v2−v1) | TP mất v1→v2 (% tổng mất) | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Khoảng cách | 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego, `hypot(x, y) < 10` | 92,3% (492/533) | 91,2% (486/533) | −1,1 | 6 (2%) | Gần như không đổi, không giải thích được mức giảm chung. Các dải xa hơn chưa đo. |
| Class | Class 5 | `cls == 5` | 84,5% (441/522) | 44,3% (231/522) | −40,2 | 210 (86%) | Giảm mạnh nhất, chiếm 210 trên 245 TP mất dù chỉ có 522 trên 6816 hộp nhãn. |
| Class | Class 1 | `cls == 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 | 21 (9%) | Giảm nhẹ. |
| Class | Class 2 | `cls == 2` | 91,0% (202/222) | 91,0% (202/222) | 0,0 | 0 (0%) | Không đổi. |
| Class | Class 3 | `cls == 3` | 80,6% (125/155) | 80,6% (125/155) | 0,0 | 0 (0%) | Không đổi. |
| Class | Class 4 | `cls == 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 | 14 (6%) | Giảm nhẹ. |
| Số điểm LiDAR | < 8 điểm | `n_points < 8`, `src=label` của `support.csv`, ghép theo frame và ID nhãn | 8,2% (73/888) | 8,0% (71/888) | −0,2 | 2 (1%) | Recall rất thấp ở cả hai bản (khoảng 8%), gần như không đổi. |
| Số điểm LiDAR | ≥ 8 điểm | `n_points >= 8` | 94,6% (5610/5928) | 90,5% (5367/5928) | −4,1 | 243 (99%) | Gần như toàn bộ phần giảm nằm ở đây. |
| Vị trí | Đầu sequence | `frame < n/3` | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 | 117 (48%) | Giảm nhiều nhất trong ba đoạn. |
| Vị trí | Giữa sequence | `n/3 ≤ frame < 2n/3` | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 | 86 (35%) | Giảm gần bằng đoạn đầu. |
| Vị trí | Cuối sequence | `frame ≥ 2n/3` | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 | 42 (17%) | Recall thấp nhất ở cả hai bản, giảm ít nhất. |
| Vị trí | Gần khoảng đứt dữ liệu | trong vòng 2 frame mỗi phía của khoảng đứt (đứt giữa g−1 và g thì lấy frame g−2 đến g+1) | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 | 45 (18%) | Recall cao hơn phần còn lại ở cả hai bản. |
| Vị trí | Xa khoảng đứt (suy ra) | phần còn lại của tập hộp nhãn, lấy toàn bộ trừ lát gần khoảng đứt | 82,2% (4715/5739) | 78,7% (4515/5739) | −3,5 | 200 (82%) | Số suy ra bằng phép trừ, không đo riêng. |

## Class 5 theo từng sequence

| Sequence | Recall v1 (a/b) | Recall v2 (a/b) | Đổi (điểm %) |
| --- | --- | --- | --- |
| sequence_01 | 87,4% (132/151) | 39,1% (59/151) | −48,3 |
| sequence_02 | 88,9% (96/108) | 41,7% (45/108) | −47,2 |
| sequence_03 | 74,5% (70/94) | 36,2% (34/94) | −38,3 |
| sequence_04 | 80,8% (59/73) | 38,4% (28/73) | −42,5 |
| sequence_05 | 87,5% (84/96) | 67,7% (65/96) | −19,8 |

Recall gộp khi bỏ class 5: v1 83,3% (5242/6294), v2 82,7% (5207/6294), giảm 0,6 điểm % (số suy ra bằng phép trừ).

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5.** Recall giảm từ 84,5% (441/522) xuống 44,3% (231/522), tức 40,2 điểm %. Lát này mất 210 trên tổng 245 TP (86%). Khi bỏ class 5, recall gộp chỉ giảm 0,6 điểm % so với 3,6 điểm % của toàn bộ. Lát này làm thay đổi bức tranh chung. Class 5 giảm ở cả 5 sequence (từ 19,8 đến 48,3 điểm %), mức giảm ít nhất ở sequence_05.

Các lát không làm thay đổi bức tranh chung: class 2 và 3 (không đổi), class 1 và 4 (giảm nhẹ), khoảng cách 0–10 m, và lát dưới 8 điểm LiDAR (mất 2 TP).

Giới hạn: matching không xét class, nên recall class 5 thấp ở v2 nghĩa là v2 không có hộp dự đoán nào khớp (IoU ≥ 0,3) với nhiều hộp nhãn class 5. Số đo hiện tại chưa nói được nguyên nhân là MDL, LBL, SNS hay PRC.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

**Dưới 8 điểm LiDAR.** Recall 8,2% (73/888) ở v1 và 8,0% (71/888) ở v2, trong khi recall chung là 83,4% và 79,8%. Cả hai bản đều bỏ sót phần lớn 888 hộp nhãn này, và hai bản gần như giống nhau, nên lát này không phải nơi v2 kém đi. Điều này phù hợp với giả thuyết cảm biến (SNS: hộp quá ít điểm), nhưng cũng phù hợp với giả thuyết nhãn (LBL: hộp nhãn không có vật thật). Cần đo thêm: tách hộp có 0 điểm với 1–7 điểm, và xem khoảng cách của các hộp này.

**Cuối sequence.** Recall 76,9% (1448/1884) ở v1 và 74,6% (1406/1884) ở v2, thấp hơn đầu và giữa sequence ở cả hai bản. Nguyên nhân chưa rõ, cần đo thêm (ví dụ cuối sequence có nhiều hộp xa hoặc ít điểm hơn không).

## Phân tích theo thời gian

- Phần giảm không dồn vào một đoạn: đầu sequence mất 117 TP (48%), giữa mất 86 (35%), cuối mất 42 (17%). Giữa và đầu giảm gần bằng nhau (−4,2 và −4,0 điểm %), cuối giảm ít hơn (−2,2).
- Gần khoảng đứt dữ liệu, recall cao hơn phần còn lại ở cả hai bản (v1 89,9% so với 82,2%; v2 85,7% so với 78,7%). Lát này chỉ chiếm 45 trên 245 TP mất. Số đo này không ủng hộ giả thuyết khoảng đứt gây ra phần lớn mức giảm.
- Chưa đo: số track cùng lỗi trong cùng các frame, recall theo từng cửa sổ frame và các dải khoảng cách ngoài 0–10 m. Nên chưa trả lời được câu hỏi có đoạn nào nhiều track cùng lỗi hay không.