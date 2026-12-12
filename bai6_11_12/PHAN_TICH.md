# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi chèn `"Chợ Lớn"` vào chỉ số `1`, lộ trình có 3 điểm (`_size = 3`, `_capacity = 4`) với `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`. Vòng lặp `for j in range(1, 3)` chạy theo chiều tăng dần như sau:

| Vòng (j) | Lệnh gán                        | \_data sau vòng                                        |
| -------- | ------------------------------- | ------------------------------------------------------ |
| 1        | `self._data[2] = self._data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', None]`        |
| 2        | `self._data[3] = self._data[2]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']` |

Sau vòng lặp, lệnh `self._data[1] = "Chợ Lớn"` ghi đè vào ô `1` tạo ra `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']`.

Vòng làm mất "Sân bay": **Vòng `j = 1`**. Lệnh `self._data[2] = self._data[1]` đã chép `"Bến Thành"` đè trực tiếp lên ô số `2` (nơi đang lưu `"Sân bay"`) trước khi `"Sân bay"` kịp được dịch sang ô số `3`.

## 2. Vòng dịch đúng chiều; chạy tay lại

Để không ghi đè phần tử chưa kịp dịch, vòng lặp phải đi ngược từ cuối về vị trí `index`:

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay lại với `index = 1`, `_size = 3` và `_data` ban đầu là `['Đón khách', 'Bến Thành', 'Sân bay', None]`:

- Vòng `j = 3`: gán `self._data[3] = self._data[2]`, `_data` thành `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']` (dịch lần 1).
- Vòng `j = 2`: gán `self._data[2] = self._data[1]`, `_data` thành `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']` (dịch lần 2).
- Sau vòng lặp, gán `self._data[1] = "Chợ Lớn"` và tăng `_size` lên `4`, kết quả là `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`.
- Tổng số lần dịch là **2 lần**, không mất điểm nào.

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn đầu tiên (`route.insert(1, "Chợ Lớn")`), lộ trình có **`_size = 4`** và **`_capacity = 4`**, nghĩa là vùng lưu trữ `_data` chỉ có 4 ô (chỉ số từ `0` đến `3`) và đã đầy hoàn toàn.

Đến lần chèn thứ hai (`route.insert(-1, "Quận 3")`), hàm `insert` trong mã hiện tại không kiểm tra đầy để gọi `_resize` mở rộng vùng nhớ. Khi vòng dịch chạy đến `j = 3`, lệnh `self._data[j + 1] = self._data[j]` cố ghi vào `self._data[4]` (vượt quá chỉ số lớn nhất là `3`), nên Python báo lỗi `IndexError: list assignment index out of range`.

## 4. Chỉ số âm

- **Mã hiện tại xử lý `index = -1`:** Mã hiện tại không chuyển đổi chỉ số âm nên giữ nguyên `index = -1` và cho vòng lặp chạy `range(-1, 4)`. Ngay ở vòng đầu `j = -1`, lệnh `self._data[0] = self._data[-1]` đã lấy phần tử cuối ghi đè lên phần tử đầu tiên, làm sai lệch hoàn toàn dữ liệu trước khi gây ra `IndexError` ở cuối vòng lặp.
- **Theo đặc tả với `index = -1`:** Khi chỉ số âm, ta cộng thêm `_size`. Với lộ trình đang có 4 điểm (`_size = 4`), `index = -1` được đổi thành `4 + (-1) = 3`, tức là chèn `"Quận 3"` vào chỉ số `3` (ngay trước điểm cuối `"Sân bay"`).
- **Theo đặc tả với `index = -99`:** Sau khi cộng thêm `_size` (ví dụ `4 + (-99) = -95`), chỉ số vẫn nhỏ hơn `0` (nhỏ hơn `-len`). Theo đặc tả giống `list.insert`, ta kẹp chỉ số về **`0`** để chèn phần tử mới vào ngay đầu lộ trình.

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình 6 điểm (`len = 6`), chèn vào vị trí `i` cần dịch `6 - i` tham chiếu sang phải:

| Chèn vào | Số tham chiếu dịch |
| -------- | ------------------ |
| 0        | 6                  |
| 2        | 4                  |
| len      | 0                  |

- **Trường hợp xấu nhất:** Chèn vào đầu lộ trình (`index = 0`), phải dịch toàn bộ `n` phần tử hiện có sang phải (và có thể mở rộng mảng chép thêm `n` phần tử), độ phức tạp là **`O(n)`**.
- **Trường hợp tốt nhất:** Chèn vào cuối lộ trình (`index = len`) khi mảng chưa đầy, không phải dịch phần tử nào (`0` lần dịch) mà chỉ ghi trực tiếp vào ô cuối, độ phức tạp là **`O(1)`** (tính cả khi mảng đầy cần nhân đôi vùng nhớ thì là **`O(1)` khấu hao**).

## 6. Bộ dữ liệu thử

| Dữ liệu                                                        | Kết quả mong đợi                                                          | Sau khi sửa                                             |
| -------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------- |
| Lộ trình rỗng (`r = Route()`, chèn `r.insert(0, "A")`)         | `r.stops() == ['A']`, `len(r) == 1`, `r.moves == 0`                       | Đạt (`['A']`, `len = 1`, `moves = 0`)                   |
| Chèn khi đầy (có 4 điểm, `_capacity = 4`, chèn vào chỉ số `1`) | Mở rộng `_capacity` lên `8`, chèn đúng vị trí, không báo lỗi `IndexError` | Đạt (`_capacity = 8`, đủ 5 điểm, không mất điểm nào)    |
| Chỉ số âm (`r.insert(-1, "X")` và `r.insert(-99, "Y")`)        | `"X"` nằm ngay trước điểm cuối; `"Y"` nằm ở đầu lộ trình (chỉ số `0`)     | Đạt (`"X"` trước điểm cuối, `"Y"` ở vị trí đầu tiên)    |
| Chỉ số vượt (`r.insert(99, "Z")`)                              | `"Z"` được chèn vào cuối lộ trình, không phải dịch phần tử nào            | Đạt (`"Z"` ở cuối danh sách, số lần dịch tăng thêm `0`) |
