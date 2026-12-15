# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng                       | Dữ liệu nhập (kiểu)                                       | Kết quả in ra khi hợp lệ                                                                          | Thông báo trong các bẫy                                                                                                                        |
| ------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Menu chính                      | Lựa chọn (`str`, `"1"`–`"5"`)                             | Chạy chức năng tương ứng                                                                          | Nhập sai (ngoài `1`–`5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`                                                                |
| 1. Xem lịch sử                  | Thứ tự (`str`: `"1"` mới nhất trước, `"2"` cũ nhất trước) | Chuỗi lịch sử dạng `A -> B -> None` và dòng `<n> mục`                                             | Lịch sử rỗng: in `None` và `0 mục`. Nhập menu phụ sai (khác `1`, `2`): `Lựa chọn không hợp lệ.`                                                |
| 2. Xem một phim                 | Tên phim (`str`)                                          | `Đã ghi <tên> vào lịch sử.` (nếu vượt 6 mục, in thêm `Đã bỏ mục cũ nhất: <tên_cũ>.`)              | Tên rỗng hoặc dài hơn 40 ký tự (sau khi bỏ khoảng trắng hai đầu): `Lỗi: Tên phim phải có từ 1 đến 40 ký tự`                                    |
| 3. Xóa mục vừa xem              | Không có                                                  | `Đã xóa <tên> khỏi lịch sử.` (nếu chỉ còn 1 node thì đưa `head`, `tail` về `None`, `size` về `0`) | Lịch sử rỗng: `Lỗi: Lịch sử xem đang trống` (hàm `remove_last` báo `IndexError("danh sách rỗng, không có phần tử để xóa")`)                    |
| 4. Nhập mục cũ từ thiết bị khác | Tên phim (`str`)                                          | `Đã nhập <tên> vào đầu lịch sử.`                                                                  | Tên sai định dạng (kiểm tra trước): `Lỗi: Tên phim phải có từ 1 đến 40 ký tự`. Đã đủ 6 mục: `Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ` |
| 5. Thoát                        | Lựa chọn `"5"` (`str`)                                    | `Hẹn gặp lại trên Galaxy Play!` rồi kết thúc chương trình                                         | Không có                                                                                                                                       |

## 2. Luồng chương trình

1. Khởi tạo lịch sử mẫu bằng `make_history()` (4 mục mặc định, `head` là mục cũ nhất, `tail` là mục mới nhất).
2. Lặp vô hạn (`while True`):
   - Gọi `show_menu()` để hiển thị menu chính (1–5).
   - Đọc lựa chọn `choice` từ người dùng (cắt khoảng trắng hai đầu).
   - Xử lý theo `choice`:
     - Chọn `"1"`: In menu phụ `1. Mới nhất trước  2. Cũ nhất trước`, đọc `order`:
       - `"1"`: In `history.to_text_backward()`, sau đó in `f"{history.size} mục"`.
       - `"2"`: In `history.to_text()`, sau đó in `f"{history.size} mục"`.
       - Khác: In `Lựa chọn không hợp lệ.`.
     - Chọn `"2"`: Đọc tên phim `text`. Trong khối `try ... except ValueError`:
       - Gọi `title, dropped = watch(history, text)` (chuẩn hóa và kiểm tra tên; thêm vào cuối bằng `add_last`; nếu `size > 6` thì gọi `remove_first` để bỏ mục cũ nhất).
       - In `Đã ghi <title> vào lịch sử.`. Nếu `dropped` khác `None`, in thêm `Đã bỏ mục cũ nhất: <dropped>.`.
       - Nếu có `ValueError`, in `Lỗi: <thông báo>`.
     - Chọn `"3"`: Trong khối `try ... except ValueError`:
       - Gọi `removed = undo_last(history)` (nếu rỗng báo `ValueError("Lịch sử xem đang trống")`, ngược lại gọi `remove_last()`).
       - In `Đã xóa <removed> khỏi lịch sử.`.
       - Nếu có `ValueError`, in `Lỗi: <thông báo>`.
     - Chọn `"4"`: Đọc tên phim `text`. Trong khối `try ... except ValueError`:
       - Gọi `title = import_old(history, text)` (kiểm tra tên trước; nếu `size >= 6` báo `ValueError("Lịch sử đã đủ 6 mục, không nhập thêm mục cũ")`; ngược lại gọi `add_first`).
       - In `Đã nhập <title> vào đầu lịch sử.`.
       - Nếu có `ValueError`, in `Lỗi: <thông báo>`.
     - Chọn `"5"`: In `Hẹn gặp lại trên Galaxy Play!` và thoát vòng lặp (`break`).
     - Lựa chọn khác: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.
3. Chương trình luôn bắt lỗi dữ liệu ở các thao tác 2, 3, 4 để không bị dừng đột ngột và quay lại menu chính cho tới khi chọn `5`.

## 3. Sơ đồ prev, next

### Trường hợp danh sách có 3 node (`A`, `B`, `C`)

**Trước khi xóa** (`size = 3`):

```text
head                              tail
  |                                 |
  v                                 v
None <- [A] <===> [B] <===> [C] -> None
```
*(Với mọi cặp kề nhau `X`, `Y`: `X.next = Y` và `Y.prev = X`; `head.prev = None`, `tail.next = None`.)*

**Sau `remove_first()`** (xóa `A`, cập nhật `head = A.next`, đặt `head.prev = None`, `size = 2`):

```text
               head         tail
                 |            |
                 v            v
[A] (đã tách)  None <- [B] <===> [C] -> None
```

**Sau `remove_last()`** (từ 3 node ban đầu xóa `C`, cập nhật `tail = C.prev`, đặt `tail.next = None`, `size = 2`):

```text
head         tail
  |            |
  v            v
None <- [A] <===> [B] -> None   [C] (đã tách)
```

### Trường hợp danh sách có 1 node (`A`)

**Trước khi xóa** (`size = 1`, `head` và `tail` cùng trỏ tới `A`):

```text
head, tail
    |
    v
None <- [A] -> None
```

**Sau `remove_first()`** (`size = 0`):

```text
head -> None
tail -> None
```

**Sau `remove_last()`** (`size = 0`):

```text
head -> None
tail -> None
```

*(Ghi chú: Nếu danh sách đã rỗng `size == 0`, cả `remove_first()` và `remove_last()` đều báo `IndexError("danh sách rỗng, không có phần tử để xóa")`.)*

## 4. Danh sách đơn và danh sách đôi

| Thao tác                 | Danh sách đơn (Big-O)                             | Danh sách đôi (Big-O) | Ghi chú                                                                                                                                                       |
| ------------------------ | ------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `add_first` (thêm đầu)   | `O(1)`                                            | `O(1)`                | Chỉ cập nhật con trỏ ở `head` (và `head.prev` ở danh sách đôi).                                                                                               |
| `add_last` (thêm cuối)   | `O(1)` nếu có `tail` (`O(n)` nếu không có `tail`) | `O(1)`                | Có sẵn `tail` nên nối trực tiếp sau `tail`, không cần duyệt.                                                                                                  |
| `remove_first` (xóa đầu) | `O(1)`                                            | `O(1)`                | Dịch `head` sang node kế tiếp; danh sách đôi đặt thêm `head.prev = None`.                                                                                     |
| `remove_last` (xóa cuối) | `O(n)`                                            | `O(1)`                | Danh sách đơn phải duyệt từ `head` để tìm node trước `tail`; danh sách đôi lùi trực tiếp qua `tail.prev`.                                                     |
| In mới nhất trước        | `O(n)`                                            | `O(n)`                | Cả hai đều duyệt `n` phần tử, nhưng danh sách đơn phải đảo ngược hoặc dùng bộ nhớ phụ `O(n)` để đảo thứ tự, còn danh sách đôi đi thẳng từ `tail` theo `prev`. |

Bộ nhớ thêm mỗi node:
- **Danh sách đơn:** Mỗi node tốn thêm **1 con trỏ (tham chiếu)** `next`.
- **Danh sách đôi:** Mỗi node tốn thêm **2 con trỏ (tham chiếu)** `prev` và `next` (tốn hơn danh sách đơn 1 tham chiếu `prev` cho mỗi node).
