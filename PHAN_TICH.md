# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

| k       | Hai list đem trộn                                                         | result sau vòng                                 |
| ------- | ------------------------------------------------------------------------- | ----------------------------------------------- |
| `k = 1` | Miền Đông `["05:30", "09:15", "22:00"]` với Miền Tây `["06:00", "13:00"]` | `["05:30", "06:00", "09:15", "13:00", "22:00"]` |

Bến An Sương không bao giờ được trộn vì vòng lặp chỉ chạy đến `len(schedules) - 2`. Với ba bến, `len(schedules) - 1 = 2`, nên `range(1, 2)` chỉ tạo `k = 1` rồi dừng; phần tử cuối của danh sách, tức An Sương tại chỉ số 2, bị bỏ qua.

## 2. Các giá trị k theo số bến

| Số bến | Các giá trị `k`      |
| ------ | -------------------- |
| 1      | Không có giá trị nào |
| 2      | Không có giá trị nào |
| 3      | `k = 1`              |
| 4      | `k = 1`, `k = 2`     |

## 3. Lỗi làm đổi lịch gốc

Khi có một bến, `result = schedules[0]` làm `result` và list gốc trỏ tới cùng một đối tượng. Sau đó `board.append("21:00")` đổi cả `board` lẫn `only`, nên lịch gốc bị thêm chuyến.

Khi có hai bến trở lên, vòng lặp gọi `merge(result, schedules[k])`, và `merge` luôn tạo ra một list mới `result`. Vì vậy giá trị gán cho `board` không còn trỏ tới list bến đầu, nên thêm chuyến không đổi lịch gốc.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng `result = schedules[0]` gây `IndexError: list index out of range` vì danh sách `schedules` không có phần tử.

Giá trị khởi đầu đúng là `result = []` (hoặc `[]` rồi trộn từng bến). Với ba bến, mỗi lần `merge` trả list mới; với một bến, trộn `[]` với list gốc cũng tạo list mới nên không chia sẻ đối tượng; với không bến, vòng lặp không chạy và vẫn trả `[]`.

## 5. Các lần gọi merge sau khi sửa

| Lần gọi | Hai list đem trộn                                                                | Số phép so sánh |
| ------- | -------------------------------------------------------------------------------- | --------------- |
| 1       | `["05:30", "09:15", "22:00"]` và `["06:00", "13:00"]`                            | 4               |
| 2       | `["05:30", "06:00", "09:15", "13:00", "22:00"]` và `["07:00", "10:30", "23:00"]` | 7               |

Kết quả cuối: `["05:30", "06:00", "07:00", "09:15", "10:30", "13:00", "22:00", "23:00"]`.

## 6. Số phép so sánh của trộn lần lượt

Với `k` bến, mỗi bến có `m` chuyến, trộn lần lượt nhiều nhất khoảng:

`m((k(k+1)/2) - 1) - (k-1)`

phép so sánh. Công thức này tính tổng độ dài trừ số lần merge trừ so sánh:

- `k = 3, m = 50`: `50((3*4/2)-1) - 2 = 248` phép so sánh nhiều nhất.
- `k = 30, m = 50`: `50((30*31/2)-1) - 29 = 23171` phép so sánh nhiều nhất.

## 7. So với nối rồi Merge sort

Nối toàn bộ `km` giờ rồi chạy Merge sort có độ phức tạp `O(km log(km))`, và bộ nhớ tạm `O(km)`.

Cách trộn lần lượt có độ phức tạp xấu nhất `O(k²m)`. Vì vậy Merge sort sau khi nối thường tốt hơn khi số bến `k` lớn (khi dãy trung gian của trộn lần lượt ngày càng dài). Trộn lần lượt có thể đơn giản và cạnh tranh với `k` nhỏ.

## 8. Bộ dữ liệu thử

| Dữ liệu                                 | Kết quả mong đợi                                                 | Kết quả sau khi sửa                                     |
| --------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------- |
| Không bến: `[]`                         | `[]`                                                             | `[]`                                                    |
| Một bến: `[["08:00", "20:00"]]`         | `["08:00", "20:00"]`; thêm 21:00 chỉ vào bảng không đổi lịch gốc | `["08:00", "20:00"]`; lịch gốc vẫn `["08:00", "20:00"]` |
| Hai bến: `[["06:00"], ["05:00"]]`       | `["05:00", "06:00"]`                                             | `["05:00", "06:00"]`                                    |
| Có bến rỗng giữa: `[[], ["06:00"], []]` | `["06:00"]`                                                      | `["06:00"]`                                             |
