# Báo cáo cá nhân · Day 28

- **MSSV** 2A202603281
- **Họ và tên** Nguyễn Viết Minh Hoàng
- **Nhóm** T045
- **Vai trò** P3 · Trưởng sửa nhãn

## Việc đã thực hiện

Ở chặng T4, em tổng hợp và đưa [mẫu 40 episode](../../ket-qua/sample40.json) cùng  lên repo nhóm. Trong 40 episode, nhóm xác định 7 trường hợp có khả năng do lỗi nhãn (LBL), trong đó có 4 trường hợp sai class.


## Kiểm chứng và điều đã học

Em đối chiếu hai dòng trong `fixes.csv` với [bảng căn cứ sửa nhãn](group_report.md#căn-cứ-sửa-nhãn). Cả 15/15 hộp đều có ít nhất 8 điểm LiDAR. Để kiểm tra việc đổi class, em so sánh kích thước trung vị của từng track với các track tham chiếu. Với mỗi track cần sửa, cả 15/15 track gần nhất về kích thước đều thuộc class 1. Kết quả này củng cố đề xuất đổi nhãn, dù nhóm chưa đo trực tiếp kích thước vật thể từ đám mây điểm.

Qua hai trường hợp này, em học được rằng số điểm LiDAR giúp đánh giá mức độ quan sát được vật thể, nhưng riêng số điểm chưa đủ để xác định class. Em cũng hiểu vì sao đổi class không làm tăng recall gộp trong bài này. Công cụ ghép hộp theo IoU trên mặt phẳng BEV và bỏ qua class, nên hai thao tác trên giữ nguyên số hộp khớp. Để đánh giá hiệu quả sửa nhãn, em cần đối chiếu class sau sửa với kết quả xác nhận của coach.
