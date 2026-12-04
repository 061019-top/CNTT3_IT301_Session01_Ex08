1. Tính tổng số trang và cách chia nguyên làm tròn lên

7 // 3 ra 2 là vì phép chia nguyên cắt bỏ phần dư 1 đơn, thành ra trang thứ 3 bị mất luôn dù vẫn còn đơn lẻ. Muốn không sót đơn thì phải làm tròn lên:
(n_orders + size - 1) // size
Thử xem:
- 6 đơn, size = 3: (6 + 3 - 1) // 3 = 8 // 3 = 2 trang (vừa khít, không dư).
- 7 đơn, size = 3: (7 + 3 - 1) // 3 = 9 // 3 = 3 trang (có thêm 1 trang cho đơn lẻ).
- 0 đơn, size = 3: (0 + 3 - 1) // 3 = 2 // 3 = 0 trang (không có đơn thì không có trang nào).

2. Lỗi start ở trang 1 và cách tính vị trí đúng

Code cũ lấy start = page * size, nên ở trang 1 (size = 3) nó tính start = 3, nhảy thẳng sang phần tử thứ 4 (DH8004) thay vì bắt đầu từ đơn mới nhất.
Trang tính từ 1 nên trước trang page đã có (page - 1) trang rồi, vậy vị trí bắt đầu phải tính theo page - 1: start = (page - 1) * size.

3. Vì sao trang 0 lại hiện đơn và cần chặn những điều kiện gì
Truyền page = 0 thì start = 0 * 3 = 0, cắt từ đầu danh sách đã đảo nên vô tình lòi ra 3 đơn mới nhất dù trang 0 là sai.
Trước khi lấy dữ liệu cần kiểm tra rõ đầu vào:
- size <= 0 hoặc n == 0 thì không thể chia trang -> trả về [].
- page < 1 hoặc page > total_pages(n, size) thì trang nằm ngoài phạm vi -> trả về [].

4. Lát cắt orders[::-1] tốn bao nhiêu bộ nhớ

orders[::-1] tạo ra một list mới đảo ngược toàn bộ danh sách, nên với 50.000 đơn thì tốn thêm 50.000 phần tử trong bộ nhớ.
Vậy bộ nhớ phụ của get_page bản cũ là O(n).

5. Vị trí đơn mới nhất của trang page trong orders và chạy tay trang 2

Danh sách orders đang xếp từ cũ đến mới nên đơn mới nhất nằm ở cuối, index là n - 1. Sang trang page, mình đã bỏ qua (page - 1) * size đơn tính từ cuối lên, nên đơn đầu trang page nằm ở index:
start_idx = n - 1 - (page - 1) * size
Từ đó mình lùi dần về đầu mảng (bước -1), lấy đủ size đơn hoặc dừng sớm nếu hết mảng (idx < 0).
Chạy tay với 7 đơn, size = 3, page = 2:
- start_idx = 7 - 1 - (2 - 1) * 3 = 6 - 3 = 3 -> 'DH8004'
- lùi về idx = 2 -> 'DH8003'
- lùi về idx = 1 -> 'DH8002'
- lấy đủ 3 đơn -> trả về ['DH8004', 'DH8003', 'DH8002'].

6. So sánh thời gian và bộ nhớ phụ của get_page

Bản cũ (dùng orders[::-1]): phải duyệt và tạo bản sao cả mảng nên thời gian là O(n), bộ nhớ phụ là O(n).
Bản mới (lùi từ start_idx lấy tối đa size phần tử): chỉ chạm vào tối đa size phần tử nên thời gian là O(size), bộ nhớ phụ là O(size).