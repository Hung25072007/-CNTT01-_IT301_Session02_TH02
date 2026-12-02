# PHÂN TÍCH BÀI TẬP FAHASA STOCK CLI

## 1. Input / Output

### Chức năng 1: Xem kho sách
- Input: Danh sách sách trong kho.
- Output: Mã sách, tên sách, số lượng tồn, giá bán và tổng giá trị kho.
- Kho rỗng: In "Kho sách đang trống."

### Chức năng 2: Nhập sách
- Input: Mã sách, tên sách, giá bán, số lượng.
- Output: Cộng số lượng nếu sách đã tồn tại hoặc thêm sách mới.
- Mã trống: Báo "Mã sách không được để trống".
- Mã trùng: Báo mã sách đã có trong kho.
- Tên trống: Báo "Tên sách không được để trống".
- Giá hoặc số lượng sai: Báo lỗi số nguyên dương.
- Dữ liệu sai không làm thay đổi kho.

### Chức năng 3: Bán sách
- Input: Mã sách và số lượng bán.
- Output: Số lượng sách còn lại.
- Mã không tồn tại: Báo mã sách không có trong kho.
- Số lượng sai: Báo lỗi số nguyên dương.
- Bán quá tồn: Báo số lượng còn lại.
- Bán hết sách: Số lượng tồn bằng 0.

### Chức năng 4: Top 3 sách tồn nhiều nhất
- Input: Danh sách sách trong kho.
- Output: Tối đa 3 sách có số lượng tồn cao nhất.
- Nếu số lượng bằng nhau thì giữ thứ tự ban đầu.
- Không làm thay đổi danh sách kho.

### Chức năng 5: Thoát
- Input: Lựa chọn 5.
- Output: "Đã đóng sổ kho. Hẹn gặp lại!"

Lựa chọn menu không hợp lệ sẽ hiển thị thông báo lỗi và yêu cầu nhập lại.

## 2. Luồng chương trình

1. Khởi tạo kho sách bằng make_books().
2. Hiển thị menu chính.
3. Nhận lựa chọn từ người dùng.
4. Gọi chức năng tương ứng.
5. Kiểm tra dữ liệu và xử lý lỗi.
6. Quay lại menu sau mỗi thao tác.
7. Chọn 5 để kết thúc chương trình.

## 3. Xử lý Top 3

Không sắp xếp trực tiếp danh sách kho vì sẽ làm thay đổi thứ tự ban đầu.

Sử dụng sorted() để tạo danh sách mới, sắp xếp theo số lượng tồn giảm dần.

Python sorted() giữ thứ tự tương đối của các phần tử có khóa bằng nhau.

Bộ nhớ phụ:
- Danh sách mới chứa tối đa n đầu sách.
- Độ phức tạp bộ nhớ phụ: O(n).

## 4. Độ phức tạp Big-O

Gọi n là số đầu sách trong kho.

| Chức năng | Thời gian |
|---|---|
| Xem kho sách | O(n) |
| Nhập sách | O(n) |
| Bán sách | O(n) |
| Top 3 sách | O(n log n) |

Giải thích:
- Xem kho: Duyệt toàn bộ danh sách.
- Nhập sách: Tìm mã sách bằng vòng lặp.
- Bán sách: Tìm mã sách bằng vòng lặp.
- Top 3: Sắp xếp danh sách bằng sorted().

## 5. Kết luận

Chương trình quản lý kho sách bằng danh sách list.
Các chức năng nhập, bán, xem kho và thống kê được tách thành các hàm riêng.

Chương trình có kiểm tra dữ liệu đầu vào, xử lý ngoại lệ và không làm thay đổi kho khi thao tác thất bại.
