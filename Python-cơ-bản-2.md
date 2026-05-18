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

# if-elif-else
<pre>
Python sẽ kiểm tra từ trên xuống dưới
- nếu gặp điều kiện nào đúng đầu tiên, nó sẽ thực thi khối lệnh đó
- và bỏ qua các phần còn lại.
</pre>

<pre>
If lồng nhau (Nested If)
- Dùng để kiểm tra những điều kiện phụ thuộc lẫn nhau.
Ví dụ: Kiểm tra một số là số dương, sau đó mới kiểm tra nó là chẵn hay lẻ.
num = 10
if num >= 0:
    if num % 2 == 0:
        print("Số dương chẵn")
    else:
        print("Số dương lẻ")
</pre>

# Kiểm tra chuỗi
<pre>
.strip() để loại bỏ khoảng trắng thừa.
.isdigit(): Kiểm tra nếu toàn bộ là số.
.isalnum():
+ Kiểm tra nếu là chữ và số (không chứa ký tự đặc biệt như @, #, $).
</pre>

# match - case
<pre>
if pt == '+':
    ket_Qua = num1 + num2
elif pt == '-':
    ket_Qua = num1 - num2
elif pt == 'x':
    ket_Qua = num1 * num2
elif pt == '/':
    ket_Qua = num1 / num2
</pre>
<pre>
match pt:
    case '+': ket_Qua = num1 + num2
    case '-': ket_Qua = num1 - num2
    case 'x': ket_Qua = num1 * num2
    case '/': ket_Qua = num1 / num2
</pre>

# Code mẫu:
<pre>
pass_word = input("Nhập mật khẩu: ")

condition_1 = len(pass_word) > 8
condition_2 = any(char.isdigit() for char in pass_word)
condition_3 = any(char.isupper() for char in pass_word)

if condition_1 and condition_2 and condition_3:
  print("Mật khẩu hợp lệ")
else:
  print("Mật khẩu không hợp lệ")
</pre>

# List Comprehension
<pre>
Cách viết for truyền thống:

raw_columns = [" First Name ", "Last_Name", "AGE ", " email_Address"]
clean_columns = []
for col in raw_columns:
    clean_columns.append(col.strip().lower())
</pre>

<pre>
clean_columns = [col.strip().lower() for col in raw_columns]
# Output: ['first name', 'last_name', 'age', 'email_address']
</pre>

<pre>
Filtering với if

user_ids = [101, None, 103, "", 105, "None"]
# Lọc bỏ None và chuỗi rỗng
valid_ids = [uid for uid in user_ids if uid is not None and uid != ""]
# Output: [101, 103, 105, 'None']
</pre>