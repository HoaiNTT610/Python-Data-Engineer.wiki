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