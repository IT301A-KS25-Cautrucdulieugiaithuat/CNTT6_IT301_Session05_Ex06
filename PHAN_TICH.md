# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trạng thái ban đầu trước khi gọi insert(1, "Chợ Lớn"): _size = 3, _capacity = 4, _data = ['Đón khách', 'Bến Thành', 'Sân bay', None].

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 1 | _data[2] = _data[1] | ['Đón khách', 'Bến Thành', 'Bến Thành', None] |
| j = 2 | _data[3] = _data[2] | ['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành'] |

Vòng làm mất "Sân bay": **Vòng đầu tiên (j = 1)** làm mất "Sân bay" vì lệnh _data[2] = _data[1] ghi đè "Bến Thành" trực tiếp lên vị trí của "Sân bay" trước khi phần tử này kịp được dịch sang phải.

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng lặp dịch đúng chiều cần duyệt ngược từ cuối mảng (_size) về tới index + 1:

    for j in range(self._size, index, -1):
        self._data[j] = self._data[j - 1]
        self.moves += 1

Chạy tay lại với _data = ['Đón khách', 'Bến Thành', 'Sân bay', None], index = 1:

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 3 | _data[3] = _data[2] | ['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay'] |
| j = 2 | _data[2] = _data[1] | ['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay'] |

Sau khi kết thúc vòng lặp, gán _data[1] = 'Chợ Lớn' thu được ['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']. Tổng số lần dịch (moves) là **2**.

## 3. Vì sao lần chèn thứ hai báo IndexError

* Ở lần chèn thứ nhất (insert(1, "Chợ Lớn")), _size tăng từ 3 lên 4, bằng đúng _capacity = 4. Mảng lưu trữ _data lúc này đã đầy hoàn toàn (chỉ số hợp lệ từ 0 đến 3).
* Ở lần chèn thứ hai (insert(-1, "Quận 3")), phương thức insert không kiểm tra điều kiện đầy để gọi _resize(2 * self._capacity) trước khi dịch.
* Bên cạnh đó, mã cũ không chuẩn hóa index = -1, khiến vòng lặp range(-1, 4) chạy tới j = 3 và thực hiện lệnh _data[4] = _data[3]. Do _capacity = 4 chỉ có tối đa chỉ số 3, truy cập _data[4] gây ra ngoại lệ IndexError: list assignment index out of range.

## 4. Chỉ số âm

* **Mã hiện tại:** Chỉ kiểm tra if index > self._size: index = self._size, hoàn toàn bỏ qua trường hợp index < 0. Khi truyền index = -1, biến index giữ nguyên giá trị -1, làm vòng lặp range(-1, self._size) dịch sai vùng nhớ và gán _data[-1] = value (ghi đè vào phần tử cuối của mảng vật lý thay vì chèn trước điểm cuối).
* **Theo đặc tả:**
  * Khi index = -1 (với lộ trình đang có _size = 4 điểm): index được cộng thêm _size thành -1 + 4 = 3 (chèn ngay trước điểm cuối cùng).
  * Khi index = -99: sau khi cộng _size (-99 + 4 = -95), giá trị vẫn nhỏ hơn 0 nên được ép về 0 (chèn vào đầu lộ trình).

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình đang có 6 điểm (len = 6):

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len | 0 |

* **Độ phức tạp thời gian (Big-O):**
  * **Trường hợp xấu nhất:** $O(n)$ — xảy ra khi chèn vào đầu danh sách (index = 0), phải dịch toàn bộ $n$ phần tử sang phải (hoặc khi mảng đầy và phải gọi _resize sao chép $n$ phần tử).
  * **Trường hợp tốt nhất:** $O(1)$ — xảy ra khi chèn vào cuối danh sách (index = len) và vùng lưu trữ chưa đầy, không cần dịch phần tử nào.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng [], gọi insert(0, "A") | ['A'], len = 1 | Đạt (['A'], len = 1) |
| Lộ trình đầy ['A', 'B'] (_capacity = 2), gọi insert(0, "X") | ['X', 'A', 'B'], _capacity = 4 | Đạt (['X', 'A', 'B'], _capacity = 4) |
| Lộ trình ['A', 'B', 'C'], gọi insert(-1, "X") và insert(-99, "Y") | ['Y', 'A', 'B', 'X', 'C'] | Đạt (['Y', 'A', 'B', 'X', 'C']) |
| Lộ trình ['A', 'B'], gọi insert(99, "Z") | ['A', 'B', 'Z'], moves = 0 | Đạt (['A', 'B', 'Z'], moves = 0) |