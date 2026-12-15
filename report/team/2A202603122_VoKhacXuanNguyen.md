# Báo cáo cá nhân · Day 28

- MSSV: 2A202603122
- Họ và tên: Võ Khắc Xuân Nguyên
- Mã nhóm và vai trò: T045 · P5 Điều phối

## Việc đã thực hiện

Chỉ giữ những dòng đã thật sự làm.

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T1 | Điền tên nhóm, mã nhóm T045 và phân công | `TEAM.md` |
| T6 | Tổng hợp báo cáo nhóm, gồm recall có trọng số theo class | `report/team/group_report.md` |
| T6 | Kiểm tra quyết định và điều kiện cho v2 và 5 bộ nhãn | `ket-qua/decision.md` |
| T6 | Làm 5 slide trình bày | `ket-qua/present.pdf` |
| Cả buổi | Kiểm tệp nộp, gắn tag | Tag `fixes-d28`, `nop-d28` |

## Kiểm chứng và điều đã học

Dùng số liệu tổng hợp, không ghi số liệu từng hộp.

- **Kết quả đã kiểm:** hai thao tác đổi class 2 thành class 1 ở sequence_01 có căn cứ về kích thước hay không.
- **Cách kiểm:** so kích thước hộp nhãn trung vị của hai track với trung vị từng class. Class 1 là 4,43 × 1,78 × 1,57 m, class 2 là 6,03 × 2,36 × 2,58 m. Cả hai track gần class 1 hơn, và 15/15 track gần nhất theo kích thước của mỗi track đều thuộc class 1. Hai bản mô hình cũng dự đoán class 1 ở mọi lượt khớp.
- **Điều đã học từ kết quả:** việc v1 và v2 cùng khác nhãn chỉ gợi ý rằng nhãn có thể sai. Cần một phép đo độc lập với mô hình, ở đây là kích thước vật, mới đủ cơ sở để sửa.

## Sử dụng công cụ AI

Dùng Claude Code để dựng và soạn nháp báo cáo nhóm.
