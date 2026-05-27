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

# Kỹ thuật thay thế

## match - case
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

## Dictionary Mapping
<pre>
Còn gọi là Lookup Table

Với if-elif: Độ phức tạp là O(n)
Với Dictionary: Độ phức tạp là O(1)

# Khi cần mở rộng, chỉ cần update "Cấu hình", không sửa "Logic"
server_mapping = {
  0: "Server Alpha",
  1: "Server Beta",
  2: "Server Gamma"
}
        
# Kiểm tra ưu tiên trước (chia hết cho 6)
if user_id % 6 == 0:
  print(f"User {user_id} -> Ưu tiên xử lý cao")
else:
  remainder = user_id % 3
  server_name = server_mapping.get(remainder)
  print(f"User {user_id} -> thuộc nhóm {server_name}")
</pre>