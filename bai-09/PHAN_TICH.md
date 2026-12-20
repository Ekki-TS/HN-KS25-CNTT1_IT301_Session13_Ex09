# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `is_valid_code` | str | True, ví dụ "TX1001", "TX54321" | "", "TX", "TX123", "TX123456", "TX12A4", "AB1234" đều trả False |
| `register` | code: str, name: str | "Đã đăng ký TX1001: Nguyễn Văn An", trạng thái ban đầu Nghỉ | " tx1002 " -> "Đã đăng ký TX1002: ...", mã đã có (kể cả "tx1001") -> "Mã đã tồn tại: TX1001", tên cũ giữ nguyên. "Mã không hợp lệ: TX12A4" (in mã đã chuẩn hóa, chuỗi rỗng thì in "Mã không hợp lệ: ") |
| `set_status` | code: str, status: str | "TX1001: Sẵn sàng" (in mã chuẩn hóa) | Trạng thái sai (kiểm trước): "Trạng thái không hợp lệ: Bay", kể cả khi mã cũng không tồn tại. Mã không có: "Không có tài xế TX9999". Bẫy 1: "tx1002" được hiểu là TX1002. Bẫy 4: đặt Sẵn sàng hai lần không đếm hai lần; hai kiểu lệnh bị từ chối ở trên không đổi bộ đếm |
| `lookup` | code: str | "TX1002 \| Trần Thị Bình \| Đang chở khách" | Chưa đăng ký hoặc mã sai dạng: "Không có tài xế TX7777". Bẫy 1: "Tx1002" ra cùng kết quả với "TX1002" |
| `count_available` | không có | int >= 0, số tài xế đang Sẵn sàng | Bẫy 4: không tăng khi đặt trùng, giảm khi rời Sẵn sàng, không đổi khi lệnh bị từ chối. Bẫy 5: gọi 100.000 lần vẫn tức thì (O(1)). Sổ rỗng trả 0 |

## 2. Chạy tay set_status của kịch bản

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---|
| set_status("TX1001", "Sẵn sàng") | Sẵn sàng (Nghỉ -> Sẵn sàng: +1) | Nghỉ | 1 |
| set_status("tx1002", "Sẵn sàng") | Sẵn sàng | Sẵn sàng (+1; tx1002 chuẩn hóa thành TX1002) | 2 |
| set_status("TX1002", "Đang chở khách") | Sẵn sàng | Đang chở khách (rời Sẵn sàng: -1) | 1 |
| set_status("TX1001", "Sẵn sàng") | Sẵn sàng (cũ cũng là Sẵn sàng: không đổi) | Đang chở khách | 1 (không đếm hai lần) |
| set_status("TX9999", "Nghỉ") | Sẵn sàng | Đang chở khách | 1 (bị từ chối: Không có tài xế TX9999) |
| set_status("TX1001", "Bay") | Sẵn sàng | Đang chở khách | 1 (bị từ chối: Trạng thái không hợp lệ: Bay) |

## 3. Giá trị lưu trong HashTable

Mỗi mã chuẩn hóa là khóa; giá trị là một list hai phần tử [tên, trạng thái]

Lý do: list là đối tượng *có thể sửa tại chỗ*. set_status chỉ cần driver = table.get(code) rồi gán driver[1] = status. Vì get trả về chính đối tượng nằm trong ô của bảng, thay đổi hiện ngay trong bảng, không cần put lại (nếu lưu tuple hoặc chuỗi bất biến thì buộc phải put lại, tốn thêm một lần băm và duyệt ô). Đồng thời get trả None khi không có khóa, mà giá trị đã lưu luôn là list (không bao giờ None), nên get(code) is None đủ để biết mã chưa đăng ký.

## 4. Vì sao count_available là O(1)

Màn hình điều phối gọi count_available() mỗi giây, và bẫy 5 gọi 100.000 lần. Nếu hàm đếm bằng cách duyệt toàn bảng (lấy từng ô, từng cặp, so trạng thái với Sẵn sàng) thì mỗi lần gọi phải xem N = 100.000 tài xế. Với 100.000 lần gọi:

> 100.000 lần gọi x 100.000 phép so sánh trạng thái = 10^10 (mười tỉ) phép so sánh

Python làm khoảng 10^7 phép đơn giản mỗi giây nên cần cỡ nhiều trăm đến hơn nghìn giây, vượt xa giới hạn 3 giây. Ngoài ra duyệt bảng còn phải đi qua cả các ô rỗng (bảng có 262.144 ô khi chứa 100.000 tài xế), tức còn nặng hơn con số trên.

Cách làm: duy trì bộ đếm _available ngay lúc đổi trạng thái (mục 2). Chi phí đếm bị dồn vào set_status (cộng/trừ 1, O(1)) nên count_available chỉ return self._available: O(1), không phụ thuộc số tài xế.

## 5. Kiểm tra mã đã tồn tại

register dùng self._table.get(code) is not None. HashTable dùng chaining và tự gấp đôi số ô khi hệ số tải vượt 0,75, nên mỗi ô chứa trung bình không quá ~0,75 phần tử. get chỉ băm khóa (độ dài khóa tối đa 7 nên là hằng số) rồi so sánh khóa với vài cặp trong một ô: O(1) trung bình, không duyệt cả bảng. (Trường hợp xấu nhất O(N) nếu mọi khóa dồn vào một ô, nhưng hệ số tải được giữ thấp nên hiếm.)

Vì sao phải chuẩn hóa trước khi kiểm tra: bảng băm so khóa theo từng ký tự, nên "tx1002", " tx1002 ", "Tx1002" và "TX1002" là bốn khóa khác nhau, mà còn băm ra các ô khác nhau. Nếu kiểm tra khi chưa chuẩn hóa, một tài xế viết khác kiểu sẽ không bị phát hiện là trùng, bị đăng ký hai lần (bẫy 2) và bị trả lương hai lần. Chuẩn hóa trước đảm bảo mỗi tài xế chỉ có một khóa chuẩn duy nhất dùng cho cả register, set_status và lookup. Kiểm tra dạng mã cũng cần mã đã chuẩn hóa, nếu không "tx1001" bị coi là sai dạng dù đúng.

Thứ tự trong register: chuẩn hóa -> kiểm tra dạng (Mã không hợp lệ) -> kiểm tra tồn tại (Mã đã tồn tại) -> put.

## 6. Bộ dữ liệu thử

Cột "Kết quả mong đợi" tính tay trước khi chạy; cột "Kết quả chạy thật" lấy từ chương trình.

| Bẫy | Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| 1 | register(" tx1002 ", "Bình") | Đã đăng ký TX1002: Bình | Đã đăng ký TX1002: Bình |
| 1 | lookup("Tx1002") sau dòng trên | TX1002 \| Bình \| Nghỉ | TX1002 \| Bình \| Nghỉ |
| 2 | register("Tx1002", "X") khi TX1002 đã có | Mã đã tồn tại: TX1002, tên cũ vẫn là Bình | Mã đã tồn tại: TX1002; lookup vẫn ra tên Bình |
| 3 | register("TX12a4", "X") | Mã không hợp lệ: TX12A4 | Mã không hợp lệ: TX12A4 |
| 3 | register("", "X"), "TX", "TX123" | Mã không hợp lệ:  , ... TX, ... TX123 | đúng như mong đợi |
| 3 | register("TX123456", "X"), "AB1234" | Mã không hợp lệ: TX123456, ... AB1234 | đúng như mong đợi |
| 3 | register("TX1234") và register("TX12345") (biên 4 và 5 chữ số) | đăng ký thành công cả hai | Đã đăng ký TX1234: X, Đã đăng ký TX12345: X |
| 4 | Đăng ký TX1001, set_status Sẵn sàng hai lần liên tiếp, rồi count_available() | 1 | 1 |
| 4 | Tiếp theo set_status("TX1001", "Nghỉ"), count_available() | 0 | 0 |
| 4 | Tiếp theo set_status("TX1001", "Bay"), set_status("TX9999", "Nghỉ"), count_available() | Trạng thái không hợp lệ: Bay, Không có tài xế TX9999, bộ đếm vẫn 0 | đúng như mong đợi, bộ đếm 0 |
| thứ tự kiểm tra | set_status("TX9999", "Bay") | Trạng thái không hợp lệ: Bay (kiểm trạng thái trước) | Trạng thái không hợp lệ: Bay |
| 5 | 100.000 register, 50.000 set_status Sẵn sàng, 100.000 lần count_available | 50000, tổng 5.000.000.000, < 3 giây | 50000; đăng ký + đổi trạng thái ~0,44 s, 100.000 lần đếm ~0,004 s; pytest 6/6 xanh |
| kịch bản | python so_tai_xe.py | 12 dòng như mục 3 của đề | khớp đúng 12 dòng, cuối là Đang sẵn sàng: 1 |

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| normalize | O(1) (xử lý chuỗi tối đa vài ký tự) | O(1) |
| is_valid_code | O(1): kiểm tra độ dài trước rồi tối đa 5 chữ số | O(1) |
| register | O(1) trung bình: get + put trên ô ngắn. Riêng lần put làm bảng gấp đôi thì tốn O(N) nhưng chia đều cho các lần đăng ký (amortized O(1)); xấu nhất O(N) | O(1) thêm cho mỗi tài xế mới (một list [tên, trạng thái]); toàn sổ O(N) |
| set_status | O(1) trung bình: get rồi sửa tại chỗ và cập nhật bộ đếm; không put nên không có resize | O(1) |
| lookup | O(1) trung bình: một lần get | O(1) |
| count_available | O(1): trả về thuộc tính _available | O(1) |
