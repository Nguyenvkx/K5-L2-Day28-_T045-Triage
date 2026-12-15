# Báo cáo cá nhân · Day 28

- MSSV: 2A202603113
- Họ và tên: Huỳnh Nhật Quang
- Mã nhóm và vai trò: T045 · P4 Trưởng báo cáo (cùng Võ Khắc Xuân Nguyên kiêm P5 Điều phối)

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T1 | Thống nhất vai trò và mã nhóm T045 với cả nhóm | `TEAM.md` |
| T6 | Tổng hợp báo cáo nhóm từ `metrics_repro.md`, `slices.md`, `triage.json` và `fixes.csv`: kết luận ngắn, bảng lát giải thích 245 hộp khớp bị mất, bảng phân bổ nguyên nhân trong mẫu 40 episode, căn cứ sửa nhãn, 4 phát hiện có nguyên nhân – bằng chứng – khuyến nghị | `report/team/group_report.md` |
| T6 | Tính recall có trọng số theo class (class 4–5 trọng số 2, class 1–3 trọng số 1), dùng cùng bộ trọng số cho v1 và v2, ghi tử số và mẫu số, báo IDSW riêng | `report/team/group_report.md` (mục Recall có trọng số theo class) |
| T6 | Soạn quyết định Rework cho v2 với ba điều kiện đo lại, Hold cho 5 bộ nhãn kèm việc cần làm, phần trả lời kết luận của đội mô hình và giới hạn | `ket-qua/decision.md` |
| T6 | Dựng 5 slide trình bày, mỗi slide ghi nguồn số liệu, không dùng ảnh chụp BEV hay bản đồ nhiệt | `ket-qua/present.pdf` |
| T7 | Trình bày và trả lời chất vấn | `ket-qua/present.pdf` |

## Kiểm chứng và điều đã học

Dùng số liệu tổng hợp, không ghi số liệu từng hộp.

- **Kết quả đã kiểm:** mọi số trong báo cáo nhóm, `decision.md` và slide có khớp với tệp nguồn của P1, P2, P3 không, và recall có trọng số có tính đúng không.
- **Cách kiểm:**
  - Recall có trọng số tính lại tay từ bảng class trong `slices.md`. v1: 3808 + 202 + 125 + 2 × 1107 + 2 × 441 = 7231 trên 4597 + 222 + 155 + 2 × 1320 + 2 × 522 = 8658, ra 83,5%. v2: 3787 + 202 + 125 + 2 × 1093 + 2 × 231 = 6762/8658, ra 78,1%. Mức giảm 5,4 điểm, lớn hơn 3,6 điểm của recall thường.
  - Đếm lại `triage.json`: 40/40 episode, MDL 19, SNS 8, LBL 7, PRC 6, khớp bảng nguyên nhân và slide 4. Theo sequence: sequence_01 có 3/10 LBL, sequence_02 có 1 episode (MDL), sequence_03 có 6/15 PRC và 1/15 LBL, sequence_04 có 1/5 LBL, sequence_05 có 2/9 LBL, khớp từng dòng Hold trong `decision.md`.
  - Episode `id` trong mẫu: 17 episode, trong đó 13 MDL, 3 SNS, 1 LBL. Số 13/17 ở phát hiện 2 khớp, và cho thấy nhóm không gán hàng loạt mọi `id` là MDL.
  - Ba điều kiện của quyết định lấy thẳng từ số v1 trong `metrics_repro.md` và `slices.md`: recall gộp 83,4% (5683/6816), recall class 5 84,5% (441/522), IDSW 49.
- **Điều đã học từ kết quả:** cùng một mức giảm, cách cân trọng số làm đổi độ lớn của vấn đề: recall thường giảm 3,6 điểm, recall có trọng số giảm 5,4 điểm, vì 210/245 hộp mất (86%) dồn vào class 5. Báo cáo chỉ nêu một chỉ số gộp sẽ làm nhẹ đi đúng phần nguy hiểm nhất. Điều thứ hai là phải tách số mô tả mẫu khỏi số dùng để quy trách nhiệm. Mẫu 40 episode lấy từ v2 và ưu tiên một số loại lỗi, nên tỉ lệ 19/40 MDL không được dùng để chia 3,6 điểm recall. Kết luận MDL dựa trên lát cắt: v1 khớp 441/522 hộp class 5 trên cùng bộ nhãn, và 243/245 hộp mất có từ 8 điểm LiDAR trở lên. Quyết định vì vậy viết thành điều kiện đo lại được, không phải nhận định chung.

## Sử dụng công cụ AI

Dùng Claude để tổng hợp nội dung hỗ trợ viết báo cáo nhóm, `decision.md` và báo cáo cá nhân này, chỉ trên số liệu tổng hợp đã có trong repo. Không tải gói dữ liệu, ảnh hay số liệu từng hộp lên công cụ AI. Cách kiểm lại: đối chiếu từng con số với `metrics_repro.md`, `slices.md`, `triage.json` và `fixes.csv`, và tính lại recall có trọng số như ở trên.
