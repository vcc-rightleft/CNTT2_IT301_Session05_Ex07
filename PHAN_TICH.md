# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Ban đầu:

- `_data = ["A", "B", "C"]`
- `_size = 3`
- `value = "A"`

| Bước | _data | _size |
|---|---|---|
| Ban đầu | ["A", "B", "C"] | 3 |
| j = 0 | ["B", "B", "C"] | 3 |
| j = 1 | ["B", "C", "C"] | 3 |
| Kết thúc | ["B", "C", "C"] | 3 |

Hàm trả về `"A"` nhưng số lượng phần tử vẫn là 3 và phần tử `"C"` bị lặp lại.

**Các bước còn thiếu:**

- Giảm `_size` đi 1 bằng `self._size -= 1`.
- Đặt ô cuối vừa bỏ trống thành `None` bằng `self._data[self._size] = None`.

Sau khi sửa:

- `_data = ["B", "C", None]`
- `_size = 2`
- `moves = 2`
- Giá trị trả về: `"A"`.

## 2. Vì sao "Chè" vẫn trong giỏ

Khi gọi `pop()` mặc định, chỉ số -1 được chuyển thành chỉ số 4, tương ứng với món "Chè".

Do "Chè" nằm cuối giỏ nên vòng lặp dịch chuyển không thực hiện lần nào.

Hàm trả về đúng "Chè" nhưng không giảm `_size` và không đặt ô cuối thành `None`. Vì vậy, phương thức `items()` vẫn đọc đủ 5 phần tử và "Chè" vẫn xuất hiện trong giỏ.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

Giỏ ban đầu: `["Trà đá", "Bánh mì", "Trà đá", "Chè", "Chè"]`.

| j | _size | _data sau vòng |
|---|---|---|
| 0 | 5 | ["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"] |
| 1 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 2 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 3 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 4 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
## 4. Hai món trùng liền nhau

Ví dụ giỏ hàng:

`["Trà đá", "Trà đá", "Bánh mì"]`

Nếu đã sửa `pop()` nhưng chưa thêm `return` vào `remove()`:

- Khi j = 0, ly "Trà đá" đầu tiên bị xóa.
- Ly "Trà đá" thứ hai được dịch về vị trí 0.
- Khi j = 1, vòng lặp chuyển sang xét "Bánh mì", bỏ qua ly "Trà đá" còn lại.
- Vòng lặp vẫn tiếp tục theo kích thước ban đầu, có thể xét cả những ô không còn chứa phần tử hợp lệ.

Nguyên nhân là sau khi xóa, phần tử tiếp theo được dịch về vị trí hiện tại nhưng j vẫn tăng lên.

Theo đặc tả, `remove()` chỉ được xóa lần xuất hiện đầu tiên. Vì vậy, cần sử dụng `return` ngay sau `self.pop(j)`.

Kết quả đúng: `["Trà đá", "Bánh mì"]`.

## 5. checks, moves; Big-O

| Món ở | checks | moves |
|---|---|---|
| đầu | 1 | n - 1 |
| cuối | n | 0 |
| không có | n | 0 |
**Độ phức tạp thời gian:**

- `pop()` ở cuối: O(1).
- `pop(0)` ở đầu: O(n).
- `pop(i)` nói chung, trường hợp xấu nhất: O(n).
- `remove(value)`: O(n).


## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| ["A"], pop() | Trả về "A", giỏ [], size = 0 | Đạt |
| [], pop() | Báo IndexError("Chỉ số ngoài phạm vi phần tử") | Đạt |
| ["Trà đá", "Trà đá", "Bánh mì"], remove("Trà đá") | ["Trà đá", "Bánh mì"], size = 2 | Đạt |
| ["A", "B"], remove("C") | Báo ValueError("không tìm thấy món"), giỏ không thay đổi | Đạt |
