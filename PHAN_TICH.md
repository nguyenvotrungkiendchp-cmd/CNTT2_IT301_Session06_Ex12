# phân tích và thiết kế dọn danh sách đơn tại chỗ
## 1 input output
| hàm | đầu vào  | trả về khi hợp lệ | trả về trong các bẫy |
| `remove_cancelled` | `orders` là `list` gồm các tuple `(mã trạng_thái)` | số nguyên `int` là số đơn hủy đã xóa và sửa trực tiếp trên `orders` | không có đơn hủy trả `0` list giữ nguyên toàn bộ hủy hoặc list rỗng trả `len(orders)` hoặc `0` và `orders` thành `[]` đơn hủy liền nhau vẫn xóa đủ `same is orders` luôn là `True` |
| `keep_last` | `orders` là `list` và `k` là `int` | số nguyên `int` là số đơn cũ đã bỏ ở đầu và giữ `k` đơn cuối trên `orders` | `k >= len(orders)` trả `0` list giữ nguyên `k <= 0` trả `len(orders)` và `orders` thành `[]` `same is orders` luôn là `True` |
| `cleanup_message` | `orders` là `list` và `k` là `int` | chuỗi `str` theo mẫu đã xóa x đơn hủy bỏ y đơn cũ còn z đơn | hoạt động đúng với mọi bẫy trên và vẫn giữ nguyên tham chiếu `orders` ban đầu |
## 2 bản cũ vì sao bỏ sót số tham chiếu phải dịch
bản cũ duyệt `orders` từ trái sang phải rồi gọi `orders.remove(o)` ngay khi gặp đơn hủy nên vừa sai vừa chậm
khi gặp `GF2` ở vị trí `1` hàm `remove` tìm từ đầu mất `2` bước rồi xóa `GF2` và kéo `GF3 GF4 GF5 GF6 GF7` sang trái `1` ô nên mất `5` lần dịch tham chiếu lúc này `GF3` bị dồn lên vị trí `1` nhưng vòng lặp lại nhảy tiếp sang vị trí `2` là `GF4` khiến `GF3` đứng liền sau `GF2` bị bỏ sót
sau đó khi xóa `GF6` ở vị trí `4` hàm `remove` lại dò từ đầu và dịch `GF7` sang trái `1` ô nên tổng cộng riêng ví dụ 7 đơn đã mất `6` lần dịch tham chiếu nếu có `n` đơn thì bản cũ tốn `O(n^2)` rất chậm
còn nếu viết `orders = [o for o in orders if not is_cancelled(o[1])]` bên trong hàm thì không đạt yêu cầu sửa tại chỗ vì phép gán chỉ tạo ra một list mới rồi gán vào biến cục bộ `orders` trong hàm biến `same` bên ngoài vẫn trỏ về list cũ chưa dọn nên kiểm tra `same is orders` ở ngoài hàm hoặc so sánh nội dung `same` sau khi gọi hàm sẽ thấy `same` không hề thay đổi
## 3 cách dọn một lượt chạy tay ví dụ
dùng hai chỉ số `read_index` chạy từ `0` đến `n - 1` để đọc từng đơn và `write_index` bắt đầu từ `0` để ghi đè các đơn không bị hủy lên đầu list mỗi khi gặp đơn hợp lệ thì gán `orders[write_index] = orders[read_index]` rồi tăng `write_index` lên `1` còn đơn hủy thì bỏ qua cuối vòng lặp xóa phần thừa ở đuôi bằng `del orders[write_index:]` và trả về `n - write_index`
| bước | chỉ số đọc | chỉ số ghi | list |
| khởi tạo | - | `0` | `[GF1 GF2 GF3 GF4 GF5 GF6 GF7]` |
| đọc `GF1` (`DONE`) | `0` | `1` | `[GF1 GF2 GF3 GF4 GF5 GF6 GF7]` |
| đọc `GF2` (`CANCELLED`) | `1` | `1` | `[GF1 GF2 GF3 GF4 GF5 GF6 GF7]` |
| đọc `GF3` (`cancelled`) | `2` | `1` | `[GF1 GF2 GF3 GF4 GF5 GF6 GF7]` |
| đọc `GF4` (`DONE`) | `3` | `2` | `[GF1 GF4 GF3 GF4 GF5 GF6 GF7]` |
| đọc `GF5` (`PENDING`) | `4` | `3` | `[GF1 GF4 GF5 GF4 GF5 GF6 GF7]` |
| đọc `GF6` (`Cancelled`) | `5` | `3` | `[GF1 GF4 GF5 GF4 GF5 GF6 GF7]` |
| đọc `GF7` (`DONE`) | `6` | `4` | `[GF1 GF4 GF5 GF7 GF5 GF6 GF7]` |
| cắt đuôi `del orders[4:]` | - | `4` | `[GF1 GF4 GF5 GF7]` |
lệnh cắt đuôi `del orders[write_index:]` chỉ xóa `r = n - write_index` phần tử ở cuối list nên không phải dịch phần tử nào phía sau chỉ tốn `O(r)` thao tác và vì `r <= n` nên tổng thời gian vẫn là `O(n) + O(r) = O(n)` không làm thay đổi độ phức tạp Big-O của cả hàm
## 4 keep_last có ghi đè không
khi `0 < k < total` ta đặt `drop_count = total - k > 0` rồi chép `orders[i] = orders[drop_count + i]` với `i` chạy từ `0` đến `k - 1`
cách này không bao giờ ghi đè đơn chưa kịp dời vì `drop_count > 0` nên luôn có `i < drop_count + i` nghĩa là vị trí đích `i` luôn nằm bên trái vị trí nguồn `drop_count + i` những ô bị ghi đè đều là phần đầu cũ cần bỏ hoặc là ô đã được chép sang trái ở các bước trước đó
## 5 bộ dữ liệu thử
| dữ liệu | kết quả mong đợi | kết quả chạy thật |
| bẫy 1 đơn hủy liền nhau `[GF1 DONE GF2 CANCELLED GF3 cancelled GF4 DONE]` | trả `2` list còn `[GF1 GF4]` | trả `2` list còn `[GF1 GF4]` |
| bẫy 2 không có đơn hủy `[GF1 DONE GF2 PENDING]` | trả `0` list giữ nguyên `[GF1 GF2]` | trả `0` list giữ nguyên `[GF1 GF2]` |
| bẫy 2 toàn bộ hủy `[GF1 CANCELLED GF2 Cancelled]` | trả `2` list thành `[]` | trả `2` list thành `[]` |
| bẫy 3 `k` ở biên `[GF1 GF2]` với `k = 5` và `k = 0` và `k = -3` | `k = 5` trả `0` giữ `2` đơn còn `k = 0` và `k = -3` đều trả `2` list `[]` | `k = 5` trả `0` list `[GF1 GF2]` còn `k = 0` và `k = -3` đều trả `2` list `[]` |
| bẫy 4 sửa tại chỗ `same = o5` với `[GF1 DONE GF2 CANCELLED GF3 DONE]` và `k = 1` | `same is o5` là `True` list còn `[GF3]` | `same is o5` là `True` list còn `[GF3]` |
| bẫy 5 `200000` đơn giữ `1000` đơn | xóa `66667` bỏ `132333` còn `1000` đơn đầu `GF198500` dưới `1` giây | xóa `66667` bỏ `132333` còn `1000` đơn đầu `GF198500` chạy hết `32` ms |
## 6 độ phức tạp
| cách | thời gian | bộ nhớ phụ |
| bản cũ | `O(n^2)` | `O(1)` |
| `remove_cancelled` | `O(n)` | `O(1)` |
| `keep_last` | `O(n)` | `O(1)` |
