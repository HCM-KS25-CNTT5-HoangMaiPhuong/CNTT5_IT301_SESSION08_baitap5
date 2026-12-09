# Phân tích lỗi: thống kê thời lượng danh sách phát

## 1. 8:48 là bao nhiêu giây? Thiếu số giây của bài nào? Vòng lặp bắt đầu từ node nào?

- **8:48 là bao nhiêu giây?** `8 * 60 + 48 = 528` giây.
- **So với 743 giây thì thiếu số giây của bài nào?** `743 - 528 = 215` giây — thiếu đúng thời lượng của bài đầu tiên **`ZM001 - 215`** (tổng 3 bài còn lại là `95 + 248 + 185 = 528` giây).
- **Vòng lặp của `total_seconds` bắt đầu từ node nào?** Do dòng `current = playlist.head.next`, vòng lặp bỏ qua node đầu tiên (`head`) và bắt đầu duyệt từ **node thứ hai** (`playlist.head.next`, tức `"ZM002 - 95"`).

## 2. Dòng khởi tạo current đã sửa; kết quả trên danh sách rỗng

- **Dòng khởi tạo sau khi sửa:**
  ```python
  current = playlist.head
  ```
- **Khi chạy trên danh sách rỗng:**
  - `playlist.head` là `None`, nên `current` nhận giá trị `None` (không còn truy cập `.next` trên `None`).
  - Điều kiện `while current is not None:` là `False` ngay lập tức, vòng lặp không chạy.
  - Hàm trả về **`0`** và **không còn báo lỗi** `AttributeError`.

## 3. Kiểu dữ liệu đang được so sánh trong longest_song; vì sao "95" > "248" là True

- **Kiểu dữ liệu đang được so sánh:** Kiểu **chuỗi (`str`)**, vì `value.split(" - ")[1]` trả về một chuỗi con, chưa được chuyển sang số nguyên.
- **Vì sao `"95" > "248"` lại là `True`?** Trong Python, phép so sánh hai chuỗi thực hiện theo **thứ tự từ điển (lexicographical order)** từng ký tự từ trái sang phải theo mã ký tự (ASCII/Unicode). Ở vị trí ký tự đầu tiên, `'9'` (mã 57) lớn hơn `'2'` (mã 50), nên Python kết luận ngay `"95" > "248"` là `True` mà không so sánh theo giá trị số học (`95 < 248`).

## 4. Với "ZM001 - 95", "ZM002 - 1000" mã hiện tại chọn bài nào? Phép so sánh đúng

- **Mã hiện tại chọn bài nào?** Chọn sai bài **`"ZM001 - 95"`**. Lý do: `best` khởi đầu là `"ZM001 - 95"`, khi so sánh chuỗi `"1000" > "95"`, ký tự đầu `'1'` (mã 49) nhỏ hơn `'9'` (mã 57) nên kết quả là `False` và `best` không được cập nhật.
- **Phép so sánh đúng** (chuyển phần số giây sang kiểu `int` trước khi so sánh):
  ```python
  if int(current.value.split(" - ")[1]) > int(best.value.split(" - ")[1]):
  ```

## 5. Hai bài cùng số giây: giữ bài nào, vì sao

- **Giữ bài đứng trước.**
- **Vì sao:** Phép so sánh dùng toán tử lớn hơn nghiêm ngặt **`>`** (không phải `>=`). Khi gặp bài đứng sau có số giây bằng `best`, biểu thức `current_seconds > best_seconds` trả về `False`, do đó `best` không thay đổi và vẫn giữ nguyên bài đứng trước.

## 6. Kiểm tra cần thêm để danh sách rỗng trả về None

- Cần thêm kiểm tra ngay đầu hàm `longest_song` trước khi truy cập `playlist.head.next` hay `best.value`:
  ```python
  if playlist.head is None:
      return None
  ```
- Khi `playlist.head` là `None`, hàm trả về `None` ngay, tránh lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. Vì sao format_duration(185) ra 3:5; cách sửa

- **Vì sao ra `3:5`:** Với `seconds = 185`, ta có `minutes = 185 // 60 = 3` và `rest = 185 % 60 = 5`. Lệnh `str(minutes) + ":" + str(rest)` đổi `5` thành `"5"` (chỉ có 1 chữ số, không đệm số `0` ở đầu) nên tạo ra `"3:5"`.
- **Cách sửa để phần giây luôn đủ hai chữ số:** Dùng f-string định dạng `:02d` (hoặc `str(rest).zfill(2)`):
  ```python
  return f"{minutes}:{rest:02d}"
  ```

## 8. Các hàm có làm đổi danh sách không? Big-O thời gian

- **Ba hàm này có làm thay đổi danh sách phát không?** **Không.**
  - `total_seconds` và `longest_song` chỉ dùng biến cục bộ (`current`, `best`) để duyệt và đọc `value`/`next`, không làm thay đổi `head`, `tail`, `size` hay các liên kết giữa các node.
  - `format_duration` chỉ xử lý tham số số nguyên `seconds`, không tác động tới danh sách phát.
- **Big-O thời gian** (với `n` là số bài trong danh sách):
  - `total_seconds(playlist)`: **`O(n)`** — duyệt tuần tự qua toàn bộ `n` node từ `head` đến `None`, mỗi bước tốn `O(1)`.
  - `longest_song(playlist)`: **`O(n)`** — duyệt tuần tự qua toàn bộ `n` node từ `head` đến `None`, mỗi bước tách chuỗi, đổi sang `int` và so sánh tốn `O(1)`.
  - (Cả hai hàm đều có độ phức tạp không gian phụ **`O(1)`** vì duyệt trực tiếp trên danh sách liên kết, không sao chép sang list Python.)
