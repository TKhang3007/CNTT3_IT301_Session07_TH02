# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output
| Chức năng | Input             | Output khi hợp lệ                             | Trường hợp lỗi |
|---        |---                |---                                            |---|
| 1         | Không cần nhập    | Hiển thị sơ đồ và số ghế còn trống            | Không có |
| 2         | Tên ghế           | Đã đặt ghế (mã)                               | Ghế sai định dạng, ngoài phòng hoặc đã có người đặt |
| 3         | Tên ghế           | Đã hủy ghế (mã)                               | Ghế sai định dạng, ngoài phòng hoặc chưa được đặt |
| 4         | Số người k (1–10) | Hiển thị khối ghế trống liền nhau đầu tiên    | Lỗi: Số người phải là số nguyên từ 1 đến 10 hoặc Không còn đủ ghế liền nhau |
| 5         | Không cần nhập    | Chúc quý khách xem phim vui vẻ!               | Menu sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |

## 2. Luồng chương trình
Hiển thị menu và nhận lựa chọn
    Chọn 1:
        Hiển thị sơ đồ ghế và số ghế còn trống
    Chọn 2:
        Nhập tên ghế, kiểm tra và đặt ghế nếu hợp lệ
    Chọn 3:
        Nhập tên ghế, kiểm tra và hủy ghế nếu ghế đã được đặt
    Chọn 4:
        Nhập số người, tìm khối ghế trống liền nhau đầu tiên
    Chọn 5:
        Thông báo và kết thúc chương trình
Nếu dữ liệu sai thì hiển thị lỗi và tiếp tục menu

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is

Cách tạo sai:
hall = [["."] * 3] * 2

Sơ đồ tham chiếu:

hall --> Hàng 0 ---
     |            |--> Cùng một list [".", ".", "."]
     --> Hàng 1 ---

Kiểm chứng:
print(hall[0] is hall[1])  # True

Hai hàng dùng chung một list. Vì vậy, thay đổi một hàng sẽ làm hàng còn lại thay đổi theo

Cách tạo đúng:
hall = [["." for _ in range(3)] for _ in range(2)]

Sơ đồ tham chiếu:
hall --> Hàng 0 --> [".", ".", "."]
     |
     |--> Hàng 1 --> [".", ".", "."]

Kiểm chứng:
print(hall[0] is hall[1])  # False

Mỗi hàng là một list riêng nên đặt ghế ở hàng này không ảnh hưởng hàng khác

## 4. Công thức chỉ số và Big-O
Công thức đổi tên ghế thành chỉ số:

Ví dụ ghế C5:
- Chỉ số hàng: ord('C') - ord('A') = 2
- Chỉ số ghế: 5 - 1 = 4

Vậy C5 tương ứng với hall[2][4]

Bảng độ phức tạp:
| Thao tác      | Big-O theo R, C   | Lý do |
|---            |---                |---    |
| book()        | O(1)              | Truy cập trực tiếp một ghế bằng chỉ số hàng và cột |
| free_count()  | O(R × C)          | Phải kiểm tra toàn bộ ghế trong phòng |
| find_block()  | O(R × C)          | Duyệt từng ghế trong các hàng để tìm khối ghế trống liền nhau |

Trong đó R là số hàng và C là số ghế của mỗi hàng