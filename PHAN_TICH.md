# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không nhập | Danh sách hóa đơn, tổng điểm và hạng | Lịch sử rỗng: Chưa có hóa đơn nào. |
| 2. Thêm hóa đơn | Số tiền (str) | Đã thêm hóa đơn <tiền>. Điểm mới: <p>. | Ngoài 1.000-5.000.000 hoặc không phải số nguyên: Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000 |
| 3. Đếm hóa đơn lớn | Ngưỡng (str) | Có <k> hóa đơn từ <ngưỡng> trở lên. | Không phải số nguyên dương: Lỗi: Ngưỡng phải là số nguyên dương |
| 4. Hóa đơn lớn nhất | Không nhập | Hóa đơn lớn nhất: <tiền> | Lịch sử rỗng: Chưa có hóa đơn nào. |
| 5. Thoát | Không nhập | Cảm ơn quý khách. Hẹn gặp lại! | Menu sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo danh sách hóa đơn mẫu từ make_bills().
2. Lặp vô hạn: hiện menu chính, đọc lựa chọn 1-5 từ người dùng.
3. Gọi hàm xử lý tương ứng với từng lựa chọn (xem lịch sử, thêm hóa đơn, đếm theo ngưỡng, tìm lớn nhất hoặc thoát).
4. Nếu nhập dữ liệu hoặc menu sai thì in thông báo lỗi rồi quay lại menu, không dừng chương trình.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | bills rỗng trả về 0 | (bills[0] // 10000) + total_points(bills[1:]) | Mỗi lần gọi bỏ đi 1 phần tử đầu nên danh sách ngắn dần tới rỗng |
| count_big | bills rỗng trả về 0 | Cộng 1 nếu bills[0] >= threshold rồi gọi count_big(bills[1:], threshold) | Danh sách giảm 1 phần tử sau mỗi lần gọi tới khi rỗng |
| largest | Rỗng trả None; có 1 phần tử trả bills[0] | Tìm max phần còn lại bằng largest(bills[1:]) rồi so với bills[0] | Danh sách ngắn dần về độ dài 1 hoặc 0 |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

    total_points([45000, 120000, 59000])
    = 4 + total_points([120000, 59000])
    = 4 + 12 + total_points([59000])
    = 4 + 12 + 5 + total_points([])
    = 4 + 12 + 5 + 0 = 21

## 4. Hội viên có 5.000 hóa đơn

Chương trình sẽ báo lỗi RecursionError vì mỗi lần đệ quy tách 1 phần tử cần 1 tầng call stack, 5.000 hóa đơn cần hơn 5.000 tầng trong khi Python mặc định chỉ cho phép khoảng 1.000 tầng.
