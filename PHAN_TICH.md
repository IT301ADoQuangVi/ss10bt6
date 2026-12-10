# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Ban đầu `head = None`, `tail = None`, `_size = 0`.

- Thêm `TK101`: hàng rỗng nên `head` và `tail` cùng trỏ tới nút `TK101`.
- Thêm `TK102`: nhánh `else` gán `tail.next = TK102`. Vì mã cũ không cập nhật `tail`, `tail` vẫn trỏ tới `TK101`.
- Thêm `TK103`: `tail.next = TK103` lại ghi đè liên kết `TK101.next` vốn đang trỏ tới `TK102`.

Chuỗi nút còn truy cập được từ `head`:

```text
head
  |
  v
[TK101] ------> [TK103] ------> None
  ^
  |
tail

[TK102] ------> None   (bị tách khỏi chuỗi, không còn truy cập được từ head)
```

`TK102` bị mất vì lần enqueue thứ ba ghi đè `next` của nút `TK101`. `_size` vẫn tăng mỗi lần nên báo 3 dù chuỗi chỉ còn 2 nút. Khi dequeue `TK101` và `TK103`, `head` thành `None`; lần dequeue thứ ba báo `IndexError` trong khi `_size` vẫn còn 1.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

Ở nhánh hàng không rỗng, sau khi nối `self.tail.next = node` phải cập nhật `self.tail = node`. Như vậy tail luôn trỏ tới nút cuối và lần enqueue kế tiếp nối tiếp vào đúng cuối chuỗi, không ghi đè liên kết trước.

Sau khi sửa enqueue, ba đơn tạo thành `TK101 -> TK102 -> TK103`, `head` trỏ `TK101`, `tail` trỏ `TK103`. `peek()` cũ trả `self.tail.value`, tức `TK103`, là đơn mới nhất. Hàng đợi FIFO phải xem đơn ở đầu hàng, vì vậy `peek()` phải trả `self.head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

Sau khi đã sửa enqueue và peek nhưng chưa sửa dequeue, lần lượt dequeue `TK101`, `TK102`, `TK103` sẽ làm `head` thành `None`. Tuy nhiên `tail` vẫn trỏ tới nút `TK103` vì dequeue cũ không cập nhật tail.

| Bước | head | tail | Chuỗi nút có thể đi từ head |
|---|---|---|---|
| Sau enqueue TK101, TK102, TK103 | TK101 | TK103 | TK101 -> TK102 -> TK103 |
| Sau dequeue TK101 | TK102 | TK103 | TK102 -> TK103 |
| Sau dequeue TK102 | TK103 | TK103 | TK103 |
| Sau dequeue TK103 | None | TK103 (sai, bị treo) | Rỗng |
| Enqueue TK104 theo mã dequeue cũ | None | TK103 | Rỗng từ head; TK103.next -> TK104 |
| Enqueue TK105 theo mã dequeue cũ | None | TK103 | Rỗng từ head; TK103.next -> TK105, TK104 bị ghi đè |

Lần enqueue `TK104` nối `TK103.next` tới `TK104`, nhưng `head` vẫn là `None`; lần enqueue `TK105` lại ghi đè liên kết đó. Do đó hai đơn mới không thể được lấy ra từ head.

## 4. Sửa dequeue; tail is None

Sau khi chuyển `head = head.next`, nếu `head is None` nghĩa là nút vừa lấy là nút cuối cùng. Khi đó phải gán thêm `tail = None` để cả hai đầu cùng biểu diễn hàng rỗng.

`enqueue()` dựa vào `tail is None` để nhận biết hàng rỗng vì tail luôn được duy trì đồng bộ: hàng rỗng thì cả `head` và `tail` đều là `None`; hàng có ít nhất một nút thì cả hai đều trỏ tới nút hợp lệ. Nhờ vậy enqueue đầu tiên đặt cả head và tail vào nút mới.

## 5. Big-O; nếu không có tail

| Thao tác | Độ phức tạp | Lý do |
|---|---|---|
| `enqueue()` | O(1) | Nối trực tiếp sau tail và cập nhật tail |
| `dequeue()` | O(1) | Chuyển head sang nút kế tiếp |
| `peek()` | O(1) | Đọc giá trị tại head |
| `size()` | O(1) | Đọc biến `_size` |

Nếu không có `tail`, mỗi lần enqueue phải duyệt từ `head` đến nút cuối để nối nút mới, nên tốn O(n) với n là số đơn đang chờ. Có tail thì enqueue giữ được O(1).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng có 1 đơn: enqueue A, peek, dequeue | peek trả A; dequeue trả A; size = 0; head = tail = None | Đạt |
| Lấy hết rồi thêm lại: enqueue A, dequeue A, enqueue X, enqueue Y | dequeue lần lượt X rồi Y; không báo hàng rỗng | Đạt |
| Peek khi rỗng | `peek()` báo `IndexError("hàng đợi rỗng")` | Đạt |
| Thêm xen kẽ lấy: enqueue A, enqueue B, dequeue, enqueue C, dequeue, dequeue | Lấy lần lượt A, B, C; cuối cùng size = 0 và head = tail = None | Đạt |

Test kiểm tra `q.tail is None` ngay sau khi lấy hết vì kết quả dequeue đúng chưa đủ chứng minh cấu trúc hàng đợi đúng. Nếu tail vẫn trỏ vào nút cũ, lần enqueue sau có thể nối vào một chuỗi không còn được head quản lý, làm mất đơn mới hoặc khiến dequeue báo hàng rỗng. Đây là lỗi trạng thái nội bộ chỉ lộ ra ở thao tác tiếp theo.
