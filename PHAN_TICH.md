Phân tích lỗi: điểm thưởng chuỗi ngày điểm danh

1. Ba câu hỏi kiểm tra cho streak_points của mã hiện tại
Câu 1: Trường hợp cơ sở trả đúng chưa? Sai ở dòng if n == 1: return 0 vì chuỗi 1 ngày phải được 100 điểm, đồng thời bỏ sót đầu vào hợp lệ nhỏ nhất là n = 0.
Câu 2: Phần ghép đúng chưa? Sai ở dòng return streak_points với n trừ 1 cộng n vì chỉ cộng n thay vì cộng 100 nhân n theo quy định.
Câu 3: Mỗi lần gọi có tiến về cơ sở không? Đúng với n từ 1 trở lên vì n giảm dần 1 mỗi bước, nhưng sai với n = 0 vì n giảm xuống âm 1, âm 2 và không bao giờ gặp n == 1.

2. Chạy tay streak_points với 3 ở mã hiện tại
Lời gọi với 3 gọi tiếp với 2 rồi cộng 3.
Lời gọi với 2 gọi tiếp với 1 rồi cộng 2.
Lời gọi với 1 gặp điều kiện dừng n == 1 nên trả về 0.
Quay lên: lời gọi với 2 trả về 0 + 2 = 2; lời gọi với 3 trả về 2 + 3 = 5.
Kết quả ra 5 vì ngày 1 trả về 0 điểm và các ngày sau chỉ cộng 2, 3 thay vì 100, 200, 300.

3. Với n = 0 và cách sửa trường hợp cơ sở
Khi gọi với 0, điều kiện n == 1 sai nên lời gọi tiếp theo là với âm 1, rồi âm 2, âm 3...
Vì n ngày càng giảm xa 1 nên không bao giờ gặp trường hợp cơ sở và gây lỗi RecursionError.
Sửa trường hợp cơ sở thành if n <= 0: return 0.

4. Phần ghép đúng
Quy định mỗi ngày thứ n được 100 nhân n điểm, nên phần ghép cũ cộng n là thiếu hệ số 100.
Viết lại phần ghép: cộng thêm 100 nhân n vào kết quả của bài toán n trừ 1.

5. Ba câu hỏi kiểm tra cho count_digits
Câu 1: Cơ sở trả đúng chưa? Sai ở dòng if n < 10: return 0 vì số có một chữ số phải trả về 1.
Câu 2: Phần ghép đúng chưa? Đúng vì bỏ chữ số cuối bằng phép chia nguyên cho 10 thì số chữ số giảm 1, nên lấy 1 cộng kết quả của phần còn lại.
Câu 3: Có tiến về cơ sở không? Đúng với số nguyên dương vì chia nguyên cho 10 liên tục làm giá trị nhỏ dần và chắc chắn nhỏ hơn 10.
Số có một chữ số phải trả về 1.

6. Số lần gọi đệ quy và Big-O
Với chuỗi n ngày, sau lời gọi ban đầu với n, hàm gọi đệ quy tiếp n lần để giảm từ n về 0, tổng cộng thực hiện n + 1 lần gọi hàm.
Big-O thời gian là O n.

7. Bộ dữ liệu thử
Hàm streak_points:
Đầu vào 0: mong đợi 0, kết quả sau sửa là 0.
Đầu vào 1: mong đợi 100, kết quả sau sửa là 100.
Đầu vào 7: mong đợi 2800, kết quả sau sửa là 2800.
Hàm count_digits:
Đầu vào 1: mong đợi 1, kết quả sau sửa là 1.
Đầu vào 7: mong đợi 1, kết quả sau sửa là 1.
Đầu vào 45000: mong đợi 5, kết quả sau sửa là 5.
