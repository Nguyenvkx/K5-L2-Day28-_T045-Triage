# Báo cáo cá nhân · Day 28

- MSSV: 2A202603075
- Họ và tên: Nguyễn Xuân Khánh
- Mã nhóm và vai trò: T045 · P1 Trưởng đánh giá

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T2 | Chạy `evalkit` cho v1 và v2, đối chiếu recall, precision, IDSW, Frag gộp 5 sequence với số đội mô hình công bố, ghi tử số và mẫu số | `ket-qua/metrics_repro.md` |
| T3 | Cắt recall v1 và v2 theo khoảng cách dưới 10 m, class 1–5, số điểm LiDAR trong hộp nhãn, vị trí trong sequence (đầu, giữa, cuối) và gần khoảng đứt dữ liệu; so mức giảm của từng lát với mức giảm chung | `ket-qua/slices.md` |

## Kiểm chứng và điều đã học

Dùng số liệu tổng hợp, không ghi số liệu từng hộp.

- **Kết quả đã kiểm:** số nhóm tự đo có khớp số công bố không, và các lát cắt có cộng lại đúng tổng không.
- **Cách kiểm:** chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`. Recall gộp là 5683/6816 (83,4%) ở v1 và 5438/6816 (79,8%) ở v2, IDSW là 49 và 94, khớp thẻ báo cáo, chênh lệch 0. Với `slices.md`, mỗi nhóm lát chia hết tập hộp nhãn nên phải cộng ra đúng tổng. Class 1–5 cộng ra 6816 hộp nhãn, 5683 TP ở v1 và 5438 TP ở v2. Hai lát số điểm LiDAR (888 + 5928) và ba đoạn đầu, giữa, cuối sequence cũng cộng ra các tổng đó. Class 5 theo 5 sequence cộng ra 441/522 ở v1 và 231/522 ở v2.
- **Điều đã học từ kết quả:** recall gộp giảm 3,6 điểm % nhưng 210 trên 245 TP mất (86%) thuộc class 5, lát chỉ chiếm 522 trên 6816 hộp nhãn. Khi bỏ class 5, recall gộp giảm 0,6 điểm %. Một chỉ số gộp che mất lát gây ra phần lớn suy giảm. Ngược lại, lát dưới 8 điểm LiDAR có recall khoảng 8% ở cả hai bản (73/888 và 71/888), nên recall thấp ở lát đó không phải do v2. Vì matching không xét class, recall class 5 thấp ở v2 chỉ cho biết v2 thiếu dự đoán khớp. Số đo chưa nói được nguyên nhân là MDL, LBL, SNS hay PRC, nên phần này chuyển sang T4. Chưa đo số track cùng lỗi trong cùng frame và các dải khoảng cách ngoài 0–10 m.

## Sử dụng công cụ AI

Dùng Claude để soạn nháp bảng trong `metrics_repro.md` và `slices.md` và gợi ý đoạn Python cắt lát theo ví dụ mục 5. Các số do lệnh chạy trên máy cá nhân cho ra. Kết quả lệnh dán vào chat chỉ là số tổng hợp. Cách kiểm lại gợi ý: đối chiếu số của `evalkit` với thẻ báo cáo, và cộng các lát cùng nhóm so với tổng như ở trên.
