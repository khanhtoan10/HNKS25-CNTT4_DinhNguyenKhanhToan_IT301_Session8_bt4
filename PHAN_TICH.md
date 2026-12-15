# Phân tích lỗi: lịch sử nghe nhạc

## 1. Sau bốn lệnh add_last, prev của ZM004 và của ZM002 là gì

Mã cũ chỉ gán `self.tail.next = node` mà không bao giờ gán `prev`. Mà `Node.__init__` đặt sẵn `prev = None`, nên:

- prev của ZM004 là None
- prev của ZM002 cũng là None

## 2. Vì sao duyệt xuôi đủ bốn bài, duyệt ngược chỉ được một bài

Duyệt từ cũ đến mới đi theo `next`. `next` đã được nối đủ (ZM001 -> ZM002 -> ZM003 -> ZM004) nên đi hết bốn bài

Duyệt từ mới về cũ bắt đầu từ `tail` (ZM004) rồi đi theo `prev`. Vì prev của ZM004 là None nên vòng lặp dừng ngay sau khi lấy ZM004, chỉ được một bài

## 3. Dòng cần thêm trong add_last

Cần thêm `node.prev = self.tail` ở nhánh `else` (khi lịch sử đã có bài). Dòng này phải đứng trước `self.tail = node`

Lý do: lúc đó `self.tail` còn là node cuối cũ, nên `node.prev` trỏ đúng về bài nghe ngay trước. Nếu đặt sau `self.tail = node` thì `self.tail` đã là chính node mới, và nodeprev sẽ trỏ về chính nó, tạo vòng lặp

Nhánh `if` (lịch sử trống) không cần thêm, vì node đầu tiên có prev là None đúng như mong muốn

## 4. Sau khi sửa add_last, dòng "Bài đứng trước bài cũ nhất" in ra gì

Nó in ra một node, dạng `<__main__.Node object at 0x...>` (chính là node ZM001), không còn là None

Lý do: lỗi của `remove_first` bị lỗi `add_last` che mất trước đây. Khi bỏ bài cũ nhất, `remove_first` chỉ đổi `head` sang ZM002 mà không đặt lại `head.prev`. Giờ prev của ZM002 đã được gán (ZM001) nên head mới vẫn trỏ ngược về node đã bỏ

## 5. Lệnh cần thêm trong remove_first

Sau khi `self.head = self.head.next`, nếu list vẫn còn bài (head mới khác None) thì thêm `self.head.prev = None`. Như vậy head mới không còn liên kết về node đã bỏ

## 6. Lịch sử một bài: sau remove_first thì head, tail là gì

Với mã cũ: `head` thành None (vì `ZM010.next` là None) nhưng `tail` vẫn trỏ tới node ZM010 đã bị bỏ, đó là "bài ma" mà nhóm kiểm thử thấy

Sửa: sau khi dời head, nếu `self.head is None` thì phải đặt luôn `self.tail = None`, còn nếu head mới không phải None thì đặt `self.head.prev = None`. Khi đó xóa bài duy nhất thì cả head và tail đều là None, và `size` về 0

## 7. remove_first trên lịch sử trống

Lịch sử trống thì `head` là None, nên dòng `code = self.head.value` gọi `.value` trên None và báo `AttributeError`

Cần kiểm tra ngay đầu hàm: nếu `self.head is None` thì `raise IndexError("lịch sử nghe đang trống")`

## 8. Vì sao không báo lỗi mà kết quả vẫn sai

Vì mọi lệnh đều hợp lệ về cú pháp và kiểu dữ liệu: `prev` mặc định là None nên không có phép nào bị lỗi, chương trình chỉ đơn giản là nối thiếu liên kết nên dữ liệu sai chứ không crash. Cái sai nằm ở mối quan hệ giữa các node (hai chiều không khớp nhau, tail không khớp head), nên Python không thể tự phát hiện

Cách phát hiện: kiểm thử cả hai chiều (so `to_text` với `to_text_backward`), kiểm tra các điều kiện luôn phải đúng sau mỗi thao tác (`head.prev` là None, `tail.next` là None, `size` khớp số node, danh sách rỗng thì cả head và tail đều None), và vẽ các liên kết ra giấy sau mỗi lần thêm, xóa. Các test của bài này làm đúng những việc đó
