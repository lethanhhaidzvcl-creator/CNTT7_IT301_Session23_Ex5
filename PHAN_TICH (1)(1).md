# Phân tích lỗi: sinh dữ liệu cho kiểm thử đối chiếu

## 1. Khoảng có low lớn hơn high

Dòng `high = rng.randint(0, 9)` cho phép `high` nhỏ hơn `low`, vì hai đầu mút được sinh độc lập. Với bộ `([3, 5], 7, 2)`, `count_brute` trả về `0` vì không có giá nào thỏa `7 <= price <= 2`. `count_fast` trả về `-2`: `bisect_left([3, 5], 2) = 0` và `bisect_left([3, 5], 7) = 2`, nên kết quả là `0 - 2 = -2`.

Đây là dữ liệu không hợp lệ vì điều kiện đầu vào yêu cầu `low <= high`. Kết quả khác nhau trên dữ liệu vi phạm điều kiện không chứng minh được lỗi của `count_fast` trong trường hợp sử dụng hợp lệ; nó chỉ cho thấy hai hàm xử lý đầu vào ngoài đặc tả khác nhau.

## 2. Danh sách giá chưa xếp, giá trị quá rộng

Dòng `prices = [rng.randint(0, 1000000) for _ in range(size)]` sinh giá trong khoảng 0 đến 1.000.000 và không sắp xếp danh sách. Vì vậy danh sách có thể chưa tăng dần và các giá trùng rất hiếm.

`count_fast` dùng `bisect_left`, thuật toán tìm kiếm nhị phân chỉ cho kết quả đúng khi danh sách đầu vào đã được sắp xếp. Nếu danh sách chưa xếp, vị trí chèn do `bisect_left` trả về không còn phản ánh đúng số phần tử nhỏ hơn giá trị cần tìm.

## 3. Dữ liệu nào làm lộ lỗi thật của count_fast

`count_fast` dùng `bisect_left(prices, high)` nên loại bỏ cả những phần tử bằng `high`. Lỗi chỉ lộ ra khi danh sách có ít nhất một giá đúng bằng `high` (và đầu vào hợp lệ). Khi đó `count_brute` tính cả giá ở biên trên, còn `count_fast` bỏ sót giá đó.

| Khoảng giá trị của từng giá | Ước lượng xác suất một giá trùng `high` |
|---|---:|
| 0 đến 9 | khoảng 1/10 = 10% |
| 0 đến 1.000.000 | khoảng 1/1.000.001, xấp xỉ 0,0001% |

Với một bộ có nhiều giá, xác suất xuất hiện ít nhất một giá bằng `high` tăng theo số lượng giá. Khoảng 0 đến 9 rất hẹp nên thường xuyên tạo được giá trùng biên; khoảng 0 đến 1.000.000 khiến trường hợp này cực kỳ hiếm.

## 4. Hai chỗ làm mất tác dụng của hạt giống

Thứ nhất, trong `random_case`, các lệnh `random.randint(...)` dùng bộ sinh ngẫu nhiên toàn cục của module `random`, thay vì dùng tham số `rng`. Vì vậy dữ liệu phụ thuộc vào trạng thái ngẫu nhiên bên ngoài và không được điều khiển bởi hạt giống của `make_cases`.

Thứ hai, trong `make_cases`, `random.Random()` được tạo mà không truyền `seed`. Bộ sinh này tự khởi tạo trạng thái riêng, nên mỗi lần gọi có thể sinh chuỗi dữ liệu khác nhau.

Chỉ sửa một chỗ là chưa đủ: nếu `make_cases` khởi tạo đúng seed nhưng `random_case` vẫn dùng `random.randint` toàn cục thì seed không điều khiển được các số được sinh; nếu `random_case` dùng `rng` nhưng `make_cases` không khởi tạo `rng` bằng seed thì trạng thái ban đầu vẫn khác nhau giữa các lần chạy. Cần sửa cả hai chỗ.

## 5. Ba bộ đầu của hạt giống 1

Sau khi sửa, ba bộ đầu là:

1. `([1, 9], 4, 4)`: `count_brute = 0`, `count_fast = 0` — không khác nhau.
2. `([0, 1, 3, 6, 7, 7, 7], 6, 9)`: `count_brute = 4`, `count_fast = 4` — không khác nhau.
3. `([], 7, 8)`: `count_brute = 0`, `count_fast = 0` — không khác nhau.

Không bộ nào trong ba bộ đầu làm lộ lỗi vì không bộ nào có giá bằng `high`. Trong bộ thứ hai, giá lớn nhất là 7 trong khi `high` là 9.

## 6. Thứ tự sinh số

Có ảnh hưởng. Bộ sinh giả ngẫu nhiên tạo ra một chuỗi giá trị xác định theo trạng thái hiện tại. Mỗi lần gọi `rng.randint` lấy một phần tử tiếp theo trong chuỗi đó, nên thay đổi thứ tự gọi sẽ làm các giá trị được gán cho `size`, từng giá, `low` và `high` thay đổi. Vì thế phải giữ đúng thứ tự đặc tả: `size`, các giá, `low`, rồi `high`.

Nếu sinh `low` trước `size`, giá trị đầu tiên của chuỗi ngẫu nhiên sẽ được gán cho `low` thay vì `size`; các lần gọi tiếp theo cũng bị dịch vai trò. Kết quả không còn khớp với ba bộ mẫu yêu cầu dù vẫn dùng cùng seed.

## 7. Các kiểm tra cho phần sinh dữ liệu

| Kiểm tra | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Mọi bộ đều hợp lệ (500 bộ sinh từ `random.Random(5)`) | Mỗi bộ có 0–8 giá, giá thuộc 0–9 và đã xếp; `0 <= low <= high <= 9` | ĐẠT — cả 500 bộ hợp lệ |
| Cùng hạt giống cho cùng dữ liệu | `make_cases(7, 50) == make_cases(7, 50)` | ĐẠT — `True` |
| Khác hạt giống cho dữ liệu khác nhau | `make_cases(7, 50) != make_cases(8, 50)` | ĐẠT — `True` |
| `count = 0` | `make_cases(1, 0) == []` | ĐẠT — `[]` |

Đã chạy `python sinh_du_lieu.py`: kết quả khớp chính xác với kết quả yêu cầu trong đề. Đã chạy `pytest -q`: **6 passed**.
