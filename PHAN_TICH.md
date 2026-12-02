# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không | In từng sách có số thứ tự, rồi tổng các cuốn sách| Kho rỗng: Kho sách đang trống. |
| 2 | Mã dạng chuỗi; mã mới thì thêm tên, giá, số lượng | Mã đã có thì báo đã cộng sách. Tồn mới thì tạo mã mới và thông báo đã thêm sách. | Lỗi: Số lượng phải là số nguyên dương, Lỗi: Giá bán phải là số nguyên dương, Lỗi: Mã sách không được để trống, Lỗi: Tên sách không được để trống |
| 3 | Mã dạng chuỗi, số lượng bán dạng chuỗi rồi đổi sang số | Đã bán kèm tên và số cuốn sách | Lỗi: Mã sách <MÃ> không có trong kho, Lỗi: Không đủ sách: còn <n> cuốn, Lỗi: Số lượng phải là số nguyên dương |
| 4 | Không | Top 3 sách tồn nhiều nhất | Kho rỗng: Kho sách đang trống. |
| Menu | Lựa chọn dạng chuỗi | Chọn 1 đến 4 thì chạy chức năng, chọn 5 thì báo đã đóng sổ kho| Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.|

## 2. Luồng chương trình

1. In menu, đọc lựa chọn.
2. Chọn 1 đến 4 thì gọi chức năng tương ứng. Nếu có lỗi thì in Lỗi kkèm thông báo và kho giữ nguyên.
3. Chọn 5 thì in lời chào và thoát. Chọn sai thì báo và hỏi lại.
4. Quay lại bước 1.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

-Không dùng sort() trên kho vì nó làm đổi thứ tự các đầu sách, mà đề yêu cầu giữ nguyên. Dùng sorted() vì nó tạo list mới nên kho không bị đổi, và tồn bằng nhau vẫn giữ thứ tự cũ.

-Bộ nhớ phụ là list mới có n phần tử, nên tốn thêm O(n).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho | O(n) | Duyệt n sách một lượt |
| 2. Nhập sách | O(n) | Tìm mã trong kho phải duyệt tối đa n sách |
| 3. Bán sách | O(n) | Tìm mã trong kho phải duyệt tối đa n sách |
| 4. Top 3 | O(n log n) | sorted sắp xếp cả n sách |