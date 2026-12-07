# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 1 | _data[2] = _data[1] | ["Đón khách", "Bến Thành", "Bến Thành", None] |
| j = 2 | _data[3] = _data[2] | ["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"] |

Vòng làm mất "Sân bay": Vòng j = 1, vì _data[2] (đang giữ "Sân bay") bị ghi đè bởi _data[1] ("Bến Thành"), sau đó vòng j = 2 lại chép tiếp "Bến Thành" sang _data[3], rồi gán "Chợ Lớn" vào _data[1] tạo ra ["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"].

## 2. Vòng dịch đúng chiều; chạy tay lại
Vòng dịch phải đi ngược từ cuối về (j từ _size xuống index + 1, gán _data[j] = _data[j - 1]). Với _size = 3, _data = ["Đón khách", "Bến Thành", "Sân bay", None], chèn "Chợ Lớn" vào index = 1:

- j = 3: _data[3] = _data[2] -> ["Đón khách", "Bến Thành", "Sân bay", "Sân bay"] (moves = 1)
- j = 2: _data[2] = _data[1] -> ["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"] (moves = 2)
- Gán _data[1] = "Chợ Lớn" và _size = 4 -> ["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"].

Số lần dịch tham chiếu: 2 lần (moves = 2).

## 3. Vì sao lần chèn thứ hai báo IndexError
Sau lần chèn đầu ("Chợ Lớn"), _size = 4 và _capacity = 4 (mảng đã đầy hẳn). Khi gọi lần chèn thứ hai insert(-1, "Quận 3"), mã cũ không kiểm tra _size == _capacity để gọi _resize(2  _capacity), nên khi vòng lặp dịch chạy tới j = 3 và thực hiện gán _data[j + 1] = _data[j] (tức _data[4] = _data[3]), chỉ số 4 vượt khỏi độ dài 4 của list _data và gây IndexError. Lúc đó _capacity = 4 và _size = 4.

## 4. Chỉ số âm
Mã hiện tại không xử lý chỉ số âm (chỉ có if index > self._size: index = self._size), nên index = -1 giữ nguyên là -1, khiến vòng range(-1, ...) không dịch đúng và gán nhầm vào _data[-1].

Theo đặc tả giống list.insert:
- index = -1 tương ứng chèn ngay trước phần tử cuối, tức chỉ số dương self._size - 1 (ví dụ _size = 4 thì -1 thành 3).
- index = -99 (nhỏ hơn -self._size) được kẹp về 0 để chèn vào đầu lộ trình.
## 5. Số tham chiếu phải dịch; Big-O

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len | 0 |
- Trường hợp xấu nhất: chèn vào đầu (index = 0 hoặc index < -len), phải dịch toàn bộ n phần tử sang phải -> $O(n)$.
- Trường hợp tốt nhất: chèn vào cuối (index >= len), không phải dịch phần tử nào (0 lần dịch) -> $O(1)$ (nếu không cần mở rộng vùng nhớ).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng, insert(0, "A") | ["A"], len == 1, moves == 0 | Đạt (["A"], len == 1, moves == 0) |
| Chèn khi đầy (_size == _capacity), insert(0, "Y") | _resize gấp đôi _capacity, chèn đúng vào đầu, không mất phần tử | Đạt (_capacity tăng gấp đôi, chèn đúng thứ tự) |
| Chỉ số âm (insert(-1, "X") trên 3 điểm; insert(-99, "Y")) | -1 chèn trước điểm cuối; -99 chèn đầu | Đạt (["A", "B", "X", "C"] và chèn "Y" vào đầu) |
| Chỉ số vượt (insert(99, "Z")) | Kẹp về cuối lộ trình (len), moves == 0 | Đạt (thêm "Z" vào cuối, không báo lỗi) |
