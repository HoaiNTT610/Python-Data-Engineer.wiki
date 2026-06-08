# Kiểu dữ liệu
<pre>
int: 10, -5
float: 10.5, 3.14
str: "Hello", 'DE'
bool: True, False
</pre>

<pre>
Ép kiểu:
int(x): Chuyển sang số nguyên.
float(x): Chuyển sang số thực.
str(x): Chuyển mọi thứ thành chuỗi để nối chuỗi hoặc lưu trữ văn bản.
</pre>

<pre>
Trong các hệ thống dữ liệu lớn (Big Data), việc chọn đúng kiểu giữ liệu int32 hay int64...
sẽ giúp tối ưu bộ nhớ:
- quyết định hệ thống của bạn chạy nhanh hay chậm
- tốn ít hay nhiều tiền server.
</pre>


# Module và package

# Nhóm function cơ bản

<pre>
Nhóm xử lý chuỗi: .upper(), .lower(), .split(), .join(), .strip().
Nhóm xử lý danh sách (List): .append(), .pop(), .sort(), len().
Nhóm chuyển đổi kiểu dữ liệu: int(), str(), list(), dict().
Nhóm kiểm tra: any(), all(), isinstance().
</pre>

<pre>
Công cụ hỗ trợ các function có thể sử dụng:
Hàm dir():
- Liệt kê tất cả các phương thức mà một đối tượng có thể sử dụng.
- Ví dụ: dir(str) sẽ hiện ra (isupper, isdigit,...).
Hàm help(): 
- Xem giải thích chi tiết về cách dùng một hàm.
- Ví dụ: help(print) sẽ cho biết tất cả các tham số của hàm print.
IntelliSense (Gợi ý code):
- Sử dụng các trình soạn thảo như VS Code hay PyCharm.
- Khi gõ chuoi., nó sẽ tự động hiện ra một danh sách các hàm kèm giải thích.
</pre>

<pre>
range(start, stop, step)
range(stop):
- Chạy từ 0 đến stop - 1.
- range(3) -> 0, 1, 2
range(start, stop):
- Chạy từ start đến stop - 1.
- range(2, 6) -> 2, 3, 4, 5
range(start, stop, step):
- Chạy từ start đến stop - 1, mỗi bước nhảy cách nhau step đơn vị.
- range(1, 10, 2) -> 1, 3, 5, 7, 9 (Lấy số lẻ)
- range(10, 0, -2) -> 10, 8, 6, 4, 2 (Đếm ngược, step âm)
</pre>

# pathlib
<pre>
from pathlib import Path

path_handling = Path("folder/year=2024/month=05/data_final.csv")
# Lấy tên file (data_final.csv)
file_name = path_handling.name

if Path_Handling.lower().endswith(".csv"):
    print("File là Csv")
</pre>

# Kiểm tra chuỗi
<pre>
.strip() để loại bỏ khoảng trắng thừa.
.isdigit(): Kiểm tra nếu toàn bộ là số.
.isalnum():
+ Kiểm tra nếu là chữ và số (không chứa ký tự đặc biệt như @, #, $).
</pre>
