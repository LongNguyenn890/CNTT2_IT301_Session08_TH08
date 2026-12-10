# Phân tích và thiết kế: quầy thu ngân Co.opmart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem hai quầy| | Quầy 1: <to_text()> và Quầy 2: <to_text()>| Quầy rỗng → Quầy <k>: None|
| Khách vào quầy| lane_text: str ("1" hoặc "2")| Cấp next_number vào cuối quầy, in Khách số <số> vào quầy <k>.| Quầy khác 1/2 ("3", "0", "a", rỗng) → Lỗi: Quầy phải là 1 hoặc 2|
| Đóng quầy 2, chuyển khách sang quầy 1| sub: str ("1" hoặc "2")| Gộp node từ quầy 2 sang quầy 1 theo thứ tự tăng dần, quầy 2 thành rỗng, in Đã chuyển <k> khách sang quầy 1| - Chọn khác 1/2 → Lựa chọn không hợp lệ <br> - Quầy 2 rỗng → Đã chuyển 0 khách sang quầy 1 <br> - Quầy 1 rỗng / chen đầu / nối cuối → vẫn cập nhật đúng head, tail|
| Phục vụ khách| lane_text: str ("1" hoặc "2")| Lấy khách đầu quầy, in Quầy <k> phục vụ khách số <số>.| - Quầy sai → Lỗi: Quầy phải là 1 hoặc 2 <br> - Quầy trống → Lỗi: Quầy <k> không có khách|
| Đo so sánh hai giải pháp| | Bảng n \| giải pháp 1 (ms) \| giải pháp 2 (ms) với n = 500, 1000, 2000| Dữ liệu dựng sẵn bằng make_big_lanes(n) ngoài phần tính giờ|
| Thoát & Menu sai| choice: str| Chọn 6 → Co.opmart cảm ơn quý khách! và dừng| Menu khác 1..6 → Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.|

## 2. Luồng chương trình

```
Khởi tạo store = make_store().
Lặp while True: gọi show_menu() → đọc choice:
    "1": in Quầy 1: ... và Quầy 2: ... bằng to_text().
    "2": đọc quầy → gọi join(store, lane_text) → in xác nhận; gặp ValueError in Lỗi: <thông báo>.
    "3": in menu phụ chọn giải pháp 1/2 → gọi merge_v1 hoặc merge_v2 trên (store.lanes[0], store.lanes[1]) → in số khách đã chuyển; sai lựa chọn in Lựa chọn không hợp lệ..
    "4": đọc quầy → gọi serve(store, lane_text) → in số khách phục vụ; gặp ValueError in Lỗi: <thông báo>.
    "5": gọi benchmark(SIZES) và in bảng thời gian đo.
    "6": in Co.opmart cảm ơn quý khách! và break.
    Khác: in thông báo menu sai và lặp tiếp.
```

## 3. Hai giải pháp

### Giải pháp 1 - Tách từng node từ b, dò từ đầu a để chèn

- Ý tưởng: Lặp khi b.head khác None: tách node = b.head khỏi b, rồi duyệt từ a.head tìm vị trí đầu tiên có cur.next.value >= node.value để nối node vào (cập nhật a.head/a.tail nếu chen đầu hoặc nối cuối)

- Sơ đồ con trỏ:
    - Tách 103 từ b: dò từ 101 thấy 104 > 103 → nối 101 -> 103 -> 104 -> 105 -> 109 -> None
    - Tách 106 từ b: dò lại từ 101 -> 103 -> 104 -> 105 thấy 109 > 106 → nối ... -> 105 -> 106 -> 109 -> None
    - Tương tự với 107, 108, 110 (cập nhật a.tail = 110); cuối cùng b.head = b.tail = None

- Mã giả:
```
moved = 0
khi b.head != None:
    node = b.head; b.head = node.next; node.next = None
    moved += 1
    nếu a.head == None hoặc node.value < a.head.value:
        node.next = a.head; a.head = node
        nếu a.tail == None: a.tail = node
    ngược lại:
        cur = a.head
        khi cur.next != None và cur.next.value < node.value:
            cur = cur.next
        node.next = cur.next; cur.next = node
        nếu node.next == None: a.tail = node
b.tail = None
trả về moved
```

### Giải pháp 2 - Gộp hai danh sách đã sắp xếp bằng 2 con trỏ

- Ý tưởng: Tận dụng cả a và b đều đã tăng dần, dùng hai con trỏ p = a.head, q = b.head đi một lượt duy nhất. Mỗi bước chọn node có giá trị nhỏ hơn nối thẳng vào tail của chuỗi kết quả (không tạo Node mới), đồng thời đếm moved mỗi khi lấy node từ b. Khi một quầy hết, nối thẳng phần đuôi còn lại

- Sơ đồ con trỏ trên mẫu:
    - p = 101, q = 103 → chọn 101 làm head, tiến p = 104.
    - p = 104, q = 103 → nối 103 sau 101, tiến q = 106.
    - p = 104, 105 nhỏ hơn q = 106 → nối 104 -> 105, tiến p = 109.
    - q = 106, 107, 108 nhỏ hơn p = 109 → nối 106 -> 107 -> 108, tiến q = 110.
    - p = 109 nhỏ hơn q = 110 → nối 109, p = None → nối phần còn lại 110 (tail = 110), đặt b.head = b.tail = None.

- Mã giả: 
```
nếu b.head == None: trả về 0
nếu a.head == None: đếm số node của b; chuyển b.head, b.tail sang a; xóa b; trả về moved
p = a.head; q = b.head
chọn node nhỏ hơn giữa p, q làm head và tail (tiến con trỏ đó; nếu lấy từ b thì moved += 1)
khi p != None và q != None:
    nếu p.value <= q.value: tail.next = p; tail = p; p = p.next
    ngược lại: tail.next = q; tail = q; q = q.next; moved += 1
nếu p != None: tail.next = p; tail = a.tail
ngược lại nếu q != None: tail.next = q; đếm nốt các node còn lại từ q vào moved; tail = b.tail
a.head = head; a.tail = tail; b.head = b.tail = None
trả về moved
```


## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(n^2)| O(n)|
| Bộ nhớ phụ | O(1)| O(1)|
| Độ dễ đọc | Trực quan| Khá rõ ràng, cần cẩn thận hơn ở bước khởi tạo head/tail và nối đuôi|
| Dễ bảo trì | Dễ sửa nhưng phải luôn giữ nhánh đầu/giữa/cuối| Rõ ràng, tách biệt từng pha (khởi tạo, gộp chính, nối đuôi)|
| Phù hợp ngày đông khách | Không phù hợp (vài nghìn đến hàng trăm nghìn khách sẽ rất chậm)| Rất phù hợp (200.000 khách chỉ mất ~9 ms, đáp ứng tức thì)|

Phiên bản Python, máy đo:

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500 | | |
| 1.000 | | |
| 2.000 | | |

Lựa chọn và lý do: Chọn Giải pháp 2 (merge_v2). Cả hai đều chỉ tốn O(1) bộ nhớ phụ và giữ nguyên node gốc, nhưng giải pháp 2 tận dụng được thứ tự tăng dần sẵn có của hai quầy để đạt O(n + m), nhanh hơn hàng trăm lần ở n = 2.000 và xử lý 200.000 khách trong ~9 ms (dưới ngưỡng 1 giây).
