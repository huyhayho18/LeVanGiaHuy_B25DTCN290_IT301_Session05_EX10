# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity: int` (`>= 1`) | Khởi tạo hàng chờ với vùng nhớ `capacity` ô `None` | - `capacity <= 0`, `bool`, `float`, `str`...: báo `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code: Any` (mã đơn, ví dụ `str` hoặc `int`) | `True` khi thêm thành công vào cuối hàng | - Hàng đã đầy: `False`, giữ nguyên hàng<br>- Hàng 1 chỗ: thêm khi rỗng trả `True`, thêm tiếp khi đang có đơn trả `False` |
| `dequeue()` | Không có | Mã đơn đứng đầu (`code`), xóa khỏi hàng và đặt ô cũ thành `None` | - Hàng rỗng: `None`<br>- Lấy hết đơn: mọi ô trong `_data` đều về `None` (không giữ tham chiếu thừa) |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có | `peek()` trả đơn đầu (không xóa); `size()` trả `int`; `is_full()` trả `bool`; `to_list()` trả `list` từ đầu tới cuối | - Hàng rỗng: `peek()` trả `None`, `size()` trả `0`, `is_full()` trả `False` (trừ khi `capacity` giả định không có, thực tế `capacity >= 1`), `to_list()` trả `[]`<br>- Sau khi quay vòng qua cuối vùng nhớ: `to_list()` vẫn trả đúng thứ tự từ đầu tới cuối hàng |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Ngoài `_data = [None] * capacity`, cần lưu thêm:
- `_head = 0`: chỉ số ô của đơn đang đứng đầu hàng.
- `_size = 0`: số đơn hiện đang có trong hàng (giúp phân biệt rõ trạng thái rỗng `_size == 0` và đầy `_size == capacity` mà không cần hy sinh một ô trống).

Vùng lưu trữ 3 ô qua từng bước của bẫy 2 (ví dụ thêm `A`, `B`, `C`; lấy 2 đơn `A`, `B`; thêm `D`, `E`):

| Bước | _data | Đầu hàng | Số đơn |
|---|---|---|---|
| Khởi tạo (`capacity = 3`) | `[None, None, None]` | `_head = 0` | `_size = 0` |
| `enqueue("A")`, `enqueue("B")`, `enqueue("C")` | `['A', 'B', 'C']` | `_head = 0` | `_size = 3` |
| `dequeue()` -> `'A'` | `[None, 'B', 'C']` | `_head = 1` | `_size = 2` |
| `dequeue()` -> `'B'` | `[None, None, 'C']` | `_head = 2` | `_size = 1` |
| `enqueue("D")` (ghi vào ô `(2 + 1) % 3 = 0`) | `['D', None, 'C']` | `_head = 2` | `_size = 2` |
| `enqueue("E")` (ghi vào ô `(2 + 2) % 3 = 1`) | `['D', 'E', 'C']` | `_head = 2` | `_size = 3` |

## 3. Công thức ô ghi và ô đầu hàng

- Gọi `cap = len(self._data)` (`capacity`).
- **Ô ghi đơn mới** khi thêm phần tử: `rear = (_head + _size) % cap`.
- **Ô của đơn đầu hàng sau khi lấy** (`dequeue`): `_head_moi = (_head + 1) % cap`.
- **Cách "quay về đầu vùng" khi chạm ô cuối:** Phép chia lấy dư `% cap` đưa chỉ số từ `cap - 1` (ô cuối cùng) quay vòng trở lại `0` (ô đầu tiên). Nhờ vậy các ô đã giải phóng ở đầu vùng lưu trữ được tái sử dụng liên tục mà không cần dịch chuyển các phần tử còn lại.

## 4. So với list và pop(0)

- Với bản cũ dùng `list` và `pop(0)`, mỗi lần lấy đơn đầu hàng từ hàng có `k` phần tử còn lại phải dồn `k - 1` tham chiếu sang trái một ô.
- Trong kịch bản chạy thử có `200.000` lượt `enqueue` và `199.960` lượt `dequeue` với hàng tối đa `50` chỗ (mỗi lần `dequeue` khi `size > 40` sẽ dịch `40` phần tử): tổng số tham chiếu phải dịch là `199.960 * 40 = 7.998.400` lần dịch chuyển phần tử (gần 8 triệu lần), làm hiệu năng giảm khi hàng dài. Với bộ đệm vòng, mỗi lần `dequeue` chỉ cập nhật `_head` và gán `None` tại đúng 1 ô nên số lần dịch chuyển phần tử là `0`.

**Mở rộng sang mảng động (khi được cấp thêm bộ nhớ và tự mở rộng khi đầy):**
Khi `_size == cap` và cần cấp phát vùng mới kích thước lớn hơn (ví dụ `new_cap = cap * 2`), không thể copy thô `_data` nguyên trạng nếu `_head != 0` vì thứ tự logic sẽ bị đứt gãy. Cần duyệt theo thứ tự từ đầu hàng tới cuối hàng: đặt phần tử tại vị trí `offset` (`0 <= offset < _size`) vào ô `offset` của vùng mới (`new_data[offset] = _data[(_head + offset) % cap]`), sau đó gán `self._data = new_data` và đặt lại `self._head = 0`.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `KitchenQueue(0)` / `KitchenQueue(-2)` (Bẫy 1/5) | Báo `ValueError("Sức chứa phải là số nguyên dương")` | Báo `ValueError("Sức chứa phải là số nguyên dương")` |
| Hàng 2 chỗ: `enqueue("A")`, `enqueue("B")`, `enqueue("C")`, rồi `dequeue()` 3 lần (Bẫy 1) | `True, True, False`; lấy ra `'A', 'B', None` | `True, True, False`; lấy ra `'A', 'B', None` |
| Hàng 3 chỗ đầy `A,B,C`, `dequeue()` 2 lần, `enqueue("D")`, `enqueue("E")` (Bẫy 2) | `to_list()` là `['C', 'D', 'E']`, `is_full()` là `True` | `to_list()` là `['C', 'D', 'E']`, `is_full()` là `True` |
| Hàng 1 chỗ: thêm/lấy xen kẽ 5 lần (Bẫy 3) | Mỗi lượt thêm `True`, thêm dư `False`, lấy đúng giá trị vừa thêm | Mỗi lượt thêm `True`, thêm dư `False`, lấy đúng giá trị vừa thêm |
| Sau khi `dequeue()` hết mọi đơn (Bẫy 4) | `size() == 0`, `peek() is None`, mọi ô trong `_data` là `None` | `size() == 0`, `peek() is None`, mọi ô trong `_data` là `None` |
| 200.000 lượt thêm/lấy trên hàng 50 chỗ (Bẫy 5) | Xong `< 1s`, đã nấu `199960`, đang chờ `40`, đầu hàng `GF199960` | Xong `< 1s`, đã nấu `199960`, đang chờ `40`, đầu hàng `GF199960` |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `enqueue(code)` | $O(1)$ | $O(1)$ |
| `dequeue()` | $O(1)$ | $O(1)$ |
| `peek()` | $O(1)$ | $O(1)$ |
| `size()` | $O(1)$ | $O(1)$ |
| `is_full()` | $O(1)$ | $O(1)$ |
| `to_list()` | $O(\text{capacity})$ (cụ thể $O(\text{size})$, tối đa $O(\text{capacity})$) | $O(\text{capacity})$ (tạo list mới chứa tối đa `capacity` phần tử) |
```[cite: 35, 37, 38]