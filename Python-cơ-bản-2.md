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