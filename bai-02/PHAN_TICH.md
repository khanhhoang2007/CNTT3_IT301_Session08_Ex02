# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh            | Các node từ head       | tail đang trỏ tới |
| ------------------- | ---------------------- | ----------------- |
| `add_last("ZM001")` | ZM001 -> None          | ZM001             |
| `add_last("ZM002")` | ZM001 -> ZM002 -> None | ZM001             |
| `add_last("ZM003")` | ZM001 -> ZM003 -> None | ZM001             |

Sau lệnh thứ hai, `tail` vẫn trỏ tới `ZM001` (đúng ra phải là `ZM002`).

## 2. Vì sao ZM002 biến mất?

Do `tail` vẫn là `ZM001`, nên lệnh thứ ba gán `ZM001.next = ZM003`, ghi đè liên kết tới `ZM002`. Không còn node nào trỏ tới `ZM002`, nên duyệt từ `head` không gặp nó nữa.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Thêm `self.tail = node` vào nhánh `else`, sau dòng `self.tail.next = node`.

## 4. head và tail của morning sau add_first("ZM010")

`head` trỏ tới `ZM010`, còn `tail` vẫn là `None`.

## 5. Vì sao self.tail.next = node báo AttributeError?

`head` đã khác `None` nên `add_last` chạy vào nhánh `else`. Lúc này `tail` là `None`, mà `None` không có thuộc tính `next`.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Cho `tail` trỏ tới node mới, vì node đó vừa là đầu vừa là cuối.

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

`add_first` quên tăng `size`. Ba lần `add_last` được đếm, còn lần `add_first("ZM000")` thì không.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

Vẫn là O(1). Mỗi thao tác chỉ tạo một node và gán vài liên kết, không có vòng lặp. Nhờ có `tail` nên thêm cuối không phải duyệt cả danh sách.
